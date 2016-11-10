[TOC]: #

### Table of Contents
- [Configuring Options](#configuring-options)
- [Parser](#parser)
- [Renderer](#renderer)
- [Available Extensions](#available-extensions)
    - [Abbreviation](#abbreviation)
    - [AnchorLink](#anchorlink)
    - [Aside](#aside)
    - [Autolink](#autolink)
    - [Emoji](#emoji)
    - [Footnotes](#footnotes)
    - [Gfm-Strikethrough](#gfm-strikethrough)
    - [Gfm-TaskList](#gfm-tasklist)
    - [Jira-Converter](#jira-converter)
    - [Spec Example](#spec-example)
    - [Tables](#tables)
    - [Table of Contents](#table-of-contents)
    - [WikiLinks](#wikilinks)
    - [YAML front matter](#yaml-front-matter)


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

class SomeClass {
    List<Extension> extensions = Arrays.asList(TablesExtension.create());
    Parser parser = Parser.builder().extensions(extensions).build();
    HtmlRenderer renderer = HtmlRenderer.builder().extensions(extensions).build();
}
```

To configure another extension in the above example, just add it to the list.

### Configuring Options

A generic options API was added to allow easy configuration of the parser, renderer and
extensions. It consists of `DataKey<T>` instances defined by various components. Each data key
defines the type of its value and a default value.

The values are accessed via the `DataHolder` and `MutableDataHolder` interfaces, with the former
being a read only container. Since the data key provides a unique identifier for the data there
is no collision for options.

To configure the parser or renderer, pass a data holder to the `builder()` method with the
desired options configured, including extensions.

```java
import javax.swing.text.html.parser.Parser;

public class SomeClass {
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

In the code sample above, `Parser.REFERENCES_KEEP` defines the behavior of references when
duplicate references are defined in the source. In this case it is configured to keep the last
value, whereas the default behavior is to keep the first value.

The `HtmlRenderer.INDENT_SIZE` and `HtmlRenderer.PERCENT_ENCODE_URLS` define options to use for
rendering. Similarly, extension options can be added at the same time. Any options not set will
default to their respective defaults as defined by their data keys.

All markdown element reference types should be stored using a subclass of `NodeRepository<T>` as
is the case for references, abbreviations and footnotes. This provides a consistent mechanism
for overriding the default behavior of these references for duplicates from keep first to keep
last.

By convention, data keys are defined in the extension class and in the case of the core in the
`Parser` or `HtmlRenderer`.

Data keys are described in their respective extension classes and in `Parser` and
`HtmlRenderer`.

### Parser

Unified options handling added which are also used to selectively disable loading of core
parsers and processors.

`Parser.builder()` now implements `MutableDataHolder` so you can use `get`/`set` to customize
properties directly on it or pass it a DataHolder with predefined options.

Defined in `Parser` class:

| Static Field                                                | Default Value    | Description                                                                                                                                                                                                                                                                                  |
|-------------------------------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ASTERISK_DELIMITER_PROCESSOR                                | `true`           | enable asterisk delimiter inline processing.                                                                                                                                                                                                                                                 |
| BLOCK_QUOTE_IGNORE_BLANK_LINE                               | `false`          | block quotes will include blank lines between block quotes and treat them as if the blank lines are also preceded by the block quote marker                                                                                                                                                  |
| BLOCK_QUOTE_PARSER                                          | `true`           | enable parsing of block quotes                                                                                                                                                                                                                                                               |
| BLOCK_QUOTE_TO_BLANK_LINE                                   | `false`          | block quotes extend to blank line when true. Enables more customary block quote parsing than commonmark strict standard                                                                                                                                                                      |
| EXTENSIONS                                                  | empty list       | list of extension to use for builders. Can use this option instead of passing extensions to parser builder and renderer builder.                                                                                                                                                             |
| FENCED_CODE_BLOCK_PARSER                                    | `true`           | enable parsing of fenced code blocks                                                                                                                                                                                                                                                         |
| HARD_LINE_BREAK_LIMIT                                       | `false`          | only treat the last 2 spaces of a hard line break in the HardLineBreak node if set to true. Otherwise all spaces are used.                                                                                                                                                                   |
| HEADING_NO_ATX_SPACE                                        | `false`          | allow headers without a space between `#` and the header text if true                                                                                                                                                                                                                        |
| HEADING_NO_LEAD_SPACE                                       | `false`          | do not allow non-indent spaces before `#` for atx headers and text or `-`/`=` marker for setext, if true (pegdown and GFM), if false commonmark rules.                                                                                                                                       |
| HEADING_PARSER                                              | `true`           | enable parsing of headings                                                                                                                                                                                                                                                                   |
| HEADING_SETEXT_MARKER_LENGTH                                | `1`              | sets the minimum number of `-` or `=` needed under a setext heading text before it being recognized as a heading.                                                                                                                                                                            |
| HTML_BLOCK_PARSER                                           | `true`           | enable parsing of html blocks                                                                                                                                                                                                                                                                |
| INDENTED_CODE_BLOCK_PARSER                                  | `true`           | enable parsing of indented code block                                                                                                                                                                                                                                                        |
| INDENTED_CODE_NO_TRAILING_BLANK_LINES                       | `false`          | enable removing trailing blank lines from indented code blocks                                                                                                                                                                                                                               |
| INTELLIJ_DUMMY_IDENTIFIER                                   | `false`          | add `'\u001f'` to all parse patterns as an allowable character, used by plugin to allow for IntelliJ completion location marker                                                                                                                                                              |
| LIST_BLOCK_PARSER                                           | `true`           | enable parsing of lists                                                                                                                                                                                                                                                                      |
| LISTS_AUTO_LOOSE                                            | `true`           | enable setting list to loose when a single item in the list is loose                                                                                                                                                                                                                         |
| LISTS_BULLET_ITEM_INTERRUPTS_ITEM_PARAGRAPH                 | `true`           | controls whether bullet list items are allowed to interrupt other item's text paragraphs. ie. second items and sublist items do not need to have a preceding blank line                                                                                                                      |
| LISTS_BULLET_ITEM_INTERRUPTS_PARAGRAPH                      | `true`           | controls whether bullet lists are allowed to interrupt paragraphs. ie. lists do not need to start with a blank line.                                                                                                                                                                         |
| LISTS_BULLET_MATCH                                          | `true`           | enable starting a new bullet list when list marker does not match                                                                                                                                                                                                                            |
| LISTS_END_ON_DOUBLE_BLANK                                   | `false`          | enable closing all nested lists on double blank line. Old markdown spec                                                                                                                                                                                                                      |
| LISTS_FIXED_INDENT                                          | `0`              | set list item indent to a fixed number of spaces, 0 means item indent is the list item prefix or 4 spaces, whichever is smaller                                                                                                                                                              |
| LISTS_ITEM_MISMATCH_TO_SUBITEM                              | `false`          | enable treating a mismatched item as a su-bitem instead of starting a new list                                                                                                                                                                                                               |
| LISTS_ITEM_TYPE_MATCH                                       | `true`           | enable starting a new list if list item types are different or treating the mismatch as a sub-item, ie. one is a bullet item the other ordered item, when false a bullet list will contain ordered items, and vice versa unless `LISTS_ITEM_MISMATCH_TO_SUBITEM` is true                     |
| LISTS_LOOSE_ON_PREV_LOOSE_ITEM                              | `false`          | enable setting the next list item as loose when making an item loose. This makes list items mimic GFM quirky list item parsing.                                                                                                                                                              |
| LISTS_ORDERED_ITEM_INTERRUPTS_ITEM_PARAGRAPH                | `true`           | controls whether ordered list items are allowed to interrupt other item's text paragraphs. ie. second items and sublist items do not need to have a preceding blank line                                                                                                                     |
| LISTS_ORDERED_ITEM_INTERRUPTS_PARAGRAPH                     | `true`           | controls whether ordered lists are allowed to interrupt paragraphs. ie. lists do not need to start with a blank line.                                                                                                                                                                        |
| LISTS_ORDERED_LIST_DOT_ONLY                                 | `false`          | ordered list items can only use `.` as delimiter                                                                                                                                                                                                                                             |
| LISTS_ORDERED_LIST_INTERRUPTS_PARAGRAPH                     | `true`           | enable an ordered list to interrupt a paragraph. if `ORDERED_LIST_START` is true then it will only interrupt a paragraph when list item number is `1.`                                                                                                                                       |
| LISTS_ORDERED_LIST_MANUAL_START                             | `true`           | enable lists to start with first item's number taken from the markdown item marker, else always 1                                                                                                                                                                                            |
| LISTS_ORDERED_LIST_START                                    | `true`           | enables lists being generated with a `start=""` attribute if their number is >1, when true and `ORDERED_LIST_INTERRUPTS_PARAGRAPH` is true then any numbered item will interrupt a paragraph                                                                                                 |
| LISTS_ORDERED_NON_ONE_ITEM_INTERRUPTS_PARAGRAPH             | `false`          | control whether items numbered >1. can break paragraphs.                                                                                                                                                                                                                                     |
| LISTS_ORDERED_NON_ONE_ITEM_INTERRUPTS_PARENT_ITEM_PARAGRAPH | `false`          | control whether sub items numbered >1. can break parent item's item text paragraphs.                                                                                                                                                                                                         |
| LISTS_ORDERED_SUBITEM_INTERRUPTS_PARENT_ITEM                | `false`          | allow an ordered sub-item to interrupt the parent item's paragraph, even if `ORDERED_LIST_INTERRUPTS_PARAGRAPH` is set to false                                                                                                                                                              |
| MATCH_CLOSING_FENCE_CHARACTERS                              | `true`           | whether the closing fence character has to match opening character, when false then back ticks can open and tildes close and vice versa. The number of characters in the opener and close still have to be the same.                                                                         |
| MATCH_NESTED_LINK_REFS_FIRST                                | `true`           | custom link ref processors that take tested `[]` have priority over ones that do not. ie. `[[^f]][test]` is a wiki link with `^f` as page ref followed by ref link `test` when this option is true. IF false then the same would be a ref link `test` with a footnote `^f` refernce for text |
| PARSE_INNER_HTML_COMMENTS                                   | `false`          | when true will parse inner HTML comments in HTML blocks                                                                                                                                                                                                                                      |
| PARSE_MULTI_LINE_IMAGE_URLS                                 | `false`          | not implemented yet, but when it is will allow parsing of multi line urls: ![](something? <br />......<br />) as part of a single paragraph.                                                                                                                                                 |
| REFERENCE_PARAGRAPH_PRE_PROCESSOR                           | `true`           | enable parsing of reference definitions                                                                                                                                                                                                                                                      |
| REFERENCES                                                  | new repository   | repository for document's reference definitions                                                                                                                                                                                                                                              |
| REFERENCES_KEEP                                             | `KeepType.FIRST` | which duplicates to keep.                                                                                                                                                                                                                                                                    |
| THEMATIC_BREAK_PARSER                                       | `true`           | enable parsing of thematic breaks                                                                                                                                                                                                                                                            |
| THEMATIC_BREAK_RELAXED_START                                | `true`           | enable parsing of thematic breaks which are not preceded by a blank line                                                                                                                                                                                                                     |
| UNDERSCORE_DELIMITER_PROCESSOR                              | `true`           | whether to process underscore delimiters                                                                                                                                                                                                                                                     |

### Renderer

Unified options handling added, existing configuration options were kept but now they modify the
corresponding unified option.

Renderer `Builder()` now has an `indentSize(int)` method to set size of indentation for
hierarchical tags. Same as setting `HtmlRenderer.INDENT_SIZE` data key in options.

Defined in `HtmlRenderer` class:

| Static Field                      | Default Value                   | Description                                                                                                                                            |
|-----------------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| DO_NOT_RENDER_LINKS               | `false`                         | Disable link rendering in the document. This will cause sub-contexts to also have link rendering disabled.                                             |
| ESCAPE_HTML                       | `false`                         | escape all html found in the document                                                                                                                  |
| ESCAPE_HTML_BLOCKS                | value of `ESCAPE_HTML`          | escape html blocks found in the document                                                                                                               |
| ESCAPE_HTML_COMMENT_BLOCKS        | value of `ESCAPE_HTML_BLOCKS`   | escape html comment blocks found in the document.                                                                                                      |
| ESCAPE_INLINE_HTML                | value of `ESCAPE_HTML`          | escape inline html found in the document                                                                                                               |
| ESCAPE_INLINE_HTML_COMMENTS       | value of `ESCAPE_HTML_BLOCKS`   | escape inline html found in the document                                                                                                               |
| GENERATE_HEADER_ID                | `false`                         | Generate a header id attribute using the configured `HtmlIdGenerator` but not render it. The id may be used by another element such as an anchor link. |
| HARD_BREAK                        | `"<br />\n"`                    | string to use for rendering hard breaks                                                                                                                |
| INDENT_SIZE                       | `0`                             | how many spaces to use for each indent level of nested tags                                                                                            |
| FENCED_CODE_LANGUAGE_CLASS_PREFIX | `language-`                     | prefix used for generating the `<code>` class for a fenced code block, only used if info is not empty                                                  |
| PERCENT_ENCODE_URLS               | `false`                         | percent encode urls                                                                                                                                    |
| RENDER_HEADER_ID                  | `false`                         | Render a header id attribute for headers using the configured `HtmlIdGenerator`                                                                        |
| SOFT_BREAK                        | `"\n"`                          | string to use for rendering soft breaks                                                                                                                |
| SOURCE_POSITION_ATTRIBUTE         | `""`                            | name of the source position HTML attribute, source position is assigned as `startOffset + '-' + endOffset`                                             |
| SOURCE_POSITION_PARAGRAPH_LINES   | `false`                         | if true enables wrapping individual paragraph source lines in `span` with source position attribute set                                                |
| SOURCE_WRAP_HTML                  | `false`                         | if generating source position attribute, then wrap HTML with source position                                                                           |
| SOURCE_WRAP_HTML_BLOCKS           | value of SOURCE_WRAP_HTML       | if generating source position attribute, then wrap HTML blocks in `div` with source position                                                           |
| SUPPRESS_HTML                     | `false`                         | suppress html output for all html                                                                                                                      |
| SUPPRESS_HTML_BLOCKS              | value of `SUPPRESS_HTML`        | suppress html output for html blocks                                                                                                                   |
| SUPPRESS_HTML_COMMENT_BLOCKS      | value of `SUPPRESS_HTML_BLOCKS` | suppress html output for html comment blocks                                                                                                           |
| SUPPRESS_INLINE_HTML              | value of `SUPPRESS_HTML`        | suppress html output for inline html                                                                                                                   |
| SUPPRESS_INLINE_HTML              | `false`                         |                                                                                                                                                        |
| SUPPRESS_INLINE_HTML_COMMENTS     | value of `SUPPRESS_INLINE_HTML` | suppress html output for inline html comments                                                                                                          |
| TYPE                              | `"HTML"`                        | renderer type. Renderer type extensions can add their own. `JiraConverterExtension` defines `JIRA`                                                     |

:exclamation: All the escape and suppress options have dynamic default value. This allows you to
set the `ESCAPE_HTML` and have all html escaped. If you set a value of a specific key then the
set value will be used for that key. Similarly, comment affecting keys take their values from
the non-comment counterpart. If you want to exclude comments from being affected by suppression
or escaping then you need to set the corresponding comment key to `false` and set the
non-comment key to `true`.

## Available Extensions

The following extensions are developed with this library, each in their own artifact.

Extension options are defined in their extension class.

### Abbreviation

Allows to create abbreviations which will be replaced in plain text into `<abbr></abbr>` tags or
optionally into `<a></a>` with titles for the abbreviation expansion.

Use class `AbbreviationExtension` from artifact `flexmark-ext-abbreviation`.

The following options are available:

Defined in `AbbreviationExtension` class:

| Static Field       | Default Value    | Description                                          |
|--------------------|------------------|------------------------------------------------------|
| ABBREVIATIONS      | new repository   | repository for document's abbreviation definitions   |
| ABBREVIATIONS_KEEP | `KeepType.FIRST` | which duplicates to keep.                            |
| USE_LINKS          | `false`          | use `<a>` instead of `<abb>` tags for rendering html |

### AnchorLink

Automatically adds anchor links to heading, using GitHub id generation algorithm

:warning: This extension will only render an anchor link for headers that have an id attribute
associated with them. You need to have the `HtmlRenderer.GENERATE_HEADER_ID` option to set to
`true` so that header ids are generated.

Use class `AnchorLinkExtension` from artifact `flexmark-ext-anchorlink`.

The following options are available:

Defined in `AnchorLinkExtension` class:

| Static Field             | Default Value | Description                                                      |
|--------------------------|---------------|------------------------------------------------------------------|
| ANCHORLINKS_SET_ID       | `true`        | whether to set the id attribute to the header id, if true        |
| ANCHORLINKS_SET_NAME     | `false`       | whether to set the name attribute to the header id, if true      |
| ANCHORLINKS_WRAP_TEXT    | `true`        | whether to wrap the heading text in the anchor, if true          |
| ANCHORLINKS_TEXT_PREFIX  | `""`          | raw html prefix. Added before heading text, wrapped or unwrapped |
| ANCHORLINKS_TEXT_SUFFIX  | `""`          | raw html suffix. Added before heading text, wrapped or unwrapped |
| ANCHORLINKS_ANCHOR_CLASS | `""`          | class for the `a` tag                                            |

### Aside

Same as block quotes but uses `|` for prefix and generates `<aside>` tags. To make it compatible
with the table extension, aside block lines cannot have `|` as the last character of the line,
and if using this extension the tables must have the lines terminate with a `|` otherwise they
will be treated as aside blocks.

Use class `AsideExtension` from artifact `flexmark-ext-aside`.

Defined in `AsideExtension` class:

| Static Field         | Default Value | Description                                                                                                                                |
|----------------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| IGNORE_BLANK_LINE    | `false`       | aside block will include blank lines between aside blocks and treat them as if the blank lines are also preceded by the aside block marker |
| EXTEND_TO_BLANK_LINE | `false`       | aside blocks extend to blank line when true. Enables more customary a la block quote parsing than commonmark strict standard               |

### Autolink

Turns plain links such as URLs and email addresses into links (based on [autolink-java]).

:warning: current implementation has significant performance impact on large files.

Use class `AutolinkExtension` from artifact `flexmark-ext-autolink`.

### Emoji

Allows to create image link to emoji images from emoji shortcuts using [Emoji-Cheat-Sheet.com]

Use class `EmojiExtension` from artifact `flexmark-ext-emoji`.

The following options are available:

Defined in `EmojiExtension` class:

| Static Field    | Default Value | Description                                                                            |
|-----------------|---------------|----------------------------------------------------------------------------------------|
| ATTR_ALIGN      | `"absmiddle"` | default attributes to use for rendering                                                |
| ATTR_IMAGE_SIZE | `"20"`        | default attributes to use for rendering                                                |
| ROOT_IMAGE_PATH | `"/img/"`     | root path for emoji image files. See <https://github.com/arvida/emoji-cheat-sheet.com> |

### Footnotes

Allows to create footnote references in the document with footnotes at the bottom of the
document with links from footnote references to footnotes and reverse.

Converts: `[^footnote]` and `[^footnote]: footnote definition` to footnotes in the document.

Use class `FootnoteExtension` from artifact `flexmark-ext-footnotes`.

The following options are available:

Defined in `FootnoteExtension` class:

| Static Field                 | Default Value        | Description                                                                                    |
|------------------------------|----------------------|------------------------------------------------------------------------------------------------|
| FOOTNOTES                    | new repository       | repository for document's footnote definitions                                                 |
| FOOTNOTES_KEEP               | `KeepType.FIRST`     | which duplicates to keep.                                                                      |
| FOOTNOTE_REF_PREFIX          | `""`                 | Prefix to use when rendering footnote reference.                                               |
| FOOTNOTE_REF_SUFFIX          | `""`                 | Suffix to use when rendering footnote reference.                                               |
| FOOTNOTE_BACK_REF_STRING     | `"&#8617;"`          | String to use for the link text on the footnote back link to text, default: &#8617;            |
| FOOTNOTE_LINK_REF_CLASS      | `"footnote-ref"`     | String to use for the class attribute of the link used to render the footnote reference        |
| FOOTNOTE_BACK_LINK_REF_CLASS | `"footnote-backref"` | String to use for the class attribute of the link used to render the link back to the footnote |

### Gfm-Strikethrough

Enables strikethrough of text by enclosing it in `~~`. For example, in `hey ~~you~~`, `you` will
be rendered as strikethrough text.

Use class `StrikethroughExtension` in artifact `flexmark-ext-gfm-strikethrough`.

### Gfm-TaskList

Enables list items based task lists using: `[ ]`, `[x]` or `[X]`

Use class `TaskListExtension` in artifact `flexmark-ext-gfm-tasklist`.

The following options are available:

Defined in `TaskListExtension` class:

| Static Field               | Default Value                                                                                                                                                                                 | Description                                                                         |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| CONVERT_ORDERED_LIST_ITEMS | `true`                                                                                                                                                                                        | enable conversion of ordered list items to task list items.                         |
| ITEM_DONE_MARKER           | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`checked="checked"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled" />` | string to use for the item done marker html.                                        |
| ITEM_NOT_DONE_MARKER       | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled" />`                                          | string to use for the item not done marker html.                                    |
| ITEM_CLASS                 | `"task-list-item"`                                                                                                                                                                            | tight list item class attribute                                                     |
| LOOSE_ITEM_CLASS           | value of `ITEM_CLASS`                                                                                                                                                                         | loose list item class attribute, if not set then will use value of tight item class |
| PARAGRAPH_CLASS            | `""`                                                                                                                                                                                          | p tag class attribute, only applies to loose list items                             |

### Jira-Converter

Allows rendering of the markdown AST as JIRA formatted text

Use class `JiraConverterExtension` in artifact `flexmark-jira-converter`.

:warning: You have to set this extension as the first one in the HtmlRenderer extension list or
set data key `HtmlRenderer.TYPE` to `"JIRA"` in builder options. Not doing either one of these
will cause all renderers that precede this extension to generate `HTML` output instead of
`JIRA`.

No options are defined. Extensions that do no support JIRA formatting will not generate any
output for their corresponding nodes.

### Spec Example

Parses the flexmark extended spec examples into example nodes with particulars broken and many
rendering options. Otherwise these parse as fenced code.

Use class `SpecExampleExtension` from artifact `flexmark-ext-spec-example`.

The following options are available:

Defined in `SpecExampleExtension` class:

| Static Field                      | Default Value                                                      | Description                                                                                                                         |
|-----------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| SPEC_EXAMPLE_RENDER_HTML          | `true`                                                             | whether to render the HTML section as raw HTML in addition to fenced code HTML                                                      |
| SPEC_EXAMPLE_RENDERED_HTML_PREFIX | `<div style="border:solid #cccccc 1px;padding:0 20px 10px 20px;">` | prefix for the rendered HTML section, default grey 1 pixel box around html                                                          |
| SPEC_EXAMPLE_RENDERED_HTML_SUFFIX | `</div>`                                                           | suffix for the rendered HTML section                                                                                                |
| SPEC_EXAMPLE_RENDER_AS            | `RenderAs.FENCED_CODE`                                             | how to render the example: **fenced code**, simple or definition list                                                               |
| SPEC_EXAMPLE_BREAK                | spec example break back ticks                                      | changes the prefix recognized. Used for testing. Used for testing to change default since the tests are specified in spec examples. |
| SPEC_TYPE_BREAK                   | `.`                                                                | section break in the spec example body. Used for testing to change default since the tests are specified in spec examples.          |
| SPEC_OPTION_NODES                 | `true`                                                             | whether to include `SpecExampleOptionsList` and `SpecExampleOption` nodes in the AST                                                |

### Tables

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options to
handle column span syntax, ability to have more than one header row, disparate column numbers
between rows, etc.

Use class `TablesExtension` in artifact `flexmark-ext-gfm-tables`.

The following options are available:

Defined in `TablesExtension` class:

| Static Field                  | Default Value         | Description                                                                                                          |
|-------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------|
| MIN_HEADER_ROWS               | `0`                   | minimum number of header rows                                                                                        |
| MAX_HEADER_ROWS               | `Integer.MAX_INTEGER` | maximum number of header rows                                                                                        |
| HEADER_SEPARATOR_COLUMN_MATCH | `false`               | when true only tables whose header lines contain the same number of columns as the separator line will be recognized |
| APPEND_MISSING_COLUMNS        | `false`               | whether table body columns should be at least the number or header columns                                           |
| DISCARD_EXTRA_COLUMNS         | `false`               | whether to discard body columns that are beyond what is defined in the header                                        |
| COLUMN_SPANS                  | `true`                | treat consecutive pipes at the end of a column as defining spanning column.                                          |
| CLASS_NAME                    | ``                    | class name to use on tables                                                                                          |

### Table of Contents

Table of contents extension is really two extensions in one: `[TOC]` element which renders a
table of contents and a simulated `[TOC]:#` element which also renders a table of contents but
is also intended for post processors that will append a table of contents after the element.
Resulting in a source file with a table of contents element which will render on any markdown
processor.

The extension has a class for generating the updated text to go under the simulated TOC element.

The TOC tag has the following format: `[TOC style]`

The simulated TOC tag has the following format: `[TOC style]: # "Title"`

1. `style` consists of space separated list of options:

    - `levels=levelList` where level list is a comma separated list of levels or ranges. Default
      is to include heading levels 2 and 3. Examples:
        - `levels=4` include levels 2,3 and 4
        - `levels=2-4` include levels 2,3 and 4. same as `levels=4`
        - `levels=2-4,5` include levels 2,3,4 and 5
        - `levels=1,3` include levels 1 and 3

    - `html` simulated TOC only, generate HTML version of the TOC content

    - `markdown` simulated TOC only, generate Markdown version of the TOC content

    - `text` to only include the text of the heading

    - `formatted` to include text and inline formatting

    - `bullet` to use a bullet list for the TOC items

    - `numbered` to use a numbered list for TOC items

2. `"Title"` specifies the text for the table of contents heading. If omitted or blank then no
   heading will be generated for the table of contents. `#` prefix in the title will specify the
   header level to use for the heading above the table of contents listing. If no `#` prefix is
   used then the heading level will be taken from project settings.

The lines after the `[TOC]: #` tag are intended to be updated to reflect the content of the
document. The child node `SimTocContent` represents the text which is to be replaced with an
updated table of contents.

Use class `TocExtension` or `SimTocExtension` in artifact `flexmark-ext-toc`.

The following options are available:

Defined in `TocExtension` class:

| Static Field | Default Value | Description                                                                                                                                |
|--------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| LEVELS       | 0x00C0        | bit mask of header levels to include in the TOC, 1 << header_level, use `TocOptions.getLevels(int...)` and pass in a list of header levels |
| IS_TEXT_ONLY | `false`       | rendered table of contents only uses the heading element's text, emphasis and other inline processing is ignored.                          |
| IS_NUMBERED  | `false`       | use ordered lists to generate the list of headings                                                                                         |

Defined in `SimTocExtension` class:

| Static Field        | Default Value | Description                                                                                                                                              |
|---------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| * LEVELS            | 0x00C0        | bit mask of header levels to include in the TOC, 1 << header_level, use `TocOptions.getLevels(int...)` and pass in a list of header levels               |
| * IS_TEXT_ONLY      | `false`       | rendered table of contents only uses the heading element's text, emphasis and other inline processing is ignored.                                        |
| * IS_NUMBERED       | `false`       | use ordered lists to generate the list of headings                                                                                                       |
| IS_HTML             | `false`       | use HTML version of the TOC to generate the Content text, otherwise Markdown (only applies to post processing of the file that you must provide)         |
| TITLE_LEVEL         | 1             | default heading level for the title of the table of contents if one is not specified in the title string  with prefixed `#`'s                            |
| TITLE               | `false`       | default text for the table of contents title if one is not specified with the element                                                                    |
| AST_INCLUDE_OPTIONS | `false`       | include style option defined in the sim TOC element as part of the AST. default style are not included in the ast, style is available in the SimTocBlock |

\* :warning: These keys are references to the same in the TocExtension. The two sets refer to
the same data points in the data set.

### WikiLinks

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options to
handle column span syntax, ability to have more than one header row, disparate column numbers
between rows, etc.

Use class `WikiLinkExtension` in artifact `flexmark-ext-wikilink`.

The following options are available:

Defined in `WikiLinkExtension` class:

| Static Field        | Default Value | Description                                                                                                                                       |
|---------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| DISABLE_RENDERING   | `false`       | disables wiki link rendering if true wiki links render the text of the node. Used to parse WikiLinks into the AST but not render them in the HTML |
| LINK_FIRST_SYNTAX   | `false`       | When two part syntax is used `[[first|second]]`, true if the link part comes first, Creole syntax; or false when text comes first, GFM syntax     |
| LINK_PREFIX         | `""`          | Prefix to add to the to generated link URL                                                                                                        |
| LINK_FILE_EXTENSION | `""`          | Extension to append to generated link URL                                                                                                         |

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
[autolink-java]: https://github.com/robinst/autolink-java
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
[CommonMark]: http://commonmark.org/
[Markdown]: https://daringfireball.net/projects/markdown/
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.vladsch.flexmark%22
[Semantic Versioning]: http://semver.org/
[commonmark.js]: https://github.com/jgm/commonmark.js

