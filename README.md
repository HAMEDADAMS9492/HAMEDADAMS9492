# Mohamed Tahirou Adamou

Baccalauréat en informatique terminé (UQTR, science des données) · vision par ordinateur · optimisation sous contraintes · applications Web complètes · Trois-Rivières, Québec

---

## Recherche : détection d'incidents de sécurité dans la vidéo

**En bref :** un logiciel qui regarde une vidéo de surveillance, repère les situations à risque et prépare le rapport d'incident pour l'agent, qui le valide.

Projet de synthèse supervisé à l'UQTR, poursuivi en projet personnel.

**Pipeline**
```
Source vidéo (fichier, webcam, RTSP) → Détection (YOLOv8) → Suivi multi-objets (ByteTrack)
→ Zones d'intérêt → Règles explicites → Chronologie → Rapports PDF / CSV
```

**Pistes analysées**
- Reproduction d'une méthode de détection publiée sur un jeu de données de référence, pour valider une base.
- Comparaison d'approches sur un second jeu de données public : détecteurs profonds, suivi d'objets, apprentissage automatique sur des caractéristiques extraites, validation croisée par groupes pour éviter les fuites entre séquences.
- Règles d'événements : intrusion en zone interdite, présence prolongée, objet abandonné, présence hors horaires, surdensité.
- Score de priorité explicable, justifié ligne par ligne, et brouillon de rapport horodaté avec image de preuve.
- Inférence causale (en cours) comme couche de décision pour réduire les fausses alertes.

**Ingénierie** : architecture modulaire (une classe, une responsabilité), tests pytest exécutables sans modèle ni vidéo grâce à des doublures de détecteurs, évaluation en ligne de commande avec cache des détections pour des résultats reproductibles, Docker.

*Python · YOLOv8 · ByteTrack · OpenCV · Streamlit · pytest · Docker · code et données non publics*

---

## Papyrus : portail sécurisé de collecte de documents

**En bref :** une plateforme Web pour les comptables et préparateurs d'impôts indépendants, qui font les déclarations de revenus de leurs clients en autonomie. Le comptable gère sa clientèle et demande à chaque client ses documents. Le client les dépose depuis son téléphone, et le comptable les reçoit classés, les vérifie et suit l'avancement de chaque dossier.

**Fonctionnalités**
- Gestion de la clientèle et d'un dossier par client et par année, liste de documents sur mesure, rappels automatiques et messagerie par dossier.
- Vérification document par document (accepté, à refaire avec une raison), dossier prêt quand tout est accepté.

**Sécurité**
- Fichiers et messages chiffrés avant stockage, clé hors base.
- Double authentification TOTP pour le comptable.
- Moindre privilège dans PostgreSQL : le compte de l'application n'a aucun droit direct sur les tables.
- Journal d'activité neutre, limites de débit, refus des numéros d'assurance sociale dans les champs texte.
- Tests de bout en bout avec Playwright.

*TypeScript · Next.js · PostgreSQL · Playwright · code privé*

---

## Shift Scheduler Universel : planification d'horaires par optimisation

**En bref :** un logiciel en ligne qui crée automatiquement les horaires de travail d'une entreprise (restaurant, commerce, usine) en respectant les lois du travail du Québec, et qui permet aux employés de consulter leur horaire sur leur téléphone.

Les règles de la *Loi sur les normes du travail* sont des **contraintes dures** du solveur : un horaire qui les enfreint n'est jamais proposé.

**Moteur de planification**
| Étape | Méthode |
|---|---|
| Besoin | Calcul des créneaux et postes requis |
| Compatibilité | Couplage biparti employé et poste (Hopcroft-Karp, NetworkX) |
| Optimisation | OR-Tools CP-SAT : couverture en objectif, règles en contraintes, coût, équité, préférences |
| Filet de sécurité | Passe gloutonne stricte avec les mêmes règles |
| Diagnostic | Raison de chaque poste resté vacant |
| Robustesse | Simulation Monte-Carlo des absences (10 000 itérations) |

Banc d'essai sur 40 entreprises fictives (120 semaines) : environ 92 % des postes remplis, aucune règle violée, environ 2 s par semaine sur un cœur.

**Architecture** : API FastAPI asynchrone (Pydantic v2, SQLAlchemy 2.0, SQLite ou PostgreSQL), frontend Next.js 14 et TypeScript, portail employé en PWA, temps réel par WebSocket, authentification JWT en cookies httpOnly avec jetons de rafraîchissement tournants, contrôle d'accès par rôles et isolation multi-entreprise, plus de 500 tests backend.

*Python · FastAPI · OR-Tools · NetworkX · Next.js · TypeScript · PostgreSQL · code privé*

---

## GENESIS : jeu de stratégie multijoueur en temps réel

**En bref :** un jeu en ligne à deux joueurs, dans le navigateur, où chacun place des motifs de cellules qui évoluent selon le Jeu de la vie de Conway pour détruire la base adverse. Réalisé dans un cours de génie logiciel.

- Moteur de règles isolé, sans aucune dépendance, testé à part.
- Site Blazor Server et Hub SignalR pour les salons et la synchronisation en temps réel.
- Principes SOLID et patrons de conception documentés, tests MSTest relancés par GitHub Actions à chaque envoi.

*C# · .NET · Blazor Server · SignalR · MSTest · GitHub Actions · code privé*

---

## Sites Web pour de petites entreprises

Sites de présentation de services conçus et mis en ligne pour des clients :
- **JD Entretien Plus** (entretien ménager, Shawinigan) : Astro, TypeScript, Tailwind CSS
- **Bijou Beauty Center** (coiffure et beauté, Niamey) : HTML, CSS, JavaScript, Bootstrap
- **FENTEA** (café-restaurant, Niamey) : Next.js, React, Tailwind CSS

---

## Autres

- **[QuranLight](https://github.com/HAMEDADAMS9492/QuranLight)** : application Web progressive, installable et utilisable hors ligne (manifeste et service worker), qui consomme deux API REST publiques pour les horaires de prière selon la position et la lecture du Coran. HTML · CSS · JavaScript · [voir en ligne](https://quranlight.vercel.app)

---

## Compétences techniques

- **IA et données** : vision par ordinateur (YOLOv8, ByteTrack, OpenCV), apprentissage automatique, évaluation et reproduction de résultats, pandas
- **Optimisation** : programmation par contraintes (OR-Tools CP-SAT), graphes (couplage biparti), simulation Monte-Carlo
- **Backend** : Python (FastAPI, SQLAlchemy async), C# (.NET, SignalR), API REST, WebSocket
- **Frontend** : TypeScript, Next.js, React, Blazor, Astro, Tailwind CSS, PWA
- **Données** : PostgreSQL, SQLite, migrations
- **Sécurité applicative** : JWT et cookies httpOnly, contrôle d'accès par rôles, chiffrement des données, TOTP, moindre privilège, notions de cryptographie
- **Qualité et outils** : pytest, MSTest, Playwright, Git, GitHub Actions, Docker, Vercel, Render

---

## In English

Completed a bachelor's degree in computer science (UQTR, data science track). Technical focus: computer vision for security event detection (YOLOv8, ByteTrack, explainable alert scoring, causal inference research), constraint-based scheduling optimization (OR-Tools CP-SAT, bipartite matching, Monte-Carlo robustness), and secure full-stack web applications (FastAPI, Next.js, PostgreSQL, .NET with SignalR).

---

[LinkedIn](https://www.linkedin.com/in/mohamedtahirou9492/)
