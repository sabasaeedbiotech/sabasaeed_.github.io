---
title: "Editing Guide"
hidden: true
---

<style>
/* make sure inline code blocks (including `...`) don't break across lines -- only affects inline code on this page */
:not(pre) > code {
  white-space: nowrap;   /* don't wrap */
  overflow-wrap: normal;
  word-break: normal;
  hyphens: none;
  line-height: inherit;  /* match surrounding text */
  vertical-align: baseline;
}
</style>

<div style="text-align:center;">
{{% button color="blue"                      href="https://gohugo.io/quick-reference/emojis/#table-of-contents"       %}}:rofl: emojis{{% /button %}}
{{% button color="red"     icon="icons"      href="https://fontawesome.com/search?ic=free-collection"                 %}}icons{{% /button %}}
{{% button color="green"   icon="list-check" href="https://markdownguide.offshoot.io/cheat-sheet/"                    %}}cheat sheet{{% /button %}}
{{% button color="#888cc4"                   href="https://mcshelby.github.io/hugo-theme-relearn/authoring/markdown/" %}}:book: full guide{{% /button %}}
{{% button color="orange"  icon="book-atlas" href="https://mcshelby.github.io/hugo-theme-relearn/shortcodes/"         %}}shortcodes{{% /button %}}
{{% button color="magenta"                   href="https://mcshelby.github.io/hugo-theme-relearn/shortcodes/mermaid/" %}}:mermaid: mermaid{{% /button %}}
<!-- alternate mermaid icons: diagram-project, sitemap -->
</div>


