## flexmark-java

Java library for parsing and rendering [Markdown] text according to the [CommonMark]
specification (and some extensions).

Provides classes for parsing input to an abstract syntax tree of nodes (AST), visiting and
manipulating nodes, and rendering to HTML. It is a rework of [commonmark-java] to generate AST
which allows recreating the original source, full source position references for all nodes and
easier JetBrains Open API PsiTree generation.

tIt has a similar API to [commonmark-java] and many added extensions and enhancements to the
core with the following features:

* Small (minimal dependencies)
* Fast, about 17 times faster than pegdown and 7 times faster than [intellij-markdown] only
  about 35% slower than [commonmark-java] after adding easy source tracking  
* Flexible (manipulate the AST after parsing, customize HTML rendering)
* Extensible (tables, strikethrough, autolinking and more, see below)
* Complete source position tracking in the AST with all source elements represended in the AST
* Practically all behavior of the core parser can be modified, including the default
  InlineParser.

### Requirements:

* Java 8 or above
* The core has no dependencies; for extensions, see below

### History

The motivation for creating this project was to replace [pegdown] as the parser for
[Markdown Navigator] plugin for JetBrains line of IDEs. [pegdown] has many performance issues
that cannot be resolved because of its implementation. Additionally, [pegdown] parsing of
markdown elements interact and it can only parse the full file with no ability to mark a spot
beyond which no roll back should occur. For some sources this causes [pegdown] to go into
exponential parse times and in a few cases into infinite parsing loops which could only be
resolved by changing the grammar to be no longer markdown compatible. 

### Changes

Since I needed to implement a lot of extensions to make this parser a superset of [pegdown] I
wanted to improve the ability of extensions to modify the behaviour of the parser to allow
implementation of any markdown dialect through the extension mechanism. I also wanted to remove
redundant code and make tests across extensions use the same [commonmark] spec.txt format but
with the addition of having the AST as part of the test so that the AST could be validated for
every construct and every extension.

The end goal is to have a parser that can be easily extended to be compatible with:

- [pegdown][]
- [CommonMark][]  
- [GitHub Flavoured Markdown][]  
- [Kramdown][]  
- [MultiMarkdown][]  
- [PhpExtra][]  

This is a work in progress. No attempt is made to keep backward compatibility to the original
project since it does not have a mechanism for full source references nor an AST which can be
used to re-create the source. The latter is a must in order to use the generated AST to create
JetBrains OpenAPI compatible parse tree and syntax highlighter.

## Changes from commonmark-java

- The project is not yet on Maven
- Java compatibility raised to 1.8 so that lambdas could be used to clean up HTML generation and
  make indented output easier
- Android compatibility neglected for now

## Table of Contents

[[Usage]]   
[[Extensions]]   
[[Testing]]   
[[Exentsions To Do List]]   
[[Benchmarks]]   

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

