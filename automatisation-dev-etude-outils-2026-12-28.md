# Automatisation du développement de projets — étude des outils

**Date : 28 décembre 2026** · Étoiles, licences et dates de dernière mise à jour relevées via l'API GitHub le jour même.
**Statut : recherche, aucune décision validée.** Ce document est la base de la spécification à écrire.

---

## 1. Le besoin tel que formulé

- Un **kanban** qui ressemble à Jira/Confluence (vue, colonnes, affectation), avec **OpenSpec derrière** comme vérité (spec, design, tasks).
- Des **tâches découpées** pour être validables une par une ; une tâche = un livrable vérifiable.
- **Affectation automatique d'un agent selon la catégorie** (dev, front, KDP, vidéo…), réaffectation possible.
- **L'humain est validateur** : c'est lui qui déplace la tâche en « réalisée », il peut aussi se l'affecter.
- **Multi-utilisateurs** : le système doit être prêt, même si l'usage de départ est solo.
- **GitHub pour le code** : dev et build en local, pipelines GitHub Actions pour les grosses tâches.
- **Agents hétérogènes** : pas uniquement Hermes — des API type DeepSeek, et la possibilité pour un utilisateur lambda de lancer un agent **local** sur sa machine en partageant la configuration.
- **Désinstallation simple** : pas de dépendance qui enferme.

---

## 2. Quatre couches, pas un seul outil

Aucun projet ne couvre les quatre couches à la fois. Il faut choisir un outil par couche et un moyen de les relier.

| Couche | Rôle | Où ça vit |
|---|---|---|
| 1. Spécification | spec, design, découpage en tâches | dans le dépôt Git (OpenSpec) |
| 2. Board | vue humaine, statuts, affectation, multi-utilisateurs | Plane, GitHub Projects, ou un board d'agents |
| 3. Orchestration | lancer l'agent, suivre, relancer | runner + file de tâches |
| 4. Exécution | écrire le code, générer le livre, la vidéo | agent CLI local, GitHub Actions, API |

---

## 3. Couche 1 — Spécification et tâches

| Outil | ★ | Licence | Dernière maj | Ce qu'il apporte | Verdict |
|---|---|---|---|---|---|
| **Fission-AI/OpenSpec** | 77 982 | MIT | 2026-12-28 | Spec-driven development : `specs/`, `changes/`, `design.md`, `tasks.md`. Léger, orienté diff, supporte plusieurs assistants | **Retenu** (déjà demandé) |
| github/spec-kit | 157 373 | n/c | 2026-12-24 | Toolkit SDD générique, orienté démarrage de projet | Plus lourd, redondant avec OpenSpec |
| BMAD-METHOD | 57 465 | n/c | 2026-12-28 | Méthode agile multi-agents (analyste, PM, dev, QA) | Rôles, pas de gestion de tâches ; intéressant pour les rôles |
| gsd-build/get-shit-done | 63 988 | MIT | 2026-05-31 | Méta-prompting / contexte | **Dormant depuis mai 2026** |
| open-kitty/spec-kitty | 1 803 | EUPL-1.2 | 2026-12-28 | CLI Python, spec-driven **avec agents en parallèle**, gouvernance, v4.0.0rc9 | Le plus proche du besoin (spec + parallèle), mais très jeune |
| buildermethods/agent-os | 5 709 | MIT | 2026-10-07 | Standards de code + specs | Annexable |
| Pimzino/spec-workflow-mcp | 4 303 | GPL-3.0 | 2026-07-03 | Workflow SDD en MCP | GPL, à éviter d'intégrer |
| gemini-cli-extensions/conductor | 3 932 | Apache-2.0 | 2026-09-01 | Plugin SDD pour agents | Orienté Gemini/Claude Code |

**Découpage en tâches** : OpenSpec le fait via `tasks.md`. En plus, **task-master** (28 674 ★, maj 15/12) maintient un `tasks.json` dans le dépôt avec sous-tâches et dépendances, indépendamment de l'outil d'exécution. C'est la brique « l'agent découpe » — utile si le découpage d'OpenSpec s'avère trop léger.

---

## 4. Couche 2 — Board humain

