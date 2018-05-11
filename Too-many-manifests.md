### index.html

```html

<link rel="publication" href="manifestA.json">

```

### manifestA.json

```json
{
  "address": "www.example.com/manifests/",
  "reading-order": [
    "index.html", "foo.html", "scylla.html", "charybdis.html"
  ],
  "reading-progression": "ltr",
  "resources": [
    "index.html", "foo.html", "scylla.html", "charybdis.html"
  ]
}

```

### foo.html

```html

<link rel="publication" href="manifestB.json">
```
### manifestB.json

```json
{
  "address": "www.example.com/manifests/",
  "reading-order": [
    "index.html", "foo.html", "charybdis.html", "scylla.html",
  ],
  "reading-progression": "ltr",
  "resources": [
    "index.html", "foo.html", "scylla.html", "charybdis.html"
  ]
}

```

## Question:

The user navigates from `index.html` to the next resource in the publication, `foo.html `.

But if the user again navigates to the next resource in the publication, do they end up at `scylla.html` (according to the original manifest on the landing page) or at `charybdis.html ` (according to the manifest of `foo.html`, the current page)?

Is this an authoring error? If so, how would you know?
