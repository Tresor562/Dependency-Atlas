# Dependency Atlas

**Auteur : Trésor HONTONNOU**

Dependency Atlas aide à comprendre la surface de dépendances d’un projet avant une mise à jour : runtime vs dev, doublons, versions flottantes et plages de versions larges.

## MVP
- Coller un `package.json`
- Cartographier dependencies/devDependencies
- Repérer doublons et versions flottantes
- Repérer les plages de versions non figées
- Résumé de criticité simple

## Production
Ajouter parsing des lockfiles, changelogs, graphes transitifs, scoring de criticité métier, propriétaires internes et simulation d’upgrade.

Créé par **Trésor HONTONNOU (@Tresor562)**.