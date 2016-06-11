Extensions need to extend the parser, or the HTML renderer, or both. To use an extension, the
builder objects can be configured with a list of extensions. Because extensions are optional,
they live in separate artifacts, so additional dependencies need to be added as well.

<!--
Let's look at how to enable tables from GitHub Flavored Markdown. First, add an additional
dependency (see [Maven Central] for others):

```xml
<dependency>
    <groupId>com.atlassian.commonmark</groupId>
    <artifactId>commonmark-ext-gfm-tables</artifactId>
    <version>0.5.1</version>
</dependency>
```
-->

Configure the extension on the builders:

```java
import com.vladsch.flexmark.ext.gfm.tables.TablesExtension;

List<Extension> extensions = Arrays.asList(TablesExtension.create());
Parser parser = Parser.builder().extensions(extensions).build();
HtmlRenderer renderer = HtmlRenderer.builder().extensions(extensions).build();
```

To configure another extension in the above example, just add it to the list.

## Changes to Extension API

`PhasedNodeRenderer` and `BlockPreProcessor` interfaces were added with associated `Builder`
methods for extending the parser.

`PhasedNodeRenderer` allows an extension to generate HTML for various parts of the HTML
document. These phases are listed in the order of their occurrence during document rendering:

- `HEAD_TOP`
- `HEAD`
- `HEAD_CSS`
- `HEAD_SCRIPTS`
- `HEAD_BOTTOM`
- `BODY_TOP`
- `BODY`
- `BODY_BOTTOM`
- `BODY_LOAD_SCRIPTS`
- `BODY_SCRIPTS`

`BODY` phase is the standard HTML generated using the `NodeRenderer::render(Node node)` method.
It is called for every node in the document.

The other phases are only called on the `Document` root node and only for custom renderers that
implement the `PhasedNodeRenderer` interface. The `PhasedNodeRenderer::render(Node node,
RenderingPhase phase)`.

The extension can call `context.render(node)` and `context.renderChildren(node)` during any
rendering phase. The functions will process the node as they do during the `BODY` rendering
phase. The `FootnoteExtension` uses the `BODY_BOTTOM` phase to render the footnotes referenced
within the page. Similarly, Table of Contents extension can use the `BODY_TOP` phase to insert
the table of contents at the top of the document.

The `HEAD...` phases are not used by any extension but can be used to generate a full HTML
document, with style sheets and scripts.

`BlockPreProcessor` interface allows customization of pre-processing of block elements at the
time they are closed by the parser. This is done by the `ParagaraphParser` to extract leading
reference definition from the paragraph. Special handling of `ParagraphParser` block was removed
from the parser and instead a generic mechanism was added that not only allows any `BlockParser`
to perform similar functionality but to also allow adding custom pre-processors to handle
elements other than the built in references.

Document level, extensible properties were added to allow extensions to have document level
properties which are available during rendering. While parsing these are available from the
`ParserState`, `state` parameter and during post-processing and rendering from the `Document`
node reachable via `getDocument()` method of any `Node`.

`PropertyKey` defines the property, its type and default value instantiation. `PropertyHolder`
interface is used to access the stored properties. `NodeRepository` is an abstract class used to
create repositories like: references, footnotes and abbreviations.

Since the AST now represents the source of the document not the HTML to be rendered, the text
stored in the AST must be as it is in the source. This means that all un-escaping and resolving
of references has to be done during the rendering phase. For example a footnote reference to an
undefined footnote will be rendered as if it was a Text node, including any emphasis embedded in
the footnote id. If the footnote reference is defined it will render both as expected.

Another issue is disparate end of lines used in the source. This means that text which contains
end of lines must be normalized before it is rendered.

This extra processing is not much of an issue since the necessary member methods were added to
the `BasedSequence` class used to represent all text in the AST.  

### Parser

TBD

### Renderer

Renderer `Builder()` now has an `indentSize(int)` method to set size of indentation for
hierarchical tags.

All the `HtmlWriter` methods now return `this` so method chaining can be used. Additionally,
`tag()` and `indentedTag()` methods that take a `Runnable` will automatically close the tag, and
un-indent after the `run()` method is executed. This makes seeing the HTML hierarchy easier in
the rendered output and in the source:

Here is the before node renderer example:

```java
    @Override
    public void visit(BlockQuote node) {
        html.line();
        html.tag("blockquote", getAttrs(node));
        html.line();
        visitChildren(node);
        html.line();
        html.tag("/blockquote");
        html.line();
    }
```

And here is the after:

```java
    @Override
    public void visit(BlockQuote node) {
        html.withAttr().tagIndent("blockquote", () -> {
            visitChildren(node);
        });
    }
```

For increased stack use the added benefit is indenting child tags of the block quote, if
indentSize is set for the Renderer. Attributes are easier to handle since they only require a
`.withAttr()` call before the `tag()` method and automatically closing tag. The previous
behavior of using explicit attribute parameter is still preserved.

