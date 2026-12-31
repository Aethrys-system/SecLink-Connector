# SecLink Connector · État des essais privés

[English](#english) · [Présentation](README.md) · [Préparer une intégration](INTEGRATION.md)

**31 décembre 2026 — révision privée 22.1.** Aethrys développe un composant de messagerie chiffrée destiné à s’intégrer dans les applications de ses clients. Aucun kit commercial n’est proposé au téléchargement ici.

| Périmètre | Observation en laboratoire | Limite |
| --- | --- | --- |
| Neuf formats | Extraction du module et contrôle de son contenu pour chaque format. | Ce contrôle ne teste pas toutes les versions des systèmes hôtes. |
| WordPress et PrestaShop | Installation dans les deux administrations, échange dans les deux sens et reprise après rechargement simultané. | Une mise à jour sur une boutique déjà en production reste à qualifier. |
| Groupe à trois | Le moteur a livré des messages dans les six sens et repris les échanges après une coupure contrôlée. | Essai court en environnement isolé, pas une validation complète entre appareils. |
| Gestion des sessions | Une instance locale a maintenu 10 000 sessions authentifiées à la fin de la montée en charge, réparties entre 100 entreprises fictives. | Ce ne sont ni 10 000 conversations en parallèle, ni une garantie de capacité par entreprise. |

Les essais d’endurance entre plateformes et la vérification des notices de redistribution Android restent à finaliser avant la diffusion commerciale. Pour discuter d’un pilote, indiquez la technologie de votre application, son usage et les contraintes de connexion, sans envoyer de données client.

## English

**31 December 2026 — private build 22.1.** Aethrys is developing an encrypted messaging component for integration into other applications. No commercial SDK is available for download here.

- All nine formats passed extraction and integrity checks. This does not certify every host version.
- WordPress and PrestaShop were installed through their admin interfaces. Two-way messaging resumed after simultaneous page reloads. Upgrading a live store remains unverified.
- Three isolated hosts exchanged messages in all six directions and reconnected after a controlled interruption. This short run does not qualify every device combination.
- One local instance supported 10,000 authenticated sessions across 100 synthetic tenants at the end of ramp-up. This is not a measurement of 10,000 concurrent conversations or a capacity guarantee for a single tenant.

Cross-platform endurance and Android redistribution notices remain open before commercial release. [Contact Aethrys](mailto:contact@aethrys.fr?subject=SecLink%20Connector) with your platform, workflow and connectivity requirements. Do not send customer records.
