#### Parse and render to HTML

```java
import com.vladsch.flexmark.html.HtmlRenderer;
import com.vladsch.flexmark.node.*;
import com.vladsch.flexmark.parser.Parser;

Parser parser = Parser.builder().build();
Node document = parser.parse("This is *Sparta*");
HtmlRenderer renderer = HtmlRenderer.builder().build();
renderer.render(document);  // "<p>This is <em>Sparta</em></p>\n"
```

This uses the parser and renderer with default options. Both builders have methods for
configuring their behavior, e.g. calling `escapeHtml(true)` on `HtmlRenderer` will escape raw
HTML tags and blocks. For all available options, see methods on the builders.

Note that this library doesn't try to sanitize the resulting HTML; that is the responsibility of
the caller.

#### Use a visitor to process parsed nodes

```java
Node node = parser.parse("Example\n=======\n\nSome more text");
WordCountVisitor visitor = new WordCountVisitor();
node.accept(visitor);
visitor.wordCount;  // 4

class WordCountVisitor extends AbstractVisitor {
    int wordCount = 0;

    @Override
    public void visit(Text text) {
        // This is called for all Text nodes. Override other visit methods for other node types.

        // Count words (this is just an example, don't actually do it this way for various reasons).
        wordCount += text.getLiteral().split("\\W+").length;

        // Descend into children (could be omitted in this case because Text nodes don't have children).
        visitChildren(text);
    }
}
```

### API documentation

Javadocs are not available online <!--on
[javadoc.io](http://www.javadoc.io/doc/com.atlassian.commonmark/commonmark).-->

