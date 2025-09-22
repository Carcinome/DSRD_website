# Disorder v2 — Plan & Roadmap

## 1) Objectifs
- **Recrutement clair** (formulaire + prérequis visibles)
- **Vitrine PVP Star Citizen** crédible et à jour
- **Communauté connectée** (Discord, RSI, YouTube/Twitch)
- **Performance** (Lighthouse 90+), **accessibilité** (WCAG AA), **SEO** de base

## 2) Public & ton
- Joueurs FR +25 ans, PVP assumé, esprit d’équipe
- Ton : sombre/sci‑fi, sérieux mais pas guindé, hiérarchie "temple/ordre" assumée

## 3) Arborescence cible (MVP)
- Accueil (/)
- Disorder (/disorder)
  - Fonctionnement (/fonctionnement)
  - Règlement (/reglement)
  - Recrutement (/recrutement)
- Multigaming (/multigaming)
  - Apex, Flight Sim, Jeux de rôles (pages enfants)
- Star Citizen (/star-citizen)
  - Harpie / Cerbère / Léviathan / Dragon (fiches flotte/escouades)
  - Events (/events)
- Actus (/actus) → blog (Markdown)
- Contact (/contact) → Discord + e‑mail

## 4) Pistes design
- Palette sombre :
  - `--bg: #0b0f14`  
  - `--surface: #121821`  
  - `--primary: #00d9ff` (accent néon)  
  - `--accent: #ff3d71` (alertes)
- Typo : Inter + JetBrains Mono (code/sous‑titres)
- Motifs : lignes fines, grilles, lueurs, halos discrets

## 5) Stack proposée (raisonnée)
- **Astro** (HTML‑first, islands → très peu de JS par défaut)
- **Tailwind** (système de design rapide, thème via variables CSS)
- **Markdown** pour Actus/Fiches (éditables via Git)
- **Vite** (bundler intégré)
- Alt sans framework : Vite + Nunjucks + Vanilla (si nécessaire)

## 6) Déploiement
- Netlify ou Vercel (CI/CD depuis GitHub)  
- Redirections / domaines : `disorder.games`  
- Formulaire : Netlify Forms ou simple lien Discord (MVP)

## 7) Migration de contenu
- **Pages à migrer** : Fonctionnement, Règlement, Recrutement, Star Citizen (Harpie/Cerbère/Léviathan/Dragon), Multigaming, Actus
- **Éléments sociaux** : Discord, YouTube, Twitch, Facebook (widgets → liens + embeds légers)

## 8) Sprints
### Sprint 0 — Kickoff & setup (J1)
- [ ] Installer Node LTS (nvm)
- [ ] Créer projet Astro + Tailwind
- [ ] Repo GitHub + CI (Netlify/Vercel)

### Sprint 1 — Squelette & design system (J2–J3)
- [ ] Layout de base (header/nav/footer)
- [ ] Palette/variables CSS + tokens Tailwind
- [ ] Accueil minimal (hero + CTA Discord/Recrutement)

### Sprint 2 — Pages statiques (J3–J4)
- [ ] Fonctionnement
- [ ] Règlement
- [ ] Recrutement (pré‑requis + bouton Discord)

### Sprint 3 — Star Citizen & Multigaming (J4–J5)
- [ ] Fiches Harpie/Cerbère/Léviathan/Dragon (modèles Markdown)
- [ ] Pages Multigaming enfants

### Sprint 4 — Actus & Events (J5–J6)
- [ ] Blog Markdown + pagination
- [ ] Page Events (agenda embed ou liste markdown)

### Sprint 5 — Finition & perf (J6–J7)
- [ ] Meta/SEO, sitemap, OpenGraph
- [ ] Images optimisées, lazy‑load
- [ ] Audit A11Y (contrastes, focus, aria)
- [ ] Tests + déploiement prod

## 9) Backlog (post‑MVP)
- Formulaire candidature natif (avec filtrage d’âge)
- Page "Hiérarchie" (rangs + icônes)
- Timeline d’events (ICS/Google Calendar)
- Light/Dark (même si dark par défaut)
- Recherche (stork/algolia)

---

## Étape courante — **Sprint 0 / Setup**
**Objectif** : projet lancé, serveur dev opérationnel.

### Check‑list
- [ ] nvm + Node LTS
- [ ] `npm create astro@latest disorder-v2`
- [ ] Ajouter Tailwind
- [ ] Démarrer serveur dev
- [ ] Premier commit + push

### Notes
- On gardera le contenu wordings existant pour MVP, puis on réécrira.
- Images : on préparera un dossier `/public/media`.

