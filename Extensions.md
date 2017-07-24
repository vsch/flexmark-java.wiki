[TOC]: #

### Table of Contents
- [Configuring Options](#configuring-options)
- [Parser](#parser)
- [Renderer](#renderer)
- [Formatting Module](#formatting-module)
- [PDF Output Module](#pdf-output-module)
- [Available Extensions](#available-extensions)
    - [Abbreviation](#abbreviation)
    - [AnchorLink](#anchorlink)
    - [Aside](#aside)
    - [Autolink](#autolink)
    - [Definition Lists](#definition-lists)
    - [Emoji](#emoji)
    - [Footnotes](#footnotes)
    - [Gfm-Issues](#gfm-issues)
    - [Gfm-Strikethrough/Subscript](#gfm-strikethroughsubscript)
    - [Gfm-TaskList](#gfm-tasklist)
    - [Gfm-Users](#gfm-users)
    - [Html To Markdown](#html-to-markdown)
    - [Ins](#ins)
    - [Jekyll Tags](#jekyll-tags)
    - [Jira-Converter](#jira-converter)
    - [Spec Example](#spec-example)
    - [Superscript](#superscript)
    - [Tables](#tables)
    - [Table of Contents](#table-of-contents)
    - [Typographic](#typographic)
    - [WikiLinks](#wikilinks)
    - [XWiki Macro Extension](#xwiki-macro-extension)
    - [YAML front matter](#yaml-front-matter)
    - [YouTrack-Converter](#youtrack-converter)


Extensions need to extend the parser, or the HTML renderer, or both. To use an extension, the
builder objects can be configured with a list of extensions. Because extensions are optional,
they live in separate artifacts, so additional dependencies need to be added as well.

Let's look at how to enable tables from GitHub Flavored Markdown or MultiMarkdown, which ever
your prefer. First, add all modules as a dependency (see [Maven Central] for individual modules):

```xml
<dependency>
    <groupId>com.vladsch.flexmark</groupId>
    <artifactId>flexmark-all</artifactId>
    <version>0.22.14</version>
</dependency>
```

Configure the extension on the builders:

```java
import com.vladsch.flexmark.ext.tables.TablesExtension;
import com.vladsch.flexmark.ext.gfm.strikethrough.StrikethroughExtension;

class SomeClass {
    static final MutableDataHolder OPTIONS = new MutableDataSet()
                .set(Parser.EXTENSIONS, Arrays.asList(TablesExtension.create(), StrikethroughExtension.create()));

    Parser parser = Parser.builder(options).build();
    HtmlRenderer renderer = HtmlRenderer.builder(options).build();
}
```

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
import com.vladsch.flexmark.html.HtmlRenderer;
import com.vladsch.flexmark.parser.Parser;

public class SomeClass {
    static final MutableDataHolder OPTIONS = new MutableDataSet()
            .set(Parser.REFERENCES_KEEP, KeepType.LAST)
            .set(HtmlRenderer.INDENT_SIZE, 2)
            .set(HtmlRenderer.PERCENT_ENCODE_URLS, true)

            // for full GFM table compatibility add the following table extension options:
            .set(TablesExtension.COLUMN_SPANS, false)
            .set(TablesExtension.APPEND_MISSING_COLUMNS, true)
            .set(TablesExtension.DISCARD_EXTRA_COLUMNS, true)
            .set(TablesExtension.HEADER_SEPARATOR_COLUMN_MATCH, true)
            .set(Parser.EXTENSIONS, Arrays.asList(TablesExtension.create()));

    static final Parser PARSER = Parser.builder(OPTIONS).build();
    static final HtmlRenderer RENDERER = HtmlRenderer.builder(OPTIONS).build();
}
```

In the code sample above, `Parser.REFERENCES_KEEP` defines the behavior of references when
duplicate references are defined in the source. In this case it is configured to keep the last
value, whereas the default behavior is to keep the first value.

The `HtmlRenderer.INDENT_SIZE` and `HtmlRenderer.PERCENT_ENCODE_URLS` define options to use for
rendering. Similarly, extension options can be added at the same time. Any options not set, will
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

<!-- @formatter:off -->

- `ASTERISK_DELIMITER_PROCESSOR` : default `true` enable asterisk delimiter inline processing.
- `BLOCK_QUOTE_IGNORE_BLANK_LINE` : default `false`, when `true` block quotes will include blank lines between block quotes and treat them as if the blank lines are also preceded by the block quote marker
- `BLOCK_QUOTE_PARSER` : default `true`, when `true` parsing of block quotes is enabled
- `BLOCK_QUOTE_TO_BLANK_LINE` : default `false`, when `true` block quotes extend to next blank line. Enables more customary block quote parsing than commonmark strict standard
- `BLOCK_QUOTE_ALLOW_LEADING_SPACE` : default `true`, when `true` leading spaces before `>` are allowed
- `BLOCK_QUOTE_INTERRUPTS_PARAGRAPH` : default `true`, when `true` block quote can interrupt a paragraph, else needs blank line before
- `BLOCK_QUOTE_INTERRUPTS_ITEM_PARAGRAPH` : default `true`, when `true` block quotes can interrupt list item text, else need blank line before to be included in list items
- `BLOCK_QUOTE_WITH_LEAD_SPACES_INTERRUPTS_ITEM_PARAGRAPH` : default `true`, when `true` block quotes with leading spaces can interrupt list item text, else need blank line before or no leading spaces
- `EXTENSIONS` : default empty list list of extension to use for builders. Can use this option instead of passing extensions to parser builder and renderer builder.
- `FENCED_CODE_BLOCK_PARSER` : default `true` enable parsing of fenced code blocks
- `FENCED_CODE_CONTENT_BLOCK` : default `false` add `CodeBlock` as child to contain the code of a fenced block. Otherwise the code is contained in a `Text` node.
- `HARD_LINE_BREAK_LIMIT` : default `false` only treat the last 2 spaces of a hard line break in the HardLineBreak node if set to true. Otherwise all spaces are used.
- `HEADING_CAN_INTERRUPT_ITEM_PARAGRAPH` : default `true` allow headings to interrupt list item paragraphs
- `HEADING_NO_ATX_SPACE` : default `false` allow headers without a space between `#` and the header text if true
- `HEADING_NO_LEAD_SPACE` : default `false` do not allow non-indent spaces before `#` for atx headers and text or `-`/`=` marker for setext, if true (pegdown and GFM), if false commonmark rules.
- `HEADING_PARSER` : default `true` enable parsing of headings
- `HEADING_SETEXT_MARKER_LENGTH` : default `1` sets the minimum number of `-` or `=` needed under a setext heading text before it being recognized as a heading.
- `HTML_BLOCK_DEEP_PARSER` default `false` - enable deep HTML block parsing
- `HTML_BLOCK_DEEP_PARSE_NON_BLOCK` default `true`, parse non-block tags inside HTML blocks
- `HTML_BLOCK_DEEP_PARSE_FIRST_OPEN_TAG_ON_ONE_LINE` default `false`, when `true` do not parse open tags unless they are contained on one line.
- `HTML_BLOCK_DEEP_PARSE_BLANK_LINE_INTERRUPTS` default `true`, when true Blank line interrupts HTML block when not in raw tag, otherwise only when closed
- `HTML_BLOCK_DEEP_PARSE_MARKDOWN_INTERRUPTS_CLOSED` default false, when true Other markdown elements can interrupt a closed HTML block without an intervening blank line
- `HTML_BLOCK_DEEP_PARSE_BLANK_LINE_INTERRUPTS_PARTIAL_TAG` default true, when true blank line interrupts partially open tag ie. `<TAG` without a corresponding `>` and having a blank line blank line before `>`
- `HTML_BLOCK_DEEP_PARSE_INDENTED_CODE_INTERRUPTS` default `false`, when `true` Indented code can interrupt HTML block without a preceding blank line.
- `HTML_BLOCK_PARSER` : default `true` enable parsing of html blocks
- `HTML_COMMENT_BLOCKS_INTERRUPT_PARAGRAPH` : default `true` enables HTML comments to interrupt paragraphs, otherwise comment to be interpreted as HTML blocks need a blank line before.
- `INDENTED_CODE_BLOCK_PARSER` : default `true` enable parsing of indented code block
- `INDENTED_CODE_NO_TRAILING_BLANK_LINES` : default `true` enable removing trailing blank lines from indented code blocks
- `INTELLIJ_DUMMY_IDENTIFIER` : default `false` add `'\u001f'` to all parse patterns as an allowable character, used by plugin to allow for IntelliJ completion location marker
- `LIST_BLOCK_PARSER` : default `true` enable parsing of lists
- `MATCH_CLOSING_FENCE_CHARACTERS` : default `true` whether the closing fence character has to match opening character, when false then back ticks can open and tildes close and vice versa. The number of characters in the opener and close still have to be the same.
- `MATCH_NESTED_LINK_REFS_FIRST` : default `true` custom link ref processors that take tested `[]` have priority over ones that do not. ie. `[[^f]][test]` is a wiki link with `^f` as page ref followed by ref link `test` when this option is true. IF false then the same would be a ref link `test` with a footnote `^f` refernce for text
- `PARSE_INNER_HTML_COMMENTS` : default `false` when true will parse inner HTML comments in HTML blocks
- `PARSE_MULTI_LINE_IMAGE_URLS` : default `false` allows parsing of multi line urls:
- `SPACE_IN_LINK_URLS` : default `false` will accept spaces in link address as long as they are not followed by `"`
- `REFERENCE_PARAGRAPH_PRE_PROCESSOR` : default `true` enable parsing of reference definitions
- `REFERENCES` : default new repository repository for document's reference definitions
- `REFERENCES_KEEP` : default `KeepType.FIRST` which duplicates to keep.
- `THEMATIC_BREAK_PARSER` : default `true` enable parsing of thematic breaks
- `THEMATIC_BREAK_RELAXED_START` : default `true` enable parsing of thematic breaks which are not preceded by a blank line
- `UNDERSCORE_DELIMITER_PROCESSOR` : default `true` whether to process underscore delimiters
- `STRONG_EMPHASIS_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping style, if null then no override
- `STRONG_EMPHASIS_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping style, if null then no override
- `EMPHASIS_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping style, if null then no override
- `EMPHASIS_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping style, if null then no override
- `CODE_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping style, if null then no override
- `CODE_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping style, if null then no override

<!-- @formatter:on -->

#### List Parsing Options

Because list parsing is the greatest discrepancy between Markdown parser implementations. Before
CommonMark there was no hard specification for parsing lists and every implementation took
artistic license with how it determines what the list should look like.

`flexmark-java` implements four parser families based on their list processing characteristics.
In addition to `ParserEmulationProfile` setting, each of the families has a standard set of
common options that control list processing, with defaults set by each but modifiable by the end
user.

There are a few ways to configure the list parsing options:

1. the recommended way is to apply `ParserEmulationProfile` to options via
   `MutableDataHolder.setFrom(ParserEmulationProfile)` to have all options configured for a
   particular parser.
2. start with the `ParserEmulationProfile.getOptions()` and modify defaults for the family and
   then pass it to `MutableDataHolder.setFrom(MutableDataSetter)`
3. by configuring an instance of `MutableListOptions` and then passing it to
   `MutableDataHolder.setFrom(MutableDataSetter)`
4. first via individual keys

##### List Item Options

<!-- @formatter:off -->

- item indent columns: `Parser.ITEM_INDENT`, `ListOptions.itemIndent`
- item code indent column: `Parser.CODE_INDENT`, `ListOptions.codeIndent`
- new item code indent column: `Parser.NEW_ITEM_CODE_INDENT`, `ListOptions.newItemCodeIndent`
- list items require explicit space after marker `Parser.LISTS_ITEM_MARKER_SPACE`, `ListOptions.itemMarkerSpace`
- mismatch item type starts a new list: `Parser.LISTS_ITEM_TYPE_MISMATCH_TO_NEW_LIST`, `ListOptions.itemTypeMismatchToNewList`
- mismatch item type start a sub-list: `Parser.LISTS_ITEM_TYPE_MISMATCH_TO_SUB_LIST`, `ListOptions.itemTypeMismatchToSubList`
- bullet or ordered item delimiter mismatch starts a new list: `Parser.LISTS_DELIMITER_MISMATCH_TO_NEW_LIST`, `ListOptions.delimiterMismatchToNewList`
- ordered items only with `.` after digit, otherwise `)` is also allowed: `Parser.LISTS_ORDERED_ITEM_DOT_ONLY`, `ListOptions.orderedItemDotOnly`
- first ordered item prefix sets start number of list: `Parser.LISTS_ORDERED_LIST_MANUAL_START`, `ListOptions.orderedListManualStart`
- item is loose if it contains a blank line after its item text: `Parser.LISTS_LOOSE_WHEN_BLANK_LINE_FOLLOWS_ITEM_PARAGRAPH`, `ListOptions.looseWhenBlankLineFollowsItemParagraph`
- item is loose if it is first item and has trailing blank line or if previous item has a trailing blank line: `Parser.LISTS_LOOSE_WHEN_PREV_HAS_TRAILING_BLANK_LINE`, `ListOptions.looseWhenPrevHasTrailingBlankLine`
- item is loose if it has loose sub-item: `Parser.LISTS_LOOSE_WHEN_HAS_LOOSE_SUB_ITEM`, `ListOptions.looseWhenHasLooseSubItem`
- item is loose if it has trailing blank line in it or its last child: `Parser.LISTS_LOOSE_WHEN_HAS_TRAILING_BLANK_LINE`, `ListOptions.looseWhenHasTrailingBlankLine`
- item is loose if it has non-list children: `Parser.LISTS_LOOSE_WHEN_HAS_NON_LIST_CHILDREN`, `ListOptions.looseWhenHasNonListChildren`
- all items are loose if any in the list are loose: `Parser.LISTS_AUTO_LOOSE`, `ListOptions.autoLoose`
- auto loose list setting `Parser.LISTS_AUTO_LOOSE` only applies to simple 1 level lists: `Parser.LISTS_AUTO_LOOSE_ONE_LEVEL_LISTS`, `ListOptions.autoLooseOneLevelLists`
- list item marker suffixes, content indent computed after suffix: `Parser.LISTS_ITEM_MARKER_SUFFIXES`, `ListOptions.itemMarkerSuffixes`
- list item marker suffixes apply to numbered items: `Parser.LISTS_NUMBERED_ITEM_MARKER_SUFFIXED`, `ListOptions.numberedItemMarkerSuffixed`

<!-- @formatter:on -->

:warning: If both `LISTS_ITEM_TYPE_MISMATCH_TO_NEW_LIST` and
`LISTS_ITEM_TYPE_MISMATCH_TO_SUB_LIST` are set to true then a new list will be created if the
item had a blank line, otherwise a sub-list is created.

##### List Item Paragraph Interruption Options

<!-- @formatter:off -->

- bullet item can interrupt a paragraph: `Parser.LISTS_BULLET_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.bulletItemInterruptsParagraph`
- ordered item can interrupt a paragraph: `Parser.LISTS_ORDERED_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.orderedItemInterruptsParagraph`
- ordered non 1 item can interrupt a paragraph: `Parser.LISTS_ORDERED_NON_ONE_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.orderedNonOneItemInterruptsParagraph`
- empty bullet item can interrupt a paragraph: `Parser.LISTS_EMPTY_BULLET_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.emptyBulletItemInterruptsParagraph`
- empty ordered item can interrupt a paragraph: `Parser.LISTS_EMPTY_ORDERED_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedItemInterruptsParagraph`
- empty ordered non 1 item can interrupt a paragraph: `Parser.LISTS_EMPTY_ORDERED_NON_ONE_ITEM_INTERRUPTS_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedNonOneItemInterruptsParagraph`
- bullet item can interrupt a paragraph of a list item: `Parser.LISTS_BULLET_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.bulletItemInterruptsItemParagraph`
- ordered item can interrupt a paragraph of a list item: `Parser.LISTS_ORDERED_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.orderedItemInterruptsItemParagraph`
- ordered non 1 item can interrupt a paragraph of a list item: `Parser.LISTS_ORDERED_NON_ONE_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.orderedNonOneItemInterruptsItemParagraph`
- empty bullet item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_BULLET_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyBulletItemInterruptsItemParagraph`
- empty ordered non 1 item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_ORDERED_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedItemInterruptsItemParagraph`
- empty ordered item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_ORDERED_NON_ONE_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedNonOneItemInterruptsItemParagraph`
- empty bullet sub-item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_BULLET_SUB_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyBulletSubItemInterruptsItemParagraph`
- empty ordered non 1 sub-item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_ORDERED_SUB_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedSubItemInterruptsItemParagraph`
- empty ordered sub-item can interrupt a paragraph of a list item: `Parser.LISTS_EMPTY_ORDERED_NON_ONE_SUB_ITEM_INTERRUPTS_ITEM_PARAGRAPH`, `ListOptions.itemInterrupt.emptyOrderedNonOneSubItemInterruptsItemParagraph`

<!-- @formatter:on -->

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
| HTML_BLOCK_OPEN_TAG_EOL           | `true`                          | When `false` will suppress EOL before HTML block tags which are automatically generated during html rendering.                                         |
| HTML_BLOCK_CLOSE_TAG_EOL          | `true`                          | When `false` will suppress EOL after HTML block tags which are automatically generated during html rendering.                                          |
| INDENT_SIZE                       | `0`                             | how many spaces to use for each indent level of nested tags                                                                                            |
| FENCED_CODE_LANGUAGE_CLASS_PREFIX | `"language-"`                   | prefix used for generating the `<code>` class for a fenced code block, only used if info is not empty                                                  |
| FENCED_CODE_NO_LANGUAGE_CLASS     | `""`                            | `<code>` class for `<code>` tag of indented code or fenced code block without info (language) specification                                            |
| PERCENT_ENCODE_URLS               | `false`                         | percent encode urls                                                                                                                                    |
| RECHECK_UNDEFINED_REFERENCES      | `false`                         | Recheck the existence of refences in `Parser.REFERENCES` for link and image refs marked undefined. Used when new references are added after parsing    |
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
| SUPPRESS_INLINE_HTML_COMMENTS     | value of `SUPPRESS_INLINE_HTML` | suppress html output for inline html comments                                                                                                          |
| TYPE                              | `"HTML"`                        | renderer type. Renderer type extensions can add their own. `JiraConverterExtension` defines `JIRA`                                                     |
| UNESCAPE_HTML_ENTITIES            | `true`                          | When `false` will leave HTML entities as is in the rendered HTML.                                                                                      |

:exclamation: All the escape and suppress options have dynamic default value. This allows you to
set the `ESCAPE_HTML` and have all html escaped. If you set a value of a specific key then the
set value will be used for that key. Similarly, comment affecting keys take their values from
the non-comment counterpart. If you want to exclude comments from being affected by suppression
or escaping then you need to set the corresponding comment key to `false` and set the
non-comment key to `true`.

### Formatting Module

Formatter renders the AST as markdown with various formatting options to clean up and make the
source consistent and possibly convert from one indentation rule set to another. Formatter API
allows extensions to provide and handle formatting options for custom nodes. See:
[[Markdown Formatter]]

### PDF Output Module

HTML to PDF conversion is done using [Open HTML To PDF] library by `PdfConverterExtension` in
`flexmark-pdf-converter` module.

[[Usage PDF Output|Usage#pdf-output]]

## Available Extensions

The following extensions are developed with this library, each in their own artifact.

Extension options are defined in their extension class.

### Abbreviation

Allows to create abbreviations which will be replaced in plain text into `<abbr></abbr>` tags or
optionally into `<a></a>` with titles for the abbreviation expansion.

Use class `AbbreviationExtension` from artifact `flexmark-ext-abbreviation`.

The following options are available:

Defined in `AbbreviationExtension` class:

| Static Field            | Default Value            | Description                                          |
|-------------------------|--------------------------|------------------------------------------------------|
| ABBREVIATIONS           | new repository           | repository for document's abbreviation definitions   |
| ABBREVIATIONS_KEEP      | `KeepType.FIRST`         | which duplicates to keep.                            |
| USE_LINKS               | `false`                  | use `<a>` instead of `<abb>` tags for rendering html |
| ABBREVIATIONS_PLACEMENT | `ElementPlacement.AS_IS` | formatting option see: [[Markdown Formatter]]        |
| ABBREVIATIONS_SORT      | `ElementPlacement.AS_IS` | formatting option see: [[Markdown Formatter]]        |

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

### Definition Lists

Converts definition syntax of [Php Markdown Extra Definition List] to `<dl></dl>` HTML and
corresponding AST nodes.

Definition items can be preceded by `:` or `~`, depending on the configured options.

Use class `DefinitionExtension` from artifact `flexmark-ext-definition`.

The following options are available:

Defined in `DefinitionExtension` class:

| Static Field                  | Default Value          | Description                                                                                               |
|-------------------------------|------------------------|-----------------------------------------------------------------------------------------------------------|
| COLON_MARKER                  | `true`                 | enable use of `:` as definition item marker                                                               |
| MARKER_SPACES                 | `1`                    | minimum number of spaces after definition item marker for valid definition item                           |
| TILDE_MARKER                  | `true`                 | enable use of `~` as definition item marker                                                               |
| DOUBLE_BLANK_LINE_BREAKS_LIST | `false`                | When true double blank line between definition item and next definition term will break a definition list |
| FORMAT_MARKER_SPACES          | `3`                    | formatting option see: [[Markdown Formatter]]                                                             |
| FORMAT_MARKER_TYPE            | `DefinitionMarker.ANY` | formatting option see: [[Markdown Formatter]]                                                             |

:information_source: this extension uses list parsing and indentation rules and will its best to
align list item and definition item parsing according to selected options. For non-fixed indent
family of parsers will use the definition item content indent column for sub-items, otherwise
uses the `Parser.LISTS_ITEM_INDENT` value for sub-items.

Wiki: [[Definition List Extension]]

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

emoji shortcuts using Emoji-Cheat-Sheet.com http://www.emoji-cheat-sheet.com/

### Footnotes

Allows to create footnote references in the document with footnotes at the bottom of the
document with links from footnote references to footnotes and reverse.

Converts: `[^footnote]` and `[^footnote]: footnote definition` to footnotes in the document.

Use class `FootnoteExtension` from artifact `flexmark-ext-footnotes`.

The following options are available:

Defined in `FootnoteExtension` class:

| Static Field                 | Default Value            | Description                                                                                    |
|------------------------------|--------------------------|------------------------------------------------------------------------------------------------|
| FOOTNOTES                    | new repository           | repository for document's footnote definitions                                                 |
| FOOTNOTES_KEEP               | `KeepType.FIRST`         | which duplicates to keep.                                                                      |
| FOOTNOTE_REF_PREFIX          | `""`                     | Prefix to use when rendering footnote reference.                                               |
| FOOTNOTE_REF_SUFFIX          | `""`                     | Suffix to use when rendering footnote reference.                                               |
| FOOTNOTE_BACK_REF_STRING     | `"&#8617;"`              | String to use for the link text on the footnote back link to text, default: &#8617;            |
| FOOTNOTE_LINK_REF_CLASS      | `"footnote-ref"`         | String to use for the class attribute of the link used to render the footnote reference        |
| FOOTNOTE_BACK_LINK_REF_CLASS | `"footnote-backref"`     | String to use for the class attribute of the link used to render the link back to the footnote |
| FOOTNOTE_PLACEMENT           | `ElementPlacement.AS_IS` | formatting option see: [[Markdown Formatter]]                                                  |
| FOOTNOTE_SORT                | `ElementPlacement.AS_IS` | formatting option see: [[Markdown Formatter]]                                                  |

### Gfm-Issues

Enables Gfm issue reference parsing in the form of `#123`

Use class `GfmIssuesExtension` in artifact `flexmark-ext-gfm-issues`.

The following options are available:

Defined in `GfmIssuesExtension` class:

<!-- @formatter:off -->

* `GIT_HUB_ISSUES_URL_ROOT` : default `"issues"` override root used for generating the URL
* `GIT_HUB_ISSUE_URL_PREFIX` : default `"/"` override prefix used for appending the issue number to URL
* `GIT_HUB_ISSUE_URL_SUFFIX` : default `""` override suffix used for appending the issue number to URL
* `GIT_HUB_ISSUE_HTML_PREFIX` : default `""` override HTML to use as prefix for the issue text
* `GIT_HUB_ISSUE_HTML_SUFFIX` : default `""` override HTML to use as suffix for the issue text

<!-- @formatter:on -->

### Gfm-Strikethrough/Subscript

Enables strikethrough of text by enclosing it in `~~`. For example, in `hey ~~you~~`, `you` will
be rendered as strikethrough text.

Use class `StrikethroughExtension` in artifact `flexmark-ext-gfm-strikethrough`.

Enables subscript of text by enclosing it in `~`. For example, in `hey ~you~`, `you` will be
rendered as subscript text.

Use class `SubscriptExtension` in artifact `flexmark-ext-gfm-strikethrough`.

To enables both subscript and strike through:

Use class `StrikethroughSubscriptExtension` in artifact `flexmark-ext-gfm-strikethrough`.

:warning: Only one of these extensions can be included in the extension list. If you want both
strikethrough and subscript use the `StrikethroughSubscriptExtension`.

The following options are available:

Defined in `StrikethroughSubscriptExtension` class:

* `STRIKETHROUGH_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping
  style, if null then no override
* `STRIKETHROUGH_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping
  style, if null then no override
* `SUBSCRIPT_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping style,
  if null then no override
* `SUBSCRIPT_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping style,
  if null then no override

### Gfm-TaskList

Enables list items based task lists using: `[ ]`, `[x]` or `[X]`

Use class `TaskListExtension` in artifact `flexmark-ext-gfm-tasklist`.

The following options are available:

Defined in `TaskListExtension` class:

| Static Field               | Default Value                                                                                                                                                                                 | Description                                                                         |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| ITEM_DONE_MARKER           | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`checked="checked"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled" />` | string to use for the item done marker html.                                        |
| ITEM_NOT_DONE_MARKER       | `<input`<br>&nbsp;&nbsp;&nbsp;`type="checkbox"`<br>&nbsp;&nbsp;&nbsp;`class="task-list-item-checkbox"`<br>&nbsp;&nbsp;&nbsp;`disabled="disabled" />`                                          | string to use for the item not done marker html.                                    |
| ITEM_CLASS                 | `"task-list-item"`                                                                                                                                                                            | tight list item class attribute                                                     |
| LOOSE_ITEM_CLASS           | value of `ITEM_CLASS`                                                                                                                                                                         | loose list item class attribute, if not set then will use value of tight item class |
| PARAGRAPH_CLASS            | `""`                                                                                                                                                                                          | p tag class attribute, only applies to loose list items                             |
| FORMAT_LIST_ITEM_CASE      | `TaskListItemCase.AS_IS`                                                                                                                                                                      | formatting option see: [[Markdown Formatter]]                                       |
| FORMAT_LIST_ITEM_PLACEMENT | `TaskListItemPlacement.AS_IS`                                                                                                                                                                 | formatting option see: [[Markdown Formatter]]                                       |

* `TaskListItemCase`
  *  `AS_IS`: no change
  *  `LOWERCASE`: change `[X]` to `[x]`
  *  `UPPERCASE`: change `[x]` to `[X]`

* `TaskListItemPlacement`
  * `AS_IS`: no change
  * `INCOMPLETE_FIRST`: sort all lists to put incomplete task items first
  * `INCOMPLETE_NESTED_FIRST`: sort all lists to put incomplete task items or items with
    incomplete task sub-items first
  * `COMPLETE_TO_NON_TASK`: sort all lists to put incomplete task items first and change
    complete task items to non-task items
  * `COMPLETE_NESTED_TO_NON_TASK`: sort all lists to put incomplete task items or items with
    incomplete task sub-items first and change complete task items to non-task items

### Gfm-Users

Enables Gfm user reference parsing in the form of `#123`

Use class `GfmUsersExtension` in artifact `flexmark-ext-gfm-users`.

The following options are available:

Defined in `GfmUsersExtension` class:

<!-- @formatter:off -->

* `GIT_HUB_USERS_URL_ROOT` : default `"https://github.com"` override root used for generating the URL
* `GIT_HUB_USER_URL_PREFIX` : default `"/"` override prefix used for appending the user name to URL
* `GIT_HUB_USER_URL_SUFFIX` : default `""` override suffix used for appending the user name to URL
* `GIT_HUB_USER_HTML_PREFIX` : default `"<strong>"` override HTML to use as prefix for the user name text
* `GIT_HUB_USER_HTML_SUFFIX` : default `"</strong>"` override HTML to use as suffix for the user name text

<!-- @formatter:on -->

### Html To Markdown

Not really and extension but useful if you need to convert HTML to Markdown.

Converts HTML to Markdown, assumes all non-application specific extensions are going to be used:

* abbreviations
* aside
* block quotes
* bold, italic, inline code
* bullet and numbered lists
* definition
* fenced code
* strike through
* subscript
* superscript
* tables
* Gfm Task list item
* will also handle conversion for multi-line URL images

Use class `FlexmarkHtmlParser` in artifact `flexmark-html-parser`.

options for output control, pass via `DataHolder` taking method `parse()` method. The following
options are available:

Defined in `TaskListExtension` class:

* `FlexmarkHtmlParser.LIST_CONTENT_INDENT`, default `true`, continuation lines of list items and
  definitions indent to content column otherwise 4 spaces
* `FlexmarkHtmlParser.SETEXT_HEADINGS`, default `true`, if true then use Setext headings for h1
  and h2
* `FlexmarkHtmlParser.OUTPUT_UNKNOWN_TAGS`, default `false`, when true unprocessed tags will be
  output, otherwise they are ignored
* `FlexmarkHtmlParser.ORDERED_LIST_DELIMITER`, default `'.'`, delimiter for ordered items
* `FlexmarkHtmlParser.UNORDERED_LIST_DELIMITER`, default `'*'`, delimiter for unordered list
  items
* `FlexmarkHtmlParser.DEFINITION_MARKER_SPACES`, default `3`, min spaces after `:` for
  definitions
* `FlexmarkHtmlParser.MIN_TABLE_SEPARATOR_COLUMN_WIDTH`, default `1`, min 1, minimum number of
  `-` in separator column, excluding alignment colons `:`
* `FlexmarkHtmlParser.MIN_TABLE_SEPARATOR_DASHES`, default `3`, min 3, minimum separator column
  width, including alignment colons `:`
* `FlexmarkHtmlParser.MIN_SETEXT_HEADING_MARKER_LENGTH`, default `3`, min 3, minimum setext
  heading marker length
* `FlexmarkHtmlParser.CODE_INDENT`, default 4 spaces, indent to use for indented code
* `FlexmarkHtmlParser.EOL_IN_TITLE_ATTRIBUTE`, default `" "`, string to use in place of EOL in
  image and link title attribute.
* `FlexmarkHtmlParser.NBSP_TEXT`, default `" "`, string to use in place of non-break-space
* `FlexmarkHtmlParser.THEMATIC_BREAK`, default `"*** ** * ** ***"`, `<hr>` replacement
* `FlexmarkHtmlParser.RENDER_COMMENTS`, default `false`. When set to true HTML comments will be
  rendered in the Markdown.
* `FlexmarkHtmlParser.DOT_ONLY_NUMERIC_LISTS`, default `true`. When set to false closing
  parenthesis as a list delimiter will be used in Markdown if present in MS-Word style list.
  Otherwise parenthesis delimited list will be converted to dot `.`.

Uses the excellent [jsoup](https://jsoup.org/) HTML parsing library and emoji shortcuts using
[Emoji-Cheat-Sheet.com](http://www.emoji-cheat-sheet.com/)

### Ins

Enables ins tagging of text by enclosing it in `++`. For example, in `hey ++you++`, `you` will
be rendered as inserted text.

Use class `InsExtension` in artifact `flexmark-ext-ins`.

The following options are available:

Defined in `InsExtension` class:

* `INS_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping style, if
  null then no override
* `INS_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping style, if
  null then no override

### Jekyll Tags

Allows rendering of Jekyll `{% tag %}` with and without parameters.

Use class `JekyllTagExtension` in artifact `flexmark-ext-jekyll-tag`.

:information_source: you can process the include tags and add the content of these files to the
`INCLUDED_HTML` map so that the content is rendered. If the included content starts off as
Markdown and may contain references that are used by the document which includes the file, then
you can transfer the references from the included document to the including document using the
`Parser.transferReferences(Document, Document)`

The following options are available:

Defined in `JekyllTagExtension` class:

| Static Field       | Default Value                | Description                                                                                            |
|--------------------|------------------------------|--------------------------------------------------------------------------------------------------------|
| ENABLE_INLINE_TAGS | `true`                       | parse inline tags.                                                                                     |
| ENABLE_BLOCK_TAGS  | `true`                       | parse block tags.                                                                                      |
| ENABLE_RENDERING   | `false`                      | render tags as text                                                                                    |
| INCLUDED_HTML      | `(Map<String, String>)null`  | map of include tag parameter string to HTML content to be used to replace the tag element in rendering |
| LIST_INCLUDES_ONLY | `true`                       | only add include tags to TAG_LIST if true, else add all tags                                           |
| TAG_LIST           | `new ArrayList<JekyllTag>()` | list of all jekyll tags in the document                                                                |

### Jira-Converter

Allows rendering of the markdown AST as JIRA formatted text

Use class `JiraConverterExtension` in artifact `flexmark-jira-converter`.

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

### Superscript

Enables ins tagging of text by enclosing it in `^`. For example, in `hey ^you^`, `you` will be
rendered as superscript text.

Use class `SuperscriptExtension` in artifact `flexmark-ext-superscript`.

The following options are available:

Defined in `SuperscriptExtension` class:

* `SUPERSCRIPT_STYLE_HTML_OPEN` : default `(String)null` override HTML to use for wrapping
  style, if null then no override
* `SUPERSCRIPT_STYLE_HTML_CLOSE` : default `(String)null` override HTML to use for wrapping
  style, if null then no override

### Tables

Enables tables using pipes as in [GitHub Flavored Markdown][gfm-tables]. With added options to
handle column span syntax, ability to have more than one header row, disparate column numbers
between rows, etc.

Use class `TablesExtension` in artifact `flexmark-ext-gfm-tables`.

The following options are available:

Defined in `TablesExtension` class:

| Static Field                  | Default Value             | Description                                                                                                                                    |
|-------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| MIN_HEADER_ROWS               | `0`                       | minimum number of header rows                                                                                                                  |
| MAX_HEADER_ROWS               | `Integer.MAX_INTEGER`     | maximum number of header rows                                                                                                                  |
| HEADER_SEPARATOR_COLUMN_MATCH | `false`                   | when true only tables whose header lines contain the same number of columns as the separator line will be recognized                           |
| APPEND_MISSING_COLUMNS        | `false`                   | whether table body columns should be at least the number or header columns                                                                     |
| DISCARD_EXTRA_COLUMNS         | `false`                   | whether to discard body columns that are beyond what is defined in the header                                                                  |
| COLUMN_SPANS                  | `true`                    | treat consecutive pipes at the end of a column as defining spanning column.                                                                    |
| WITH_CAPTION                  | `true`                    | when true will parse table caption line, line after table with format `[` ... `]`                                                              |
| CLASS_NAME                    | ``                        | class name to use on tables                                                                                                                    |
| FORMAT_LEAD_TRAIL_PIPES       | `true`                    | formatting option when enabled adds opening and closing pipes on table rows, see: [[Markdown Formatter]]                                       |
| FORMAT_SPACE_AROUND_PIPE      | `true`                    | formatting option when enabled adds space around cell text, see: [[Markdown Formatter]]                                                        |
| FORMAT_ADJUST_COLUMN_WIDTH    | `true`                    | expand columns to align column pipes across rows, formatting option see: [[Markdown Formatter]]                                                |
| FORMAT_APPLY_COLUMN_ALIGNMENT | `true`                    | when `true` and `FORMAT_ADJUST_COLUMN_WIDTH` is `true` then apply column alignment to cell text, formatting option see: [[Markdown Formatter]] |
| FORMAT_FILL_MISSING_COLUMNS   | `false`                   | when true add columns to make all rows have same number of columns, formatting option see: [[Markdown Formatter]]                              |
| FORMAT_REMOVE_CAPTION         | `false`                   | when true table caption is removed, formatting option when enabled removes table caption, see: [[Markdown Formatter]]                          |
| FORMAT_LEFT_ALIGN_MARKER      | `DiscretionaryText.AS_IS` | how to handle the left align `:` in output, formatting option see: [[Markdown Formatter]]                                                      |

* `DiscretionaryText`
  *  `AS_IS`: no change
  *  `ADD`: add to columns which have no alignment
  *  `REMOVE`: remove from columns which have left alignment

When used with `Formatter` renderer with default options will convert:

```markdown
day|time|spent
:---|:---:|--:
nov. 2. tue|10:00|4h 40m
nov. 3. thu|11:00|4h
nov. 7. mon|10:20|4h 20m
total:|| **13h**
```

to

```markdown
| day         | time  |   spent |
|:------------|:-----:|--------:|
| nov. 2. tue | 10:00 |  4h 40m |
| nov. 3. thu | 11:00 |      4h |
| nov. 7. mon | 10:20 |  4h 20m |
| total:             || **13h** |

```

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

   * `levels=levelList` where level list is a comma separated list of levels or ranges. Default
     is to include heading levels 2 and 3. Examples:
     * `levels=4` include levels 2,3 and 4
     * `levels=2-4` include levels 2,3 and 4. same as `levels=4`
     * `levels=2-4,5` include levels 2,3,4 and 5
     * `levels=1,3` include levels 1 and 3

   * `html` simulated TOC only, generate HTML version of the TOC content

   * `markdown` simulated TOC only, generate Markdown version of the TOC content

   * `text` to only include the text of the heading

   * `formatted` to include text and inline formatting

   * `bullet` to use a bullet list for the TOC items

   * `numbered` to use a numbered list for TOC items

   * `hierarchy`: hierarchical list of headings

   * `flat`: flat list of headings

   * `reversed`: flat reversed list of headings

   * `increasing`: flat, alphabetically increasing by heading text

   * `decreasing`: flat, alphabetically decreasing by heading text

2. `"Title"` specifies the text for the table of contents heading. If omitted or blank then no
   heading will be generated for the table of contents. `#` prefix in the title will specify the
   header level to use for the heading above the table of contents listing. If no `#` prefix is
   used then the heading level will be taken from `SimTocExtension.TITLE_LEVEL` option.

The lines after the `[TOC]: #` tag are intended to be updated to reflect the content of the
document. The child node `SimTocContent` represents the text which is to be replaced with an
updated table of contents.

Use class `TocExtension` or `SimTocExtension` in artifact `flexmark-ext-toc`.

The following options are available:

Defined in `TocExtension` class:

| Static Field | Default Value | Description                                                                                                                                |
|--------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| LEVELS       | `0x00C0`      | bit mask of header levels to include in the TOC, 1 << header_level, use `TocOptions.getLevels(int...)` and pass in a list of header levels |
| IS_TEXT_ONLY | `false`       | rendered table of contents only uses the heading element's text, emphasis and other inline processing is ignored.                          |
| IS_NUMBERED  | `false`       | use ordered lists to generate the list of headings                                                                                         |

Defined in `SimTocExtension` class:

| Static Field        | Default Value | Description                                                                                                                                              |
|---------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| * LEVELS            | `0x00C0`      | bit mask of header levels to include in the TOC, 1 << header_level, use `TocOptions.getLevels(int...)` and pass in a list of header levels               |
| * IS_TEXT_ONLY      | `false`       | rendered table of contents only uses the heading element's text, emphasis and other inline processing is ignored.                                        |
| * IS_NUMBERED       | `false`       | use ordered lists to generate the list of headings                                                                                                       |
| IS_HTML             | `false`       | use HTML version of the TOC to generate the Content text, otherwise Markdown (only applies to post processing of the file that you must provide)         |
| TITLE_LEVEL         | 1             | default heading level for the title of the table of contents if one is not specified in the title string  with prefixed `#`'s                            |
| TITLE               | `false`       | default text for the table of contents title if one is not specified with the element                                                                    |
| AST_INCLUDE_OPTIONS | `false`       | include style option defined in the sim TOC element as part of the AST. default style are not included in the ast, style is available in the SimTocBlock |

\* :warning: These keys are references to the keys in the TocExtension. The two sets refer to
the same data points in the data set.

### Typographic

Converts plain text to typographic characters for:

Use class `TypographicExtension` in artifact `flexmark-ext-typographic`.

The following options are available:

Defined in `TypographicExtension` class:

| Static Field           | Default Value | Description                                                                      |
|------------------------|---------------|----------------------------------------------------------------------------------|
| ENABLE_QUOTES          | `true`        | process quotes `"`, `'`, `<<`, `>>`                                              |
| ENABLE_SMARTS          | `true`        | process smarts: `'`, `...`, `. . .`, `--`, `---`                                 |
| ANGLE_QUOTE_CLOSE      | `"&raquo;"`   | what to use for corresponding typographic sequence                               |
| ANGLE_QUOTE_OPEN       | `"&laquo;"`   | what to use for corresponding typographic sequence                               |
| ANGLE_QUOTE_UNMATCHED  | `null`        | what to use when neither opening nor closing sequence or null if to leave as is. |
| DOUBLE_QUOTE_CLOSE     | `"&rdquo;"`   | what to use for corresponding typographic sequence                               |
| DOUBLE_QUOTE_OPEN      | `"&ldquo;"`   | what to use for corresponding typographic sequence                               |
| DOUBLE_QUOTE_UNMATCHED | `null`        | what to use when neither opening nor closing sequence or null if to leave as is. |
| ELLIPSIS               | `"&hellip;"`  | what to use for corresponding typographic sequence                               |
| ELLIPSIS_SPACED        | `"&hellip;"`  | what to use for corresponding typographic sequence                               |
| EM_DASH                | `"&mdash;"`   | what to use for corresponding typographic sequence                               |
| EN_DASH                | `"&ndash;"`   | what to use for corresponding typographic sequence                               |
| SINGLE_QUOTE_CLOSE     | `"&rsquo;"`   | what to use for corresponding typographic sequence                               |
| SINGLE_QUOTE_OPEN      | `"&lsquo;"`   | what to use for corresponding typographic sequence                               |
| SINGLE_QUOTE_UNMATCHED | `"&rsquo;"`   | what to use when neither opening nor closing sequence or null if to leave as is. |

### WikiLinks

Enables wiki links `[[page reference]]` and optionally wiki images `![[image reference]]`

To properly resolve wiki link to URL you will most likely need to implement a custom link
resolver to handle the logic of your project. Please see:
[PegdownCustomLinkResolverOptions](https://github.com/vsch/flexmark-java/blob/master/flexmark-java-samples/src/com/vladsch/flexmark/samples/PegdownCustomLinkResolverOptions.java)

Use class `WikiLinkExtension` in artifact `flexmark-ext-wikilink`.

The following options are available:

Defined in `WikiLinkExtension` class:

| Static Field         | Default Value | Description                                                                                                                                             |
|----------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| ALLOW_INLINES        | `false`       | to allow delimiter processing in text part when `|` is used, or when combined text and page ref in the contained text.                                  |
| DISABLE_RENDERING    | `false`       | disables wiki link rendering if true wiki links render the text of the node. Used to parse WikiLinks into the AST but not render them in the HTML       |
| IMAGE_LINKS          | `false`       | enables wiki image link format `![[]]` same as wiki links but with a `!` prefix, alt text is same as wiki link text and affected by `LINK_FIRST_SYNTAX` |
| IMAGE_PREFIX         | `""`          | Prefix to add to the to generated link URL                                                                                                              |
| IMAGE_FILE_EXTENSION | `""`          | Extension to append to generated link URL                                                                                                               |
| LINK_FIRST_SYNTAX    | `false`       | When two part syntax is used `[[first|second]]`, true if the link part comes first, Creole syntax; or false when text comes first, GFM syntax           |
| LINK_PREFIX          | `""`          | Prefix to add to the to generated link URL                                                                                                              |
| LINK_FILE_EXTENSION  | `""`          | Extension to append to generated link URL                                                                                                               |

### XWiki Macro Extension

Application provided macros of the form `{{macroName}}content{{/macroName}}` or the block macro
form:

```markdown
{{macroName}}
content
{{/macroName}}
```

Use class `MacroExtension` in artifact `flexmark-ext-xwiki-macros`.

The following options are available:

Defined in `MacroExtension` class:

| Static Field         | Default Value | Description                             |
|----------------------|---------------|-----------------------------------------|
| ENABLE_INLINE_MACROS | `true`        | enable inline macro processing          |
| ENABLE_BLOCK_MACROS  | `true`        | enable block macro processing           |
| ENABLE_RENDERING     | `false`       | enable rendering of macro nodes as text |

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

### YouTrack-Converter

Allows rendering of the markdown AST as YouTrack formatted text

Use class `YouTrackConverterExtension` in artifact `flexmark-youtrack-converter`.

No options are defined. Extensions that do no support YouTrack formatting will not generate any
output for their corresponding nodes.

[autolink-java]: https://github.com/robinst/autolink-java
[Emoji-Cheat-Sheet.com]: http://www.emoji-cheat-sheet.com/
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.vladsch.flexmark%22
[Open HTML To PDF]: https://github.com/danfickle/openhtmltopdf
[Php Markdown Extra Definition List]: https://michelf.ca/projects/php-markdown/extra/#def-list
[CommonMark]: http://commonmark.org/
[commonmark.js]: https://github.com/jgm/commonmark.js
[Markdown]: https://daringfireball.net/projects/markdown/
[Semantic Versioning]: http://semver.org/

