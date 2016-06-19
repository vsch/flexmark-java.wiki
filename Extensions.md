Extensions need to extend the parser, or the HTML renderer, or both. To use an extension,
the builder objects can be configured with a list of extensions. Because extensions are
optional, they live in separate artifacts, so additional dependencies need to be added as
well.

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

### Configuring Options

A generic options API was added to allow easy configuration of the parser, renderer and
extensions. It consists of `DataKey<T>` instances defined by various components. Each data
key defines the type of its value and a default value.

The values are accessed via the `DataHolder` and `MutableDataHolder` interfaces, with the
former being a read only container. Since the data key provides a unique identifier for the
data there is no collision for options.

To configure the parser or renderer, pass a data holder to the `builder()` method with the
desired options configured, including extensions.

```java
import javax.swing.text.html.parser.Parser;public class SomeClass {
    static final MutableDataHolder OPTIONS = new MutableDataSet()
            .set(Parser.REFERENCES_KEEP, KeepType.LAST)
            .set(HtmlRenderer.INDENT_SIZE, 2)
            .set(HtmlRenderer.PERCENT_ENCODE_URLS, true)
            .set(Parser.EXTENSIONS, Arrays.asList(TablesExtension.create()))
            ;
    
    static final Parser PARSER = Parser.builder(OPTIONS).build();
    static final HtmlRenderer RENDERER = HtmlRenderer.builder(OPTIONS).build();
}
```

In the code sample above, `ReferenceRepository.KEEP` defines the behavior of references when
duplicate references are defined in the source. In this case it is configured to keep the
last value, whereas the default behavior is to keep the first value.

The `HtmlRenderer.INDENT_SIZE` and `HtmlRenderer.PERCENT_ENCODE_URLS` define options to use
for rendering. Similarly, extension options can be added at the same time. Any options not
set will default to their respective defaults as defined by their data keys.

All markdown element reference types should be stored using a subclass of
`NodeRepository<T>` as is the case for references, abbreviations and footnotes. This
provides a consistent mechanism for overriding the default behavior of these references for
duplicates from keep first to keep last.

By convention, data keys are defined in the extension class and in the case of the core in
the `Parser` or `HtmlRenderer`.

Data keys are described in their respective extension classes and in `Parser` and
`HtmlRenderer`.

### Parser

Unified options handling added which are also used to selectively disable loading of core
parsers and processors.

`Parser.builder()` now implements `MutableDataHolder` so you can use `get`/`set` to
customize properties directly on it or pass it a DataHolder with predefined options.

| Class  | Static Field                      | Default Value    | Description                                                                                                                                          |
|--------|-----------------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Parser | ASTERISK_DELIMITER_PROCESSOR      | `true`           | enable asterisk delimiter inline processing.                                                                                                         |
| Parser | BLOCK_QUOTE_PARSER                | `true`           | enable parsing of block quotes                                                                                                                       |
| Parser | EXTENSIONS                        | empty list       | list of extension to use for builders. Can use this option instead of passing extensions to parser builder and renderer builder.                     |
| Parser | FENCED_CODE_BLOCK_PARSER          | `true`           | enable parsing of fenced code blocks                                                                                                                 |
| Parser | HEADERS_NO_ATX_SPACE              | `false`          | allow headers without a space between `#` and the header text if true                                                                                |
| Parser | HEADERS_NO_LEAD_SPACE             | `false`          | do not allow non-indent spaces before `#` for atx headers and text or `---` marker for setext, if true (pegdown and GFM), if false commonmark rules. |
| Parser | HEADING_PARSER                    | `true`           | enable parsing of headings                                                                                                                           |
| Parser | HTML_BLOCK_PARSER                 | `true`           | enable parsing of html blocks                                                                                                                        |
| Parser | INDENTED_CODE_BLOCK_PARSER        | `true`           | enable parsing of indented code block                                                                                                                |
| Parser | INLINE_RELAXED_EMPHASIS           | `false`          | Use less stringent emphasis delimiter matching rules if true (like pegdown and GFM), if false use commonmark rules                                   |
| Parser | LIST_BLOCK_PARSER                 | `true`           | enable parsing of lists                                                                                                                              |
| Parser | REFERENCE_PARAGRAPH_PRE_PROCESSOR | `true`           | enable parsing of reference definitions                                                                                                              |
| Parser | REFERENCES                        | new repository   | repository for document's reference definitions                                                                                                      |
| Parser | REFERENCES_KEEP                   | `KeepType.FIRST` | which duplicates to keep.                                                                                                                            |
| Parser | THEMATIC_BREAK_PARSER             | `true`           | enable parsing of thematic breaks                                                                                                                    |
| Parser | UNDERSCORE_DELIMITER_PROCESSOR    | `true`           | enable underscore delimiter inline processing.                                                                                                       |

