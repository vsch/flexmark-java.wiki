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


    ---
    
    key: value list: - value 1 - value 2 literal: | this is literal value.
    
    literal values 2
    ---
    
    document starts here 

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
