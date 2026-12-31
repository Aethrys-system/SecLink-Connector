# SecLink Connector · La conversation dans votre application

[English](README.en.md) · [Présentation Aethrys](https://aethrys.fr/products/seclink-connector.html) · [Proposer un cas d’usage](mailto:contact@aethrys.fr?subject=SecLink%20Connector)

**En développement.** Ce dépôt présente le projet. Il ne distribue pas de SDK commercial, de clé ni de service de production.

Une technicienne ouvre son intervention, sélectionne un collègue et lui demande une précision. La réponse reste dans le fil de discussion : elle ne modifie ni le bon d’intervention, ni le statut de la commande.

## Où commence et où s’arrête le connecteur ?

| Responsabilité | Principe prévu |
| --- | --- |
| Votre application | Authentifier la personne, vérifier ses droits et choisir le contexte métier. |
| Composant de messagerie | Présenter le fil dans votre interface et traiter localement le contenu chiffré. |
| Services Aethrys | Contrôler la licence et aider les appareils à se joindre, sans faire office de boîte aux lettres pour les conversations. |

Le modèle vise une connexion directe entre appareils. Si elle est impossible, l’interface doit rendre l’attente visible. Une simple présence en ligne ne constitue pas un accusé de réception.

## Intégrations visées

Web (JavaScript, React, composant Web), WordPress, PrestaShop, Windows (Electron et .NET), Android (React Native et bibliothèque native Kotlin/Java). Ces neuf formats sont des cibles, pas une liste de compatibilités certifiées.

## Où en sont les essais ?

**31 décembre 2026 · kit privé 22.1.** Les neuf modules ont été extraits et vérifiés. WordPress et PrestaShop ont aussi été installés depuis leurs interfaces d’administration. Les deux utilisateurs ont pu reprendre leur échange après le rechargement simultané des pages, sans perdre le fil de la conversation.

Ces résultats ne constituent pas une certification de production. Consultez le [bilan des essais et ses limites](VALIDATION.md) avant de préparer un pilote.

[Préparer une intégration](INTEGRATION.md) · [Signaler un problème de sécurité](SECURITY.md)

La documentation est publique. Le moteur, les services d’exploitation et le kit de développement propriétaire ne font pas partie de ce dépôt.