| Outil | ★ | Licence | Dernière maj | Multi-utilisateurs | Self-host | Verdict |
|---|---|---|---|---|---|---|
| **makeplane/plane** | 64 764 | AGPL-3.0 | 2026-12-28 | **Oui** (équipe, rôles, e-mails) | Oui (Docker) | **Seul outil mature** qui répond à « prêt pour plusieurs utilisateurs » |
| GitHub Projects | — | — | — | Oui (comptes GitHub) | — (SaaS) | Gratuit, collé au dépôt, mais pauvre : pas de rôles fins, pas d'affectation à un agent |
| hardcoreeng/huly | n/c | — | — | Oui | Oui | Alternative Jira/Linear, notoriété faible dans les relevés |
| Jira / Confluence | — | — | — | Oui | Non (payant) | Rejeté : ne porte pas une spec OpenSpec, abonnement + API pour rien |

**Board d'agents (couche 2 + 3)** — c'est la catégorie qui a le plus bougé en 2026 :

| Outil | ★ | Licence | Dernière maj | Ce qu'il fait | Verdict |
|---|---|---|---|---|---|
| BloopAI/vibe-kanban | 29 095 | Apache-2.0 | 2026-12-05 | Board + worktree par tâche, 10 agents | **Écarté : la société a fermé, board en export-only** (source : comparatif tesseract.dev, déc. 2026) |
| getpaseo/paseo | 29 107 | NOASSERTION | 2026-12-28 | Orchestration desktop + mobile, serveur, Docker, CLI, SDK, plugins | Mature en étoiles, mono-utilisateur, licence à clarifier |
| OrchestratorInc/agent-orchestrator | 16 268 | Apache-2.0 | 2026-12-28 | Planifie et supervise une flotte : tâche → PR mergée, CI qui relance le bon agent, **DeepSeek cité dans le README** | **Le plus complet pour la couche 3**, desktop, Apache-2.0 |
| ParadevAI/Paradev | 17 758 | MIT | 2026-12-28 | Alternative Codex App / Conductor, orchestration multi-agents | Jeune, à suivre |
| kdlbs/kandev | 1 349 | AGPL-3.0 | 2026-12-28 | Kanban + environnement de dev, agents CLI | Jeune, Go, AGPL |
| emanuele-em/kanzo | 1 534 | AGPL-3.0 | 2026-12-28 | Kanban partageable humains + agents, **binaire unique 4,7 Mo**, plusieurs postes | Jeune ; idée du binaire unique à retenir pour la désinstallabilité |
| cline/kanban | 1 407 | Apache-2.0 | 2026-11-13 | `npx kanban`, lance des agents CLI en parallèle | Research preview Cline |
| veritas-kanban | 852 | n/c | 2026-12-27 | Harnais d'orchestration léger | Trop jeune |
| phodal/routa | 1 852 | n/c | 2026-11-11 | Coordination multi-agents | Trop jeune |
| herdrdev/herdr | 56 732 | Apache-2.0 | 2026-12-05 | « runtime où vivent les agents » | Couche infrastructure |
| Tencent/LoopForge | 7 224 | NOASSERTION | 2026-12-28 | Workflows self-hosted : CodeBuddy, Codex, Claude Code | GPL-like à vérifier |
| windmill-labs/windmill | 19 283 | NOASSERTION | 2026-12-28 | Orchestrateur self-hostable + workflows + IA | Outil de workflow généraliste, pas un board |

---

## 5. Couche 4 — Agents et fournisseurs

| Outil | ★ | Licence | Dernière maj | Pertinence |
|---|---|---|---|---|
| earendil-works/pi | 130 188 | MIT | 2026-12-28 | Toolkit agent + **API LLM unifiée** + CLI |
| **cline/cline** | 72 414 | Apache-2.0 | 2026-12-23 | SDK + CLI + extension, multi-fournisseurs, mode headless |
| Aider-AI/aider | 50 640 | n/c | **2026-05-22** | **Dormant depuis mai 2026** |
| musistudio/claude-code-router | 38 744 | MIT | 2026-12-28 | **Un point de contrôle pour tous les agents** : route Claude Code vers DeepSeek/OpenAI, Docker, CLI |
| OpenCode / Codex / Claude Code | — | — | — | Runners matures ; DeepSeek passe par un routeur (OpenCode le supporte nativement) |
| github/gh + Actions | — | — | — | Builds lourds, tests, publication |

