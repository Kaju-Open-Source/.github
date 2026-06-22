<div align="center">

# 🥜 Kaju Open Source · `.github` repo

<img src="https://img.shields.io/badge/Uses-Community_Standards-181717?style=for-the-badge&logo=github&logoColor=white" alt="Community Standards"/>
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge&logo=git&logoColor=white" alt="PRs Welcome"/>
<img src="https://img.shields.io/badge/Maintained-Yes-00C853?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Maintained"/>

</div>

> 👋 **Looking for the org landing page?**
> That's at **[github.com/Kaju-Open-Source](https://github.com/Kaju-Open-Source)** — this repo is the engine room behind the scenes.

---

## 📦 What's in here?

This `.github` repository holds **organization-wide configuration** that GitHub applies across every repo under `Kaju-Open-Source`:

| Path | Purpose |
|:---|:---|
| `profile/README.md` | Renders on the org's GitHub profile page (`github.com/Kaju-Open-Source`) |
| `ISSUE_TEMPLATE/` | Issue forms that appear when filing bugs, feature requests, etc. |
| `PULL_REQUEST_TEMPLATE.md` | Auto-loaded checklist when opening a PR |
| `CODEOWNERS` | Default reviewers per path |
| `workflows/` | Reusable GitHub Actions shared across repos |
| `CODE_OF_CONDUCT.md` | Community standards (also auto-linked under every issue/PR) |
| `CONTRIBUTING.md` | How to contribute (also auto-linked) |
| `SECURITY.md` | How to report vulnerabilities |
| `FUNDING.yml` | Sponsor / funding button config |
| `SUPPORT.md` | Where to get help |

Changes here propagate to **every repository** in the org, so please open a PR rather than editing directly.

---

## 🤝 Contributing to this repo

```mermaid
flowchart LR
    A[📖 Read CONTRIBUTING.md] --> B[🌿 Branch from main]
    B --> C[✏️ Make your change]
    C --> D[✅ Verify locally]
    D --> E[📬 Open PR]
    E --> F[🗣 Org admin review]
    F --> G{Approved?}
    G -- Yes --> H[🚀 Merge]
    G -- No --> C
```

**Ground rules for this repo specifically:**

- ⚠️ Changes here affect **every** Kaju project — keep PRs small and well-justified.
- 🧪 If you add or modify a workflow, validate it on a fork first.
- 📝 Update `CONTRIBUTING.md` if you change contributor-facing behavior.
- 🚫 Don't add secrets, tokens, or org-internal data — `.github` is public.

---

## 🛡 Governance

<table align="center">
<tr>
<td align="center" width="33%"><h3>📜</h3><b><a href="CODE_OF_CONDUCT.md">Code of Conduct</a></b><br/><sub>Be kind. Be constructive.</sub></td>
<td align="center" width="33%"><h3>📖</h3><b><a href="CONTRIBUTING.md">Contributing Guide</a></b><br/><sub>PRs, issues, reviews.</sub></td>
<td align="center" width="33%"><h3>🔒</h3><b><a href="SECURITY.md">Security Policy</a></b><br/><sub>Report vulns privately.</sub></td>
</tr>
</table>

### 🔧 Org Configuration

| Setting | Value |
|:---|:---|
| Default branch | `main` |
| Branch protection | PRs require review · status checks required |
| Issues enabled | ✅ Yes |
| Discussions enabled | ✅ Yes |
| Wiki | ❌ Off (use docs in-repo) |
| Projects | ✅ Enabled — linked from each repo's **Projects** tab |

---

## 🆘 Need Help?

| If you want to… | Go here |
|:---|:---|
| 🚀 Use a project | The project repo's **README** + **Discussions** tab |
| 🐛 Report a bug | That project's **Issues** tab → "New issue" |
| 💡 Suggest a feature | [Org-level Discussions](https://github.com/orgs/Kaju-Open-Source/discussions) |
| 🤝 Contribute code | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 🔐 Report a security issue | [SECURITY.md](SECURITY.md) |
| 💬 Just chat | [Org Discussions](https://github.com/orgs/Kaju-Open-Source/discussions) |

---

## 🧭 Maintainers

> Org admins & top-level maintainers — listed in [`CODEOWNERS`](CODEOWNERS) for canonical ownership.

<!-- Add yourself here via PR -->
<!-- Maintainers table intentionally minimal to avoid stale info -->

---

<div align="center">

<sub>🥜 <a href="https://github.com/Kaju-Open-Source">Kaju Open Source</a> · This is the engine room — boring on purpose.</sub>
<br/>
<sub>Built with curiosity, collaboration, and a healthy amount of ☕ caffeine.</sub>

</div>
