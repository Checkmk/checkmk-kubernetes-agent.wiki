Because we are targeting compatibility with existing check plugins, most of rustik works just fine on an unmodified Checkmk 2.5 instance.

This page documents how to test it using the published master-branch images and Helm chart.

## Pull Mode

First, we deploy the in-cluster agent. Eventually, a Quick Setup will guide the user through how to do this.

Create a file, `values.yaml` with the following:

> [!WARNING]
> This test YAML is insecure: It disables authentication on the pull endpoints. Don't use it on a cluster with sensitive data.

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
> The test YAML above uses `NodePort`. If you'd rather use an `Ingress` and already have an ingress controller, you can create an `Ingress` manually targeting the service `<release name>-cmk-rustik-metrics-cache-pull` and the named port `pull`. Note that `<release name>` will be `rustik` if you follow the command below.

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
  * A `metrics-fetcher` pod **for every eligible Linux node** in the cluster
  * Everything should have status `Running`

```
$ kubectl get pod -n checkmk-monitoring
NAME                                               READY   STATUS    RESTARTS   AGE
rustik-cmk-rustik-metrics-cache-6fbb989f5b-ncvth   1/1     Running   0          2m16s
rustik-cmk-rustik-metrics-fetcher-fc4wg            1/1     Running   0          2m16s
```

Now you should be able to see section data if you do `curl some-node:30050/pull/sections` replacing `some-node` with the IP address of some node in your cluster. Pull mode is now working.

Now you can use the data from it in Checkmk.

If using Checkmk 3.0 dailies, you can use the ruleset "Kubenetes pull mode" (will be renamed in the future). Set the base URL to `http://yourcluster:30050`. The Helm chart now also lets you configure an Ingress if you prefer.

In Checkmk 2.5, we can use a trick use a trick to see the pull-mode data, `curl`ing the agent as a data source, see below:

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


## Push Mode

Create a file, `values.yaml` with the following:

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

push:
  enabled: true
```

Before we can proceed, we need to collect some information from Checkmk:
* A one-time token (OTT)
* The site CA certificate for push mode registration

First, download the site certificate:

Setup > Certificate overview

<img width="653" height="362" alt="image" src="https://github.com/user-attachments/assets/8d3e7e60-a648-4867-a0cb-3ad044aa8899" />

Download the certificate with description "Signing the site certificate":
<img width="1247" height="558" alt="image" src="https://github.com/user-attachments/assets/0279f031-2300-4385-b36b-17026c0a3da1" />

Now, create a new host and set "Checkmk agent connection mode" to push mode. You can also set "IP address family" to "No IP".

> [!NOTE]
> The name of this host **must exactly match** the `clusterHostName` setting in your `values.yaml` (`mytest` in the above example).

After you set "Checkmk agent connection mode" a button should appear next to the dropdown. Press this button to open a slideout.

> [!NOTE]
> In Checkmk `master`/3.0 there is currently a bug where this button does not show after selecting push mode. To work around this, click **show more** on the right side of the "Basic settings" section of the "Add host" page, and click the check box next to "Monitored on relay" (keep the value set to the default, "No Relay"). This will force the button to show up.

<img width="926" height="620" alt="image" src="https://github.com/user-attachments/assets/8cf864d4-c2a2-4d49-8e61-a8462ad3a0c6" />

In the slideout, keep the default selection: Linux > DEB. Click "Save host & next step".

> [!IMPORTANT]
> **Do not** run any command provided by the slideout. We are **only** doing this to generate a one-time token.

<img width="806" height="510" alt="image" src="https://github.com/user-attachments/assets/397f76c4-a046-4c8e-9f97-d12d3ea4166c" />

Click "Generate one-time token" and click "Next step: Register agent". Again, do not run (or save) any command provided by the slideout.

<img width="1048" height="588" alt="image" src="https://github.com/user-attachments/assets/19b805a9-473a-4bff-8467-ef7f42c8995c" />

On the "Register agent" step, click "Generate one-time token"

<img width="1049" height="612" alt="image" src="https://github.com/user-attachments/assets/53ca02b1-81d0-4b2c-a764-adb28379d56c" />

This will generate the token we need:

<img width="1035" height="734" alt="image" src="https://github.com/user-attachments/assets/862a7107-b973-4fac-8bce-395fde33d22e" />

Copy the string beginning with (and including) `0:`; in this example, copy `0:c9081d9e-4b01-40c7-86b0-ef1afe91f918`. Also take note of the **server hostname and port number** in the output. Once you have copied the token to your clipboard, you can complete the rest of the slideout and save the host.

Create the target namespace if it does not already exist:

```bash
kubectl create namespace checkmk-monitoring
```

Create a Kubernetes Secret containing the one-time token and site CA. The key names must be exactly `token` and `site-ca-pem`. Replace the example token and certificate path with your own:

```bash
kubectl create secret generic rustik-push-registration \
  --namespace checkmk-monitoring \
  --from-literal=token=0:c9081d9e-4b01-40c7-86b0-ef1afe91f918 \
  --from-file=site-ca-pem="$HOME/Downloads/ca.pem"