**Point d'aucun** : la config d'un agent est un fichier dans le dépôt (`.claude/`, `opencode.json`, `.cline/`, `aider.conf.yml`). C'est ce qui permet à un utilisateur lambda de cloner le repo, mettre sa clé API et lancer le même agent que les autres.

---

## 6. Trois architectures possibles

### A — Tout dans Git (le plus simple)
`OpenSpec` + **GitHub Projects** (vue kanban) + GitHub Actions + runner local.
- Coût : 0 €. Multi-utilisateurs par GitHub. Désinstallation : supprimer un dossier.
- Faiblesse : GitHub Projects ne sait pas « affecter une tâche à un agent » ni suivre une exécution ; il faut un pont quand même.

### B — Hybride (Git + Plane + pont) — **recommandé**
- **Git + OpenSpec** = vérité (spec, design, tasks).
- **Plane self-hosted** = board humain multi-utilisateurs, API pour pousser/lire les tâches.
- **Pont maison** (petit service Python) : OpenSpec → tâches → Plane ; affectation par catégorie ; appel du runner ; écrit le statut et le coût dans la tâche.
- **Runner** : Cline CLI ou OpenCode (multi-fournisseurs) ou Claude Code via claude-code-router pour DeepSeek. Config partagée dans le dépôt.
- Faiblesse : un composant de plus (Plane) ; licence AGPL (OK si non modifié et auto-hébergé).

### C — Board d'agents tout-en-un
**agent-orchestrator** ou **kandev** ou **kanzo** ou **paseo** (couches 2, 3 et 4).
- Coût de développement le plus bas, orchestration prête (DeepSeek cité).
- Faiblesse : outil jeune (1 à 16 k ★, tous créés en 2026), **mono-utilisateur**, spec nativement absente — OpenSpec resterait à part dans le dépôt. Précédent fâcheux : Vibe Kanban, 29 k ★, éditeur fermé.

---

## 7. Recommandation provisoire (à valider)

**Architecture B**, avec deux garde-fous :
1. **Tout ce qui est vérité reste en `.md` dans Git** (OpenSpec) — Plane, le pont et le runner sont remplaçables sans rien perdre.
2. **Le pont est mince** : il ne contient aucune règle métier qui ne soit pas dans la spec ; si Plane disparaît, GitHub Projects le remplace.

À suivre de près : **agent-orchestrator** (Apache-2.0, DeepSeek, flotte, CI). Si sa maturité se confirme, il peut remplacer le couple pont + runner.

---

## 8. Ce qui n'a pas pu être vérifié

- Support réel de DeepSeek par chaque runner : cité dans les README de `agent-orchestrator` et `claude-code-router`, **non testé**.
- Licences de spec-kit et BMAD : non relevées par l'API à cette date.
- Qualité d'usage réelle (installation, ergonomie) : aucune prise en main faite.
- Plane : non installé, fonctionnalités IA/agents non vérifiées.
- Vibe Kanban : fermeture de la société sourcée par un comparatif tiers, non confirmée par une annonce officielle.

---

## 9. Questions ouvertes pour la suite

1. **Board** : Plane self-hosted (multi-user prêt, un service de plus) ou GitHub Projects (gratuit, collé au repo, plus pauvre) ?
2. **Runner** : Cline CLI, OpenCode, ou Claude Code via claude-code-router (DeepSeek) — lequel partage le plus simplement sa config à un utilisateur lambda ?
3. **Où tournent les agents** : machine de l'utilisateur (config partagée), VPS, ou les deux selon la catégorie ?
4. **Modèle de tâche** : champs obligatoires (id, catégorie, agent, statut, critère d'acceptation, coût, lien spec) et transitions autorisées.
5. **Découpage** : la règle de taille maximale d'une tâche (~2 h d'agent ? un livrable ? un fichier ?) et qui valide le découpage.
6. **Multi-utilisateurs** : comptes via Plane ou via GitHub ? Rôles (validateur, exécutant, observateur).
