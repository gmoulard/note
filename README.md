# note

# Projet : Application de gestion et de collecte des Forecasts

## 1. Objectif

Créer une application, éventuellement avec l'aide de Copilot, permettant de simplifier et d'automatiser le processus de saisie, de collecte et de suivi des Forecasts.

L'objectif est de disposer d'un outil centralisé, évitant les échanges de fichiers Excel par e-mail et les consolidations manuelles.

## 2. Référentiel de départ

L'application s'appuiera sur le fichier Excel actuel des Forecasts.

Ce fichier contient notamment :
- Les applications concernées.
- Les adresses e-mail des personnes associées aux applications.

Le fichier ne contient pas les identifiants utilisateurs ni les rôles. L'adresse e-mail sera donc la donnée de référence pour identifier les destinataires des campagnes.

Les informations complémentaires (identité, manager, droits d'accès) pourront éventuellement être récupérées via le SSO ou LeanIX.

## 3. Gestion des campagnes

Un utilisateur habilité, appartenant au CCoE, pourra créer et lancer une campagne de collecte.

Il pourra :
- Choisir la période du Forecast (par exemple juin 2027, décembre 2027 ou exercice 2026).
- Sélectionner les applications concernées.
- Déterminer les destinataires de la campagne.
- Lancer la campagne et suivre son avancement.

Les personnes concernées recevront un e-mail les invitant à se connecter à l'application pour renseigner leurs chiffres.

## 4. Saisie et confirmation

Chaque contributeur pourra :
- Consulter les applications pour lesquelles il est sollicité.
- Saisir les chiffres du Forecast.
- Modifier ses données tant que la campagne est ouverte.

Après chaque saisie, un e-mail de confirmation sera envoyé.

## 5. Suivi et relances

Un tableau de bord permettra au CCoE de visualiser :
- Les personnes ayant répondu.
- Les applications pour lesquelles les Forecasts ont été renseignés.
- Les données saisies.
- La date et l'heure de chaque saisie.
- Les réponses manquantes.

Possibilité de relancer individuellement ou collectivement les contributeurs qui n'ont pas encore répondu.

L'application conservera un historique des saisies et des modifications.

## 6. Intégration avec les outils existants

- **Excel :** import du fichier actuel et export ou synchronisation des données.
- **Power BI :** mise à disposition des données collectées pour alimenter les rapports.
- **LeanIX :** étude d'une connexion permettant de récupérer les informations sur les applications et leurs responsables.
- **SSO Crédit Agricole :** étude de la possibilité d'utiliser l'authentification professionnelle existante.

## 7. Architecture technique : deux scénarios à étudier

### Option A – Power Apps

Développer l'application dans l'environnement Microsoft :
- Power Apps pour l'interface.
- Power Automate pour les campagnes et les notifications.
- Dataverse ou SharePoint pour le stockage.
- Power BI pour le reporting.

Avantages : intégration naturelle avec l'écosystème Microsoft, authentification et automatisation.

### Option B – Application indépendante

Développer une application spécifique hébergée dans un conteneur (Docker, par exemple), sur une infrastructure distincte de Power Platform.

L'application pourrait disposer :
- D'une interface Web de saisie.
- D'une API pour les échanges de données.
- D'une base de données pour les campagnes et l'historique.
- D'un moteur d'envoi d'e-mails.
- D'interfaces avec Excel, LeanIX et Power BI.

Avantages : davantage de liberté technique, maîtrise de l'architecture et possibilité d'évolution indépendante.

## 8. Études préalables

Les principaux points à valider :
- Les possibilités d'utilisation de Copilot pour accélérer le développement.
- Les contraintes de sécurité et d'hébergement du Crédit Agricole.
- La faisabilité du SSO.
- Les API disponibles dans LeanIX.
- Les modalités d'intégration avec Power BI.
- Les coûts de licences Power Apps et Power Automate.
- La comparaison entre une solution Microsoft et une application indépendante.

## 9. Résultat attendu

Disposer d'un outil permettant au CCoE de piloter les campagnes de Forecast, de collecter les données auprès des contributeurs, de suivre les réponses et de mettre automatiquement les résultats à disposition de Power BI.

L'objectif est de réduire le temps de collecte, de fiabiliser les données et d'améliorer la traçabilité du processus.