```

Now install rustik, setting `push.registrationSecret` to the name of that Secret:

```bash
helm upgrade --install rustik oci://ghcr.io/checkmk/charts/cmk-rustik \
  --version 0.0.0-master \
  -n checkmk-monitoring \
  --values values.yaml \
  --set push.registrationSecret=rustik-push-registration \
  --set push.url=https://<hostname>:<port number>/<site name>
```

For example, the final two arguments might be:

```bash
  --set push.registrationSecret=rustik-push-registration \
  --set push.url=https://checkmk.example.com:8000/heute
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
  * A `metrics-fetcher` pod **for every eligible Linux node** in the cluster
  * Everything should have status `Running`

```
$ kubectl get pod -n checkmk-monitoring
NAME                                               READY   STATUS    RESTARTS   AGE
rustik-cmk-rustik-metrics-cache-6fbb989f5b-ncvth   1/1     Running   0          2m16s
rustik-cmk-rustik-metrics-fetcher-fc4wg            1/1     Running   0          2m16s
```

If all goes well, metrics-cache creates a Secret called `metrics-cache-cmk-push-cert` in the `checkmk-monitoring` namespace. The `rustik-push-registration` Secret is the one you created above:

```
[tmp]$ kubectl get secret -n checkmk-monitoring
NAME                                  TYPE                 DATA   AGE
metrics-cache-cmk-push-cert           Opaque               4      68s  # <---- success!
rustik-cmk-rustik-intra-cluster-ca    kubernetes.io/tls    3      162m
rustik-push-registration              Opaque               2      69s
sh.helm.release.v1.rustik.v1          helm.sh/release.v1   1      69s
```

After `metrics-cache-cmk-push-cert` has been created, the registration Secret is no longer needed. You may remove it; metrics-cache will continue using its persisted client certificate:

```bash
kubectl delete secret rustik-push-registration -n checkmk-monitoring
```

Now push should be working. If you run into issues, check `kubectl logs` on the metrics-cache pod. Otherwise, you should see log lines like:

```
2026-08-10T14:15:56.264526Z DEBUG Successfully pushed metrics to Checkmk server
```

Then proceed to the section below on creating your DCD rule.

## Creating your DCD rule

Now that you have data coming into Checkmk, we must create a DCD rule so that piggyback hosts get created from the sections.

Go to Setup > Dynamic host management:

<img width="590" height="431" alt="image" src="https://github.com/user-attachments/assets/021c6594-7204-4c5c-aabc-11fcdbb9c1fb" />

Click "Add connection", and set up a new Piggyback connector:

<img width="1155" height="1167" alt="image" src="https://github.com/user-attachments/assets/2f9fa9b9-de9d-42dd-9c21-b203fcec4f69" />

Now **activate your changes** and wait for DCD to run (up to two minutes in the worst case: one minute per DCD cycle and one minute per Push cycle from the in-cluster agent).

Soon, resources will begin to show up as hosts (note that pod hosts are **disabled by default** so you will not see them):

<img width="551" height="433" alt="image" src="https://github.com/user-attachments/assets/eee9916c-2f6a-4814-8846-e75d3e15edb2" />
