# Préparer une intégration · Integration checklist

Ce guide décrit un parcours métier, pas une API stable. This is a workflow, not an API reference.

| Étape | Comportement attendu / Expected behavior |
| --- | --- |
| 1 · Identité / Identity | Votre serveur vérifie la session, l'entreprise et le droit de contacter le destinataire. / Check session, tenant and recipient authorization on your server. |
| 2 · Ouverture / Open | Afficher un fil distinct de la fiche. Ne pas transmettre automatiquement le dossier métier. / Keep work order data separate from chat. |
| 3 · Indisponibilité / Offline | Ne jamais afficher « reçu » sur la seule présence du correspondant. / Presence alone must not trigger a delivery receipt. |
| 4 · Reprise / Resume | Retrouver la même conversation sans dupliquer l’envoi. / Resume without duplicating a message. |
| 5 · Sortie / Exit | Retirer la vue, arrêter la session et masquer les données lors du changement de compte. / Detach the view, end the session and isolate the next user. |

**À préciser avec Aethrys** : plateforme et version, mode d’authentification, nombre de sociétés et cas d’usage. Ne joignez ni dossier client ni accès technique.

**Tell Aethrys** your target platform, authentication approach, tenant count and use case. Do not send customer records or credentials.

[Contact](mailto:contact@aethrys.fr?subject=SecLink%20Connector)
