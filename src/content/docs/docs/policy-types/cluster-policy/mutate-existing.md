---
title: Mutate Existing Resources
description: Retroactively apply mutations to existing resources in your cluster using background policies.
sidebar:
  order: 5
---

In addition to standard mutations, Kyverno also supports mutation on existing resources with `patchStrategicMerge` and `patchesJson6902`. Unlike regular mutate policies that are applied through the AdmissionReview process, mutate existing policies are applied in the background by the background controller, which updates existing resources in the cluster.

These "mutate existing" policies, like traditional mutate policies, are still triggered via the AdmissionReview process but apply to existing resources. This decoupling also allows triggering on one resource and mutating a different one. They may also optionally be configured to apply when the policy itself is updated.

This has two important implications:

1. Mutation for existing resources is an asynchronous process. This means there will be a variable amount of delay between the trigger being observed and the existing resource being mutated.
2. Custom permissions are almost always required. Because these mutations occur on existing resources and not on an AdmissionReview object that does not yet exist, Kyverno may need additional permissions which it does not have by default. See [customizing permissions](/docs/installation/customization#customizing-permissions) for how to grant additional permission to the Kyverno background controller's ServiceAccount. Kyverno performs these permission checks when a mutate existing policy is installed. Missing or incorrect permissions will result in failure to create the policy.

## Trigger And Target Resources

To define a mutate existing policy, trigger resources need to be specified in the `match` block. The target resources, or the resources targeted for mutation, are specified in each mutate rule under `mutate.targets`.

Mutate existing rules differ from standard mutate rules when these targets are defined. All target resources within a single rule must share the same definition schema. For example, a mutate existing rule fails if this rule mutates both `Pod` and `Deployment` as they do not share the same OpenAPI V3 schema except for `metadata`.

Because the `match` and `mutate.targets[]` stanzas have two separate scopes, when wishing to match on and mutate the same kind of resources any exclusionary conditions must be placed in the correct scope. Match filter criteria do not implicitly function as the input filter for target selection. For example, wishing to match on and mutate existing Ingress resources which have the annotation `corp.org/facing=internal` should at least have the annotation as a selection criteria in the targets section and may use either anchors or preconditions as described further below. Placing this annotation in the `match` clause will only result in Kyverno triggering upon those resources and not necessarily mutating them.

:::caution[Note]
Mutation of existing Pods is limited to mutable fields only. See the Kubernetes [documentation](https://kubernetes.io/docs/concepts/workloads/pods/#pod-update-and-replacement) for more details.
:::

This policy, which matches when the trigger resource named `dictionary-1` in the `staging` Namespace changes, writes a label `foo=bar` to the target resource named `secret-1` also in the `staging` Namespace.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: mutate-existing-secret
spec:
  rules:
    - name: mutate-secret-on-configmap-event
      match:
        any:
          - resources:
              kinds:
                - ConfigMap
              names:
                - dictionary-1
              namespaces:
                - staging
      mutate:
        targets:
          - apiVersion: v1
            kind: Secret
            name: secret-1
            namespace: '{{ request.object.metadata.namespace }}'
        patchStrategicMerge:
          metadata:
            labels:
              foo: bar
```

## Policy Update Behavior

By default, the above policy will not be applied when it is installed. This behavior can be configured via the `mutateExistingOnPolicyUpdate` attribute. If you set `mutateExistingOnPolicyUpdate` to `true`, Kyverno will mutate the existing secret on policy `CREATE` and `UPDATE` AdmissionReview events.

When `mutateExistingOnPolicyUpdate` is specified as `true`, `mutate.targets` must be specified.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: mutate-existing-secret
spec:
  rules:
    - name: mutate-secret-on-configmap-event
      match:
        any:
          - resources:
              kinds:
                - ConfigMap
              names:
                - dictionary-1
              namespaces:
                - staging
      mutate:
        mutateExistingOnPolicyUpdate: true
        # ...
        targets:
          - apiVersion: v1
            kind: Secret
            name: secret-1
            namespace: '{{ request.object.metadata.namespace }}'
        # ...
```

:::caution[Note]
Installation of a mutate existing policy affects the `ValidatingWebhookConfiguration` Kyverno manages as opposed to traditional mutate rules affecting the `MutatingWebhookConfiguration`.
:::

## Selecting Targets

When defining a list of `targets[]`, the fields `name` and `namespace` are not strictly required but encouraged. If omitted, it implies a wildcard (`"*"`) for the omitted field which can have unintended impact on other resources.

Target resources can also be selected using label selectors. The below policy example shows a policy that matches `ConfigMaps` with a label `should-match=yes` on `Secret` events.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: mutate-existing-configmap
spec:
  rules:
    - name: mutate-configmap-on-secret-event
      match:
        any:
          - resources:
              kinds:
                - Secret
      mutate:
        targets:
          - apiVersion: v1
            kind: ConfigMap
            selector:
              matchLabels:
                should-match: 'yes'
        patchStrategicMerge:
          metadata:
            labels:
              foo: bar
```

In order to more precisely control the target resources, mutate existing rules support both [context variables](/docs/policy-types/cluster-policy/external-data-sources) and [preconditions](/docs/policy-types/cluster-policy/preconditions). Preconditions which occur inside the `targets[]` array must use the target prefix as described [below](#variables-referencing-target-resources).

This sample below illustrates how to combine preconditions and conditional anchors within `targets[]` to precisely select the desired existing resources for mutation. This policy restarts existing Deployments if they are consuming a Secret that has been updated, has the assigned label `kyverno.io/watch: "true"`, and has a name beginning with `testing-`.

```yaml
apiVersion: kyverno.io/v2beta1
kind: ClusterPolicy
metadata:
  name: refresh-env-var-in-pods
spec:
  rules:
    - name: refresh-from-secret-env
      match:
        any:
          - resources:
              kinds:
                - Secret
              selector:
                matchLabels:
                  kyverno.io/watch: 'true'
              operations:
                - UPDATE
      mutate:
        mutateExistingOnPolicyUpdate: false
        targets:
          - apiVersion: apps/v1
            kind: Deployment
            namespace: '{{request.namespace}}'
            preconditions:
              all:
                - key: '{{target.metadata.name}}'
                  operator: Equals
                  value: testing-*
        patchStrategicMerge:
          spec:
            template:
              metadata:
                annotations:
                  corp.org/random: "{{ random('[0-9a-z]{8}') }}"
              spec:
                containers:
                  - env:
                      - valueFrom:
                          secretKeyRef:
                            <(name): '{{ request.object.metadata.name }}'
```

:::caution[Note]
The targets matched by a mutate existing rule are not subject to Kyverno's [resource filters](/docs/installation/customization#resource-filters). Always develop and test rules in a sandboxed cluster to ensure the scope is correctly confined.
:::

## Reconciliation And DELETE Operations

Mutate existing rules are force reconciled every hour by default regardless of the `mutateExistingOnPolicyUpdate` value. The reconciliation interval can be customized through use of the environment variable `BACKGROUND_SCAN_INTERVAL` set on the background controller.

Starting from Kyverno `v1.11.2`, mutate existing rules that trigger on deletion of a resource will be skipped unless explicitly specified that the `DELETE` operation should match.

For example, the following policy should add a label to a ConfigMap when a Deployment is created or updated.

```yaml
apiVersion: kyverno.io/v1
kind: Policy
metadata:
  name: mutate-configmap-on-undefined-deployment-operation
spec:
  background: false
  rules:
    - name: mutate-configmap-on-undefined-deployment-operation
      match:
        all:
          - resources:
              kinds:
                - Deployment
      mutate:
        targets:
          - apiVersion: v1
            kind: ConfigMap
            name: example
            namespace: example
        patchesJson6902: |-
          - path: "/metadata/labels/modified-by-kyverno"
            op: add
            value: "true"
```

To have it also run the mutation when the Deployment is deleted, the policy should be modified as such.

```yaml
apiVersion: kyverno.io/v1
kind: Policy
metadata:
  name: mutate-configmap-on-undefined-deployment-operation
spec:
  background: false
  rules:
    - name: mutate-configmap-on-undefined-deployment-operation
      match:
        all:
          - resources:
              kinds:
                - Deployment
              operations:
                # add other operations if needed
                - DELETE
      mutate:
        targets:
          - apiVersion: v1
            kind: ConfigMap
            name: example
            namespace: example
        patchesJson6902: |-
          - path: "/metadata/labels/modified-by-kyverno"
            op: add
            value: "true"
```

## Variables Referencing Target Resources

To reference data in target resources, you can define the variable `target` followed by the path to the desired attribute. For example, using `target.metadata.labels.env` references the label `env` in the target resource.

This policy copies the ConfigMaps' value `target.data.key` to their label with the key `env`.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: sync-cms
spec:
  rules:
    - name: concat-cm
      match:
        any:
          - resources:
              kinds:
                - ConfigMap
              names:
                - cmone
              namespaces:
                - foo
      mutate:
        mutateExistingOnPolicyUpdate: false
        targets:
          - apiVersion: v1
            kind: ConfigMap
            name: cmtwo
            namespace: bar
          - apiVersion: v1
            kind: ConfigMap
            name: cmthree
            namespace: bar
        patchesJson6902: |-
          - op: add
            path: "/metadata/labels/env"
            value: "{{ target.data.key }}"
```

The `{{ @ }}` special variable is added to reference the in-line value of the target resource.

This policy adds the value of `keyone` from the trigger ConfigMap named `cmone` in the `foo` Namespace as the prefix to target ConfigMaps in their data with `keynew`.

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: sync-cms
spec:
  rules:
    - name: concat-cm
      match:
        any:
          - resources:
              kinds:
                - ConfigMap
              names:
                - cmone
              namespaces:
                - foo
      mutate:
        mutateExistingOnPolicyUpdate: false
        targets:
          - apiVersion: v1
            kind: ConfigMap
            name: cmtwo
            namespace: bar
          - apiVersion: v1
            kind: ConfigMap
            name: cmthree
            namespace: bar
        patchStrategicMerge:
          data:
            keynew: '{{request.object.data.keyone}}-{{@}}'
```

## Events And Troubleshooting

Once a mutate existing policy is applied successfully, an event can be emitted if `omitEvents` allows it. By default, Kyverno omits success and skipped events.

```sh
$ kubectl describe deploy foobar
...
Events:
  Type     Reason             Age                From                   Message
  ----     ------             ----               ----                   -------
  Normal   PolicyApplied      29s (x2 over 31s)  kyverno-mutate         policy add-sec/add-sec-rule applied
```

To troubleshoot policy application failure, inspect the `UpdateRequest` Custom Resource to get details. Successful `UpdateRequests` may be automatically cleaned up by Kyverno.

For example, if the corresponding permission is not granted to Kyverno, you should see a value of `Failed` in the `updaterequest.status` field, however a permission check is performed when a policy is installed.

```sh
$ kubectl get ur -n kyverno
NAME       POLICY    RULETYPE   RESOURCEKIND   RESOURCENAME   RESOURCENAMESPACE   STATUS   AGE
ur-swsdg   add-sec   mutate     Deployment     foobar         default             Failed   84s

$ kubectl describe ur ur-swsdg -n kyverno
Name:         ur-swsdg
Namespace:    kyverno
...
Status:
  Message:  deployments.apps "foobar" is forbidden: User "system:serviceaccount:kyverno:kyverno-service-account" cannot update resource "deployments" in API group "apps" in the namespace "default"
  State:    Failed
```

## Mutate Existing Tips

Combine multiple mutate existing rules into a single rule when they mutate the same resource. When these rules are combined, only a single mutation happens which is quicker and more efficient. Otherwise, by using separate rules, multiple UpdateRequests may be created as Kyverno attempts to reconcile changes from both rules simultaneously. This can take longer, require more processing resources, and in some extreme instances can fail.
