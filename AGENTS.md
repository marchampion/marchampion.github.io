# Consignes pour ce site

## Périmètre des demandes

- Limiter les consultations et les vérifications aux éléments visés par la demande. Pour ouvrir ou examiner un autre fichier, document ou emplacement, attendre une demande explicite de l’utilisateur ou lui demander son accord au préalable.
- Attendre la confirmation explicite de l’utilisateur avant d’appliquer toute modification. Limiter les changements à ce qu’il a confirmé. Une demande d’avis, une question ou une remarque appelle une réponse et ne vaut pas confirmation.
- Dans les propositions et les comptes rendus, distinguer les mises à jour de fond, qui portent sur le contenu, des mises à jour de forme, qui portent sur la présentation et l’interface du site. Si une proposition touche aux deux, présenter les deux volets séparément pour que l’utilisateur puisse les valider indépendamment.
- Pour une mise à jour de contenu, conserver la présentation, les éléments d’interface, le menu et les coordonnées. Ajouter ou déplacer un bouton uniquement si l’utilisateur le demande.
- Créer un commit ou pousser des changements uniquement sur demande explicite pour les changements concernés. Une autorisation de publication couvre les changements désignés au moment où elle est donnée. Une demande de commit seule autorise le commit local.

## Accueil et CV

- Modifier les sources Hugo de l’accueil dans `content/_index.md` et `content/authors/admin/_index.md`, selon le contenu demandé. Maintenir `public/index.html` cohérent pour les parties modifiées.
- Le CV téléchargeable est servi à `/uploads/resume.pdf`. Pour un remplacement demandé, synchroniser `static/uploads/resume.pdf` et `public/uploads/resume.pdf` et vérifier le lien du profil.
- Après une publication autorisée, vérifier le résultat du déploiement GitHub Pages et les URL publiques concernées.
