## 1. Minimal WPUB based on today's spec

### Folder structure:
```
minimal
  index.html
  manifest.json
```

### Content of index.html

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

### Content of manifest.json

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

## 2. Entry Page has nothing to do with publication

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