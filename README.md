<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:1F6FEB&height=170&section=header&text=Christophe&fontSize=56&fontColor=ffffff&desc=VBCr%C3%A9ation.io%20%C2%B7%20Logiciel%20%C2%B7%20IA%20%C2%B7%20Automatisation&descAlignY=72&descSize=18&animation=fadeIn" alt="Christophe — VBCréation.io · Logiciel · IA · Automatisation" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&duration=3500&pause=900&color=58A6FF&center=true&vCenter=true&width=620&height=34&lines=Logiciel%20et%20SaaS%20sur%20mesure;Agents%20IA%2C%20RAG%20et%20serveurs%20MCP;Automatisation%20de%20processus%20m%C3%A9tier;Du%20cadrage%20%C3%A0%20la%20mise%20en%20production" alt="Logiciel et SaaS sur mesure · Agents IA, RAG et serveurs MCP · Automatisation de processus métier · Du cadrage à la mise en production" />
</p>

<p align="center">
  <a href="https://vbcreation.io"><img src="https://img.shields.io/badge/vbcreation.io-0D1117?style=flat-square&logo=cloudflare&logoColor=white" alt="vbcreation.io" /></a>
  &nbsp;
  <a href="mailto:contact@vbcreation.io"><img src="https://img.shields.io/badge/contact-email-58A6FF?style=flat-square&logo=gmail&logoColor=white&labelColor=24292F" alt="contact" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/christophe-vb"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" /></a>
</p>

**20+ ans de projets techniques · IA appliquée depuis 2020.** Je conçois et je construis des logiciels, des outils métier et des solutions d'IA pour les entreprises. Je couvre tout le chemin : comprendre le besoin, choisir l'architecture, développer ou piloter la réalisation, mettre en production, puis faire évoluer.

> <b>EN —</b> Software, applied AI and automation for businesses: custom software, SaaS, AI agents, RAG and MCP, from scoping to production. B2B engagements through VBCréation.io, remote-first.

<br/>

## `~ $ cat services.txt`

```log
[ DEV  ] Logiciel & SaaS sur mesure     applications web, API, multi-tenant, outils métier
[ IA   ] IA appliquée                   agents, RAG, assistants documentaires, serveurs MCP
[ AUTO ] Automatisation de processus    workflows, intégrations, digitalisation de PME
[ LEAD ] Conseil & pilotage technique   cadrage, architecture, audit technique, chef de projet
[ MAINT] Maintenance & évolution        reprise, fiabilisation et évolution d'applications
```

**Parcours.** Plus de 20 ans de direction technique, d'opérations et de pilotage de projets avant de fonder VBCréation.io. Formation en électrotechnique et automatisation industrielle : j'automatise des processus métier (chiffrage, devis, suivi de production) depuis bien avant l'arrivée des LLM.

<br/>

## `~ $ ls projets/ --phares`

<sub>Produits et R&D de VBCréation.io, pas des missions client. Dépôts privés : démonstration sur demande.</sub>

### → Engramme — système de connaissances piloté par IA

```yaml
usage:      base de connaissances d'entreprise, interrogeable depuis Claude, Cursor… via MCP
stack:      Python 3.12 · FastAPI · SDK MCP officiel · Docker
ingestion:  PDF · DOCX · XLSX · PPTX, durcie (liste blanche, anti zip-bomb, extraction isolée)
recherche:  BM25 par défaut · hybride en option (embeddings BGE-M3 + fusion RRF + reranker)
données:    contenu en Markdown brut, index SQLite, aucun enfermement propriétaire
accès:      rôles et droits par thème sur l'interface web
sécurité:   mots de passe bcrypt · protection CSRF · anti brute-force · en-têtes CSP / HSTS
            clés API des utilisateurs chiffrées (AES-256-GCM)
statut:     v0.1.0 en stabilisation
```

### → SwyftSite — un produit construit par une flotte d'agents IA

```yaml
usage:      prospection B2B et refonte de sites de TPE (France, Royaume-Uni en préparation)
agents:     flotte Paperclip (open source) pilotée par mon superviseur maison
stack:      monorepo pnpm · Next.js 16 sur Cloudflare Workers · Cloudflare Pages
méthode:    code écrit par les agents · depuis juin 2026, chaque PR vers main exige mon approbation
livraison:  825 PR fusionnées sur 4 dépôts de mai à octobre 2026, dont 631 approuvées par moi
garde-fous: PR obligatoire vers main · CI bloquante (types, tests, scan de secrets)
```

