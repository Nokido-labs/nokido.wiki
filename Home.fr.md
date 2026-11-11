# Wiki Nokido

<!-- revu-le: 2026-10-30 -->
> Mise à jour : 2026-10-30 · **Nouveau :** [25 — Nouveautés (22–30 oct.)](25-Whats-New.fr)

> 🌐 [English](Home) · **Français**

Bienvenue sur le wiki **Nokido**. Nokido est un **runtime local-first pour un
organisme artificiel** : le système nerveux et la physiologie qui permettent à
plusieurs IA — modèles locaux, fournisseurs cloud, agents de code — de
travailler ensemble sur votre machine sans devenir un tas d'agents
indépendants. Le [README](https://github.com/Nokido-labs/nokido/blob/main/docs/i18n/README.fr.md) donne la vue d'ensemble et
l'état réel de chaque partie.

Ce wiki est le **manuel opérateur** — installation, configuration, workflows
quotidiens, troubleshooting. Pour le *pourquoi* derrière la conception,
lire [MANIFESTO.md](https://github.com/Nokido-labs/nokido/blob/main/MANIFESTO.md). Pour les internals techniques,
lire [docs/ARCHITECTURE.md](https://github.com/Nokido-labs/nokido/blob/main/docs/ARCHITECTURE.md).

---

## 🗺️ Table des matières

### Démarrage
- [01 — Installation](01-Installation.fr) · Docker, natif, extras pip
- [17 — Premier lancement](17-First-Launch.fr) · Walkthrough 10 étapes avec l'UI web admin
- [02 — Démarrage rapide](02-Quick-Start.fr) · Premier appel, workflows courants
- [03 — Aperçu architecture](03-Architecture.fr) · Anatomie du hub

### Connecter les clients
- [04 — Configuration clients MCP](04-MCP-Clients-Setup.fr) · Claude Code, Antigravity (agy), Codex CLI, OpenCode, Mistral Vibe, Cline, Claude Desktop
- [24 — Pairs cloud](24-Cloud-Peers.fr) · claude.ai et ChatGPT en HTTPS, quarantaine owner
- [05 — Providers LLM](05-LLM-Providers.fr) · 29 providers, UI admin web

### Opération
- [06 — Référence API hub](06-Hub-API-Reference.fr) · 25 tools MCP
- [07 — Modèle de sécurité](07-Security-Model.fr) · Couches Zero-Trust
- [08 — Vault & secrets](08-Vault-and-Secrets.fr) · DPAPI, Keychain, libsecret
- [09 — Référence TUI](09-TUI-Reference.fr) · Panes, raccourcis
- [10 — Profils Docker](10-Docker-Profiles.fr) · core, hub, full, all, dev
- [11 — Notes multi-OS](11-Cross-OS-Notes.fr) · Windows vs Linux vs macOS

### Approfondir
- [12 — Pile cognitive AMI](12-AMI-Cognitive-Stack.fr) · LeCun, Friston, Hasani
- [13 — Roadmap matérielle](13-Hardware-Roadmap.fr) · NPU, neuromorphique, analogique, photonique
- [18 — Lanceurs & fichiers services](18-Launchers.fr) · `.bat`, NSSM, systemd, plist
- [19 — Knowledge Pack](19-Knowledge-Pack.fr) · Pack optionnel pré-vectorisé code Nokido (5-10 MB)
- [20 — Référence des modules](20-Modules-Reference.fr) · Chaque module, défini par sa propre docstring, groupé par organe (généré)
- [23 — Orchestration & workflows](23-Orchestration-and-Workflows.fr) · GOAP, boucle d'événements, exécution durable (Temporal / Mistral)
- [21 — SSoT Cross-CLI](21-SSoT-Cross-CLI.fr) · source unique de vérité, « point sur X » uniforme entre les CLI, 5 domaines
- [22 — Gouvernance, cognition & auto-sûreté](22-Governance-Cognition-Safety.fr) · intégrité de livraison, soif de connaissance, garde held-out, RAG pondéré par l'autorité, sync Qdrant continue

### Ce qui a changé
- [25 — Nouveautés](25-Whats-New.fr) · 22–30 oct. 2026 : worktrees de tâche et délégation parallèle, recensement des offres gratuites, enquêtes en lecture seule, lecture conditionnelle, ACP par le hub, identités de job RFC 8693

### Aide
- [14 — Troubleshooting](14-Troubleshooting.fr)
- [15 — Glossaire](15-Glossary.fr)
- [16 — FAQ](16-FAQ.fr)

---

## 📍 Liens rapides

| Ressource | URL |
|---|---|
| Hub (local) | <http://127.0.0.1:8766> |
| UI admin providers | <http://127.0.0.1:8766/admin/providers> |
| Dashboard RBAC | <http://127.0.0.1:7400/rbac> |
| Endpoint health | <http://127.0.0.1:8766/health> |
| Endpoint MCP | <http://127.0.0.1:8766/mcp> |
| Repo | <https://github.com/Nokido-labs/nokido> |
| Contact sécurité | onglet *Security* → *Report a vulnerability* |

---

*Ce wiki suit les branches `alpha` et `beta`. La release publique reflète `main`.
Sections marquées **alpha-only** peuvent évoluer.*
