 
Client de l'API de catalogue musical (Spotify).
 
Authentification « client credentials » : le token est mis en cache puis
renouvelé automatiquement (voir 
 
- **See:** \App\Services\self::getToken()). Les résultats
de recherche sont mis en cache 
- **See:** \App\Services\self::$cacheTtl secondes.
 
Toutes les méthodes publiques peuvent lever une
 
- **See:** \Illuminate\Http\Client\RequestException (réponse 4xx/5xx) ou une
 
- **See:** \RuntimeException (token absent) : c'est à l'appelant de les gérer.
 
***
 
* Full name: `\App\Services\CatalogClient`
 
## Constants
 
| Constant    | Visibility | Type | Value                                    |
|-------------|------------|------|------------------------------------------|
| `API_URL`   | private    |      | 'https://api.spotify.com/v1'             |
| `TOKEN_URL` | private    |      | 'https://accounts.spotify.com/api/token' |
| `TOKEN_KEY` | private    |      | 'spotify:access_token'                   |
 
## Properties
 
### clientId
 
Identifiant d'application Spotify (config/services.php).
 
```php
private string $clientId
```
 
***
 
### clientSecret
 
Secret d'application Spotify (ne jamais l'exposer côté client).
 
```php
private string $clientSecret
```
 
***
 
### market
 
Code pays ISO 3166-1 utilisé pour filtrer le catalogue (défaut « CA »).
 
```php
private string $market
```
 
***
 
### cacheTtl
 
Durée de vie du cache des résultats, en secondes (défaut 1 h).
 
```php
private int $cacheTtl
```
 
***
 
## Methods
 
### __construct
 
Charge la configuration depuis config/services.php.
 
```php
public __construct(): mixed
```
 
***
 
### searchArtists
 
Recherche des artistes par nom.
 
```php
public searchArtists(string $name, int $limit = 10): list<array{id: string, name: string, genres: list<string>, image: ?string, spotify_url: ?string}>
```
 
**Parameters:**
 
| Parameter | Type       | Description                                            |
|-----------|------------|--------------------------------------------------------|
| `$name`   | **string** | Texte recherché                                        |
| `$limit`  | **int**    | Nombre de résultats, borné à 1..10 (limite de /search) |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### searchAlbums
 
Recherche des albums par titre, éventuellement restreints à un artiste.
 
```php
public searchAlbums(string $title, string|null $artist = null, int $limit = 10, int $offset = 0): list<array{id: string, name: string, image: ?string, spotify_url: ?string, artist_name: ?string, artist_id: ?string, year: string}>
```
 
- Sans $artist : recherche libre (Spotify cherche dans tous les champs).
- Avec $artist : utilise les filtres album:"..." artist:"...".
- /search est plafonné à 10 résultats par appel (paginer avec $offset).
 
**Parameters:**
 
| Parameter | Type             | Description                                                      |
|-----------|------------------|------------------------------------------------------------------|
| `$title`  | **string**       | Titre (ou texte libre) recherché                                 |
| `$artist` | **string\|null** | Nom d'artiste pour affiner (optionnel)                           |
| `$limit`  | **int**          | Taille de page, bornée à 1..10                                   |
| `$offset` | **int**          | Index du premier résultat, borné pour que offset + limit <= 1000 |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### buildAlbumQuery
 
Construit le paramètre « q » de la recherche d'albums.
 
```php
private buildAlbumQuery(string $title, string|null $artist): string
```
 
Les guillemets doubles sont retirés de la saisie pour qu'ils ne
cassent pas les filtres album:"..." artist:"...".
 
**Parameters:**
 
| Parameter | Type             | Description                   |
|-----------|------------------|-------------------------------|
| `$title`  | **string**       | Titre saisi par l'utilisateur |
| `$artist` | **string\|null** | Artiste saisi (optionnel)     |
 
**Return Value:**
 
Requête prête à envoyer à Spotify
 
***
 
### searchArtistAlbums
 
Retourne une page de la discographie d'un artiste.
 
```php
public searchArtistAlbums(string $artistId, int $offset = 0, int $limit = 10): array{total: int, has_more: bool, items: list<array<string,mixed>>}
```
 
**Parameters:**
 
| Parameter   | Type       | Description                    |
|-------------|------------|--------------------------------|
| `$artistId` | **string** | ID Spotify de l'artiste        |
| `$offset`   | **int**    | Index du premier album (>= 0)  |
| `$limit`    | **int**    | Taille de page, plafonnée à 10 |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### getArtist
 
Retourne la fiche d'un artiste.
 
```php
public getArtist(string $id): array{id: string, name: string, genres: list<string>, image: ?string, spotify_url: ?string}
```
 
**Parameters:**
 
| Parameter | Type       | Description             |
|-----------|------------|-------------------------|
| `$id`     | **string** | ID Spotify de l'artiste |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### searchAlbumById
 
Retourne un album et ses pistes.
 
```php
public searchAlbumById(string $id): array{id: string, name: string, image: ?string, spotify_url: ?string, artist_name: ?string, artist_id: ?string, artist_url: ?string, date: ?string, total_tracks: int, tracks: array}
```
 
**Parameters:**
 
| Parameter | Type       | Description           |
|-----------|------------|-----------------------|
| `$id`     | **string** | ID Spotify de l'album |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### albumTracks
 
Retourne une page des pistes d'un album.
 
```php
public albumTracks(string $id, int $limit = 50, int $offset = 0): array{total: int, has_more: bool, items: list<array{id: string, disc: int, number: int, title: string, duration_ms: int}>}
```
 
**Parameters:**
 
| Parameter | Type       | Description                       |
|-----------|------------|-----------------------------------|
| `$id`     | **string** | ID Spotify de l'album             |
| `$limit`  | **int**    | Taille de page, bornée à 1..50    |
| `$offset` | **int**    | Index de la première piste (>= 0) |
 
**Throws:**
 
Si Spotify répond 4xx/5xx
- `RequestException`
 
***
 
### requestToken
 
Demande un nouveau token à Spotify (client credentials) et le met en cache.
 
```php
private requestToken(): string
```
 
**Return Value:**
 
Le token d'accès
 
**Throws:**
 
Si l'authentification échoue
- `RequestException`
Si la réponse ne contient pas de token
- `RuntimeException`
 
***
 
### getToken
 
Retourne le token en cache, ou en demande un nouveau.
 
```php
private getToken(): string
```
 
**Return Value:**
 
Le token d'accès
 
***
 
### get
 
Effectue un GET authentifié sur l'API Spotify.
 
```php
private get(string $path, array<string,mixed> $query = [], bool $canRetry = true): array<string,mixed>
```
 
Réessaie UNE fois : sur 401 (token expiré, on le purge) ou sur 429
(limite de débit, on attend le délai demandé par Spotify).
 
**Parameters:**
 
| Parameter   | Type                    | Description                                     |
|-------------|-------------------------|-------------------------------------------------|
| `$path`     | **string**              | Chemin relatif, ex. « /search »                 |
| `$query`    | **array<string,mixed>** | Paramètres de requête                           |
| `$canRetry` | **bool**                | Faux au 2e essai pour éviter une boucle infinie |
 
**Return Value:**
 
Corps JSON décodé
 
**Throws:**
 
Si la réponse finale est 4xx/5xx
- `RequestException`
 
***
 