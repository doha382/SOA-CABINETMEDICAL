# Rapport de TP : Architecture SOA - Cabinet Médical

## 1. Présentation du Projet
Ce projet implémente une architecture orientée services (SOA). L'intelligence de communication est centralisée dans un **ESB ** qui expose des routes unifiées pour accéder aux services métier.

cabinetmedicalTp2SOA/
├── cabinet-repo/                # Module partagé (Entités JPA & Repositories)
│   └── src/main/java/ma/fsr/soa/cabinetrepo/
│       ├── model/               # Patient, Medecin, RendezVous, Consultation
│       └── repository/          # Interfaces JpaRepository
├── patient-service-api/            # Micro-service Patient (Port 8082)
├── medecin-service-api/             # Micro-service Médecin (Port 8083)
├── rendez-vous-service/         # Micro-service RDV (Port 8084)
├── consultation-service-api/    # Micro-service Consultation (Port 8085)
├── cabinet-esb/                 # Bus de services Apache Camel (Port 8080)
│   └── src/main/java/.../routes/ # Définition des routes camel
├── data/                        # Dossier de la base de données H2
│   └── cabinet_db.mv.db         # Fichier physique des données
├── screenshots/                 # Captures d'écran des tests REST CLIENT
├── pom.xml                      # POM parent (Gestion des dépendances)
└── README.md                    # Rapport de TP

### Composants du système :
- **Bus de services (ESB)** : Point d'entrée unique (Port 8080).
- **Services Métier** : Patient, Médecin, Rendez-vous, et Consultation.
- 
### Liste des Services et Ports :
- **ESB Gateway ** : Port 8080
- **Patient Service** : Port 8082
- **Medecin Service** : Port 8083
- **Rendez-vous Service** : Port 8084
- **Consultation Service** : Port 8085

---

## 2. Liste des endpoints

###  APIs Externes (Point d'entrée ESB Camel)
*Interfacées via le port **8080**. C'est la porte d'entrée recommandée.*

| Service | Méthode | Route ESB (Gateway)  | Rôle |
| :--- | :--- |:---------------------| :--- |
| **Patient** | `POST` | `/api/patients`      | Enregistrer un nouveau patient |
| **Médecin** | `POST` | `/api/medecins`      | Ajouter un médecin |
| **Rendez-vous** | `POST` | `/api/rendezvous`    | Planifier une séance |
| **Consultation** | `POST` | `/api/consultations` | Valider une consultation |



[Image of SOA service bus architecture diagram]


###  APIs Internes (Micro-services Métiers)
*Utilisées pour la gestion granulaire des ressources.*

| Micro-service | Port | Endpoint                        | Description |
| :--- | :--- |:--------------------------------| :--- |
| **Patient** | 8082 | `internal/api/v1/patients`      | CRUD Patients |
| **Médecin** | 8083 | `internal/api/v1/medecins`      | CRUD Médecins |
| **Rendez-vous** | 8084 | `internal/api/v1/rendezvous`    | Gestion des RDV |
| **Consultation** | 8085 | `internal/api/v1/consultations` | Gestion des rapports |

---

## 3. Phase de Tests & Validation

### Test 1 : Création d'un Patient via l'ESB
**Endpoint** : `POST http://localhost:8080/api/patients`
![Capture Patient](./screenshots/post-patients.png)
**Endpoint** : `GET http://localhost:8082/api/v1/patients`
![Capture Patient](./screenshots/get-patients.png)

### Test 2 : Création d'un Médecin
**Endpoint** : `POST http://localhost:8080/api/medecins`
![Capture Medecin](./screenshots/post-medecins.png)
**Endpoint** : `Get http://localhost:8083/api/v1/medecins`
![Capture Medecin](./screenshots/get-medecins.png)

### Test 3 : Création d'un Rendez-vous
**Endpoint** : `POST http://localhost:8080/api/rendezvous`
![Capture RDV](./screenshots/post-rendezvous.png)
**Endpoint** : `GET http://localhost:8084/api/v1/rendezvous`
![Capture RDV](./screenshots/get-rendezvous.png)

### Test 4 : Enregistrement de la Consultation Finale
**Endpoint** : `GET http://localhost:8080/api/consultations`
![Capture Consultation](./screenshots/get-consultations.png)
**Endpoint** : `POST http://localhost:8080/api/consultations`
![Capture Consultation](./screenshots/post-consultations.png)
---

## 4. Technologies & Techniques Utilisées
### 1. Frameworks et Langages
* **Java 21 (JDK)** : Utilisation des dernières fonctionnalités de performance et de sécurité.
* **Spring Boot 3.2.0** : Socle principal pour la création des micro-services autonomes.
* **Apache Camel** : Utilisé comme **ESB** pour l'orchestration, le routage des messages et la médiation entre les ports.
### 3. Architecture SOA & Design Patterns
* **API Gateway Pattern** : Centralisation des appels via l'ESB Camel pour masquer la topologie du réseau.
* **Shared Kernel (Module commun)** : Le module `cabinet-repo` centralise le modèle de domaine pour éviter la duplication de code (DRY - Don't Repeat Yourself).
* **RESTful Web Services** : Utilisation du format JSON pour l'échange de données.
### 4. Outils de Développement
* **Maven** : Gestionnaire de dépendances multi-modules.
* **REST CLIENT** : Outil de test pour valider les endpoints internes et les routes Camel.
* **IntelliJ IDEA** : Environnement de développement principal.