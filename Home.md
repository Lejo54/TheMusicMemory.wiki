
This is an automatically generated documentation for **Documentation**.

## Namespaces

### \App\Http\Controllers

#### Classes

| Class                                                               | Description                                                                   |
|---------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`AlbumController`](./classes/App/Http/Controllers/AlbumController) | Pages et endpoints liés au catalogue : recherche, fiche album, fiche artiste. |
| [`Controller`](./classes/App/Http/Controllers/Controller)           |                                                                               |
| [`UserController`](./classes/App/Http/Controllers/UserController)   | Gestion des comptes et de la collection d'albums.                             |

### \App\Http\Middleware

#### Classes

| Class                                                                    | Description |
|--------------------------------------------------------------------------|-------------|
| [`AuthenticateMyUser`](./classes/App/Http/Middleware/AuthenticateMyUser) |             |

### \App\Providers

#### Classes

| Class                                                              | Description |
|--------------------------------------------------------------------|-------------|
| [`AppServiceProvider`](./classes/App/Providers/AppServiceProvider) |             |

### \App\Services

#### Classes

| Class                                                   | Description                                                                 |
|---------------------------------------------------------|-----------------------------------------------------------------------------|
| [`CatalogClient`](./classes/App/Services/CatalogClient) | Summary of CatalogClient
All the route for the Catalogue API (here spotify) |
| [`UserDatabase`](./classes/App/Services/UserDatabase)   | Client de l'API TheMusicMemory (comptes utilisateurs et collections).       |

# Documentation JavaScript


# Documentation JavaScript

## Modules

<dl>
<dt><a href="#module_carrousel">carrousel</a></dt>
<dd><p>Carrousel 3D de la collection d&#39;albums (page « Ma collection »).</p>
<p>Attend dans le DOM un élément racine :</p>
<pre><code class="language-html">&lt;section data-carousel data-url=&quot;/user/collection&quot;&gt;
  &lt;div data-stage&gt;&lt;/div&gt;      &lt;!-- conteneur des pochettes --&gt;
  &lt;div data-caption&gt;&lt;/div&gt;    &lt;!-- légende de l&#39;album actif --&gt;
  &lt;button data-prev&gt;&lt;/button&gt; &lt;button data-next&gt;&lt;/button&gt;
&lt;/section&gt;
</code></pre>
<p>L&#39;URL de data-url doit renvoyer du JSON :
<code>[{ id, title, image, artist, year, tracks, url }, ...]</code></p>
<p>Contrôles : boutons, flèches du clavier, glissement tactile/souris, clic sur une pochette.</p>
</dd>
<dt><a href="#module_app">app</a></dt>
<dd><p>Comportements communs à toutes les pages (chargé par mainLayout.blade.php).</p>
<p>Fonctionnalités :</p>
<ul>
<li>ombre sur la barre de navigation au défilement ;</li>
<li>raccourcis clavier de la recherche (« / » et Ctrl/Cmd+K, Échap pour quitter) ;</li>
<li>confirmation avant une action sensible (attribut data-confirm) ;</li>
<li>désactivation du bouton d&#39;envoi pendant la soumission d&#39;un formulaire.</li>
</ul>
<p>Éléments attendus dans le DOM (tous optionnels) :
  [data-tmm-header]  la barre de navigation (navbar.blade.php)
  [data-tmm-search]  le champ de recherche (navbar.blade.php)
  [data-confirm]     tout élément cliquable demandant une confirmation</p>
</dd>
</dl>

<a name="module_carrousel"></a>

## carrousel
Carrousel 3D de la collection d'albums (page « Ma collection »).

Attend dans le DOM un élément racine :

```html
<section data-carousel data-url="/user/collection">
  <div data-stage></div>      <!-- conteneur des pochettes -->
  <div data-caption></div>    <!-- légende de l'album actif -->
  <button data-prev></button> <button data-next></button>
</section>
```

L'URL de data-url doit renvoyer du JSON :
`[{ id, title, image, artist, year, tracks, url }, ...]`

Contrôles : boutons, flèches du clavier, glissement tactile/souris, clic sur une pochette.


