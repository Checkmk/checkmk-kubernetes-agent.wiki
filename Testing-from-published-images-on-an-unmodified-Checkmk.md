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

This will bind the `metrics-cache` service to port 30050 via `NodePort`.

> [!NOTE]  
> The test yaml above uses `NodePort`. If you'd rather use an `Ingress` and you have a controller already, you can create an `Ingress` manually targetting the service `<release name>-cmk-rustik-metrics-cache-pull` and the named port `pull`. Note that `<release name>` will be `rustik` if you follow the command below.

Run the following:

```bash
helm upgrade --install rustik oci://ghcr.io/checkmk/charts/cmk-rustik \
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

Now you can use the data from it in Checkmk. Since we are assuming an unmodified Checkmk 2.5, it means we do not for now rely on a special agent. Future versions of Checkmk will have a special agent (and related ruleset) that can automatically query the above URL.

For now, in Checkmk 2.5 or later, we'll use a trick to see the pull-mode data.

First, create a host:

> [!NOTE]  
> The name of this host **must exactly match** the `clusterHostName` setting in your `values.yaml` (`mytest` in the above example).

Most defaults are fine left as-is.

<img width="796" height="645" alt="image" src="https://github.com/user-attachments/assets/9f2d6cde-625e-471b-b78d-fdbeed60e1f0" />

Once the host is saved, set up a new "Individual program call instead of agent access" rule:

<img width="672" height="384" alt="image" src="https://github.com/user-attachments/assets/b800bf1a-fce4-4d33-93f1-dc36c6d683c5" />

Replace `localhost` below with the IP of your node.

<img width="833" height="483" alt="image" src="https://github.com/user-attachments/assets/b2705759-3e14-4106-aaf9-b85a0bc3e4ea" />

Then proceed to the section below on creating your DCD rule.

