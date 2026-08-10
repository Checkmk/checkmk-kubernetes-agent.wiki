Because we are targeting compatibility with existing check plugins, most of rustik works just fine on an unmodified Checkmk 2.5 instance.

This page documents how to test it using the published master-branch images and Helm chart.

## Pull Mode

First, we deploy the agent in-cluster. Eventually, a Quick Setup will guide the user through how to do this.

Create a file, `values.yaml` with the following:

> [!WARNING]  
> This test YAML is insecure by default: It disable authentication on the pull endpoints. Don't use on a cluster with sensitive data in it.

```yaml
clusterName: mytest
clusterHostName: mytest
logLevel: debug

metricsFetcher:
  image:
    tag: master

metricsCache:
  image:
    tag: master

  service:
    type: NodePort
    nodePort: 30050

pull:
  enabled: true
  authentication:
    enabled: false
```

This will bind the `metrics-cache` service to port 30050 via NodePort.

Run the following:

```bash
helm upgrade --install oci://ghcr.io/checkmk/charts/cmk-rustik \
  --version 0.0.0-master \
  -n checkmk-monitoring \
  --create-namespace \
  --values values.yaml
```

You should see output like the following:

```
Release "rustik" does not exist. Installing it now.
Pulled: ghcr.io/checkmk/charts/cmk-rustik:0.0.0-master
Digest: sha256:64f1cb86135dc564fc6417b3ea4dfc2d89f6e6a1c894d0328ab53776eebdb16f
NAME: rustik
LAST DEPLOYED: Mon Aug 10 13:34:19 2026
NAMESPACE: checkmk-monitoring
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

Wait a few seconds for things to spin up. You can check the status with `kubectl get pod -n checkmk-monitoring`. You should see:
  * A **single** `metrics-cache` pod; and
  * A `metrics-fetcher` pod **for every node** in the cluster
  * Everything should have status `Running`

```
$ kubectl get pod -n checkmk-monitoring
NAME                                               READY   STATUS    RESTARTS   AGE
rustik-cmk-rustik-metrics-cache-6fbb989f5b-ncvth   1/1     Running   0          2m16s
rustik-cmk-rustik-metrics-fetcher-fc4wg            1/1     Running   0          2m16s
```

Now you should be able to see section data if you do `curl some-node:30050/pull/sections` replacing `some-node` with the IP address of some node in your cluster. Pull mode is now working.

