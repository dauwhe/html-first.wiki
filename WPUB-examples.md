## 1. Minimal WPUB based on today's spec

### Entry page

```html
<!DOCTYPE html>
<html>
  <head>
    <title>.</title>
    <link href=manifest.json rel=publication>
  </head>
  <body>
    <p>Call me Ishmael.
</html>
```

### manifest.json

```json
{
  "address": "www.example.com/minimal/",
  "reading-order": [
    "index.html"
  ],
  "reading-progression": "ltr",
  "resources": [
    "index.html", "manifest.json"
  ]
}

```

### Analysis

 * Not a realistic example :)

## 2. Entry page that contains only link to manifest

```html
<!DOCTYPE html>
<html>
  <head>
    <title></title>
    <link href="manifest.json" rel="publication">
    <script src="wpub-viewer.js">
  </head>
  <body></body> <!--content comes from script-->
</html>

```

### Analysis

 * scripting required to display content; no fallback. 
 * need to fetch() manifest before doing anything
 * publication metadata expressed in linked file is not available to search engines without additional scripting

## 3. Entry page contains `nav`

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Moby-Dick</title>
    <link rel="publication" src="manifest.json"> <!-- manifest could contain reading order -->
  </head>
  <body>
    <nav role="doc-toc">
      <ol>
        <li><a href="c001.html">Loomings</a></li>
        <li><a href="c002.html">The Spouter-Inn</a></li>
      </ol>
    </nav>
  </body>
</html>

```

### Analysis

* Good fallback--with no script, all publication primary resources can be accessed with browser
* nav could serve as serialization of infoset's required reading order, but we could decide otherwise
* fetch() still required to access publication metadata
* publication metadata not accessible to search engines without additional scripting


## 4. Embedded manifest + `nav` (showing extended metadata)

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Moby-Dick</title>
    <script type="application/ld+json">
      {
	"@context": "http://schema.org",
	"@type": "Book",
	"address": "https://www.example.com/moby-dick/",
	"reading-progression": "ltr",
	"resources": [
		"index.html", "c001.html", "c002.html", "style.css"
	],
	"accessibilityAPI": "ARIA",
	"accessibilityControl": [
		"fullKeyboardControl",
		"fullMouseControl"
	],
	"accessibilityFeature": [
		"largePrint/CSSEnabled",
		"highContrast/CSSEnabled",
		"resizeText/CSSEnabled"
	],
	"accessibilityHazard": [
		"noFlashing",
		"noMotionSimulation",
		"noSound"
	],
	"aggregateRating": {
		"@type": "AggregateRating",
		"reviewCount": "0"
	},
	"bookFormat": "EBook/wpub",
	"copyrightHolder": {
		"@type": "Organization",
		"name": "Harper & Row"
	},
	"author": "Herman Melville",
	"datePublished": "1851-10-19",
	"image": "moby-dick-book-cover.jpg",
	"offers": {
		"@type": "Offer",
		"availability": "https://example.com/BuyMe?isbn=9780316123456",
		"price": "6.99",
		"priceCurrency": "USD"
	},
	"copyrightYear": "1851",
	"description": "Project Gutenberg edition of Moby-Dick",
	"genre": "Literary Fiction",
	"inLanguage": "en-US",
	"isFamilyFriendly": "true",
	"isbn": "9780316123456",
	"name": "Moby-Dick",
	"numberOfPages": "000",
	"publisher": {
		"@type": "Organization",
		"name": "Harper & Row"
	}
}
   </script>
  </head>
  <body>
    <nav role="doc-toc">
      <ol>
        <li><a href="c001.html">Loomings</a></li>
        <li><a href="c002.html">The Spouter-Inn</a></li>
      </ol>
    </nav>
  </body>
</html>

```

### Analysis

 * No external files needed to process publication structure (in `nav`) or metadata (in `script`)
 * Good fallback as before
 * publication metadata readable by search engines even without script

## 5. Journal article (single-file publication)

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Whale Classification in Moby-Dick</title>
    <script type="application/json">
      {
       "address": "www.example.com/Journal/2018/05/classification/",
       "reading-progression": "ltr",
       "resources": [
       "index.html", "style.css"
         ]
      }
   </script>
  </head>
  <body>
    <article>
     <p>Entire content of publication, such as a journal article</p>
     …
   </article>
  </body>
</html>
```

### Analysis

 * reading order redundant for single-file publication.
 * everything contained in a single resource


## Journal Issue (containing journal articles)

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Journal of Applied Cetology, May 2018</title>
    <script type="application/json">
      {
       "address": "www.example.com/Journal/2018/05/",
       "reading-progression": "ltr",
       "resources": [
       "classification/index.html",  "fin/index.html"
         ]
      }
   </script>
  </head>
  <body>
    <nav role="doc-toc">
      <ol>
        <li><a href="classification/index.html">Whale Classification in Moby-Dick</a></li>
        <li><a href="fin/index.html">The Semiotics of Fins</a></li>
      </ol>
    </nav>
  </body>
</html>
```
### Analysis
 * nested!
