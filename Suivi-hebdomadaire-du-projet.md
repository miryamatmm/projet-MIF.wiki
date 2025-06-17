# 🌱 Wiki de Suivi Hebdomadaire du Projet

## 📅 Suivi Hebdomadaire

### ✅ Semaine 1 - Lancement du projet *(24/02)*

**Travail attendu** : 5h

#### Actions réalisées
- Groupe GitLab créé
- Projet initialisé
- Page de garde et page "Équipe" créées
- Salon Discord dédié
- Ajout des enseignants comme rapporteurs GitLab


#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

### ✅ Semaine 2 - Organisation & Conception *(03/03)*

**Travail attendu** : 10h

#### Actions réalisées
- Définition des rôles
- Création des user stories
- Début des maquettes (Figma)
- Objectifs et cibles utilisateurs rédigés sur la page d’accueil

#### Cas d'utilisation (UX)
- Recherche d’itinéraire
- Estimation CO₂ d’un trajet
- Visualisation sur carte

#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

### ✅ Semaine 3 - Stack et Démarrage *(24/03)*

**Travail attendu** : 10h

#### Réalisations
- Mise en place VM
- Mise en place CI/CD
- Mise en place de SonarQube
- Premier test : "Hello World" depuis la BDD affiché sur le frontend

#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

### ✅ Semaine 4 - MVP (Proto 1) *(31/03)*

**Travail attendu** : 15h

#### Réalisations
- Fonctionnalité testable : affichage CO₂ selon un trajet
- Intégration API Google Maps (par Idyl)
- CI/CD opérationnelle (tests, qualité, déploiement)
- Affichage base PostgreSQL sur carte avec trajet

#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

### ✅ Semaine 5 - Dev & Tests *(21/04)*

**Travail attendu** : 15h

#### Réalisations
- Ajout tests Jest (frontend) & Pytest (backend)
- Revue qualité du code sur SonarQube
- Tickets GitLab traités :
  - Front : composant trajet
  - Back : endpoint calcul CO₂
  - Base : stockage itinéraires

#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

### ✅ Semaine 6 - Livraison *(19/05)*

**Travail attendu** : 10h

#### Réalisations
- Finalisation & nettoyage du code
- Guide utilisateur sur le Wiki
- Démo réussie sur VM
- MAJ architecture technique
- Documentation technique disponible

#### Présence aux stand-ups
| Date       | Présents                            | Absent(s) |
|------------|--------------------------------------|-----------|
| Lundi      | Tous                                 | Aucun     |
| Mercredi   | Tous                                 | Aucun     |
| Vendredi   | Tous                                 | Aucun     |

#### Travails effectués par chacun de membre

**TON Hoang Chi**

**semaine 1**: prise de connaissance, attribution des rôles

**semaine 2**: recherche architecture bd, prise de connaissance de Django

**semaine 3 et 4**: mise en place du gitlab CI/CD et intervention dans le script sonarqube

**semaine 5 et 6**:déploiement vm (Nginx, gunicorn et test de la vm) 


**GENONCEAU Janelle**

**semaine 1**: prise en main du sujet, attribution des rôles

**semaine 2**: recherche architecture bdd, création des maquettes sur figma à plusieurs (page d'accueil, admin)

**semaine 3, 4**: développement du front du site (page d'accueil, à propos, contact et login)

**semaine 5, 6**: finalisation du code, fix des problèmes

**BECKER Nicolas**

**Semaine 1** : prise en main du projet et attribution des rôles.

**Semaine 2**: Apprentissage/Documentation du framework Vue.js et développement de la navbar (front end) du site.

**Semaines 3 et 4**:Développement du front end des pages admins du site.

**Semaines 5 et 6**:Installation Sonarqube et finalisation des pages admins.

**BAICHE Hedy**

**Semaine 1** : J’ai pris connaissance du projet et participé à la répartition des rôles au sein de l’équipe pour bien structurer le travail à venir.

**Semaine 2**: Nous avons discuté des choix techniques et réalisé une première maquette fonctionnelle pour poser les bases de l’interface.

**Semaines 3 et 4**: J’ai amorcé la mise en place du backend avec Django REST Framework : création du projet, des routes, et connexion à la base de données.

**Semaines 5 et 6**: Finalisation de l'interconnexion avec le frontend et backend pour permettre l’affichage des données et tester le bon déroulement des échanges API.

**MAHAMOUD GUEDI Idil**

**Semaine 1**: Prise en main du sujet et analyse des besoins et participation active à l'attribution des rôles dans l'équipe.
  
**Semaine 2**: Recherche sur l'architecture de la base de données et création des maquettes Figma pour la page d'accueil et l'interface admin en collaboration. 
 
**Semaine 3**: Documentation technique et recherche d'API disponibles et configuration initiale de l'API sélectionné.  

**Semaine 4**: Mise en place de l'API de cartographie et développement du calcul des distances pour les trajets.  

**Semaine 5**: Intégration complète de l'API dans le système et mise à jour et amélioration de l'interface utilisateur.  

**Semaine 6**: Correction des bugs et rédaction de la documentation finale dans le wiki.

## 🛠 Suivi des Issues

Chaque tâche est suivie via GitLab Board avec ces colonnes :
- À faire
- En cours
- À valider
- Terminé

## 🧪 Qualité et Analyse (SonarQube)

- Screenshots hebdomadaires de l’état SonarQube à partir de la Semaine 4
- Évolution de la dette technique documentée

## 📞 Communication

- Discord : coordination quotidienne
- GitLab Issues : gestion des tâches
- GitLab Wiki : centralisation des informations
- Visio       : stand-up distanciels & sessions collaboratives
