+++ 
draft = false
date = 2026-12-08T21:48:01+01:00
title = "Bootstraping secrets into kubernetes using OpenTofu"
description = "How i store secrets and bootstrap them into the cluster on install using OpenTofu"
slug = ""
authors = ["Bjørn Kristian Strand"]
tags = ["Kubernetes", "OpenTofu"]
categories = []
externalLink = ""
series = []
+++

## Using OpenTofu's kubernetes provider

When bootstraping your kubernetes-cluster, there are a few kubernetes resources you must create in the cluster before you can let your CD solution of choice take over the provisioning of additional software and configuration, and one especially important problem to solve is how you're going to generate, store and apply your secrets to the cluster.

You can easily create kubernetes-objects using OpenTofu and the official [kubernetes-provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs) created by hashicorp. For instance, a basic configuration can look like this:

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = ">= 2.0.0"
    }
  }
}

provider "kubernetes" {
  config_path = "~/.kube/config"
}

resource "kubernetes_secret_v1" "example" {
  metadata {
    name = "github-auth-token"
  }

  type = "Opaque"

  data = {
    token = "github-auth-token-value"
  }
}
```

This will indeed deploy a kubernetes secret to your cluster, but there are a couple big problem with this solution, namely that the token value exists in plaintext in your OpenTofu kode and that the value will be stored in tfsate and tfplan files. This is not ideal from a secrets management or security standpoint.

## Getting sensitive value out of tfsate and tfplan

To prevent your secrets from ending up in tfstate, there is a small change you can do to the `kubernetes_secret_v1` resource. By changing `data` to `data_wo` and adding `data_wo_revision = 1` you prevent Tofu from persisting values in state or plan files.

```hcl
# Tofu kode now looks like this
resource "kubernetes_secret_v1" "example" {
  metadata {
    name = "github-auth-token"
  }

  type = "Opaque"

  data_wo_revision = 1
  data_wo = {
    token = "github-auth-token-value"
  }
}
```

But the issue of having the secrets as plaintext in your tofu-kode is still present, so the question is "how do i store and fetch the secrets from a secure vault?"

## Chosing a secrets management solution

There are multiple solutions you can use for hosting your secrets like Hashicorp Vault, Azure Key Vault, self hosted OpenBao, etc. These are all nice solutions with their own pro's and con's, and for me personally, none of them really make sense for my minimal homelab setup.
I do not want to pay for a third-party solution to host my secrets exclusively for kubernetes, and i don't want any local dependencies that i have to host on "dedicated infra" just to be able to boot my kubernetes cluster(s).

So for me, the choice ended up being the provider i'm already paying to host my passwords, 1Password. And luckily for me, they have pretty decent developer solutions that i can use to integrate with kubernetes, not only for the bootstraping part, but also for managing secrets in my cluster in general.

## Fetching secrets from 1Password

So, since i'm already hosting secrets in 1Password, how can i fetch them when running `tofu apply`? Here the developer integration of 1Password is starting to shine as you can use their official [terraform-provider](https://www.1password.dev/terraform#1password-app) to fetch secrets from your vaults. To use a secret you can add the following to your tofu code.

```hcl
terraform {
  required_providers {
    onepassword = {
      source  = "1password/onepassword"
      version = "3.4.1"
    }
  }
}

provider "onepassword" {
  account = "<account name or id>"
}

ephemeral "onepassword_item" "example" {
  vault = "kubernetes-homelab"
  title = "github-auth-token"
}
```

This will try to fetch the item `github-auth-token` from your vault `kubernetes-homelab`, but how do you authenticate towards the 1Password API?

The 1Password provider has a few different ways to authenticate towards 1Password when running `tofu apply`, the one i find easiest for this setup is to use the 1Password desktop app. As you can see in the `provider` block, the `account` field takes in either a account name or id, and if you follow the prerequisite step of enabling the setting `integrate with 1password SDKs` in the 1Password desktop app, this will handle all the authentication for you.

Also, notice how i'm using the `ephemral` resource in tofu instead of the regular `resource` or `data`, this prevents the data you get from 1Password from being stored in tfstate or tfplan output, so when we couple this with the `wo_data` from the first code example none of the secret values will be stored in tfstate/tfplan, and none of the secret values are defined in plaintext tofu-code.

The combined example code for getting a secret from 1Password and creating a kubernetes secret resource looks like this:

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
  account = "<account name or id>"
}

ephemeral "onepassword_item" "example" {
  vault = "kubernetes-homelab"
  title = "github-auth-token"
}

resource "kubernetes_secret_v1" "example" {
  metadata {
    name = "github-auth-token"
  }

  type = "Opaque"

  data_wo_revision = 1
  data_wo = {
    token = ephemeral.onepassword_item.example.token
  }
}
```

Every time you run `tofu apply` you will get prompted to "authorize tofu", note that you will need to have the 1password desktop app running while doing this.

## How do i add the secret to 1Password?

You can create secrets in the 1Password app/portal by manually creating a Secure Note item and adding fields based to fit your format, choose text-fields for non-sensitive values and rename the field from "text" to something descriptive like "username", and choose password-fields for sensitive values and rename the field from "password" to something descriptive like in our example "token".

When you fetch the secret using tofu and you want to use it to create a new kubernetes secret, you have to map these fields from 1password to kubernetes using the following syntax.

```hcl
data_wo = {
  username = ephemeral.onepassword_item.example.username
  token = ephemeral.onepassword_item.example.token
}
```
notice how the username field of the kubernetes secret resource has specified the username field of the 1Password secret, and likewise for the token field and value.

If you have a local file (e.g. SSH-key) that you want to create a 1Password secret from, or you just like being a cli-warrior, you can create secrets with the 1password-cli using the following syntax.

```bash
op item create --vault "kubernetes-homelab" --category "Secure Note" --title "github-access-token" \
  'type[text]=git' \
  'url[text]=git@github.com:github-user/kubernetes-homelab.git' \
  "sshPrivateKey[concealed]=$(cat ./id_ed25519)"
```
This will create a secret with all the values you need to create a ArgoCD git source using a locally generated SSH-key.
