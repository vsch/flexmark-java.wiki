## ![flexmark icon logo] flexmark-java

Java library for parsing and rendering [Markdown] text according to the [CommonMark]
specification with many extensions. Originally written as a replacement for [pegdown] parser
used in [Markdown Navigator] plugin for [JetBrains] line of IDEs.

Provides classes for parsing input to an abstract syntax tree of nodes (AST), visiting and
manipulating nodes, and rendering to HTML. It is a rework of [commonmark-java] to generate AST
that represents markdown source elements with full source offset details for every character in
the element's AST which allows recreating the original source or using it for syntax
highlighting.

It has a similar API to [commonmark-java] and many added extensions and enhancements to the core
with the following features:

* Small (minimal dependencies)
* Fast, about 30x faster than pegdown, 10x faster than [intellij-markdown] and only about
  35%-50% slower than [commonmark-java] after adding source tracking and other markdown
  emulation modes.
* Flexible: custom block parsers, delimiter parsers, manipulate the AST after parsing, customize
  HTML rendering, roll your own option for everything.
* Extensible with tables, strikethrough, auto-links and other extensions included out of the
  box.
* Complete source position tracking in the AST with all markdown source elements represented and
  source offset for every non-space character in the source available
* Universal options API used to to configure parser, renderer and extensions.
* Practically all behavior of the core parser can be modified, including disabling and replacing
  core block parsers and default inline processing.

### Wiki Topics

* [[Usage]]
* [[Pegdown Migration]]
* [[Extensions]]
* [[Markdown Formatter]]
* [[Writing Extensions]]
* [[Testing]]
* [[Basic Benchmarks]]

### Requirements

* Java 7 or above
* Android compatibility to be added
* The project is on Maven: `com.vladsch.flexmark`
* The core has no dependencies; for extensions, see below

  The API is still evolving to accommodate new extensions and functionality.

### Feature Comparison