### Renderer

Unified options handling added, existing configuration options were kept but now they modify
the corresponding unified option.

Renderer `Builder()` now has an `indentSize(int)` method to set size of indentation for
hierarchical tags. Same as setting `HtmlRenderer.INDENT_SIZE` data key in options.

| Class        | Static Field         | Default Value | Description                                                 |
|--------------|----------------------|---------------|-------------------------------------------------------------|
| HtmlRenderer | SOFT_BREAK           | `"\n"`        | string to use for rendering soft breaks                     |
| HtmlRenderer | ESCAPE_HTML          | `false`       | escape html found in the document                           |
| HtmlRenderer | PERCENT_ENCODE_URLS  | `false`       | percent encode urls                                         |
| HtmlRenderer | INDENT_SIZE          | `0`           | how many spaces to use for each indent level of nested tags |
| HtmlRenderer | SUPPRESS_HTML_BLOCKS | `false`       | suppress html output for html blocks                        |
| HtmlRenderer | SUPPRESS_INLINE_HTML | `false`       | suppress html output for inline html                        |

## Available Extensions

The following extensions are developed with this library, each in their own artifact.

Extension options are defined in their extension class.

### Autolink

Turns plain links such as URLs and email addresses into links (based on [autolink-java]).

:warning: current implementation has significant performance impact on large files.

Use class `AutolinkExtension` from artifact `flexmark-ext-autolink`.

### Abbreviations

Allows to create abbreviations which will be replaced in plain text into `<abbr></abbr>`
tags or optionally into `<a></a>` with titles for the abbreviation expansion.  

Use class `AbbreviationExtension` from artifact `flexmark-ext-abbreviation`.

The following options are available:

| Class                 | Static Field       | Default Value    | Description                                          |
|-----------------------|--------------------|------------------|------------------------------------------------------|
| AbbreviationExtension | ABBREVIATIONS      | new repository   | repository for document's abbreviation definitions   |
| AbbreviationExtension | ABBREVIATIONS_KEEP | `KeepType.FIRST` | which duplicates to keep.                            |
| AbbreviationExtension | USE_LINKS          | `false`          | use `<a>` instead of `<abb>` tags for rendering html |

### Emoji

Allows to create image link to emoji images from emoji shortcuts using
[Emoji-Cheat-Sheet.com]  

Use class `EmojiExtension` from artifact `flexmark-ext-emoji`.

The following options are available:

| Class          | Static Field    | Default Value | Description                                                                            |
|----------------|-----------------|---------------|----------------------------------------------------------------------------------------|
| EmojiExtension | ROOT_IMAGE_PATH | `"/img/"`     | root path for emoji image files. See <https://github.com/arvida/emoji-cheat-sheet.com> |

### Footnotes

Allows to create footnote references in the document with footnotes at the bottom of the
document with links from footnote references to footnotes and reverse.   

Converts:

Use class `FootnoteExtension` from artifact `flexmark-ext-footnotes`.

The following options are available:

