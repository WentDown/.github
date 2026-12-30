<p align="left">
  <a href="https://wentdown.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://wentdown.io/logos/wentdown-logo-white.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://wentdown.io/logos/wentdown-logo.svg" />
      <img src="https://wentdown.io/logos/wentdown-logo.svg" alt="WentDown" height="32" />
    </picture>
  </a>
</p>

**Uptime monitoring, on-call scheduling, and status pages for small engineering teams.**

Monitoring should wake you less, and be right when it does.

[Website](https://wentdown.io) · [Start free](https://app.wentdown.io) · [Documentation](https://docs.wentdown.io) · [Pricing](https://wentdown.io/pricing) · [Status](https://status.wentdown.io)

---

### What WentDown does

- **Check three regions simultaneously** — Every monitor runs from US East, EU Central, and AP Northeast on every cycle, with full phase timings (DNS, TCP, TLS, TTFB) and per-region evidence. Supports HTTP/HTTPS, JSON API assertions, keyword checks, TCP, DNS, ping, scheduled job check-ins, and SSL/domain expiry alerts.
- **Know when an outage needs you** — Two or more failing regions mark a service down and trigger an on-call alert. A single failing region is flagged as degraded and stays quiet by default, with options to escalate selected or persistent regional failures.
- **Separate speed from availability** — Slow responses open separate slow incidents based on per-region baselines so you can investigate latency without distorting your uptime record.
- **Handle one incident together** — Related failures group into a single incident with one opening alert and one recovery notification. Bring in Sentry and Datadog alerts, acknowledge or escalate in Slack, and export the timeline as a Markdown postmortem in one click.
- **Keep customers informed** — Status pages run on separate, independent static infrastructure so they stay online on their own, updating automatically from linked monitors with maintenance windows, RSS feeds, email subscribers, and custom domains.

Unlimited team members on every plan, with no per-seat fees. See [wentdown.io/pricing](https://wentdown.io/pricing) for plan details.

---

### Start from your terminal

Install the [`wentdown` CLI](https://github.com/WentDown/WentDown-cli) to inspect monitors, triage incidents, or bootstrap monitoring from your repository:

```bash
curl -fsSL https://wentdown.io/install.sh | sh
wentdown auth login
wentdown init
```

Every command supports `--json`, `--quiet`, `--no-input`, and structured exit codes for CI scripts and coding agents.

---

### Repositories & developer resources

| Resource | Description |
| --- | --- |
| [`WentDown/WentDown-cli`](https://github.com/WentDown/WentDown-cli) | Official CLI for managing monitors, triaging incidents, and configuring `wentdown.yaml` |
| [Documentation](https://docs.wentdown.io) | Guides for monitoring, incident response, on-call rotations, Slack, webhooks, and status pages |
| [REST API](https://docs.wentdown.io/api/quickstart) & [OpenAPI](https://docs.wentdown.io/openapi.json) | Organization API at `https://api.wentdown.io/api/v1` with read-only and read-write keys |
| [Agent Skill](https://wentdown.io/skills/wentdown/SKILL.md) | CLI instructions for Codex, Claude Code, and other coding agents |
| [Free Diagnostic Tools](https://wentdown.io/tools) | Live 3-region speed test, uptime check, SSL certificate checker, and RDAP domain lookup |

---

### Support & status

- **Questions or feedback:** [support@wentdown.io](mailto:support@wentdown.io)
- **Live service status:** [status.wentdown.io](https://status.wentdown.io)
