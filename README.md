# Madeet × Pleine Image Live

Site vitrine de l'offre commune : organisation d'événements (Madeet) et production
technique (Pleine Image Live). Trilingue FR / EN / ES.

## Contenu

    index.html          le site entier — une seule page, routeur interne
    support.js          moteur de rendu
    i18n-madeet.js      traductions EN et ES (le français est dans le HTML)
    assets/             logo Madeet et photographies
    fonts/              Barlow et Barlow Condensed, auto-hébergés
    vercel.json         URLs propres et cache long sur les ressources

## Déploiement

Site statique, aucune construction. Vercel détecte le projet et sert `index.html`
à la racine. Aucune dépendance, aucun appel à un service tiers : ni Google Fonts,
ni CDN, ni mesure d'audience — donc aucun bandeau cookies à poser.

## Modifier

Le site est un composant : le gabarit est entre `<x-dc>` et `</x-dc>`, la logique
dans le `<script data-dc-script>` en fin de fichier. Les textes français sont
écrits en clair dans le gabarit ; les traductions se règlent dans `i18n-madeet.js`,
par clé `data-t`.

## À compléter avant la mise en production

- l'hébergeur dans les mentions légales
- trois références réelles à la place des trois cas d'exemple
- le logo Madeet en SVG (la version actuelle est un PNG détouré)
