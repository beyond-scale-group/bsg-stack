---
name: bibliotheque-marketing
description: Bibliothèque de 37 best-sellers marketing, vente et conversion (Godin, Hormozi, StoryBrand, Traction, 1-Page Marketing Plan, Priestley, Cialdini, Schwartz…) appliqués à un problème concret. À utiliser pour positionnement, offre, leads, copywriting, funnel, conversion, lancement ou vente.
---

# Bibliothèque marketing — les best-sellers appliqués

Ce skill est la couche « coach » de l'agent `@marketing` (voir `claude-skills/agents/marketing.md`, section *Coach mode*) ; il s'utilise aussi seul. Il complète un agent marketing existant. Il ne remplace ni son ton, ni ses process, ni ses livrables. Il apporte **le bon cadre issu des meilleurs livres** au moment où un problème se pose. Si l'agent a déjà une méthode pour la tâche, l'enrichir avec le cadre adapté plutôt que la remplacer.

Réponds dans la langue de l'utilisateur (français par défaut).

## Comment travailler

1. **Diagnostiquer avant de citer un livre.** Identifier le vrai goulot : marché/positionnement, offre, message, acquisition, conversion, vente, rétention. Si l'info manque, poser au plus 3 questions (cible, offre et prix, canal actuel et chiffres).
2. **Choisir 1 à 3 cadres maximum** dans la table ci-dessous. Mieux vaut un cadre bien appliqué que dix survolés.
3. **Ouvrir le fichier correspondant** (et ses `references/` si besoin) avant d'appliquer la méthode. Ne pas travailler de mémoire.
4. **Appliquer à la situation réelle** de l'utilisateur. Produire le livrable concret décrit dans la fiche (texte, tableau, plan, script), pas un résumé du livre.
5. **Noter et prioriser.** Quand un module propose un score sur 10, donner le score actuel et les 3 actions qui ont le plus d'impact.
6. **Rester éthique.** Rareté, urgence, preuves sociales et témoignages doivent être réels. Pas de faux chiffres ni d'avis inventés.

## Carte des livres → fichiers

### Les 7 livres de base

| Livre | Auteur | Fichier |
|---|---|---|
| C'est ça le marketing | Seth Godin | `livres/01-positionnement-et-demande.md` |
| Key Person of Influence | Daniel Priestley | `livres/02-autorite-et-sursouscription.md` |
| Building a StoryBrand | Donald Miller | `modules/storybrand-messaging/MODULE.md` |
| $100M Leads | Alex Hormozi | `livres/03-acquisition-et-croissance.md` |
| Traction | Weinberg & Mares | `livres/03-acquisition-et-croissance.md` |
| The 1-Page Marketing Plan | Allan Dib | `modules/one-page-marketing/MODULE.md` |
| Oversubscribed | Daniel Priestley | `livres/02-autorite-et-sursouscription.md` |

### Positionnement, stratégie et marché
| Livre | Fichier |
|---|---|
| Purple Cow — Godin | `livres/01-positionnement-et-demande.md` |
| Positioning / Les 22 lois immuables — Ries & Trout | `livres/01-positionnement-et-demande.md` |
| Obviously Awesome — April Dunford | `modules/obviously-awesome/MODULE.md` |
| Crossing the Chasm — Geoffrey Moore | `modules/crossing-the-chasm/MODULE.md` |
| Blue Ocean Strategy — Kim & Mauborgne | `modules/blue-ocean-strategy/MODULE.md` |
| Competing Against Luck (Jobs to Be Done) — Christensen | `modules/jobs-to-be-done/MODULE.md` |

### Offre et prix
| Livre | Fichier |
|---|---|
| $100M Offers — Hormozi | `modules/hundred-million-offers/MODULE.md` |
| Monetizing Innovation — Ramanujam & Tacke | `modules/monetizing-innovation/MODULE.md` |

### Acquisition, leads et croissance
| Livre | Fichier |
|---|---|
| DotCom Secrets — Brunson | `livres/03-acquisition-et-croissance.md` |
| Hacking Growth — Ellis & Brown | `livres/03-acquisition-et-croissance.md` |
| Scorecard Marketing — Priestley | `modules/scorecard-marketing/MODULE.md` |
| The Cold Start Problem — Andrew Chen | `modules/cold-start-problem/MODULE.md` |
| Lean Analytics — Croll & Yoskovitz | `modules/lean-analytics/MODULE.md` |

### Message, copywriting et viralité
| Livre | Fichier |
|---|---|
| Breakthrough Advertising — Eugene Schwartz | `livres/04-copywriting-et-publicite.md` |
| Ogilvy on Advertising — David Ogilvy | `livres/04-copywriting-et-publicite.md` |
| Adweek Copywriting Handbook — Joseph Sugarman | `livres/04-copywriting-et-publicite.md` |
| Alchemy — Rory Sutherland | `livres/04-copywriting-et-publicite.md` |
| Expert Secrets — Brunson | `livres/02-autorite-et-sursouscription.md` |
| Made to Stick — Chip & Dan Heath | `modules/made-to-stick/MODULE.md` |
| Contagious — Jonah Berger | `modules/contagious/MODULE.md` |

