All extension tests were changed to use a modified spec.txt format which combines documentation,
markdown source and expected HTML result.

The format was modified to add AST output to allow testing of the generated AST which is crucial
for using this parser for syntax highlighting.

The markdown headers in the spec are used to mark sections. Each test case has the following
format:

    ```````````````````````````````` example
    10) foo
        - bar
    .
    <ol start="10">
    <li>foo
    <ul>
    <li>bar</li>
    </ul>
    </li>
    </ol>
    .
    Document[0, 18]
      OrderedList[0, 18]
        ListItem[0, 18] open:[0, 3, "10)"]
          Paragraph[4, 8]
            Text[4, 7]
          BulletList[12, 18]
            ListItem[12, 18] open:[12, 13, "-"]
              Paragraph[14, 18]
                Text[14, 17]
    ````````````````````````````````

The first part is the markdown source, the expected HTML is separated by single `.` on the line.
Expected AST is added as a third part to the original spec.txt, also separated by a single `.`
on the line.  

I find this format to be an excellent way of generating tests. To make creation of expectations
easier I added a `FullSpecTestCase` class to be inherited by extension tests. This test replaces
the expected HTML and AST with the result from parsing the source. Then the full text is
compared to the original file. The purpose of this is to use the difference of this test to
update the test file, preferably with a diff/merge tool to ensure that no inadvertent changes
are made, but if you are careful then copy/paste can be used.

The best way to create an extension is to start with a copy of an existing one and modify the
source and tests to suit the new extension.

