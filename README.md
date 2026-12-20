# OpenTelemetry GitOps Integration

This directory captures the shared configuration that backs the FluxCD deployment of the OpenTelemetry Operator and the Bouc.io collector pipeline.

## Repository layout

- `base.values.yaml`, `lcl.values.yaml`, `snbx.values.yaml`: values for the OpenTelemetry Operator
  chart, shared and per environment
- `collectors/base/`: the `boucio-otel-collector` and `jaeger-v2` collector definitions Flux applies
- `OBSERVABILITY_DESIGN.md` and `opentelemetry-diagram.svg`: how traces, metrics and logs flow

## FluxCD GitOps

- `clusters/base/infrastructure/fluxcd-opentelemetry.yaml` registers the upstream Helm repository
  and defines the operator `HelmRelease`, which reads the `opentelemetry-base-values` and
  `opentelemetry-level-values` ConfigMaps. It also holds the Jaeger image automation (see
  [Versions](#versions)).
- `clusters/<env>/config/kustomization.yaml` generates those ConfigMaps from the values files.
- `clusters/<env>/flux-system/otel-collectors-base-kustomization.yaml` applies
  `clusters/components/opentelemetry/collectors/base` once the operator is in place.

This directory reaches Flux as the `clusters/components/opentelemetry` Git submodule, so a change
lands when the Flux repo moves its submodule pointer.

## Secret Management

The collector references `datadog-secret` (key `api-key`) for the Datadog API key.
It is delivered by External Secrets, not created by hand: the
`boucio-datadog-secret` ExternalSecret in
`infrastructure/external-secrets/externalsecrets/infra/<env>/` writes it into this
namespace. The `datadog` namespace gets its own copy from the same source value,
because Secrets are namespace-scoped.

Set the source value once (`boucio-datadog-api-key`): on local in the gitignored
`boucio-local-external-credentials.yaml`, on sandbox in GCP Secret Manager. See
`infrastructure/external-secrets/README.md`.

These ExternalSecrets are applied by the `<env>-eso-infra-externalsecrets`
Kustomization, which is deliberately `wait: false` with nothing depending on it, so
a missing Datadog key degrades Datadog only and never blocks other reconciliation.

For a standalone install outside this GitOps setup, create it manually:

```shell
kubectl create secret generic datadog-secret \
  -n opentelemetry \
  --from-literal api-key=<API KEY>
```

## Local

1. Ensure the Datadog secret exists in your cluster.
2. Push this repo and move the Flux repo's submodule pointer.
3. Trigger reconciliation:
   ```shell
   flux reconcile kustomization flux-system --with-source
   ```
4. Confirm resources:
   ```shell
   kubectl get pods -n opentelemetry
   kubectl get otelcol -n opentelemetry
   ```

## Accessing the Jaeger UI

The Jaeger v2 UI is served at `https://jaeger.<CLUSTER_DOMAIN>` (and `tracing.<CLUSTER_DOMAIN>`)
through the Istio ingress gateway. The `jaeger-v2-nodeport` Service also exposes it on port
`30686` of every node.

## Versions

Nothing here is pinned by hand. Flux keeps all three current:

- **Operator:** the `HelmRelease` tracks the latest chart in its semver range. `base.values.yaml`
  holds only what differs from the chart defaults. The chart validates its values, so a setting
  removed upstream makes the upgrade fail at render time (HelmRelease not Ready, previous version
  kept) instead of being silently ignored.
- **`boucio-otel-collector`:** sets no `spec.image`, so the operator runs its default collector image
  (`manager.collectorImage`, contrib) at the operator's own version. It is upgraded with the operator.
- **`jaeger-v2`:** its image tag is `${JAEGER_VERSION}`, filled in by Flux postBuild substitution from
  each env's `flux-system/otel-collectors-base-kustomization.yaml`. Flux image automation
  (`jaeger-img-repo`, `jaeger-imgpolicy`, `jaeger-auto-imgupdate`) commits each new release in its
  semver range to that file.

Flux installs the operator, so there is no manual `helm install` step.

## References

1. https://opentelemetry.io/docs/what-is-opentelemetry/
2. https://opentelemetry.io/docs/
3. https://opentelemetry.io/docs/platforms/kubernetes/helm/

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
