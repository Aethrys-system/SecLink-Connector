# Préparer une intégration · Integration checklist

Ce guide décrit un parcours métier, pas une API stable. This is a workflow, not an API reference.

| Étape | Comportement attendu / Expected behavior |
| --- | --- |
| 1 · Identité / Identity | Votre serveur vérifie la session, l'entreprise et le droit de contacter le destinataire. / Check session, tenant and recipient authorization on your server. |
| 2 · Ouverture / Open | Afficher un fil distinct de la fiche. Ne pas transmettre automatiquement le dossier métier. / Keep work order data separate from chat. |
| 3 · Indisponibilité / Offline | Ne jamais afficher « reçu » sur la seule présence du correspondant. / Presence alone must not trigger a delivery receipt. |
| 4 · Reprise / Resume | Retrouver la même conversation sans dupliquer l’envoi. / Resume without duplicating a message. |
| 5 · Sortie / Exit | Retirer la vue, arrêter la session et masquer les données lors du changement de compte. / Detach the view, end the session and isolate the next user. |

## Préparer un pilote / Planning a pilot

1. **Choisir un cas concret.** Par exemple, deux agents d’une même entreprise échangent depuis une intervention. Tester aussi le refus d’accès depuis une autre entreprise. / Choose one workflow. Include a denied cross-tenant access attempt.
2. **Distinguer les états.** Vérifier les libellés « en attente » et « reçu » lors d’une coupure. / Check pending and delivered states during an interruption.
3. **Vérifier la reprise.** Recharger les deux clients, puis changer de compte. Le fil doit être conservé pour son propriétaire et masqué pour le suivant. / Reload both clients, then switch accounts. Preserve the owner’s thread without exposing it to the next user.

[Résultats au 31 décembre 2026 / Latest test results](VALIDATION.md)

## Étape précédente / Previous milestone

**29 décembre 2026 — En développement.** Les neuf formats ont passé le contrôle d’extraction. Cela ne signifie pas que chaque plateforme est prête pour la production.

- **Groupes Web.** Le module de groupe est livré dans le kit privé des trois intégrations Web. Trois navigateurs ont échangé des messages et retrouvé la conversation après redémarrage. L’application hôte fournit une session authentifiée ; un service distinct reste nécessaire pour les droits et la mise en relation.
- **Avant un déploiement.** Vérifiez le comportement en cas de perte du réseau, de départ d’un membre et de changement de compte. Les groupes sur appareils natifs et les essais d’endurance sur plusieurs réseaux restent à qualifier.

**29 December 2026 — In development.** All nine packages passed extraction checks. This is not a production compatibility guarantee.

- **Web groups.** The private kit includes the group module for the three Web integrations. Three browsers exchanged messages and reopened the conversation after restart. The host application supplies an authenticated session; authorization and peer discovery still require a separate service.
- **Before deployment.** Check network loss, member departure and account switching. Native group support and multi-network endurance testing remain under evaluation.

Le moteur et les paquets d'essai ne sont pas distribués ici. / This repository does not distribute the engine or private test packages.

**À préciser avec Aethrys** : plateforme et version, mode d’authentification, nombre de sociétés et cas d’usage. Ne joignez ni dossier client ni accès technique.

**Tell Aethrys** your target platform, authentication approach, tenant count and use case. Do not send customer records or credentials.

[Contact](mailto:contact@aethrys.fr?subject=SecLink%20Connector)