* [carrousel](#module_carrousel)
    * _static_
        * [.showMessage(text)](#module_carrousel.showMessage) ⇒ <code>void</code>
        * [.render()](#module_carrousel.render) ⇒ <code>void</code>
        * [.field(label, value)](#module_carrousel.field) ⇒ <code>HTMLDivElement</code>
        * [.go(i)](#module_carrousel.go) ⇒ <code>void</code>
    * _inner_
        * [~Slide](#module_carrousel..Slide) : <code>Object</code>

<a name="module_carrousel.showMessage"></a>

### carrousel.showMessage(text) ⇒ <code>void</code>
Remplace tout le carrousel par un message (erreur ou collection vide).
Utilise textContent : pas de risque d'injection HTML.

**Kind**: static method of [<code>carrousel</code>](#module_carrousel)  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | Message à afficher |

<a name="module_carrousel.render"></a>

### carrousel.render() ⇒ <code>void</code>
Applique à chaque pochette sa position 3D (selon sa distance à la
pochette active) puis reconstruit la légende de l'album actif.

**Kind**: static method of [<code>carrousel</code>](#module_carrousel)  
<a name="module_carrousel.field"></a>

### carrousel.field(label, value) ⇒ <code>HTMLDivElement</code>
Construit un bloc « étiquette + valeur » de la légende.

**Kind**: static method of [<code>carrousel</code>](#module_carrousel)  

| Param | Type | Description |
| --- | --- | --- |
| label | <code>string</code> | Libellé (ex. « Année ») |
| value | <code>string</code> | Valeur affichée |

<a name="module_carrousel.go"></a>

### carrousel.go(i) ⇒ <code>void</code>
Centre la pochette d'index i (bornée à 0..n-1) et rafraîchit l'affichage.

**Kind**: static method of [<code>carrousel</code>](#module_carrousel)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | Index demandé |

<a name="module_carrousel..Slide"></a>

### carrousel~Slide : <code>Object</code>
**Kind**: inner typedef of [<code>carrousel</code>](#module_carrousel)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| src | <code>string</code> | URL de la pochette |
| alt | <code>string</code> | Texte alternatif |
| title | <code>string</code> | Titre de l'album |
| year | <code>string</code> | Année de sortie |
| artist | <code>string</code> | Nom de l'artiste |
| tracks | <code>string</code> \| <code>number</code> | Nombre de pistes |
| url | <code>string</code> | Lien vers la fiche album |

<a name="module_app"></a>

## app
Comportements communs à toutes les pages (chargé par mainLayout.blade.php).

Fonctionnalités :
 - ombre sur la barre de navigation au défilement ;
 - raccourcis clavier de la recherche (« / » et Ctrl/Cmd+K, Échap pour quitter) ;
 - confirmation avant une action sensible (attribut data-confirm) ;
 - désactivation du bouton d'envoi pendant la soumission d'un formulaire.

Éléments attendus dans le DOM (tous optionnels) :
  [data-tmm-header]  la barre de navigation (navbar.blade.php)
  [data-tmm-search]  le champ de recherche (navbar.blade.php)
  [data-confirm]     tout élément cliquable demandant une confirmation


* [app](#module_app)
    * [.SUBMITTERS](#module_app.SUBMITTERS) : <code>string</code>
    * [.onScroll()](#module_app.onScroll) ⇒ <code>void</code>
    * [.onSearchShortcut(event)](#module_app.onSearchShortcut) ⇒ <code>void</code>
    * [.onConfirmClick(event)](#module_app.onConfirmClick) ⇒ <code>void</code>
    * [.setLoading(btn, loading)](#module_app.setLoading) ⇒ <code>void</code>
    * [.onSubmit(event)](#module_app.onSubmit) ⇒ <code>void</code>
    * [.onPageShow(event)](#module_app.onPageShow) ⇒ <code>void</code>

<a name="module_app.SUBMITTERS"></a>

### app.SUBMITTERS : <code>string</code>
Sélecteur des boutons qui envoient un formulaire.

**Kind**: static constant of [<code>app</code>](#module_app)  
<a name="module_app.onScroll"></a>

### app.onScroll() ⇒ <code>void</code>
Ajoute la classe « is-scrolled » dès que la page a défilé de plus de 8 px.

**Kind**: static method of [<code>app</code>](#module_app)  
<a name="module_app.onSearchShortcut"></a>

### app.onSearchShortcut(event) ⇒ <code>void</code>
« / » ou Ctrl/Cmd+K : met le focus sur la recherche.
Échap : quitte la recherche.

**Kind**: static method of [<code>app</code>](#module_app)  

| Param | Type |
| --- | --- |
| event | <code>KeyboardEvent</code> | 

<a name="module_app.onConfirmClick"></a>

### app.onConfirmClick(event) ⇒ <code>void</code>
Si l'élément cliqué (ou un de ses parents) porte data-confirm, affiche
une boîte de confirmation. Si l'utilisateur refuse, le clic est annulé :
un lien n'est pas suivi, et un bouton « submit » n'envoie pas son formulaire.

Exemple : `<button type="submit" data-confirm="Supprimer ?">`
Fonctionne sur n'importe quel élément, pas seulement un lien.

**Kind**: static method of [<code>app</code>](#module_app)  

| Param | Type |
| --- | --- |
| event | <code>MouseEvent</code> | 

<a name="module_app.setLoading"></a>

### app.setLoading(btn, loading) ⇒ <code>void</code>
Active ou désactive l'état « chargement » d'un bouton d'envoi.

Le contenu d'origine est sauvegardé dans un attribut data-* avant d'être
remplacé par « Loading… », puis restauré. Un <input> n'a pas de contenu HTML :
on modifie sa propriété « value » à la place.

**Kind**: static method of [<code>app</code>](#module_app)  

| Param | Type | Description |
| --- | --- | --- |
| btn | <code>HTMLButtonElement</code> \| <code>HTMLInputElement</code> | Bouton concerné |
| loading | <code>boolean</code> | Vrai pour passer en chargement, faux pour restaurer |

<a name="module_app.onSubmit"></a>

### app.onSubmit(event) ⇒ <code>void</code>
À l'envoi d'un formulaire, désactive le bouton pour éviter les doubles envois.

**Kind**: static method of [<code>app</code>](#module_app)  

| Param | Type |
| --- | --- |
| event | <code>SubmitEvent</code> | 

<a name="module_app.onPageShow"></a>

### app.onPageShow(event) ⇒ <code>void</code>
Bouton « Précédent » du navigateur : la page revient du cache (bfcache)
avec les boutons encore désactivés, on les réactive.

**Kind**: static method of [<code>app</code>](#module_app)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>PageTransitionEvent</code> | « persisted » vaut true si la page vient du cache |

