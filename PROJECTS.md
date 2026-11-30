# TON STUDIO — Inventaire des projets

Ce dépôt est l'espace indépendant du tableau de bord TON STUDIO.

## Dépôts GitHub actuellement repérés

| Projet | Dépôt | État |
|---|---|---|
| One Piece Card Collection | https://github.com/murbrique0-dot/one-piece-card-collection.ch | Site publié, dépôt accessible |
| CYCLE+ | https://github.com/murbrique0-dot/Cycle-plus- | Dépôt accessible, publication Pages à vérifier |
| Helveegeek | https://github.com/murbrique0-dot/Helveegeek | Site vitrine en cours de migration |
| TON STUDIO | https://github.com/murbrique0-dot/one-piece-card-collection. | Dépôt technique utilisé actuellement pour le tableau de bord |

## Jeux à connecter

- The Lost Labyrinth — dépôt à identifier/créer.
- Mystic Island — dépôt à identifier/créer.
- Autres jeux — ajout ultérieur.

## Limites actuelles

Le tableau de bord fournit des liens vers les projets. Le workflow planifié contrôle la disponibilité HTTP des deux sites configurés et ouvre/actualise une issue GitHub en cas d'échec.

Ce contrôle n'est pas un agent IA qui lit, corrige et republie automatiquement le code. Pour cela, il faut ajouter un service d'agent hébergé, un fournisseur de modèle IA, des secrets de déploiement limités et une procédure de tests propre à chaque dépôt. Ne jamais stocker de clé API dans le code public.

## Politique de publication envisagée

1. L'agent travaille sur une branche dédiée.
2. Il exécute les tests et vérifications.
3. Il ne publie que si tous les contrôles passent.
4. Il conserve une version précédente et un moyen de retour arrière.
5. Les changements de données, authentification, paiements ou permissions nécessitent une validation humaine.
