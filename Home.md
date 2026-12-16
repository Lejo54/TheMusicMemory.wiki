# The Music Memory

Documentation générée automatiquement à partir des commentaires du code.

## PHP

### \App\Http\Controllers

| Class                                                               | Description                                                                   |
|---------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`AlbumController`](App-Http-Controllers-AlbumController) | Pages et endpoints liés au catalogue : recherche, fiche album, fiche artiste. |
| [`Controller`](App-Http-Controllers-Controller)           |                                                                               |
| [`UserController`](App-Http-Controllers-UserController)   | Gestion des comptes et de la collection d'albums.                             |

### \App\Http\Middleware

| Class                                                                    | Description |
|--------------------------------------------------------------------------|-------------|
| [`AuthenticateMyUser`](App-Http-Middleware-AuthenticateMyUser) |             |

### \App\Providers

| Class                                                              | Description |
|--------------------------------------------------------------------|-------------|
| [`AppServiceProvider`](App-Providers-AppServiceProvider) |             |

### \App\Services

| Class                                                   | Description                                                                 |
|---------------------------------------------------------|-----------------------------------------------------------------------------|
| [`CatalogClient`](App-Services-CatalogClient) | Summary of CatalogClient All the route for the Catalogue API (here spotify) |
| [`UserDatabase`](App-Services-UserDatabase)   | Client de l'API TheMusicMemory (comptes utilisateurs et collections).       |

## JavaScript

- [Carrousel 3D](JavaScript#carrousel) : affichage de la collection
- [Comportements communs](JavaScript#app) : raccourcis clavier, confirmations, boutons d'envoi
