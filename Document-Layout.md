Document Layout
===============

General Style and Metadata
--------------------------
```
{document}
title: <string>
subtitle: <string>
author: <string>
draft: <string>
revision: <string>
pdf-title: <string>
#style
 family:
 font:
 size:
 lead:
 autolead:
```
The `{document}` directive is used to set the document's
metadata, such as author, draft version, revision and title. Typically
these are the information that are displayed only when looking at a PDF
document's properties. For example:

```
{document}
author:     Jim Jones
pdf-title:  The New Earth
#style
 family:    helvetica
 size:      10
```
Page Size
---------
```
{page}
#dimensions
papersize: letter|legal|trade ...
width: <value><units>
length: <value><units>
#margins
left: <value><units>
right: <value><units>
top: <value><units>
bottom: <value><units>
recto-verso <no-args> or
recto-verso: force
```
The `{page}` directive is used to set the page's dimensions.
`size` is used to use a standard predefined size. Alternately
`width` and `length` can be used to set a custom
page size. For example:
```
{page}
#dimensions
 width:  6in
 length: 9in
#margins
 left:   2cm
 right:  1.5cm
 recto-verso: force
```
The `recto-verso` directive can be used with or without the
`force` option. Used by itself, `recto-verso`
switches the left and right margins and header/footer placement for odd
and even pages when printing on both sides of the page. Adding the
`force` option will add blank pages as required to ensure that
new chapters always begin on odd pages.

Headers
-------
```
{headers}
#general
 family: <string>
 size:   <value>
 color:  <string>
 margin: <value><units>
 gap:    <value><units>
#left
 family: <string>
 font:   <string>
 size:   <string>
 string: <string>
 color:  <string>
 caps    <no-args>
 smallcaps <no-args>
#right
 family: <string>
 font:   <string>
 size:   <string>
 string: <string>
 color:  <string>
 caps    <no-args>
 smallcaps <no-args>
#center
 family: <string>
 font:   <string>
 size:   <string>
 string: <string>
 color:  <string>
 caps    <no-args>
 smallcaps <no-args>
#rule
 weight: <value>
 gap:    <value><units>
 color:  <string>
 none    <no-args>
```
Example:

~~~~ {.western}
{headers}
~~~~

\

\

  -------------------------- ------------------------------------------------------------------------------------------------------------------------
  Header Variables           \
                             

  \\E\*[\$TITLE]             the current argument passed to .TITLE

  \\E\*[\$DOCTITLE]          the current argument passed to .DOCTITLE

  \\E\*[\$DOC\_TYPE]         the NAMED argument passed to .DOCTYPE

  \\E\*[\$AUTHOR]            the current first argument passed to .AUTHOR

  \\E\*[\$CHAPTER\_STRING]   he current argument passed to .CHAPTER\_STRING. If not specified, will use “Chapter” as the chapter string by default.

  \\E\*[\$CHAPTER]           The current chapter number.

  \\E\*[\$CHAPTER\_TITLE]    The current argument passed to .CHAPTER\_TITLE

  \#                         To replace a header string with page number.

  \\\*[PAGE\#]               To include page number as part of a string.
  -------------------------- ------------------------------------------------------------------------------------------------------------------------

\

Footers {.western}
-------

{footers}

/\* not available yet \*/

\

Margins {.western}
-------

**{margins}**

left: \<value\>\<units\>

right: \<value\>\<units\>

top: \<value\>\<units\>

bottom: \<value\>\<units\>

\

Pagination {.western}
----------

### Style {.western}

**{pagination}**

style: roman|ROMAN|alpha|ALPHA|digit

position:top-left|top-center|top-right|bottom-left|bottom-center|bottom-right

family: \<string\>

font: \<value\>

size: \<string\>

color: \<string\>

on-first-page //Paginate the first page.

hyphenate-page-numbers //For example: -3-

### Toggles {.western}

{pagination: on}

{pagination: off}

{page \#\<value\>} //Sets the page number to \<value\>.

\