| Feature                                                                          | flexmark-java                                                    | commmonmark-java                                                  | pegdown                                                              |
|----------------------------------------------------------------------------------|:-----------------------------------------------------------------|:------------------------------------------------------------------|:---------------------------------------------------------------------|
| Relative parse time (less is better)                                             | :heavy_check_mark: 1x                                            | :heavy_check_mark: 0.6x to 0.7x                                   | :x: 25x average, 20,000x to ∞ for pathological input [(2)](#2)       |
| All source elements in the AST                                                   | :heavy_check_mark:                                               | :heavy_check_mark:                                                | :heavy_check_mark:                                                   |
| AST elements with source position                                                | :heavy_check_mark:                                               | :x:                                                               | :heavy_check_mark: with some errors and idiosyncrasies               |
| AST can be easily manipulated                                                    | :heavy_check_mark: AST post processing is an extension mechanism | :heavy_check_mark: AST post processing is an extension mechanism  | :x: not an option. No node's parent information, children as List<>. |
| AST elements have detailed source position for all parts                         | :heavy_check_mark:                                               | :x:                                                               | :x: only node start/end                                              |
| Can disable core parsing features                                                | :heavy_check_mark:                                               | :x:                                                               | :x:                                                                  |
| Core parser implemented via the extension API                                    | :heavy_check_mark:                                               | :x: `instanceOf` tests for specific block parser and node classes | :x: core exposes few extension points                                |
| Easy to understand and modify parser implementation                              | :heavy_check_mark:                                               | :heavy_check_mark:                                                | :x: one massive PEG parser with complex interactions [(2)](#2)       |
| Parsing of block elements is independent from each other                         | :heavy_check_mark: [(1)](#1)                                     | :heavy_check_mark: [(1)](#1)                                      | :x: everything in one PEG grammar                                    |
| Uniform configuration across: parser, renderer and all extensions                | :heavy_check_mark:                                               | :x: none beyond extension list                                    | :x: `int` bit flags for core, none for extensions                    |
| Parsing performance optimized for use with extensions                            | :heavy_check_mark:                                               | :x: parsing performance for core, extensions do what they can     | :x: performance is not a feature                                     |
| Feature rich with many configuration options and extensions out of the box       | :heavy_check_mark:                                               | :x: limited extensions, no options                                | :heavy_check_mark:                                                   |
| Dependency definitions for processors to guarantee the right order of processing | :heavy_check_mark:                                               | :x: order specified by extension list ordering, error prone       | :x: not applicable, core defines where extension processing is added |

<!--
|  | :x: | :x: | :x: |
|  | :x: | :x: | :x: |
|  | :x: | :x: | :x: |
|  | :x: | :x: | :x: |
|  | :x: | :x: | :x: |
|--|:----|:----|:----|
|  | :x: | :x: | :x: |
-->

###### (1)

pathological input of 10,000 `[` parses in 11ms, 10,000 nested `[` `]` parse in 450ms

###### (2)

pathological input of 17 `[` parses in 650ms, 18 `[` in 1300ms

### History

The motivation for creating this project was to replace [pegdown] as the parser for
[Markdown Navigator] plugin for [JetBrains] line of IDEs. [pegdown] has many performance issues
that cannot be resolved because of its implementation. Additionally, [pegdown] parsing of
markdown elements interact with each other and it can only parse the full file with no ability
to mark a spot beyond which no roll back should occur. For some sources this causes [pegdown] to
go into exponential parse times and in a few cases into infinite parsing loops which could only
be resolved by changing the grammar to be no longer markdown compatible.

Since I needed to implement a lot of extensions to make this parser a superset of [pegdown] I
wanted to improve the ability of extensions to modify the behaviour of the parser to allow
implementation of any markdown dialect through the extension mechanism. I also wanted to remove
boiler plate code and make tests in extensions use the [commonmark] spec.txt format but with the
addition of having the AST as part of the test so that the AST could be validated for every
construct and every extension.

The end goal is to have a parser that can be easily extended to be compatible with major
processor families and individual processor variations:

* [CommonMark] for latest implemented spec, currently [CommonMark (spec 0.28)]
  * [ ] &nbsp;[League/CommonMark]
  * [CommonMark (spec 0.27)] for specific version compatibility
  * [CommonMark (spec 0.28)] for specific version compatibility
  * [GitHub] Comments
* [Kramdown]
  * [ ] &nbsp;[Jekyll]
* [Markdown.pl][Markdown]
  * [ ] &nbsp;[Php Markdown Extra]
  * [GitHub] Docs
* FixedIndent
  * [MultiMarkdown]
  * [Pegdown]

Despite its name, commonmark is neither a superset nor a subset of other markdown flavors.
Rather, it proposes a standard, unambiguous syntax specification for the original, "core"
Markdown, thus effectively introducing yet another flavor. While flexmark is by default
commonmark compliant, its parser can be tweaked in various ways. The sets of tweaks required to
emulate the most commonly used markdown parsers around are available in flexmark as
ParserEmulationProfiles.

As the name ParserEmulationProfile implies, it's only the parser that is adjusted to the
specific markdown flavor. Applying the profile does not add features beyond those available in
commonmark. If you want to use flexmark to fully emulate another markdown processor's behavior,
you have to adjust the parser and configure the flexmark extensions that provide the additional
features available in the parser that you want to emulate.

[CommonMark]: http://commonmark.org/
[CommonMark (spec 0.27)]: http://spec.commonmark.org/0.27/
[CommonMark (spec 0.28)]: http://spec.commonmark.org/0.28/
[commonmark-java]: https://github.com/atlassian/commonmark-java
[flexmark icon logo]: https://github.com/vsch/flexmark-java/raw/master/assets/images/flexmark-icon-logo.png
[GitHub]: https://github.com/vsch/laravel-translation-manager
[intellij-markdown]: https://github.com/valich/intellij-markdown
[Jekyll]: https://jekyllrb.com
[JetBrains]: https://plugins.jetbrains.com
[Kramdown]: http://kramdown.gettalong.org/
[League/CommonMark]: https://github.com/thephpleague/commonmark
[Markdown]: https://daringfireball.net/projects/markdown/
[Markdown Navigator]: http://vladsch.com/product/markdown-navigator
[MultiMarkdown]: http://fletcherpenney.net/multimarkdown/
[pegdown]: http://pegdown.org
[PHP Markdown Extra]: http://michelf.com/projects/php-markdown/extra/#abbr
[.gitignore]: http://hsz.mobi
[Android Studio]: http://developer.android.com/sdk/installing/studio.html
[AppCode]: http://www.jetbrains.com/objc
[autolink-java]: https://github.com/robinst/autolink-java
[CLion]: https://www.jetbrains.com/clion
[commonmark.js]: https://github.com/jgm/commonmark.js
[commonMarkSpec.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/commonMarkSpec.md
[Craig's List]: http://montreal.en.craigslist.ca/
[DataGrip]: https://www.jetbrains.com/datagrip
[flexmark-java]: https://github.com/vsch/flexmark-java
[flexmark-java on Maven]: https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.vladsch.flexmark%22
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
[GitHub Flavoured Markdown]: https://help.github.com/articles/basic-writing-and-formatting-syntax/
[GitHub Issues page]: issues
[hang-pegdown.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown.md
[hang-pegdown2.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown2.md
[idea-markdown]: https://github.com/nicoulaj/idea-markdown
[IntelliJ IDEA]: http://www.jetbrains.com/idea
[JetBrains plugin comment and rate page]: https://plugins.jetbrains.com/plugin/writeComment?pr=&pluginId=7896
[JetBrains plugin page]: https://plugins.jetbrains.com/plugin?pr=&pluginId=7896
[Kotlin]: http://kotlinlang.org
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.atlassian.commonmark%22
[Maven Central status]: https://img.shields.io/maven-central/v/com.vladsch.flexmark/flexmark.svg
[nicoulaj]: https://github.com/nicoulaj
[nicoulaj/idea-markdown plugin]: https://github.com/nicoulaj/idea-markdown
[Pandoc]: http://pandoc.org/MANUAL.html#pandocs-markdown
[PhpExtra]: https://michelf.ca/projects/php-markdown/extra/
[PhpStorm]: http://www.jetbrains.com/phpstorm
[Pipe Table Formatter]: https://github.com/anton-dev-ua/PipeTableFormatter
[PyCharm]: http://www.jetbrains.com/pycharm
[RubyMine]: http://www.jetbrains.com/ruby
[Semantic Versioning]: http://semver.org/
[sirthias]: https://github.com/sirthias
[spec.txt]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/spec.md
[table.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/table.md
[VERSION.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/VERSION.md
[vsch/pegdown]: https://github.com/vsch/pegdown/tree/develop
[WebStorm]: http://www.jetbrains.com/webstorm
[wrap.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/wrap.md

