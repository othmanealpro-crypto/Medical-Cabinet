# Medical Project

Application de gestion de cabinet médical construite en **microservices Spring Boot / Spring Cloud** : patients, médecins et rendez-vous, pilotés depuis un tableau de bord web.

Le projet montre la conception d'un système distribué : un service par domaine métier, découverte dynamique avec Eureka, configuration centralisée, point d'entrée unique avec Spring Cloud Gateway, communication entre services avec OpenFeign et WebClient, et persistance MySQL avec Spring Data JPA.

## Fonctionnalités

- Création et consultation des patients
- Gestion des médecins et de leur spécialité
- Planification et consultation des rendez-vous, y compris par patient
- Tableau de bord web (Thymeleaf) qui regroupe patients, médecins et rendez-vous
- Découverte des services avec Eureka et routage automatique par la Gateway
- Configuration centralisée avec Spring Cloud Config

## Architecture

```text
                    ┌──────────────────────────┐
                    │    interface-service     │  Tableau de bord web
                    │        port 8083         │  (Thymeleaf + WebClient)
                    └─────┬──────────────┬─────┘
                          │              │
             ┌────────────▼───┐      ┌───▼────────────┐
             │ patient-service│─────►│   rdv-service  │
             │    port 8081   │Feign │    port 8082   │
             └────────────┬───┘      └───┬────────────┘
                          │              │
                          └──────┬───────┘
                                 ▼
                          MySQL · medicaldb

   api-gateway (8080) : point d'entrée des APIs, routes créées à partir d'Eureka
   eureka-server (8761) : annuaire des services
   config-server (8888) : configuration centralisée (dépôt Git)
```

`patient-service` interroge `rdv-service` avec **OpenFeign** pour récupérer les rendez-vous d'un patient. Le tableau de bord appelle les deux services avec **WebClient**.

## Modules

| Module | Rôle | Port |
| --- | --- | ---: |
| `config-server` | Configuration centralisée (Spring Cloud Config) | `8888` |
| `eureka-server` | Annuaire et découverte des services | `8761` |
| `api-gateway` | Point d'entrée unique, routage via Eureka | `8080` |
| `patient-service` | API des patients | `8081` |
| `rdv-service` | API des médecins et des rendez-vous | `8082` |
| `interface-service` | Tableau de bord web | `8083` |
| `medical-model` | Entités JPA partagées (`Patient`, `Medecin`, `RendezVous`) | – |

## API REST

| Méthode | Route | Service | Description |
| --- | --- | --- | --- |
| `GET` | `/patients` | patient-service | Liste des patients |
| `GET` | `/patients/{id}` | patient-service | Détail d'un patient |
| `POST` | `/patients` | patient-service | Création d'un patient |
| `GET` | `/medecins` | rdv-service | Liste des médecins |
| `GET` | `/medecins/{id}` | rdv-service | Détail d'un médecin |
| `POST` | `/medecins` | rdv-service | Création d'un médecin |
| `GET` | `/rdv` | rdv-service | Liste des rendez-vous |
| `GET` | `/rdv/patient/{id}` | rdv-service | Rendez-vous d'un patient |
| `POST` | `/rdv` | rdv-service | Création d'un rendez-vous |

Via la Gateway, chaque route est préfixée par le nom du service, par exemple `http://localhost:8080/patient-service/patients`.

## Modèle de données

- **Patient** : nom, prénom, CIN, téléphone, email
- **Médecin** : nom, prénom, profession
- **RendezVous** : patient, médecin, date, symptômes

## Technologies

Java 17 · Spring Boot · Spring Cloud Gateway · Spring Cloud Config · Netflix Eureka · OpenFeign · WebClient · Spring Data JPA · MySQL · Thymeleaf · Lombok · Maven

## Lancement en local

**Prérequis** : JDK 17+, Maven 3.8+, MySQL 8+.

1. Créer la base de données :

   ```sql
   CREATE DATABASE medicaldb;
   ```

2. Adapter les identifiants MySQL dans les `application.properties` de `patient-service`, `rdv-service` et `interface-service`. En dehors d'une démo locale, passer plutôt par des variables d'environnement.

3. Compiler depuis la racine :

   ```bash
   mvn clean install
   ```

4. Démarrer les modules dans cet ordre, chacun avec `mvn spring-boot:run` dans son dossier :
   1. `config-server`
   2. `eureka-server`
   3. `patient-service` et `rdv-service`
   4. `api-gateway`
   5. `interface-service`

5. Ouvrir :
   - le tableau de bord : `http://localhost:8083/dashboard`
   - la console Eureka : `http://localhost:8761`

## Structure

```text
Medical-Project/
├── api-gateway/
├── config-server/
├── eureka-server/
├── interface-service/
├── medical-model/
├── patient-service/
├── rdv-service/
└── pom.xml
```

## Auteur

Othmane Al Amrani · [GitHub](https://github.com/othmanealpro-crypto) · [Portfolio](https://othmanealpro-crypto.github.io/OAPortfolio/)
