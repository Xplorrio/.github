<div align="center">

<img src="https://xplorr.io/favicon.svg" width="72" alt="Xplorr" />

# Xplorr

### Cloud cost intelligence for AWS, Azure, Google Cloud, Kubernetes and the tools billed beside them

Your cloud bill has waste hiding in it. Xplorr finds it, shows the working, and measures whether the fix actually landed in your next invoice.

[**Website**](https://xplorr.io) · [**Documentation**](https://docs.xplorr.io) · [**Console**](https://console.xplorr.io) · [**Status**](https://status.xplorr.io) · [**Pricing**](https://xplorr.io/pricing)

</div>

---

## This organisation does not host the product's source

Xplorr is a **commercial, hosted SaaS product**. It is not open source, and the repositories here are private.

There is nothing to clone, no self-hosted edition, and no issue tracker for the product in this organisation. If you have arrived looking for source, that is why it is empty.

**To reach a human, use one of these rather than opening an issue:**

| You want to | Contact |
|---|---|
| See the product, or ask whether it fits | [hello@xplorr.io](mailto:hello@xplorr.io) |
| Join the private beta | [beta@xplorr.io](mailto:beta@xplorr.io) |
| Talk about pricing or a contract | [sales@xplorr.io](mailto:sales@xplorr.io) |
| Get help as an existing customer | [support@xplorr.io](mailto:support@xplorr.io) |
| Report a security issue | [security@xplorr.io](mailto:security@xplorr.io) |
| Ask about data handling or privacy | [privacy@xplorr.io](mailto:privacy@xplorr.io) |

Security reports are welcome and read. Please send them to the security address rather than filing them publicly.

---

## What Xplorr does

**Analyze.** Cost analysis with equal-period comparison and cost drivers, two periods or two accounts side by side, allocation by tag, team and account, unit economics per customer or tenant or request, month-end forecasting from actual spend, saved views, and CSV, Excel and PDF reports for any date range.

**Optimize.** Recommendations for idle, oversized and orphaned resources. Realized savings measured in your actual bill rather than estimated. Savings coverage of on-demand against covered spend. Savings Plans and Reserved Instance utilization. Approvals so a change is signed off before it is made. Network and egress costs.

**Govern.** Budgets and alerts, anomaly detection, scheduled reports, audit trails, SSO and SAML, role-based access down to individual accounts.

Alerts can fire on an **included allowance being consumed**, not only on money spent. Where a plan covers usage up to a limit, the bill reads zero right up until it does not, so a spend threshold cannot warn you in time. Xplorr watches the allowance itself.

**Kubernetes.** Cluster cost with efficiency, node, volume and commitment views, built on [OpenCost](https://www.opencost.io/), including a push-based collector for private clusters that cannot be reached inbound.

### What it connects to

| Category | Sources |
|---|---|
| Cloud | AWS, Microsoft Azure, Google Cloud |
| Kubernetes | Any cluster, via OpenCost |
| AI | OpenAI, Anthropic |
| Data and observability | Snowflake, Databricks, Datadog |
| Developer | GitHub, including Actions minutes by runner OS, Copilot seats and the included allowance you have consumed |

Billing data can also be ingested from a [FOCUS](https://focus.finops.org/) export, the FinOps Foundation's open billing specification, so the numbers line up with whatever else reads your bill.

### How it connects

Access is **read-only**. Xplorr reads billing and inventory; it does not hold permission to change or delete your infrastructure. Credentials are encrypted before storage and are never returned to the browser. AWS supports role assumption with an external ID, so no long-lived keys need to be shared.

### Beyond the console

- **MCP server** at `mcp.xplorr.io`, so an AI assistant that speaks the [Model Context Protocol](https://modelcontextprotocol.io/) can query your cost data directly.
- **Slack and Microsoft Teams app**, with a daily digest, alerts, and approval workflows in the channel where the decision gets made.

---

## Status

Xplorr is in **private beta** and is **free during the beta**. Paid plans are Starter, Growth and Enterprise; see [pricing](https://xplorr.io/pricing).

Live service status is published at [status.xplorr.io](https://status.xplorr.io).

We do not publish an average customer saving. What a given team recovers depends on what they are running, and a number quoted without that context is marketing rather than information. The product measures realized savings against your own bill, which is the number that matters.

---

## Built and operated by CloudDrove

Xplorr is a product of **[CloudDrove](https://clouddrove.com)**, which builds and runs it end to end: the platform, the infrastructure it runs on, and the support behind it.

CloudDrove is a cloud consulting and managed services company working in AWS, Azure, Google Cloud, Kubernetes and Terraform, and maintains a large body of genuinely open source infrastructure modules at [github.com/clouddrove](https://github.com/clouddrove). Xplorr came out of doing cost work for clients often enough that it was worth building properly.

If you want the people who build Xplorr to look at your cloud estate directly, that is a conversation CloudDrove has: [clouddrove.com](https://clouddrove.com).

---

<div align="center">

**[xplorr.io](https://xplorr.io)** · [Documentation](https://docs.xplorr.io) · [Security](https://xplorr.io/security) · [Privacy](https://xplorr.io/privacy) · [Terms](https://xplorr.io/terms)

A [CloudDrove](https://clouddrove.com) product

</div>