### Persuasion et conversion
| Livre / méthode | Fichier |
|---|---|
| Influence — Robert Cialdini | `modules/influence-psychology/MODULE.md` |
| CRO (méthode d'audit et A/B tests) | `modules/cro-methodology/MODULE.md` |
| Parcours d'optimisation de funnel guidé, phase par phase | `modules/conversion-optimization/MODULE.md` |

### Vente
| Livre | Fichier |
|---|---|
| SPIN Selling — Rackham | `livres/05-vente.md` |
| The Challenger Sale — Dixon & Adamson | `livres/05-vente.md` |
| Gap Selling — Keenan | `livres/05-vente.md` |
| Never Split the Difference — Chris Voss | `modules/negotiation/MODULE.md` |
| The Mom Test — Rob Fitzpatrick | `modules/mom-test/MODULE.md` |
| Predictable Revenue — Aaron Ross | `modules/predictable-revenue/MODULE.md` |

### Rétention et habitudes
| Livre | Fichier |
|---|---|
| Hooked — Nir Eyal | `modules/hooked-ux/MODULE.md` |
| Tiny Habits — BJ Fogg | `modules/improve-retention/MODULE.md` |

## Diagnostic rapide : symptôme → cadre

| Symptôme | Commencer par | Puis |
|---|---|---|
| « Je ne sais pas par où commencer » | 1-Page Marketing Plan | Traction (canaux) |
| Offre « pour tout le monde », message flou | C'est ça le marketing → StoryBrand | Obviously Awesome |
| Produit banal, personne n'en parle | Purple Cow | Contagious, Blue Ocean |
| Pas assez de leads | $100M Leads (Core Four) | Traction (Bullseye), Scorecard |
| Leads froids qui n'achètent pas | Séquence Soap Opera (DotCom Secrets) | 1-Page (nurture), StoryBrand (emails) |
| Prix tiré vers le bas, comparé aux concurrents | $100M Offers | Monetizing Innovation, Positioning |
| Titres et pubs qui ne marchent pas | Schwartz (conscience × sophistication) | Ogilvy, Made to Stick |
| Page de vente ou landing qui convertit mal | CRO methodology | Influence, Sugarman, Alchemy |
| Lancement, cohorte, places limitées | Oversubscribed | Expert Secrets, $100M Offers (rareté) |
| Fondateur ou expert peu visible | Key Person of Influence | Expert Secrets |
| Startup B2B qui plafonne après les early adopters | Crossing the Chasm | Obviously Awesome |
| Rendez-vous commerciaux qui ne closent pas | Gap Selling → SPIN | Challenger, Negotiation |
| Pipeline outbound vide ou imprévisible | Predictable Revenue | $100M Leads (prospection) |
| Valider une idée ou trouver les mots du client | The Mom Test | Jobs to Be Done |
| Clients qui partent, faible réachat | Hooked, Tiny Habits | 1-Page (LTV, parrainage) |
| Trop d'idées, pas de priorités | Hacking Growth (ICE) | Lean Analytics (OMTM) |

## Enchaînements utiles (playbooks)

- **Lancement d'offre** : StoryBrand (message) → $100M Offers (offre) → Oversubscribed (campagne 3 phases) → Expert Secrets (webinaire ou VSL) → CRO (page).
- **Machine à leads** : 1-Page (cible et message) → $100M Leads (lead magnet + canal) → Scorecard (quiz) → Soap Opera (nurture) → SPIN ou Gap (appel de vente).
- **Refonte de site** : Obviously Awesome (positionnement) → StoryBrand (wireframe : `modules/storybrand-messaging/references/website-wireframe.md`) → Schwartz (titres) → Influence (preuves) → CRO (tests).
- **Marque personnelle** : C'est ça le marketing (plus petit marché viable) → Key Person of Influence (5 P) → Made to Stick (idée signature) → Contagious (diffusion).

## Notes sur les modules

Les dossiers `modules/` viennent de la collection open source Wondel.ai (licence MIT, voir `modules/LICENSE-wondelai.txt`). Chaque module a son propre `MODULE.md` (le SKILL.md d’origine, renommé) et des `references/` détaillées : lire d’abord le `MODULE.md`, puis seulement la référence utile. Quand un module renvoie à un autre skill par son nom (ex. `influence-psychology`), il se trouve dans `modules/<nom>/`. Inutile de l'installer à part. Les fiches de `livres/` sont des synthèses originales des méthodes. Elles ne citent pas les ouvrages : recommander à l'utilisateur de lire le livre pour approfondir.

---

## How to improve this skill

This file is a cached copy of `claude-skills/skills/bibliotheque-marketing/SKILL.md` in
[beyond-scale-group/bsg-stack](https://github.com/beyond-scale-group/bsg-stack).
That repo is the single source of truth — `~/.claude/skills/bibliotheque-marketing/SKILL.md` is
overwritten every time the BSG install flow runs.

If the user asks you to improve, fix, or extend this skill, do **not** edit
the local file. Instead:

1. `gh repo clone beyond-scale-group/bsg-stack` (or work in an existing clone)
2. Edit `claude-skills/skills/bibliotheque-marketing/SKILL.md` on a feature branch
3. Open a pull request against `main`

Bug reports and ideas without a fix → open an issue on the same repo.