I find it is more convenient to validate:

```html
<p>This paragraph has a footnote<sup id="fnref-1"><a class="footnote-ref" href="#fn-1">1</a></sup>.</p>
<div class="footnotes">
  <hr />
  <ol>
    <li id="fn-1">
      <p>This is the body of the footnote.
      with continuation text. Inline <em>italic</em> and
      <strong>bold</strong>.</p>
      <p>Multiple paragraphs are supported as other
      markdown elements such as lists.</p>
      <ul>
        <li>item 1</li>
        <li>item 2</li>
      </ul>
      <a href="#fnref-1" class="footnote-backref">&#8617;</a>
    </li>
  </ol>
</div>
```

Rather than:

```html
<p>This paragraph has a footnote<sup id="fnref-1"><a class="footnote-ref" href="#fn-1">1</a></sup>.</p>
<div class="footnotes">
<hr />
<ol>
<li id="fn-1">
<p>This is the body of the footnote.
with continuation text. Inline <em>italic</em> and
<strong>bold</strong>.</p>
<p>Multiple paragraphs are supported as other
markdown elements such as lists.</p>
<ul>
<li>item 1</li>
<li>item 2</li>
</ul>
<a href="#fnref-1" class="footnote-backref">&#8617;</a>
</li>
</ol>
</div>
```

Or to correlate 

```markdown
> - item 1
> - item 2
>     1. item 1
>     2. item 2
```

```html
<blockquote>
  <ul>
    <li>item 1</li>
    <li>item 2
      <ol>
        <li>item 1</li>
        <li>item 2</li>
      </ol>
    </li>
  </ul>
</blockquote>
```

Some methods of HtmlWriter were changed to be more descriptive instead of passing boolean
arguments. New methods were added to allow accumulation of attributes without having to create a
hash map and then invoke `extendRenderingNodeAttributes()`:

- `tagVoid()` a void tag
- `tagVoidLine()` a void tag that should be by itself on a line, equivalent to
  `.line().tag().line()`
- `tagLine()` a non-void tag that should start on a new line and should have its closing tag the
  last one on the line.
- `tagIndent()` a tag that indents contained lines, takes a `Runnable` argument.
- `attr(String name, String value)` set an attribute for the next `.withAttr()` tag generation.
- `withAttr()` the next tag should take accumulated attributes as default and allow overrides by
  extensions.
- `withCondIndent()` will do an indent before an indenting child tag. Used by a tight list item,
  which does not normally do an indent, but if it contains other indenting tags then these
  should be indented. 

## Available Extensions

The following extensions are developed with this library, each in their own artifact.

### Autolink

Turns plain links such as URLs and email addresses into links (based on [autolink-java]).

Use class `AutolinkExtension` from artifact `flexmark-ext-autolink`.

### Abbreviations

Allows to create abbreviations which will be replaced in plain text into `<abbr></abbr>` tags or
optionally into `<a></a>` with titles for the abbreviation expansion.  

Use class `AbbreviationExtension` from artifact `flexmark-ext-abbreviation`.

### Emoji

Allows to create image link to emoji images from emoji shortcuts using [Emoji-Cheat-Sheet.com]  

Use class `EmojiExtension` from artifact `flexmark-ext-emoji`.

### Footnotes

Allows to create footnote references in the document with footnotes at the bottom of the
document with links from footnote references to footnotes and reverse.   

Converts:



Use class `FootnoteExtension` from artifact `flexmark-ext-footnotes`.

### Strikethrough

Enables strikethrough of text by enclosing it in `~~`. For example, in `hey ~~you~~`, `you` will
be rendered as strikethrough text.

Use class `StrikethroughExtension` in artifact `flexmark-ext-gfm-strikethrough`.

### Tables

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options to
handle column span syntax, ability to have more than one header row, disparate column numbers
between rows, etc.

Use class `TablesExtension` in artifact `flexmark-ext-gfm-tables`.

### YAML front matter

Adds support for metadata through a YAML front matter block. This extension only supports a
subset of YAML syntax. Here's an example of what's supported:

```


```

```markdown
    ---
    
    key: value list: - value 1 - value 2 literal: | this is literal value.
    
    literal values 2
    ---
    
    document starts here 
```


Use class `YamlFrontMatterExtension` in artifact `flexmark-ext-yaml-front-matter`. To fetch
metadata, use `YamlFrontMatterVisitor`.

[Emoji-Cheat-Sheet.com]: http://www.emoji-cheat-sheet.com/
[CommonMark]: http://commonmark.org/
[Markdown]: https://daringfireball.net/projects/markdown/
[commonmark.js]: https://github.com/jgm/commonmark.js
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.atlassian.commonmark%22
[Semantic Versioning]: http://semver.org/
[autolink-java]: https://github.com/robinst/autolink-java
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
