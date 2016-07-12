
## ![](raw/master/assets/images/flexmark-icon-logo.png) flexmark-java

Java library for parsing and rendering [Markdown] text according to the [CommonMark]
specification (and some extensions).

Provides classes for parsing input to an abstract syntax tree of nodes (AST), visiting and
manipulating nodes, and rendering to HTML. It is a rework of [commonmark-java] to generate AST
which allows recreating the original source, full source position references for all nodes and
easier JetBrains Open API PsiTree generation.

It has a similar API to [commonmark-java] and many added extensions and enhancements to the core
with the following features:

* Small (minimal dependencies)
* Fast, about 25 times faster than pegdown and 10 times faster than [intellij-markdown] only
  about 35%-40% slower than [commonmark-java] after adding easy source tracking  
* Flexible (manipulate the AST after parsing, customize HTML rendering)
* Extensible (tables, strikethrough, autolinks and more, see below)
* Complete source position tracking in the AST with all source elements represented in the AST
* Extensible common options setting mechanism to allow easy parser, renderer and extension
  behaviour modification.
* Practically all behavior of the core parser can be modified, including the default
  InlineParser.

### Requirements

* Java 8 or above
* The core has no dependencies; for extensions, see below

### Comparison Chart

| Feature                                                                          | flexmark-java                                                    | commmonmark-java                                                 | pegdown                                                              |
|----------------------------------------------------------------------------------|:-----------------------------------------------------------------|:-----------------------------------------------------------------|:---------------------------------------------------------------------|
| Relative parse time (less is better)                                             | 1x                                                               | 0.6x to 0.7x                                                     | 25x average, 20,000x to ∞ for pathological input [(2)](#2)           |
| All source elements in the AST                                                   | :heavy_check_mark:                                               | :x:                                                              | :heavy_check_mark:                                                   |
| AST elements with source position                                                | :heavy_check_mark:                                               | :x:                                                              | :heavy_check_mark: with some errors and idiosyncrasies               |
| AST can be easily manipulated                                                    | :heavy_check_mark: AST post processing is an extension mechanism | :heavy_check_mark: AST post processing is an extension mechanism | :x: not an option. No node's parent information, children as List<>. |
| AST elements have detailed source position for all parts                         | :heavy_check_mark:                                               | :x:                                                              | :x: only node start/end                                              |
| Can disable core parsing features                                                | :heavy_check_mark:                                               | :x:                                                              | :x:                                                                  |
| Core parser implemented via the extension API                                    | :heavy_check_mark:                                               | :x:                                                              | :x:                                                                  |
| Easy to understand and modify parser implementation                              | :heavy_check_mark:                                               | :heavy_check_mark:                                               | :x: one massive PEG parser with complex interactions [(2)](#2)       |
| Parsing of block elements is independent from each other                         | :heavy_check_mark: [(1)](#1)                                     | :heavy_check_mark: [(1)](#1)                                     | :x: everything in one PEG grammar                                    |
| Uniform configuration across: parser, renderer and all extensions                | :heavy_check_mark:                                               | :x: none beyond extension list                                   | :x: bit mask for core, none for extensions                           |
| Parsing performance optimized for use with extensions                            | :heavy_check_mark:                                               | :x: parsing performance for core, extensions do what they can    | :x: performance is not a feature                                     |
| Feature rich with many configuration options and extensions out of the box       | :heavy_check_mark:                                               | :x: limited extensions, no options                               | :heavy_check_mark:                                                   |
| Dependency definitions for processors to guarantee the right order of processing | :heavy_check_mark:                                               | :x: order specified by extension list ordering, error prone      | :x: not applicable, core defines where extension processing is added |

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
[Markdown Navigator] plugin for JetBrains line of IDEs. [pegdown] has many performance issues
that cannot be resolved because of its implementation. Additionally, [pegdown] parsing of
markdown elements interact with each other and it can only parse the full file with no ability
to mark a spot beyond which no roll back should occur. For some sources this causes [pegdown] to
go into exponential parse times and in a few cases into infinite parsing loops which could only
be resolved by changing the grammar to be no longer markdown compatible.

### Changes

Since I needed to implement a lot of extensions to make this parser a superset of [pegdown] I
wanted to improve the ability of extensions to modify the behaviour of the parser to allow
implementation of any markdown dialect through the extension mechanism. I also wanted to remove
boiler plate code and make tests in extensions use the [commonmark] spec.txt format but
with the addition of having the AST as part of the test so that the AST could be validated for
every construct and every extension.

The end goal is to have a parser that can be easily extended to be compatible with:

- [pegdown][]
- [CommonMark][]  
- [GitHub Flavoured Markdown][]  
- [Kramdown][]  
- [MultiMarkdown][]  
- [PhpExtra][]  

This is a work in progress with many API changes.

No attempt is made to keep backward compatibility to the original project.

## Changes from commonmark-java project

- The project is not yet on Maven
- Java compatibility raised to 1.8 so that lambdas could be used to clean up HTML generation and
  make indented output easier
- Android compatibility neglected for now

## Table of Contents

[[Usage]]   
[[Extensions]]   
[[Writing Extensions]]   
[[Testing]]   
[[Basic Benchmarks]]   

[idea-markdown]: https://github.com/nicoulaj/idea-markdown
[commonMarkSpec.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/commonMarkSpec.md
[hang-pegdown.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown.md
[hang-pegdown2.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown2.md
[spec.txt]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/spec.md
[table.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/table.md
[VERSION.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/VERSION.md
[wrap.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/wrap.md
[flexmark-java]: https://github.com/vsch/flexmark-java
[.gitignore]: http://hsz.mobi
[Android Studio]: http://developer.android.com/sdk/installing/studio.html
[AppCode]: http://www.jetbrains.com/objc
[autolink-java]: https://github.com/robinst/autolink-java
[CLion]: https://www.jetbrains.com/clion
[commonmark-java]: https://github.com/atlassian/commonmark-java
[commonmark.js]: https://github.com/jgm/commonmark.js
[CommonMark]: http://commonmark.org/
[Craig's List]: http://montreal.en.craigslist.ca/
[DataGrip]: https://www.jetbrains.com/datagrip
[gfm-tables]: https://help.github.com/articles/organizing-information-with-tables/
[GitHub Flavoured Markdown]: https://help.github.com/articles/basic-writing-and-formatting-syntax/
[GitHub Issues page]: issues
[GitHub]: https://github.com/vsch/laravel-translation-manager
[IntelliJ IDEA]: http://www.jetbrains.com/idea
[intellij-markdown]: https://github.com/valich/intellij-markdown 
[JetBrains plugin comment and rate page]: https://plugins.jetbrains.com/plugin/writeComment?pr=&pluginId=7896
[JetBrains plugin page]: https://plugins.jetbrains.com/plugin?pr=&pluginId=7896
[Kotlin]: http://kotlinlang.org
[Kramdown]: http://kramdown.gettalong.org/
[Markdown Navigator]: http://vladsch.com/product/markdown-navigator
[Markdown]: https://daringfireball.net/projects/markdown/
[Maven Central]: https://search.maven.org/#search|ga|1|g%3A%22com.atlassian.commonmark%22
[MultiMarkdown]: http://fletcherpenney.net/multimarkdown/
[nicoulaj/idea-markdown plugin]: https://github.com/nicoulaj/idea-markdown
[nicoulaj]: https://github.com/nicoulaj
[pegdown]: http://pegdown.org
[PhpExtra]: https://michelf.ca/projects/php-markdown/extra/
[PhpStorm]: http://www.jetbrains.com/phpstorm
[Pipe Table Formatter]: https://github.com/anton-dev-ua/PipeTableFormatter
[PyCharm]: http://www.jetbrains.com/pycharm
[RubyMine]: http://www.jetbrains.com/ruby
[Semantic Versioning]: http://semver.org/
[sirthias]: https://github.com/sirthias
[vsch/pegdown]: https://github.com/vsch/pegdown/tree/develop
[WebStorm]: http://www.jetbrains.com/webstorm

