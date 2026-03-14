# TodoApi - ASP.NET Core Web API

## Description
Cette application est une API Web ASP.NET Core pour gérer une liste de tâches ("Todo").  
Elle inclut :
- CRUD complet pour les Todo
- Sécurisation avec JWT et rôles (Admin/User)
- Publication via GitLab CI/CD et Docker

## Lien du dépôt GitLab
[https://gitlab.com/aminata054-group/projetaspnet](https://gitlab.com/aminata054-group/projetaspnet)

## Prérequis
- .NET 8 SDK
- Visual Studio 2022 ou supérieur / VS Code
- Docker (optionnel pour exécuter dans un container)

## Étapes pour exécuter l’application

### 1. Cloner le projet

git clone https://gitlab.com/aminata054-group/projetaspnet.git
cd TodoApi

### 2. Restaurer les packages NuGet
dotnet restore

### 3. Compiler l’application
dotnet build

### 4. Lancer l’application
dotnet run

L’API sera disponible sur :
https://localhost:7100
http://localhost:5125

### 5. Tester via Swagger

Ouvrir : https://localhost:7100/swagger
Tu peux tester tous les endpoints : GET, POST, PUT, DELETE.

### 6. Tester la sécurité (JWT)

Login via /api/auth/login (ex : username = admin)

Copier le token généré

Cliquer sur "Authorize" dans Swagger et coller le token

Les endpoints POST, PUT, DELETE sont réservés à l’admin