| Class             | Static Field                 | Default Value        | Description                                                                                    |
|-------------------|------------------------------|----------------------|------------------------------------------------------------------------------------------------|
| FootnoteExtension | FOOTNOTES                    | new repository       | repository for document's footnote definitions                                                 |
| FootnoteExtension | FOOTNOTES_KEEP               | `KeepType.FIRST`     | which duplicates to keep.                                                                      |
| FootnoteExtension | FOOTNOTE_REF_PREFIX          | `""`                 | Prefix to use when rendering footnote reference.                                               |
| FootnoteExtension | FOOTNOTE_REF_SUFFIX          | `""`                 | Suffix to use when rendering footnote reference.                                               |
| FootnoteExtension | FOOTNOTE_BACK_REF_STRING     | `"&#8617;"`          | String to use for the link text on the footnote back link to text, default: &#8617;            |
| FootnoteExtension | FOOTNOTE_LINK_REF_CLASS      | `"footnote-ref"`     | String to use for the class attribute of the link used to render the footnote reference        |
| FootnoteExtension | FOOTNOTE_BACK_LINK_REF_CLASS | `"footnote-backref"` | String to use for the class attribute of the link used to render the link back to the footnote |

### Gfm-Strikethrough

Enables strikethrough of text by enclosing it in `~~`. For example, in `hey ~~you~~`, `you`
will be rendered as strikethrough text.

Use class `StrikethroughExtension` in artifact `flexmark-ext-gfm-strikethrough`.

### Gfm-TaskList

Enables bullet list items based task lists using: `[ ]`, `[x]` or `[X]`

Use class `TaskListExtension` in artifact `flexmark-ext-gfm-tasklist`.

The following options are available:

| Class             | Static Field         | Default Value                                                                                                                                                                                             | Description                                                                         |
|-------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| TaskListExtension | ITEM_DONE_MARKER     | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`checked="checked"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled">`<br>`</input>` | string to use for the item done marker html.                                        |
| TaskListExtension | ITEM_NOT_DONE_MARKER | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled">`<br>`</input>`                                          | string to use for the item not done marker html.                                    |
| TaskListExtension | ITEM_CLASS           | `"task-list-item"`                                                                                                                                                                                        | tight list item class attribute                                                     |
| TaskListExtension | LOOSE_ITEM_CLASS     | value of `ITEM_CLASS`                                                                                                                                                                                     | loose list item class attribute, if not set then will use value of tight item class |
| TaskListExtension | PARAGRAPH_CLASS      | `""`                                                                                                                                                                                                      | p tag class attribute, only applies to loose list items                             |

### Tables

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options
to handle column span syntax, ability to have more than one header row, disparate column
numbers between rows, etc.

Use class `TablesExtension` in artifact `flexmark-ext-gfm-tables`.

The following options are available:

| Class           | Static Field             | Default Value         | Description                                                                                                 |
|-----------------|--------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------|
| TablesExtension | MIN_HEADER_ROWS          | `0`                   | minimum number of header rows                                                                               |
| TablesExtension | MAX_HEADER_ROWS          | `Integer.MAX_INTEGER` | maximum number of header rows                                                                               |
| TablesExtension | HEADER_SEPARATOR_COLUMNS | `false`               | when true only tables whose header lines contain no more columns than the separator line will be recognized |
| TablesExtension | APPEND_MISSING_COLUMNS   | `false`               | whether table body columns should be at least the number or header columns                                  |
| TablesExtension | DISCARD_EXTRA_COLUMNS    | `false`               | whether to discard body columns that are beyond what is defined in the header                               |
| TablesExtension | COLUMN_SPANS             | `true`                | treat consecutive pipes at the end of a column as defining spanning column.                                 |

### WikiLinks

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options
to handle column span syntax, ability to have more than one header row, disparate column
numbers between rows, etc.

Use class `TablesExtension` in artifact `flexmark-ext-gfm-tables`.

The following options are available:

| Class             | Static Field        | Default Value | Description                                                                                                                                    |
|-------------------|---------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| WikiLinkExtension | LINK_FIRST_SYNTAX   | `false`       | When two part syntax is uses `[[first|second]]`, true if \the link part comes first, Creole syntax; or false when text comes first, GFM syntax |
| WikiLinkExtension | LINK_FILE_EXTENSION | `".md"`       | Extension to append to generated URL link                                                                                                      |

### YAML front matter

Adds support for metadata through a YAML front matter block. This extension only supports a
subset of YAML syntax. Here's an example of what's supported:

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
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.vladsch.flexmark%22
[Semantic Versioning]: http://semver.org/
[autolink-java]: https://github.com/robinst/autolink-java
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
