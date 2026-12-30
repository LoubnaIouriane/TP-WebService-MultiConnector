# TP Web Services Multi-Connecteurs

**Réalisé par : Loubna Iouriane**
**Classe :** 5DDSIR G4
**École :** EMSI Rabat

## Description

Application bancaire en Java / Spring Boot qui expose les mêmes services métier (clients, comptes, transactions) à travers plusieurs technologies.

## Connecteurs

- **REST** : avec documentation Swagger UI
- **SOAP** : avec Apache CXF (WSDL)
- **GraphQL** : avec l'interface GraphiQL
- **gRPC** : contrat défini dans `bank.proto`

## Structure

| Dossier        | Contenu                                 |
| -------------- | --------------------------------------- |
| `presentation` | Contrôleurs REST, SOAP, GraphQL et gRPC |
| `service`      | Logique métier et modèles               |
| `dao`          | Accès aux données                       |
| `dtos`         | Objets de transfert                     |
| `config`       | Configuration                           |
| `postman`      | Collection de tests Postman             |
| `captures`     | Captures d'écran                        |

## Lancement

Prérequis : un JDK et Maven.

```bash
mvn spring-boot:run
```

Les ports et la base de données sont configurés dans `src/main/resources/application.properties`.
