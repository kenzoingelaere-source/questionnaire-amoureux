QUESTIONNAIRE AMOUREUX — VERSION CONNECTÉE À FIREBASE

Le site envoie les réponses vers Firestore pour qu'elles puissent être consultées depuis un autre téléphone.

À FAIRE DANS FIREBASE AVANT DE TESTER :
1. Ouvre Authentication > Commencer > Méthode de connexion.
2. Active « Adresse e-mail/Mot de passe » ET « Anonyme ».
3. Dans Utilisateurs, ajoute un utilisateur avec TON e-mail et un mot de passe. Garde ces identifiants privés : ils servent à lire les réponses.
4. Dans Firestore > Règles, remplace les règles par celles ci-dessous puis publie :

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /questionnaires/reponses-partenaire-2026 {
      allow create, update: if request.auth != null
        && request.auth.token.firebase.sign_in_provider == 'anonymous';
      allow read: if request.auth != null
        && request.auth.token.firebase.sign_in_provider == 'password';
      allow delete: if false;
    }
  }
}

UTILISATION :
- Ta partenaire ouvre le site et répond aux questions. Les réponses sont enregistrées automatiquement en ligne.
- Sur ton téléphone, ouvre le site, termine le questionnaire ou affiche l'écran de code, saisis 24.04.26, puis entre ton e-mail et ton mot de passe Firebase pour consulter les réponses.

IMPORTANT :
- Ne laisse pas Firestore en mode test / règles ouvertes.
- Le code 24.04.26 est une première étape d'interface, pas une sécurité à lui seul. La lecture des réponses est protégée par la connexion Firebase.
- Le site doit être publié sur un hébergement HTTPS pour fonctionner normalement sur les deux téléphones. Ouvrir directement index.html peut bloquer certaines fonctions.
