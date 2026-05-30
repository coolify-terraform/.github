<p align="center">
  <img src="https://raw.githubusercontent.com/coolify-terraform/terraform-provider-coolify/main/assets/logo.png" alt="Terraform Provider for Coolify" width="300">
</p>

<h3 align="center">Terraform Provider for Coolify</h3>

<p align="center">
  Manage your self-hosted PaaS infrastructure as code.<br>
  Deploy applications, databases, servers, backups, and more with Terraform.
</p>

<p align="center">
  <a href="https://github.com/coolify-terraform/terraform-provider-coolify"><strong>Get Started</strong></a>
</p>

---

### What We Build

**[terraform-provider-coolify](https://github.com/coolify-terraform/terraform-provider-coolify)** is a Terraform provider for [Coolify](https://coolify.io/), the open-source, self-hostable alternative to Heroku, Netlify, and Vercel.

Instead of clicking through the Coolify UI, define your infrastructure in HCL, review changes in pull requests, and deploy with `terraform apply`.

### At a Glance

| | |
|---|---|
| **33** managed resources | Applications, databases, servers, backups, env vars, and more |
| **44** data sources | Query existing infrastructure for read-only access |
| **870+** tests | Unit and acceptance tests with race detection |
| **16** scenario examples | Real-world ACME Corp setups tested against a live Coolify instance |

### Quick Start

```hcl
terraform {
  required_providers {
    coolify = {
      source = "coolify-terraform/coolify"
    }
  }
}

provider "coolify" {
  endpoint = "https://your-coolify-instance"
  token    = "your-api-token"
}

resource "coolify_project" "example" {
  name = "my-project"
}
```

### Links

- [Documentation and Guides](https://github.com/coolify-terraform/terraform-provider-coolify#guides)
- [Examples](https://github.com/coolify-terraform/terraform-provider-coolify/tree/main/examples)
- [Contributing](https://github.com/coolify-terraform/terraform-provider-coolify/blob/main/CONTRIBUTING.md)
- [Coolify](https://coolify.io/) (upstream project)

### License

MPL-2.0