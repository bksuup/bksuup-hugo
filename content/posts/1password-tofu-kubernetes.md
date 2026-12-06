+++ 
draft = false
date = 2026-12-06T10:33:05+01:00
title = "Bootstrapping 1Password into kubernetes using OpenTofu"
description = "How i am using OpenTofu to bootstrap 1Password into a kubernetes-cluster"
slug = ""
authors = ["Bjørn Kristian Strand"]
tags = ["kubernetes", "opentofu", "1password"]
categories = []
externalLink = ""
series = []
+++

## Background

One of the first things you have to decide on when running kubernetes is how you want to handle secrets.
There are many alternatives to doing this, flux has great support out of the box for using SOPS so that your secrets can live in the same repo while being encrypted by AGE, or you could to host your own instance of OpenBao, or maybe you just want someone else to deal with storing your secrets so you use Azure Key Vault with the External Secrets Operator.
All of these options has their pros and their cons (as all options do), but for my own personal kubernetes cluster i decided to go for 1Password.

The motivation for chosing 1Password came for a couple different reasons:

All the other alternatives i mentioned above had some drawbacks that i wanted to avoid.

1. SOPS secrets are nice, and i have used them for a while, but having my secrets inside my repo is slightly anxiety inducing. Having to run pre-commit hooks to check that i have encrypted the secrets before pushing them to git, and potentially having to rotate secrets if i don't was not ideal.

2. OpenBao requires existing infrastructure for my homelab, which i want to avoid. Ideally i want to have no local dependencies for my kubernetes cluster so that it can run standalone regardless of the state of the rest of my homelab (with emphasis on _**lab**_).

3. Azure Key Vault or similar offerings from other cloud-providers, and External Secrets Operator is a common pattern you will find in enterprise, so learning how to use them is a good reason to use them, however, i don't want the additional expenses of buying this service from a third-party provider just to host some secrets in kubernetes.

With that being said, i am paying for a third-party provider to host my kubernetes secrets by using 1Password in my cluster, the difference is: i was already paying for 1Password for personal use, and i have absolutely 0 intentions of stoping to pay for their services.

So, in this case, i'm just getting more for the money i'm already paying them.

## 1Password Connect

So, what is 1Password Connect?

1Password Connect is a self-hosted server that you can host on your own infrastructure, it authenticates your requests towards the 1Password API and caches the reposes locally. Using their kubernetes operator alongside the connect server allows for creating kubernetes secrets from items in your 1password vault. Both of these will be installed using the official `Connect` helm-chart provided by 1Password.

## The Chicken or the Egg

So, now we actually have to install the helm-chart into our kubernetes-cluster, but the connect-operator requires two secrets to connect to the 1Password API, so how do we get them into the cluster?

That is where OpenTofu comes in.

## Bootstrapping connect-operator with OpenTofu

1Password has an official Terraform / OpenTofu [provider](https://registry.terraform.io/providers/1Password/onepassword/latest/docs) that combined with the official [kubernetes-provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs) makes it easy to create kubernetes-secrets based on 1Password items.

You can retrieve items from your vault using your ephemral `onepassword_item` resource, and write them to a kubernetes secret using a `kubernetes_secret_v1` resource along with the `data_wo` functionality in Tofu. This fetches your secret and writes it to kubernetes without storing it in state

But how does Tofu authenticate towards 1Password?

This is simpler than i initially though, because if you have the 1Password desktop app installed on your machine, all you have to do is go into your settings and enable "Integrate with 1Password SDK" and Tofu can authenticate to the 1Password API through your local 1Password installation.

So, using the following code, you can automate the bootstrapping of 1Password Connect Operator into your kubernetes cluster.

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = ">= 2.0.0"
    }
    onepassword = {
      source  = "1password/onepassword"
      version = "3.4.1"
    }
  }
}

provider "kubernetes" {
  config_path = "~/.kube/config"
}

provider "onepassword" {
  account = "<>"
}

########################
# Kubernetes Namespace #
########################
resource "kubernetes_namespace_v1" "op" {
  metadata {
    name = "1password"
  }
}

#####################
# 1Password Secrets #
#####################
ephemeral "onepassword_item" "arctos-connector-credentials" {
  vault = "homelab"
  title = "connector-credentials"
}

ephemeral "onepassword_item" "arctos-access-token" {
  vault = "homelab"
  title = "access-token"
}

######################
# Kubernetes Secrets #
######################

resource "kubernetes_secret_v1" "arctos-connector-credentials" {
  metadata {
    name      = "op-credentials"
    namespace = kubernetes_namespace_v1.op.id
  }

  type = "Opaque"

  # Connect expects the credentials JSON base64-encoded inside the secret value
  data_wo = {
    "1password-credentials.json" = ephemeral.onepassword_item.arctos-connector-credentials.file[0].content
  }

  data_wo_revision = 1
}

resource "kubernetes_secret_v1" "arctos-access-token" {
  metadata {
    name      = "op-token"
    namespace = kubernetes_namespace_v1.op.id
  }

  type = "Opaque"

  # key must match operator.token.key in k8s/infra/1password/values.yaml
  data_wo = {
    token = ephemeral.onepassword_item.arctos-access-token.credential
  }

  data_wo_revision = 1
}
```

When running `tofu apply` you will get a popup from 1Password desktop asking if you want to authorize Tofu towards 1Password.

## Installing 1Password Connect

The recommended way to install the Connect Operator into kubernetes is by using their official helm-charts, and if you want to bootstrap 1Password Connect at the same time as you're adding the secrets with Tofu, you can use the [Helm-provider](https://registry.terraform.io/providers/hashicorp/helm/latest/docs) to install it. Personally, i like to have flux (or your CD-tool of choice) install the applications. So in addition to bootstrapping 1Password secrets with Tofu, you can also add the SSH-key for flux the same way as the 1Password secrets, and then bootstrap flux with their own [flux-provider](https://registry.terraform.io/providers/fluxcd/flux/latest/docs).

With flux, the current installations looks like this:

```yaml
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: 1password
  namespace: 1password
spec:
  interval: 24h
  url: https://1password.github.io/connect-helm-charts/
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: 1password
  namespace: 1password
  annotations:
    kustomize.toolkit.fluxcd.io/prune: disabled
spec:
  interval: 10m
  chart:
    spec:
      chart: connect
      version: "2.4.3"
      sourceRef:
        kind: HelmRepository
        name: 1password
  install:
    strategy:
      name: RetryOnFailure
  upgrade:
    remediation:
      retries: 3
      remediateLastFailure: true
    strategy:
      name: RemediateOnFailure
  valuesFrom:
    - kind: ConfigMap
      name: 1password-values
      valuesKey: values.yaml

---
# values.yaml file in repo, uses a kustomization generator to generate a config-map of the values, ref: valuesFrom.kind: ConfigMap in helm-release
connect:
  credentialsName: op-credentials
  credentialsKey: 1password-credentials.json
operator:
  create: true
  token:
    name: op-token
    key: token
```
