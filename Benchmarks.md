Here are some basic benchmarking results:

| File             | commonmark-java | flexmark-java | intellij-markdown |    pegdown |
|:-----------------|----------------:|--------------:|------------------:|-----------:|
| README-SLOW      |         0.733ms |       0.907ms |           1.849ms |   17.046ms |
| VERSION          |         1.265ms |       1.638ms |           3.837ms |   46.608ms |
| commonMarkSpec   |        42.768ms |      71.486ms |         583.770ms |  610.797ms |
| markdown_example |        19.889ms |      25.544ms |         209.726ms | 1061.904ms |
| spec             |         8.613ms |      11.752ms |          33.912ms |  318.577ms |
| table            |         0.238ms |       0.225ms |           0.664ms |    4.220ms |
| table-format     |         1.452ms |       1.802ms |           3.983ms |   24.965ms |
| wrap             |         4.590ms |       9.153ms |          14.637ms |   93.394ms |

| File             | commonmark-java | flexmark-java | intellij-markdown |   pegdown |
|:-----------------|----------------:|--------------:|------------------:|----------:|
| README-SLOW      |            1.00 |          1.24 |              2.52 |     23.24 |
| VERSION          |            1.00 |          1.29 |              3.03 |     36.85 |
| commonMarkSpec   |            1.00 |          1.67 |             13.65 |     14.28 |
| markdown_example |            1.00 |          1.28 |             10.54 |     53.39 |
| spec             |            1.00 |          1.36 |              3.94 |     36.99 |
| table            |            1.06 |          1.00 |              2.95 |     18.75 |
| table-format     |            1.00 |          1.24 |              2.74 |     17.19 |
| wrap             |            1.00 |          1.99 |              3.19 |     20.35 |
| -----------      |       --------- |     --------- |         --------- | --------- |
| overall          |            1.00 |          1.54 |             10.72 |     27.38 |

| File             | commonmark-java | flexmark-java | intellij-markdown |   pegdown |
|:-----------------|----------------:|--------------:|------------------:|----------:|
| README-SLOW      |            0.81 |          1.00 |              2.04 |     18.79 |
| VERSION          |            0.77 |          1.00 |              2.34 |     28.45 |
| commonMarkSpec   |            0.60 |          1.00 |              8.17 |      8.54 |
| markdown_example |            0.78 |          1.00 |              8.21 |     41.57 |
| spec             |            0.73 |          1.00 |              2.89 |     27.11 |
| table            |            1.06 |          1.00 |              2.95 |     18.75 |
| table-format     |            0.81 |          1.00 |              2.21 |     13.85 |
| wrap             |            0.50 |          1.00 |              1.60 |     10.20 |
| -----------      |       --------- |     --------- |         --------- | --------- |
| overall          |            0.65 |          1.00 |              6.96 |     17.77 |

* [VERSION.md] is the version log file I use for Markdown Navigator
* [commonMarkSpec.md] is a 33k line file used in [intellij-markdown] test suite for performance
  evaluation.
* [spec.txt] commonmark spec markdown file in the [commonmark-java] project
* [hang-pegdown.md] is a file containing a single line of 17 characters `[[[[[[[[[[[[[[[[[`
  which causes pegdown to go into a hyper-exponential parse time.
* [hang-pegdown2.md] a file containing a single line of 18 characters `[[[[[[[[[[[[[[[[[[` which
  causes pegdown to go into a hyper-exponential parse time.
* [wrap.md] is a file I was using to test wrap on typing performance only to discover that it
  has nothing to do with the wrap on typing code when 0.1 seconds is taken by pegdown to parse
  the file. In the plugin the parsing may happen more than once: syntax highlighter pass, psi
  tree building pass, external annotator.
* markdown_example.md a file with 10,000+ lines containing 500kB+ of text.
* [table.md] is a file with a fairly large table to test table parsing performance

[commonmark-java]: https://github.com/atlassian/commonmark-java
[commonMarkSpec.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/commonMarkSpec.md
[hang-pegdown.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown.md
[hang-pegdown2.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/hang-pegdown2.md
[spec.txt]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/spec.md
[table.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/table.md
[VERSION.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/VERSION.md
[wrap.md]: https://github.com/vsch/idea-multimarkdown/blob/master/test/data/performance/wrap.md
[intellij-markdown]: https://github.com/valich/intellij-markdown 
