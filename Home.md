# The Music Memory
 
Documentation générée automatiquement à partir des commentaires du code.
 
## PHP
 
### \App\Http\Controllers
 
| Class                                                               | Description                                                                   |
|---------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`AlbumController`](App-Http-Controllers-AlbumController) | Pages et endpoints liés au catalogue : recherche, fiche album, fiche artiste. |
| [`UserController`](App-Http-Controllers-UserController)   | Gestion des comptes et de la collection d'albums.                             |
 
### \App\Services
 
| Class                                                   | Description                                                           |
|---------------------------------------------------------|-----------------------------------------------------------------------|
| [`CatalogClient`](App-Services-CatalogClient) | Client de l'API de catalogue musical (Spotify).                       |
| [`UserDatabase`](App-Services-UserDatabase)   | Client de l'API TheMusicMemory (comptes utilisateurs et collections). |
 
## JavaScript
 
- [Carrousel 3D](JavaScript#carrousel) : affichage de la collection
- [Comportements communs](JavaScript#app) : raccourcis clavier, confirmations, boutons d'envoi
 