### In the beginning was the web. 

In the beginning was the web. 

You didn't need much. Some content, expressed in HTML. A server. A URL, so someone could find the content. And a browser, so someone else could read the content.

The browser provided a window to your content, and a few simple tools, like bookmarks and a back button. But everything else was up to you.

And people made a million things, things no one expected. Could Tim Berners-Lee have imagined that his document-sharing system at CERN would one day lead to the [Space Jam](https://www.warnerbros.com/archive/spacejam/movie/jam.html) website?

The web became words and pictures and programs; anything you could think of that could be expressed in HTML, CSS, and JS. 

### Books

Before the beginning there were books. Books were words and pictures, and so naturally people put books on the web. But they were often ugly, and often hard to read. The web seemed really good for small bits of content, where you read a paragraph or five, a poem or a story or an article. But it felt harder to read the same thing for hours or days, when you need to remember your place or don't want to be distracted by a million other thing.

Around the time of “Space Jam” people were thinking about what electronic books might look like. Note that they were called 'ebooks' instead of 'web books' or something. Ebooks were digital, but they also inherited the “thingness” of books—something you make, sell, buy, borrow, own. A website is a clump of web pages, loosely or tightly tangled both within itself and with other websites. A book is just a blob, a lump, an island—discrete, bounded, bundled.

Electronic books are a discrete bundle of digital files. XML was the thing back then, so the bundling was done with XML, describing how all the pieces fit together into a whole. The pieces are HTML, but that hardly mattered. The HTML isn’t part of that tangled world wide web, and you are’'t expected to read it with a browser. There is no URL, and the server belongs to someone else.

### Interfaces

Printed books are also made of words and pictures, but you don't need anything else to read them. A print book is content and user interface all at once. Human beings aren't digital natives, no matter what the marketers say, and so need tools to read digital content. Web pages had browsers, but these new ebooks had something different, something more—the reading system. The reading system kept track of your books, remembered where you were, gave you a way to turn pages and make bookmarks. The reading system took responsibility for everything but the words and pictures. 

So we have two models—the tangled web, with browsers and URLs and links and everyone doing whatever they want, and ebooks, with a blob of content, reading systems and little control over anything but the words and pictures themselves.

### Publishing @ W3C

Publishing at W3C was formed with the goal of making publications “first-class citizens” of the web. The Publishing Working Group (PWG) is trying to design and specify “web publications” (WP), and therefore attempting to reconcile these two models, the web and the blob. 

But wait—aren’t there already publications on the web? Absolutely. People have been putting publications on the web since the beginning. So why do we need this new spec? Macmillan's Rachel Comerford often asks an important question: what problem are we trying to solve? As publishers and book people, what problems are we trying to solve with web publications? The consensus answer is that the problem is reading systems—everyone wants web publications without reading systems. 

### Browsers and Reading Systems

But the spec the PWG is actually writing is designed for reading systems. The WP spec essentially takes a lot of descriptive and structural information about a publication and puts it in a JSON file. This is almost exactly how EPUB works: a bunch of descriptive and structural information about a publication put into an external file, the only difference being it’s an XML file. But who will interpret that JSON file, who will provide the user interface? 

*Who will provide the user interface?* That’s the key question. We forget how much browsers provide a user interface for web sites, with bookmarks, back buttons, the URL bar, etc. Beyond that, the content creator decides how you interact with a web site. They are responsible for navigation, search, and everything else. 

With EPUB, the reading system provides the user interface. EPUB authors create an HTML `nav` file, which is processed by the reading system and displayed to the end user in a different form. EPUB reading systems provide interfaces for moving forwards and backwards through publications. 

The PWG hopes that browsers will decide to implement most of the features of EPUB reading systems natively, with a model that looks almost exactly like EPUB. But I don't know how likely that is. Two browser vendors already support EPUB as-is.  Apple makes a standalone EPUB reading system, and Microsoft Edge supports EPUB directly. Multiple browser vendors have warned against a monolithic spec, suggesting that propose small extensions to the web platform itself in ways that might be beneficial for publications as websites. No browser vendors are actively participiating in the PWG. 

Do we even want browsers to define the UI for web publications? This seems like a step in the wrong direction, a step towards less diversity, less experimentation, less choice. Why do publishers want to abdicate this responsibility? Why do they want to avoid tailoring the reading experience for the content?

We want to be part of the web, but we are not acting like it. The web provides tools to build things, not the finished product. We are ignoring the [Extensible Web Manifesto](https://extensiblewebmanifesto.org). We are trying to standardize high-level features, rather than building low-level capabilities. We are trying to do [early-stage design](https://infrequently.org/2018/06/effective-standards-work-part-1-the-lay-of-the-land/) in a Working Group. We are not paving the cowpaths—we haven't even agreed on whether to buy some cows. 


But that's not the worst thing. The worst thing is that **none of this extends the capabilities of the web**. Literally nothing we've talked about in PWG can't be done today with scripting. Nothing is stopping us from making all the web publications we want. 

***

### What should be done?

First, we should stop work on WP. It's too soon to write a web publications spec. The working group has never had a shared vision or enthusiastic consensus. We don't need working drafts, we need incubation and experimentation. We need to look at what's out there, try stuff, see what works. Rewriting EPUB does not help bring the web to its full potential.

Second, we should decouple EPUB 4 from Web Publications. There is a natural path to evolve EPUB 4 towards the web—eliminating unimplemented features, moving towards the HTML serialization of HTML5, etc. That work can happen in parallel with WP.

Finally, we should work on things which actually would truly extend the capabilities of the web. Here are just a few things that would make it much easier to make your own web publications. 

1. Remembering state/scroll position across devices. Companies live and die because of sync. Why should that not be simple and built-in?

2. Browsers should provide better options to personalize web content. Most browsers have reading modes, which often provide controls for font and font size. Could web pages opt-in to reading mode? The concept of user stylesheets addressed an actual need, but in a way that was far too complex for almost any user. 

3. Native pagination. Much of the pain in the EPUB world is caused by polyfilling pagination with CSS multicol. Much work has been done in the CSS Working Group to properly specify pagination, but interest from browsers has been limited so far. 

4. The SuperDOM: define a collection of document objects that can represent a multi-file publication, a site, an app; which allows metadata for the collection, methods to navigate between members of the collection, etc. This is useful far beyond publications. 

5. URLs to iframes. Nearly every attempt at putting multi-file publications online involves iframes. But it’s impossible to share a link to an iframe without a lot of complexity.


Instead of writing EPUB in JSON, and fundamentally changing nothing, let's make a better web for all, and then use it for our publications. 