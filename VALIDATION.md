# Validations à faire

## 2.7.10-6

Révision de sécurité : Django 5.2.20 et paquets Debian à jour, sonde de santé absente du journal. Aucune migration.

Préalable : prendre le `docker-compose.yml` du kit 2.7.10-6 (sans `pull_policy: never`), puis Arrêter → Nettoyer → Créer dans Container Manager.

- [ ] Version : `diacamma version` dans le terminal du conteneur affiche `2.7.10-6`.
- [ ] Mise à jour : l'onglet Journal ne contient ni `Mise à jour détectée` ni `ERREUR`.
- [ ] Application : la connexion par le portail Web Station, une recherche dans une liste et l'impression d'un PDF fonctionnent.
- [ ] Sauvegarde : `diacamma backup` crée une archive `.lbk` dans `backups/`.
- [ ] Analyse des failles, après publication : le workflow « Failles de sécurité », lancé à la main dans l'onglet Actions, réussit.
