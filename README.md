#  Student API — REST API avec Spring Boot

Une API REST complète de gestion des étudiants, construite avec **Spring Boot**, **MySQL**, **Spring Data JPA**, **DTO**, **Record Java** et documentée avec **Swagger UI**.

---

##  Table des matières

- [Technologies utilisées](#technologies-utilisées)
- [Architecture du projet](#architecture-du-projet)
- [Prérequis](#prérequis)
- [Installation et démarrage](#installation-et-démarrage)
- [Étapes de réalisation](#étapes-de-réalisation)
- [Endpoints disponibles](#endpoints-disponibles)
- [Tests Swagger](#tests-swagger)

---

##  Technologies utilisées

| Technologie | Rôle |
|---|---|
| Spring Boot 3.x | Framework principal |
| Spring Web | Création des endpoints REST |
| Spring Data JPA | Persistance des données |
| MySQL (XAMPP) | Base de données relationnelle |
| Swagger / OpenAPI | Documentation et tests |
| Java Record | Définition concise des DTO |
| Maven | Gestion des dépendances |

---

##  Architecture du projet

```
src/main/java/ma/fst/studentapi/
├── controller/
│   └── StudentController.java       # Gestion des requêtes HTTP
├── dto/
│   ├── StudentRequestDTO.java       # Données reçues du client
│   └── StudentResponseDTO.java      # Données envoyées au client
├── entity/
│   └── Student.java                 # Entité JPA / table MySQL
├── exception/
│   ├── ResourceNotFoundException.java
│   └── GlobalExceptionHandler.java  # Gestion globale des erreurs
├── mapper/
│   └── StudentMapper.java           # Conversion entité <-> DTO
├── repository/
│   └── StudentRepository.java       # Accès aux données
├── service/
│   └── StudentService.java          # Logique métier
└── StudentApiApplication.java       # Point d'entrée
```

---

##  Prérequis

- JDK 17 ou supérieur
- Maven
- XAMPP avec MySQL démarré
- IntelliJ IDEA

---

##  Installation et démarrage

### 1. Cloner le projet

```bash
git clone https://github.com/TON_USERNAME/student-api.git
cd student-api
```

### 2. Démarrer MySQL via XAMPP

Ouvrir XAMPP Control Panel et démarrer le service **MySQL**.

### 3. Configurer la base de données

Dans `src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

### 4. Lancer l'application

Depuis IntelliJ, lancer `StudentApiApplication.java`.

### 5. Accéder à Swagger UI

```
http://localhost:8080/swagger-ui/index.html
```

---

##  Étapes de réalisation

### Étape 1 — Création du projet Spring Boot
Génération du projet via [Spring Initializr](https://start.spring.io) avec les dépendances : Spring Web, Spring Data JPA, MySQL Driver, Validation, et Springdoc OpenAPI pour Swagger.

### Étape 2 — Configuration de MySQL
Connexion à la base `student_db` via le fichier `application.properties`. La table est créée automatiquement par Hibernate au démarrage.

### Étape 3 — Création de l'entité JPA
Modélisation de la table `students` avec les champs : `id`, `firstName`, `lastName`, `email`, `major`, `age`. L'annotation `@Entity` lie la classe à la base de données.

### Étape 4 — Création du Repository
Interface `StudentRepository` qui étend `JpaRepository<Student, Long>` pour accéder automatiquement aux opérations CRUD sans écrire de requêtes SQL.

### Étape 5 — Création des DTO avec Record
- `StudentRequestDTO` : données reçues du client avec validations (`@NotBlank`, `@Email`, `@Min`, `@Max`)
- `StudentResponseDTO` : données renvoyées au client incluant l'`id` généré

### Étape 6 — Création du Mapper
Classe `StudentMapper` annotée `@Component` qui assure la conversion entre l'entité `Student` et les DTO, avec trois méthodes : `toEntity`, `toResponseDTO`, et `updateEntityFromDTO`.

### Étape 7 — Création du Service
Classe `StudentService` annotée `@Service` contenant la logique métier pour les opérations : `addStudent`, `getAllStudents`, `getStudentById`, `updateStudent`, `deleteStudent`.

### Étape 8 — Création du Contrôleur REST
Classe `StudentController` annotée `@RestController` qui expose les 5 endpoints CRUD sous le chemin `/api/students`.

### Étape 9 — Gestion des exceptions
- `ResourceNotFoundException` : exception personnalisée pour les ressources introuvables (404)
- `GlobalExceptionHandler` : gestionnaire global avec `@RestControllerAdvice` pour retourner des erreurs propres en JSON

### Étape 10 — Tests avec Swagger UI
Validation de tous les endpoints via l'interface Swagger accessible à `http://localhost:8080/swagger-ui/index.html`.

---

##  Endpoints disponibles

| Méthode | URL | Description | Code retour |
|---|---|---|---|
| `POST` | `/api/students` | Ajouter un étudiant | 201 Created |
| `GET` | `/api/students` | Lister tous les étudiants | 200 OK |
| `GET` | `/api/students/{id}` | Rechercher par ID | 200 OK |
| `PUT` | `/api/students/{id}` | Modifier un étudiant | 200 OK |
| `DELETE` | `/api/students/{id}` | Supprimer un étudiant | 204 No Content |

---

##  Tests Swagger

Tous les endpoints ont été testés via Swagger UI. Voici les résultats obtenus :

###  POST /api/students — Ajouter un étudiant
> Réponse **201 Created** avec l'objet étudiant et son `id` généré automatiquement.

![POST](les-interfaces/tp8-post.PNG)

---

###  GET /api/students/{id} — Rechercher par ID
> Réponse **200 OK** avec les détails de l'étudiant correspondant à l'identifiant.

![GET by ID](les-interfaces/tp8-get.PNG)

---

###  PUT /api/students/{id} — Modifier un étudiant
> Réponse **200 OK** avec les données mises à jour de l'étudiant.

![PUT](les-interfaces/tp8-put.PNG)

---

###  DELETE /api/students/{id} — Supprimer un étudiant
> Réponse **204 No Content** — suppression réussie, aucun corps dans la réponse.

![DELETE](les-interfaces/tp8-delete.PNG)

---

###  GET /api/students/{id} après suppression — Vérification 404
> Réponse **404 Not Found** avec message d'erreur personnalisé : *"Étudiant introuvable avec l'id : 1"*.

![GET après DELETE](les-interfaces/tp8-get-apres-delete.PNG)

---

##  Bonnes pratiques appliquées

- Séparation des responsabilités : Controller → Service → Repository
- Utilisation des DTO pour ne jamais exposer directement les entités JPA
- Validation des données à l'entrée avec `@Valid`
- Gestion centralisée des erreurs avec `@RestControllerAdvice`
- Utilisation de `record` Java pour des DTO concis et immuables
- Injection de dépendances par constructeur (recommandée)