### → CortiA — système de trading crypto multi-services

```yaml
stack:      FastAPI · TimescaleDB · Redpanda · Traefik · Prometheus / Grafana
services:   13 microservices Python + frontend Next.js, orchestrés en Docker Compose
modèles:    TFT · EMGNN · apprentissage par renforcement (PPO, SAC, TD3) · backtesting
sécurité:   revue de sécurité assistée par IA, inspirée de l'OWASP ASVS 5.0
statut:     R&D
```

### → Simtaux — simulateurs financiers

```yaml
en ligne:   simtaux.com
stack:      Next.js 16 · decimal.js-light · Cloudflare Pages + Worker pour l'assistant IA
calculs:    taux BCE mis à jour chaque jour · TAEG par équivalence actuarielle
fiabilité:  calculs financiers en décimal · ~460 tests Vitest + 49 tests E2E Playwright
exports:    PDF personnalisé · CSV
```

En ligne : [simtaux.com](https://simtaux.com) · vitrine publique : [simtaux-showcase](https://github.com/Christophe-VB/simtaux-showcase)

**Aussi :** Gantt BTP, un planning de chantier autonome (chemin critique, valeur acquise, matrice des risques, jours fériés de 15 cantons suisses et de 9 pays européens, FR / DE / EN), sans installation ni serveur.

<br/>

## `~ $ ps aux | grep building`

<!-- BUILDING:START -->
```log
[ RUN ] COMPANION            fork adapté de The Companion (MIT) : Claude Code à distance, 2FA
[ RUN ] Simtaux              simulateurs financiers en ligne (simtaux.com), calculs décimaux
[ RUN ] vbcreation.io        site vitrine Next.js 16, itération continue
[ RUN ] vbcreation-social    contenus multi-réseaux (5 réseaux) via Claude Agent SDK local
[ RUN ] SwyftSite            refonte de sites TPE FR/UK, produit construit par la flotte Paperclip
[ RUN ] VBPaperclip          superviseur d'instances Paperclip, orchestration multi-entreprises
[WORK ] Engramme             agent de connaissance local-first, wiki Markdown exposé via MCP
[ R&D ] CortiA               bot de trading crypto, 13 microservices FastAPI
[ R&D ] GestionChantier Pro  SaaS BTP suisse multi-tenant : spécifications et prototypes, en conception
```

<sub>Section régénérée automatiquement depuis .github/now-building.yml</sub>
<!-- BUILDING:END -->

<br/>

## `~ $ env | grep STACK`

```ini
IA        = claude · llm multi-fournisseurs · rag · mcp · agents · multi-agents · prompt engineering
BACKEND   = python · fastapi · node · bun · api rest
FRONTEND  = next.js 16 · react 19 · typescript · tailwind 4
DATA      = postgresql · timescaledb · redis · redpanda · pytorch
INFRA     = docker · cloudflare pages & workers · traefik · prometheus · grafana
MÉTHODE   = cadrage · architecture · pilotage · tests · revues de sécurité OWASP ASVS
```

<br/>

<p align="center">
  Un logiciel à construire, un processus à automatiser, un projet IA à cadrer ? Parlons-en.
  <br/><br/>
  <a href="mailto:contact@vbcreation.io"><img src="https://img.shields.io/badge/Discutons%20de%20votre%20projet-58A6FF?style=flat-square&logo=gmail&logoColor=white&labelColor=58A6FF" alt="Discutons de votre projet" /></a>
  &nbsp;
  <a href="https://vbcreation.io"><img src="https://img.shields.io/badge/vbcreation.io-0D1117?style=flat-square&logo=cloudflare&logoColor=white" alt="vbcreation.io" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/christophe-vb"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" /></a>
</p>

<br/>

## `~ $ git log --oneline | head`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Christophe-VB&theme=github-dark-blue&hide_border=true&background=0D1117&ring=58A6FF&fire=FF6B6B&currStreakLabel=58A6FF&sideLabels=58A6FF&dates=8B949E" />
    <img src="https://streak-stats.demolab.com/?user=Christophe-VB&theme=default&hide_border=true&ring=0969DA&fire=FF6B6B&currStreakLabel=0969DA" alt="Statistiques de contributions" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Christophe-VB/Christophe-VB/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Christophe-VB/Christophe-VB/output/github-snake.svg" alt="Animation de mes contributions GitHub" />
  </picture>
</p>

<br/>

```bash
$ exit
# construire · automatiser · innover
```
