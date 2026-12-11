# Kubernetes hosting provider for Spitzli Cloud

![Plugin icon](assets/icon.svg)

Kubernetes provider for Greenfield Core.

This repository contains the standalone provider source for Spitzli Cloud Greenfield. The workspace pins the shared Provider SDK to a Git revision.

```sh
cargo build --locked --workspace
```

See the [Spitzli Cloud documentation](https://docs.spitzli.cloud/) for the Core runtime and plugin configuration.

## Distribution and runtime contract

The source release is composed into Core with the kubernetes-remote or kubernetes-embedded distribution profile. It implements the private [Hosting contract](https://buf.build/spitzli/hosting). The tagged source and release lock record the tested Core revision and the original source pin.

For a remote provider, Core uses CLOUD_PROVIDER_ENDPOINT and the matching PROVIDER_TOKEN. The provider reads KUBE_PROVIDER_CONFIG. The embedded profile loads CLOUD_EMBEDDED_KUBERNETES_CONFIG. Choose a single hosting binding per installation.
