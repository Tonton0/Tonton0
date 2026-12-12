<br/>

```bash
$ whoami
Vonboss — fondateur de VBCreation
$ pwd
/home/vb/projects → fintech · microservices · AI-native workflows
$ uptime
7 projets en production · 0 démos · 100 % code livré
```

<p align="center">
  <a href="https://vbcreation.io"><img src="https://img.shields.io/badge/vbcreation.io-0D1117?style=flat-square&logo=cloudflare&logoColor=white" alt="vbcreation.io" /></a>
  &nbsp;
  <a href="mailto:contact@vbcreation.io"><img src="https://img.shields.io/badge/contact-email-58A6FF?style=flat-square&logo=gmail&logoColor=white&labelColor=24292F" alt="contact" /></a>
  &nbsp;
  <img src="https://komarev.com/ghpvc/?username=Tonton0&label=Visiteurs&color=58A6FF&labelColor=24292F&style=flat-square" alt="Visiteurs" />
</p>

<br/>

```text
~ $ cat manifesto.txt
─────────────────────────────────────────────────────────────────
Je construis l'infrastructure que je voulais avoir :
fintech crypto auditée, microservices résilients, IA orchestrée
en local. Pas des démos — du code en production, des chiffres
mesurables, des audits OWASP qui passent.
─────────────────────────────────────────────────────────────────
```

<br/>

## `~ $ ps aux | grep building`

<!-- BUILDING:START -->
```log
[ RUN ] COMPANION            fork personnalisé de The Companion (MIT) : Claude Code à distance, ZeroTier + 2FA
[ RUN ] Simtaux              simulateurs financiers en ligne (simtaux.com), Next.js 16, calculs décimaux
[ RUN ] vbcreation.io        site vitrine Next.js 16, itération continue
[ RUN ] vbcreation-social    rédaction et planification multi-réseaux (5 réseaux), Claude Agent SDK local
[ RUN ] SwyftSite            refonte de sites TPE FR/UK, produit construit par la flotte Paperclip
[ RUN ] VBPaperclip          superviseur d'instances Paperclip, orchestration multi-entreprises
[WORK ] Engramme             agent de connaissance local-first, wiki Markdown exposé via MCP
[ R&D ] CortiA               bot de trading crypto, 13 microservices FastAPI
[ R&D ] GestionChantier Pro  SaaS BTP suisse multi-tenant : spécifications et prototypes, en conception
```

<sub>Section régénérée automatiquement depuis .github/now-building.yml</sub>
<!-- BUILDING:END -->

<br/>

## `~ $ ls -la projets/`

```text
drwxr-xr-x  CortiA/              Trading crypto IA — 13 microservices FastAPI
drwxr-xr-x  COMPANION/           Claude Code à distance via ZeroTier
drwxr-xr-x  vbcreation.io/       Site vitrine Next.js 16, hero 3D R3F
drwxr-xr-x  Simtaux/             Simulateurs financiers, calculs Decimal.js
drwxr-xr-x  Gantt-BTP/           Planning standalone, BTP suisse
drwxr-xr-x  vbcreation-social/   Social piloté par Claude SDK local
drwxr-xr-x  Engramme/            Mémoire longue local-first exposée en MCP
drwxr-xr-x  SwyftSite/           Refonte de sites TPE, livré par des agents
drwxr-xr-x  VBPaperclip/         Superviseur d'entreprises agentiques
drwxr-xr-x  GestionChantier/     SaaS BTP suisse multi-tenant (conception)
```

### → CortiA — Trading crypto IA

```yaml
stack:        FastAPI · TimescaleDB · Redpanda · TFT/EMGNN/RL
microservices: 13
status:       21 / 21 services healthy
latence:      < 20 ms
throughput:   > 1 800 RPS
security:     OWASP ASVS 5.0 — 93.8 / 100
compliance:   MiCA · RGPD
```

### → COMPANION — Claude Code à distance

```yaml
stack:        Bun · Hono · React PWA · ZeroTier P2P
version:      v0.95.0
auth:         2FA TOTP · TLS auto-signé
offline:      IndexedDB queue
audit:        17 findings OWASP corrigés
deploy:       systemd
```

### → vbcreation.io — Site vitrine

```yaml
stack:        Next.js 16 · React 19 · Cloudflare Pages
chatbot:      Groq + RAG TF-IDF
lighthouse:   96 / 96 / 100
i18n:         63 pages · FR / EN / TH
hero:         R3F (2 000 particules + bloom)
a11y:         WCAG 2.1 AA
cost:         0 $ / mois
```

### → Simtaux — Simulateurs financiers

```yaml
stack:        Next.js 16 · Decimal.js · Cloudflare SSG
version:      v1.7.2
math:         taux BCE auto-fetch · TAEG Newton-Raphson
tests:        30 Vitest + E2E Playwright
exports:      PDF (branded) · CSV
guarantee:    jamais de float sur des €
```

