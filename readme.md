# Déploiement d'une application Web (ASP.NET API + App Client JS)

## Web API
### Hébergement via plateforme _(avec option gratuite)_
- [Somee [Web app + MSSQL]](https://www.somee.com)
- [Alwaysdata [Web app + PostgreSQL]](https://www.alwaysdata.com/fr/)
- [Neon [PostgreSQL]](https://neon.com)
- [Render [Web app via Docker]](https://render.com/docs/web-services) _(Non testé)_

### Hébergement via VPS
Pour réaliser un déploiement sur un serveur privé virtuel (VPS), vous devez : 
- Vous connecter via SSH ou Remote control.
- Installer le nécessaire pour le serveur web : 
  - Linux : Nginx [_(Tutoriel)_](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-10.0&tabs=linux-ubuntu).
  - Windows : IIS [_(Tutoriel)_](https://learn.microsoft.com/en-us/aspnet/core/tutorials/publish-to-iis?view=aspnetcore-10.0&tabs=visual-studio).
- Déployer l'application via :
  - FTP
  - Web Deploy _(si installé)_

Alternative _(beaucoup moins prise de tête :p)_, installer Docker sur le VPS et ensuite déployer la Web API via un container [_(Tutoriel)_](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/?view=aspnetcore-10.0).

### Exemple de déploiement sur Somee
#### Créer un compte avec l'abonnement `Free hosting package`
- Application web \
  <img alt="Web app somee" src="./images/somee_website.png" width="600">
- Base de données \
  <img alt="Database somee" src="./images/somee_database.png" width="600">

#### Migration de la base de données via EFCore
Ajouter la chaîne de connexion (connection string) dans la commande _(Pas besoin de modifier le projet !)_

<pre style="overflow-x: auto;">
dotnet ef --project "Dev.UAA3.Backend.Infrastructure.Database" --startup-project "Dev.UAA3.Backend.Presentation.WebAPI" database update --connection "Votre ConnectionString ici"
</pre>

#### Publier l'application via Visual Studio
- Créer un profil de publication (Clic droit sur le projet API, ensuite `Publish`)
- Profil pour Somee
  - Config du FTP \
    <img alt="Config somee 1" src="./images/vs_config_somee_1.png" width="600">
  - Config de l'App \
    <img alt="Config somee 2" src="./images/vs_config_somee_2.png" width="600">

_NB : Il n'est pas nécessaire de modifier la chaîne de connexion dans le projet !_

## App Client JS
### Hébergement via plateforme _(avec option gratuite)_
- [Vercel [CI/CD intégré]](https://vercel.com)
- [Netlify [CI/CD intégré]](https://www.netlify.com)
- [GitHub Pages [Nécessite de build l'app]](https://docs.github.com/fr/pages/quickstart)
- [Render](https://render.com/docs/static-sites)

### Exemple de déploiement sur Vercel
- Créer un compte lié à votre compte GitHub _(ou autre)_
- Créer un projet en sélectionnant votre dépôt
- Configurer le projet _(Variables d'environnement)_

_NB : Pour contacter votre Web API depuis l'application client, il vous suffit de changer l'adresse utilisée lors des requêtes Ajax (Idéalement via des variables d'environnement)._