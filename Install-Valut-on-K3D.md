Welcome to the vault-with-quarkus wiki!
## Config K3d

```yaml
# config.yaml
apiVersion: k3d.io/v1alpha4 # this will change in the future as we make everything more stable
kind: Simple # internally, we also have a Cluster config, which is not yet available externally
metadata:
  name: vault-cluster # name that you want to give to your cluster (will still be prefixed with `k3d-`)
servers: 1 # same as `--servers 1`
agents: 2 # same as `--agents 2`
kubeAPI: # same as `--api-port myhost.my.domain:6445` (where the name would resolve to 127.0.0.1)
  host: "vault.cch.com" # important for the `server` setting in the kubeconfig
  hostIP: "127.0.0.1" # where the Kubernetes API will be listening on
  hostPort: "6450"
image: rancher/k3s:v1.27.7-k3s1
network: vault-net
ports:
  - port: 8050:80
    nodeFilters:
      - loadbalancer
  - port: 8453:443
    nodeFilters:
      - loadbalancer
options:
  k3s:
    extraArgs:
      - arg: --disable=traefik
        nodeFilters:
          - server:*
```

## Install

```bash
$ k3d cluster create --servers-memory 3G  --agents-memory 3G -c config.yaml
```

## Install Ingress
```bash
$ helm repo add ingress-nginx  https://kubernetes.github.io/ingress-nginx
$ helm search repo ingress-nginx
$ helm install ingress-nginx ingress-nginx/ingress-nginx --version 4.8.3 --namespace ingress-nginx --create-namespace
$ kubectl get all -n ingress-nginx
```


## Install Vault

```bash
$ helm repo add hashicorp https://helm.releases.hashicorp.com
$ helm search repo hashicorp/vault
$ helm install vault hashicorp/vault --version 0.26.1 --namespace vault --create-namespace -f values.y
aml
NAME: vault
LAST DEPLOYED: Thu Nov 30 20:51:14 2023
NAMESPACE: vault
STATUS: deployed
REVISION: 1
NOTES:
Thank you for installing HashiCorp Vault!

Now that you have deployed Vault, you should look over the docs on using
Vault with Kubernetes available here:

https://developer.hashicorp.com/vault/docs


Your release is named vault. To learn more about the release, try:

  $ helm status vault
  $ helm get manifest vault
```

## Unseal Vault 

```bash
$ kubectl --namespace vault exec -it vault-0 -- vault operator init
Unseal Key 1: aOhcaszM/VkqgdyqNTi6MrKTUj9LI3cuz7Wpb59vCKQ2
Unseal Key 2: sD8SgkQHwgAggLnGIyP8kxc1jpdLSNgFvVHnHUJI5mS9
Unseal Key 3: 9tVnJuHXZrFyKDxAFz89YmzslegtZlzln3PwBVpa968h
Unseal Key 4: YqJYBIAsZvNDSIkyCaiQlEyqkM1EYy7ZtkgG5qzwTHN0
Unseal Key 5: JlEPsfRigmYmrB8fZP6ZHLWvyKcNMVrN56PmS3lZuDTx
# Root token
Initial Root Token: hvs.2fVKDYNbdS1kxa186pWZuDWn 

Vault initialized with 5 key shares and a key threshold of 3. Please securely
distribute the key shares printed above. When the Vault is re-sealed,
restarted, or stopped, you must supply at least 3 of these keys to unseal it
before it can start servicing requests.

Vault does not store the generated root key. Without at least 3 keys to
reconstruct the root key, Vault will remain permanently sealed!

It is possible to generate new unseal keys, provided you have a quorum of
existing unseal keys shares. See "vault operator rekey" for more information.
```

```bash

kubectl --namespace vault exec -ti vault-0 -- vault operator unseal aOhcaszM/VkqgdyqNTi6MrKTUj9LI3cuz7Wpb59vCKQ2
kubectl --namespace vault exec -ti vault-0 -- vault operator unseal 9tVnJuHXZrFyKDxAFz89YmzslegtZlzln3PwBVpa968h
kubectl --namespace vault exec -ti vault-0 -- vault operator unseal JlEPsfRigmYmrB8fZP6ZHLWvyKcNMVrN56PmS3lZuDTx

```

