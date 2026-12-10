# Timo Götz

**KI-Manager (DEKRA) · Automation Architect · Business Developer**

## Problem

KMU und Handwerksbetriebe verlieren Zeit durch fragmentierte Tools: E-Rechnungen, Posteingang, Leads und Buchhaltungsvorbereitung laufen in getrennten Silos — ohne nachvollziehbare Gates und ohne belastbare DSGVO-/GoBD-Story.

## Lösung

Ich baue **deterministische Mandanten-Chassis**: ein wiederholbares Repo-Layout (`01_core`–`08_ops`), Docker-isolierte Stacks, n8n-Orchestrierung mit **Human-in-the-Loop**, Bruno-Gates vor Produktion und dokumentierte Daten-Lineage in PostgreSQL (`pain_radar`).

| Schicht | Was du bekommst |
| --- | --- |
| **Template** | [`client-project-template`](https://github.com/TimoGoetz1988/client-project-template) — Mandant in Stunden, nicht in Monaten |
| **Sicherheit** | [`preflight-guard`](https://github.com/TimoGoetz1988/preflight-guard) — HMAC + Sanitizer vor jeder Automatisierung |
| **Workflows** | [`malt-kmu-workflows`](https://github.com/TimoGoetz1988/malt-kmu-workflows) — exportierte, versionierte n8n-Pakete |
| **Sichtbarkeit** | [timogoetz.de](https://timogoetz.de) · [automation-plus-ki.de](https://automation-plus-ki.de) |

## Messbarer Nutzen

- **~4,5 h/Woche** weniger manuelle Büroarbeit bei typischen E-Rechnungs- und Posteingangs-Pipelines (Referenz-KMU, Draft-only bis Freigabe).
- **GoBD-/DSGVO-taugliche Architektur**: lokale PII-Maskierung, Secrets nur über 1Password, Audit-Spuren in SQL statt „Black Box KI“.
- **Planbare Einführung**: Lab → Pilot → ERP mit Bruno-Smoke-Tests — ohne GitHub Actions als Pflicht (Proof lokal).

---

**Kontakt:** [Malt](https://www.malt.de) · [automation-plus-ki.de](https://automation-plus-ki.de) · Region Hochtaunus / Rhein-Main