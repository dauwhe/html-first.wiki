In the beginning was the web. 

You didn't need much. Just some content, expressed in HTML. A server. A URL, so someone could find the content. And a browser, so someone else could read the content.

The browser provided a window to your content, and a few simple tools--bookmarks, a back button. But everything else was up to you. 

And people made a million things, things no one expected they could do. Did tim think that his document-sharing system at CERN would one day lead to the Space Jam website?

the web became words and pictures and programs; anything you could think of that could be expressed in HTML and CSS and JS. 

***

Before the beginning there were books. Books were words and pictures, and so naturally people put books on the web. But they were kind of ugly, and kind of hard to read. The web seemed really good at short things, where you read a paragraph or ten, a poem or a story or an article. But it felt harder to read the same thing for hours or days, when you need to remember your place or don't want to be distracted by a million other thing.


Around the time of "Space Jam" people were thinking about what electronic books might look like. Note that we called them 'ebooks' instead of 'web books' or something. ebooks were digital, but they also inherited the "thingness" of books—something you make, sell, buy, borrow, own. A website is a clump of web pages, loosely or tightly tangled both within itself and with other websites, a tangled web we weave together. A book is just a lump, or maybe a book is an island, discrete, bounded, bundled.

And so electronic books were a discrete bundle of digital files. XML was the thing back then, so the "bones" of the book were XML, describing how all the pieces fit together into a whole. The pieces were HTML, but that hardly mattered. The book wasn't part of the tangled world wide web, and you weren't expected to read it with a browser. There was no URL, and the server belonged to someone else.

Printed books give you those words and pictures, but you don't need anything else to read them. Human beings aren't digital natives, no matter what the marketers say, so we need tools to read digital content. Web pages had browsers, but these new ebooks had something different—the reading system. The reading system kept track of your books, remembered where you were, gave you a way to turn pages and make bookmarks. The reading system took responsibility for everything but the words and pictures. 

So we have two models—the tangled web, with browsers and URLs and links and everyone doing whatever they want, and ebooks, with discrete content, reading systems and little control over anything but the words and pictures themselves.

* * *

So here we are today, trying to make web publications, trying to reconcile islands and tangles, trying to make lumps from webs, or webs from lumps. No wonder it's hard.

* * *

So what are web publications for? Why are we standardizing them? No one expects every web site to be structured the same way. 

Macmillan's Rachel Comerford often asks the most important question: what problem are we trying to solve? As publishers and book people, what problem are we trying to solve with web publications?

I can identify lots of problems with EPUB that are worth solving:

 - lack of interoperability
 - can't reliably use JS, interactivity, forms
 - poor typography
 - only a subset of what you can do on web
 - no control over UI, or reading system UI can interfere with content
 - giant margins everywhere
 - reading system gets analytics, but publisher/author doesn't
 - IT DOESN'T JUST WORK
 - annoying to create or edit
 
These problems have two fundamental sources. First, EPUB reading systems are sometimes based on home-made or out of date rendering engines (cough, ADE, cough). Second, in order to provide acceptable reading experiences, they dramatically alter the book content to enable pagination, personalization, etc. 

(I think there are other reasons, which I forget at the moment)

 
But the Publishing Working Group is writing a spec that essentially takes a lot of descriptive information about a publication and puts it in a JSON file. This is almost exactly how EPUB works—a bunch of descriptive information about a publication put into an external file, the only difference being it's an XML file. This doesn't really address most of the problems listed above. So why are we doing this??

I can think of several possible reasons:

1. we expect browsers to natively implement all the features of reading systems, if only they had a spec to work from that didn't involve XML.

2. we expect someone to build browser extensions to implement the features of reading systems, and get people to use them

3. we want to standardize some sort of data model, so that lots of people will write scripts and frameworks that provide reading system functionality


But I think what people are actually thinking is this:

1. People will author web publications, and send them to someone else.


This is just recreating the ebook ecosystem with JSON instead of XML.

**The key point in all of the above is WE ARE NOT EXTENDING THE CAPABILITIES OF THE WEB.**

Nothing is stopping anyone from putting publications on the web. They're out there. I think some of them have a bad user experience, but they're out there. The publishing working group has been working very hard for a very long time without creating any new tools, any new features.

So what would extend the capabilities of the web?

1. remembering state/scroll position across devices. we see companies live and die because of sync. Why should that not be simple and built-in?

2. URLs to iframes. Nearly every attempt at putting publications online involves iframes. But you can't share a link to an iframe without a lot of complexity.

3. opt into reading mode/better personalization in browsers

4. SuperDOM... define a collection of document objects that can represent a publication, a site, an app; allows metadata for the collection, methods to navigate between members of the collection, etc.

5. Native pagination. Much of the pain in the EPUB world is caused by polyfilling pagination with CSS multicol. 

So why don't we solve real problems, instead of reserializing epub?