# Quiz — Lire un courriel formel (A2 / B1)

Quiz interactif HTML pour adultes en formation FLE de niveau **A2/B1**, public **BPI** (Bénéficiaires de la Protection Internationale), produit par le **FJT Tarbes**.

## 📝 Objectif pédagogique

Apprendre à **lire**, **comprendre** et **choisir** les bonnes formules de courriers et mails formels (CAF, France Travail, médecin, école, employeur…).

## 🧱 Structure du quiz

**20 questions** réparties en 4 parties, **35 points** au total :

| Partie | Type | Nombre | Points |
|--------|------|--------|--------|
| 1 — Les bonnes formules | QCM 4 options | 5 questions | 5 pts |
| 2 — Textes à compléter | Mots à placer | 5 mini-mails × 4 mots | 20 pts |
| 3 — Lecture de courriels reçus | QCM 4 options avec mail | 5 questions | 5 pts |
| 4 — Quel message choisir ? | Choix binaire (2 messages) | 5 situations | 5 pts |

## 🚀 Déploiement sur GitHub Pages

1. Créer un repo GitHub (ex : `quiz-courriels-formels`).
2. Y déposer **`index.html`** (et ce README).
3. Dans **Settings → Pages**, activer **GitHub Pages** sur la branche `main`, dossier racine `/`.
4. Le quiz est accessible à : `https://<votre-utilisateur>.github.io/quiz-courriels-formels/`

Le fichier est entièrement **autonome** : aucune dépendance externe sauf Google Fonts. L'image hero est embarquée en base64.

## 📧 Remontée des résultats

À la fin du quiz, le stagiaire clique sur **« Envoyer mes résultats à mon formateur »**. Cela ouvre son client mail avec un mail pré-rempli adressé à **r.fabbri@fjt-tarbes.fr**, contenant :

- nom et prénom de l'apprenant
- score total et pourcentage
- détail par partie

Pas de serveur requis — fonctionne via `mailto:`.

## 📚 Source pédagogique

Quiz dérivé du dossier *« J'écris des messages, des mails, des lettres »* (A2/B1, FJT Tarbes).

## 🛠 Régénération

Le quiz est généré par `build_quiz.py`. Pour modifier les questions :

```bash
python3 build_quiz.py
```

Le script vérifie automatiquement :
- la distribution équilibrée des bonnes réponses (A/B/C/D)
- l'absence de séries répétitives (max 2 mêmes positions par bloc, aucune répétition consécutive)
- la cohérence des textes à trous (un mot par blanc)

## 📄 Licence

Usage pédagogique libre — FJT Tarbes, 2026.
