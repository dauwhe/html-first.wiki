## Requirements for a Web Publication (from the spec)

A web publication must have

1. A URL (the "address" defined in the infoset) which resolves to…
2.  an HTML page (the "entry page") which contains…
3. a link to the…
4. manifest (a serialization of the infoset), which contains 
default reading order, resource list, and reading progression.

## Example from Hadrien

### URL

https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/

### Entry Page 

server returns https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/title.html:

```html
…
<link href="manifest.json" rel="manifest" type="application/webpub+json">
…
<main>
    <div style="text-align:center;">
        <img src="images/cover.jpg" width="300">
        <div>
           <a href="html/title.html">Read now</a>
        </div>
        <div>
           <a href="https://hadriengardeur.github.io/webpub-manifest/examples/viewer/">Read with publication viewer</a>
        </div>
    </div>
  </main>
```

### Manifest

```json
{
  "@context": "http://readium.org/webpub/default.jsonld",

  "metadata": {
    "@type": "http://schema.org/Book",
    "title": "Moby-Dick",
    "author": "Herman Melville",
    "identifier": "https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/",
    "language": "en",
    "modified": "2018-02-10T17:00:00Z"
  },

  "links": [
    {"rel": "cover", "href": "images/cover.jpg", "type": "image/jpeg", "height": 1253, "width": 797}, 
    {"rel": "self", "href": "http://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/manifest.json", "type": "application/webpub+json"}
  ],

  "spine": [
    {"href": "html/title.html", "type": "text/html", "title": "Title Page"},
    {"href": "html/copyright.html", "type": "text/html", "title": "Copyright"},
    {"href": "html/introduction.html", "type": "text/html", "title": "Etymology"},
    {"href": "html/epigraph.html", "type": "text/html", "title": "Extracts"}, 
    {"href": "html/c001.html", "type": "text/html", "title": "Chapter 1 - Loomings"}, 
    {"href": "html/c002.html", "type": "text/html", "title": "Chapter 2 - The Carpet-Bad"}, 
    {"href": "html/c003.html", "type": "text/html", "title": "Chapter 3 - The Spouter-Inn"}, 
    {"href": "html/c004.html", "type": "text/html", "title": "Chapter 4 - The Counterpane"}, 
    {"href": "html/c005.html", "type": "text/html", "title": "Chapter 5 - Breakfast"}, 
    {"href": "html/c006.html", "type": "text/html", "title": "Chapter 6 - The Street"}
  ],

  "resources": [
    {"href": "html/toc.html", "rel": "contents", "type": "text/html", "title": "Table of Contents"}, 
    {"href": "css/mobydick.css", "type": "text/css"},
    {"href": "fonts/STIXGeneral.otf", "type": "application/vnd.ms-opentype"},
    {"href": "fonts/STIXGeneralBol.otf", "type": "application/vnd.ms-opentype"},
    {"href": "fonts/STIXGeneralBolIta.otf", "type": "application/vnd.ms-opentype"},
    {"href": "fonts/STIXGeneralItalic.otf", "type": "application/vnd.ms-opentype"}
  ]
}
```

### Reading Flow

The entry page contains two links, for two different types of reading experiences

#### Web Model

One allows reading the publication in a linear fashion by clicking previous/next links, which are part of the content of the publication (see `nav class=publication` below). The first link is https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/html/title.html:

```html
 <main>
    <div class="galley-rw"><div class="frontmatter-rw BookTitlePage-rw">
      <div class="title-block-rw">
        <h1>Moby-Dick</h1>
        <p class="title-other-rw">or</p>
        <p class="title-sub-rw">The Whale</p>
        <p class="title-author-rw">Herman Melville</p></div>
      </div>
    </div>
  </main>
  <nav class="publication">
    <a href="toc.html">Table of Contents</a>
    <span class="right"><a href="copyright.html">Copyright Page -></a></span>
    <div class="display-mode-test" style="display:none">This is only displayed in standalone mode.</div>
  </nav>
```

This model offers few affordances, only allowing navigation to the next chapter by clicking a link that's part of the publication itself.

#### Viewer Model

The other link opens the WP in a "viewer" web application. It launches the URL https://hadriengardeur.github.io/webpub-manifest/examples/viewer/?manifest=true&href=https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/manifest.json&document=https://hadriengardeur.github.io/webpub-manifest/examples/MobyDick/html/title.html

Which creates a new "reader" page https://hadriengardeur.github.io/webpub-manifest/examples/viewer/:

```html
<body style="margin: 0;">
  <nav class="publication">
    <div class="controls" style="display: flex; position: fixed; top: 0px; right: 0px; width: 100%; background-color: rgb(221, 221, 221); height: 2em;">
      <p id="links" style="flex: 1 1 0%; text-align: center; margin: 0px; padding: 2px">
        <a rel="start">Start</a>
      </p>
      <p style="flex: 1 1 0%; text-align: center; margin: 0px; padding: 2px">
        <a rel="prev">&lt; Previous</a>&nbsp;&nbsp;<a rel="next">Next &gt;</a>
      </p>
    </div>
  </nav>
  <main>
    <iframe style="border:0; width:100%; overflow: hidden;"></iframe> 
  </main>
  <script src="../../polyfills/fetch.js"></script>
  <script src="../../polyfills/urlsearchparams.js"></script>
  <script src="viewer.js" async></script>
</body>
```

…which then loads the publication in the iframe.

This model offers more affordances, including access to the TOC from anywhere. 

## Analysis

1. Both structural information and metadata are encoded in JSON, and available via a link from the entry page.
2. The viewing app is separate from the publication, and displays publication resources in iframes.
3. The URL of the publication is distinct from the URL of the publication in the context of the viewing app.