### → Gantt BTP — Planning standalone

```yaml
stack:        HTML5 · JS vanilla · Canvas 2D custom
deps:         zéro · fonctionne en file://
templates:    6 (façade pierre, intérieur, etc.)
features:     CPM · EVM · matrice risques
calendrier:   25 cantons suisses
i18n:         FR / DE / EN
```

### → vbcreation-social — Social piloté IA

```yaml
stack:        FastAPI · ARQ · Telegram bot · Claude SDK local
réseaux:      7 plateformes
variantes:    7 par post
sécurité:     callbacks HMAC signés · 127.0.0.1 only
infra:        Docker hybride · systemd
cost:         0 $ / mois
```

### → Engramme — Mémoire longue local-first

```yaml
stack:        Python 3.12 · FastAPI · MCP SDK Anthropic
principe:     wiki Markdown à plat, aucun lock-in propriétaire
exposition:   serveur MCP — lisible par n'importe quel LLM
retrieval:    BM25 + RRF · dense opt-in (BGE-M3)
clients:      Obsidian desktop / mobile · bot Telegram
statut:       jalons J0 → J5 livrés · release privée en stabilisation
```

### → VBPaperclip — Superviseur d'entreprises agentiques

```yaml
rôle:         piloter et auditer des instances Paperclip depuis le terminal
scope:        création société · budgets · organigramme agents · audits
isolation:    multi-entreprises cloisonnées · Docker
statut:       R&D
sortie:       SwyftSite (ci-dessous)
```

### → SwyftSite — Refonte de sites TPE, livrée par des agents

```yaml
produit:      prospection B2B + refonte de sites TPE (FR / UK)
stack:        monorepo pnpm · Next.js 16 · Cloudflare Pages · Workers
méthode:      code écrit par la flotte Paperclip, review humaine avant merge
livraison:    343 PR mergées entre le 3 mai et le 5 août 2026
garde-fous:   jamais de push sur main · build + type-check + lint bloquants
```

### → GestionChantier Pro — SaaS BTP suisse

```yaml
cible:        PME BTP et marbreries suisses (FR / DE / IT)
offline:      mobile terrain 100 % hors-ligne, sync auto (PowerSync)
conformité:   QR-bill v2.3 · TVA · nLPD · 25 cantons
identité:     passkeys WebAuthn FIDO2 · audit log hash-chainé SHA-256
multi-tenant: white-label OKLCH par entreprise, sans redéploiement
statut:       en conception — 8 modules, 10 phases planifiées
```

<br/>

## `~ $ env | grep STACK`

```ini
BACKEND     = python · fastapi · bun · hono · node
FRONTEND    = next.js-16 · react-19 · typescript · tailwind-4 · shadcn · r3f
DATA_ML     = timescaledb · postgres · redis · redpanda · pytorch · claude · groq
INFRA       = docker · traefik · cloudflare · prometheus · grafana · systemd
SECURITY    = owasp-asvs-5.0 · jwt-hs256 · aes-256-gcm · docker-secrets · 2fa-totp
```

<br/>

## `~ $ cat services.txt`

```log
[ AVAILABLE ] Audits sécurité fintech       OWASP ASVS 5.0 · MiCA / RGPD · threat modeling
[ AVAILABLE ] Architecture microservices    Python · FastAPI · Redis PubSub + Kafka
[ AVAILABLE ] Frontend premium              Next.js 16 + React 19 · OKLCH · Lighthouse 95+
[ AVAILABLE ] Workflows IA                  Agents Claude · MCP servers · RAG local
```

<p align="center">
  <a href="mailto:contact@vbcreation.io"><img src="https://img.shields.io/badge/Discutons%20de%20votre%20projet-58A6FF?style=flat-square&logo=gmail&logoColor=white&labelColor=58A6FF" alt="Discutons de votre projet" /></a>
  &nbsp;
  <a href="https://vbcreation.io"><img src="https://img.shields.io/badge/vbcreation.io-0D1117?style=flat-square&logo=cloudflare&logoColor=white" alt="vbcreation.io" /></a>
</p>

<br/>

## `~ $ git log --oneline | head`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=Tonton0&theme=github-dark-blue&hide_border=true&background=0D1117&ring=58A6FF&fire=FF6B6B&currStreakLabel=58A6FF&sideLabels=58A6FF&dates=8B949E" />
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=Tonton0&theme=default&hide_border=true&ring=0969DA&fire=FF6B6B&currStreakLabel=0969DA" alt="Streak stats" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=Tonton0&bg_color=0D1117&color=58A6FF&line=58A6FF&point=ffffff&area=true&hide_border=true" />
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=Tonton0&color=0969DA&line=0969DA&point=000000&area=true&hide_border=true" alt="Graphe d'activité" />
  </picture>
</p>

<br/>

```bash
$ exit
# construire · automatiser · innover
```
