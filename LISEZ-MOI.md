# DevSecOps Java - Atelier Pratique

## Description
Application Java Spring Boot avec pipeline DevSecOps integre.

## Structure du projet
- `src/main/java/ma/enset/devsecops/` - Code source principal
  - `DevsecopsApplication.java` - Point d'entree
  - `ApiController.java` - Endpoints REST
  - `SecurityConfig.java` - Configuration Spring Security
- `src/test/java/ma/enset/devsecops/` - Tests
  - `ApiSecurityTest.java` - Tests de securite
- `.github/workflows/` - Pipelines CI/CD
  - `devsecops.yml` - Pipeline DevSecOps (tests + Trivy)

## Complements
- `complements/partie-6/` - SecurityConfig corrige (hasRole ADMIN)
- `complements/partie-7/` - POM avec dependance vulnerable + POM corrige
- `complements/partie-8/` - Workflow CodeQL

## Endpoints
- `GET /api/public` - Acces public (200)
- `GET /api/admin/report` - Acces restreint (401 anonyme, 403 USER, 200 ADMIN)

## Execution
```bash
mvn spring-boot:run
mvn clean verify
```