## Markdown
In your <tt>_index.md</tt> files you mainly write "Markdown", which is an easy way to add simple formatting to a document just by typing.  If you just write text it will get displayed as text (without any special formatting).  By adding simple punctuation you can mark portions of text as **bold**, *italic*, ==highlighted==, `quoted`, lists, headings of a half dozen levels, inlined images, [web links](https://www.htgaa.org/), and more.
* You can copy-paste into your markdown any emoji (`😁`) or type its name (`:grin:` ) from the [official ==emoji== list](https://gohugo.io/quick-reference/emojis/#table-of-contents)
* [Icons](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/icon/) can be included via <code>{{%/* icon <i>&lt;icon-name&gt;</i> */%}}</code> using <tt><i>&lt;icon-name&gt;</i></tt>s which you can [search](https://fontawesome.com/search?ic=free-collection) for in the [official ==icon== directory](https://fontawesome.com/search?ic=free-collection) (be sure the "Free" box on the right, below the search bar, is selected).  If the "Web Awesome" code has a <tt>family</tt> name listed (e.g. if you click the "Web Awesome" tab for [this icon](https://fontawesome.com/icons/google?f=brands&s=solid) you see the family name is <tt>brands</tt>), enter that after the icon name, e.g. `{{%/* icon google brands */%}}`. 
* See a [basic markdown ==cheat sheet==](https://markdownguide.offshoot.io/cheat-sheet/)
* Or refer to a [more complete ==markdown guide==](https://mcshelby.github.io/hugo-theme-relearn/authoring/markdown/) with many more advanced features (navigate using the Table of Contents by clicking the {{% icon list-alt %}} icon at top on the left side)


## Tools
The markdown you write is processed using the [Hugo Relearn Theme](https://mcshelby.github.io/hugo-theme-relearn/).[^hugo]  For advanced layout of your pages you can use their many ["shortcodes"](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/) -- a few to call out are:
* For layout & formatting, use [cards](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/cards/) and [notices](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/notice/); also [buttons](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/button/) can provide colorful links.
* For organization, you can group related pages into directories and use [children](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/children/) to automatically display titles & optional descriptions of all pages below in various formats.  We also provide a custom version of it, `{{%/* childrenof path="/projects" ... */%}}` which takes all the same parameters as `children` but only lists children which are underneath your specified `path`.
* To guide the reader's focus, use [expand/collapse](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/expand/) and [tabs](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/tabs/).
* You might have occasion to write [chemical formulae](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/math/index.html#chemical-formulae) (part of the [math](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/math/) package)
  * Tip: if you use chemical formulae or other math expressions on a page, put this: <code>{{%/*math*/%}}{{%/*/math*/%}}</code>
    somewhere in that page so that the system will automatically load the math package (otherwise you have to
    [load it yourself](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/math/#force-loading-of-the-mathjax-library)
    on that page (put the "yaml" version in the page's front matter).
* [mermaid](https://mcshelby.github.io/hugo-theme-relearn/shortcodes/mermaid/) makes it easy to create all sorts of diagrams. (Very detailed documentation is also in the [official docs](https://docs.mermaidchart.com/mermaid-oss/syntax/flowchart.html) -- find your desired diagram type in the left nav bar)
{{% expand "Mermaid diagram inside too small a box?  Expand this." %}}
If the diagram the box is in is too small, here is a markdown snippet to make it larger (put your diagram inside the mermaid section, and pick your own scale factor):
````
<div style="text-align:center; scale: 200%;"><!-- next line must be blank! -->

```mermaid {zoom="true"}
graph LR
a-->b-->c
```
</div>
````
Be aware that Hugo only leaves room for the original size, so you might need to arrange for enough blank space around your diagram if you don't want the diagram spilling over onto other content.
{{% /expand %}}

For even more advanced customization you can define your own shortcodes, define your own formatting, and more!


## New pages
Typically you'll want to have a new directory for each new page, and put the markdown you write for that page in `_index.md` in that directory.  The `_index.md` files should all start with a simple header which looks something like this simple one:
```
---
title: 'Title for This Page'
---
```
Hugo calls this "front matter" and on lines between the `---` markers it can contain other customizations including:
* `type: chapter` for an intermediate page which groups others (like Homework or Weeks), `type: home` for your top-level homepage
* `weight: 100` if you want to set the ordering of this page relative to its peer pages (sorted by the values each page has) in a `{{%/* children sort="weight" */%}}` list (ditto `childrenof` list, see above)
* `description: "Brief blurb about the page"` will display that description attached to the page title in `{{%/* children description="true" */%}}` (and `childrenof`)

Be aware that the front matter section is picky about formatting and only allows a few settings to be made; and anything it doesn't like in front matter in any page will break the build of all your pages until it's fixed!  And don't forget the `---` lines starting & ending the front matter.


## Images
You can upload images for a page to use into its directory and include them inside a page by filename: `![Accessibility text](my-image.webp)`.  Make sure there are no spaces in your image filenames (rename the image file ***before uploading*** to remove any spaces; if you've uploaded already with spaces, delete the file from this system, rename your local copy, and upload again).  Image formats supported are (grouped in rough order of preference, #1 the most preferred, but all will work):
1) `.webp`
2) `.jpeg`/`.jpg` for photos; <br> `.png` for graphics and screenshots; <br> native (not converted) `.svg` for digital drawings
3) `.gif`, `.tif`/`.tiff`, `.bmp`

> [!tip]
> If your images are large (more than 1600 pixels wide) they might be slow to upload and display, with no benefit &mdash; even
> 1600-wide images will already be downsized by a browser viewing your webpages.  You might consider resizing any large images
> to be only 1600 pixels wide (with height automatic or whatever is needed to preserve the original image's aspect ratio)
> and they will upload, load, and display faster.  (While you're at it, convert them to `.webp` for an even faster experience!)

You can even use images you have uploaded to other directories: `![](labs/labimage.jpg)` (for an image in the `labs` directory one level "down"(=contained within the current directory)) or `![](../imagefilename.png)` (for an image in the directory one level "up").

If a page is in a `{{%/* children type="card" */%}}` (or `childrenof`) card listing, add an image in the child's directory with the the word `feature` anywhere in its filename and the card for that child will display the featured image.


## Tips
#### Good Practices
* Get content in first – just type text! – then add markdown for formatting later.
* Add/change a bit at a time; save ("Commit") often and view the results right away.
* Only make changes to one file at a time (don't have multiple tabs open trying to edit simultaneously).
* Browse & copy markdown/layout tricks freely from anyone &mdash; *BUT NOT CONTENT!*
* Need some markdown tips?  See the [HTGAA Editing Guide](/editing-guide/), which also links to a
  [Markdown Cheat Sheet](https://markdownguide.offshoot.io/cheat-sheet/) and
  [Full (Markdown) Guide](https://mcshelby.github.io/hugo-theme-relearn/authoring/markdown/)
  This is linked from every one of your generated pages: "Resources" (lower left) &rightarrow; "Editing Guide"
* ASK FOR HELP!  in the [Editing/Publishing category on forum.htgaa.org](https://forum.htgaa.org/c/general/editing-publishing/26).
  Don't spend days fighting a problem someone can help solve in minutes!

#### Common Symptoms & Solutions
* **Not seeing the change you expected?**  Wait 5 secs, reload; then check the Build Failure log.
* Build is all-or-nothing – a breaking mistake on one page will prevent **all your** pages from being built/redeployed!
* **Unexpected line break?**  Check for &ge;2 trailing spaces on end of previous line.
* **Icon not displaying?**  Be sure it's from their Free collection, not any of the Pro (paid) collections.  Does it need a
  [second "family" name](https://2026a.htgaa.org/2026a/course-pages/editing-guide/#markdown)?
* **Mysterious ![icon](../chrome-broken-image-icon.png?classes=inline&height=1lh "Chrome's icon for a broken image") or
  ![icon](../safari-broken-image-icon.png?classes=inline&height=1lh "Safari's icon for a broken image")?**  You have an image link
  `![]()` with an incorrect filename or path.  <!-- images in same dir as this file need ../ since it expects we're in a bundle -->
* On a markdown page in [edit.htgaa.org](https://edit.htgaa.org/) is the **pencil icon not clickable** to edit / does it say
  **"You must fork this repository to make or propose changes to this file"**?  You're not logged in (or you're trying to edit
  someone else's pages).
* Stuck puzzling over how to format something using markdown?  AIs (LLMs) are actually pretty good at markdown;
  tell them you're using "hugo-theme-relearn" for targeted advice on formatting *BUT NOT CONTENT!*

<!-------------------------------------------------------------------------------------------------------------------------------->

[^hugo]: Specifically, your markdown is processed by [Hugo](https://gohugo.io/), a leading *"static site generator"*, using the [Relearn](https://mcshelby.github.io/hugo-theme-relearn/) theme.
