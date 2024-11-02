# Heading 1

## Heading 2

### Heading 3

#### Heading 4

##### Heading 5

Failed test:

|Table test &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;|||
|---|---|---|
|colunmn 1| column 2| column 3|
---|---|---
test 1|test 2|test 3|

[StackOverflow](https://stackoverflow.com/questions/23571724/github-markdown-colspan) says this can be done with HTML! See below:

<table>
  <tr>
    <td colspan="3" style="text-align: center; vertical-align: middle;">This is a table (link regarding [centering](https://stackoverflow.com/questions/8986260/how-to-center-the-contents-of-an-html-table) text)</td>
  </tr>
  <tr>
    <td>column 1</td>
    <td>column 2</td>
    <td>column 3</td>
  </tr>
  <tr>
    <td>test 1</td>
    <td>test 2</td>
    <td>test 3</td>
  </tr>
</table>

Notes to self:
-> this editor does not understand 'enter' as a line break unlike with the headings above... interesting.
<br>
-> buut using the "br" tag does the trick though;
-> ctrl+k does not work, just paste the link over text;
<br>
-> on that note, do not combine ^this with HTML (does not work);
<br>
-> conclusion: make tables great (again) with html
<br>
<br>
Retrying table with hyperlink, pure HTML approach:

<table>
  <tr>
    <td colspan="3" style="text-align: center; vertical-align: middle;">This is a table (link regarding <a href="https://stackoverflow.com/questions/8986260/how-to-center-the-contents-of-an-html-table">centering</a> text)</td>
  </tr>
  <tr>
    <td>column 1</td>
    <td>column 2</td>
    <td>column 3</td>
  </tr>
  <tr>
    <td>test 1</td>
    <td>test 2</td>
    <td>test 3</td>
  </tr>
</table>

THAT^ worked (using the "a" tag with the "href" attribute).

# --Table of Contents (TOC)
(note to self: need space between hash symbol and anything else, otherwise heading does not kick in)
1. [Heading 1](#Heading-1)

(Image as) link test:

<a href="https://www.youtube.com/watch?v=zQf2TiwBFHo">
 <img src="https://github.com/Wintergreen85/learningGitHubWiki/blob/main/yt_logo_tiny.png">
</a>