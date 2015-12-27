Document Style and Structure 
============================

[cover]



[cover] is used to create a cover page.



[title]



[title] is used to create a title page.



[copyright]



[copyright] is used to create a copyright page.



[introduction]

[preface]

[foreword]

[acknowledgements]

[section]

[comment]



Chapters 
--------

### Style 

**{chapter-****headings****}**

**#number**

string: <string>

family: <string>

font: <string>

quad: left|right|center|justify

**#title**

family: <string>

font: <string>

quad: <string>

start-on-odd-pages //To force new chapters to start on odd pages.



### Usage 

**[chapter <string>] <string>**



The `[chapter]` element is used to create a chapter. The
chapter number must be specified within the tag. In its most simple form
is used in the following way:



~~~~ 
[chapter 1] The Winner
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 

[chapter Two] The Loser
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~



The additional options are also availble for `[chapter]`:



**[chapter <string>] <string>**

title: <string>

subtitle: <string>

attribution:<string>

author: <string>

editor: <string>

toc-entry: <string>

header-title:<string>

title-family:<string>



For example, if we would like to specify a different chapter title in
the Table of Contents and in the header:



~~~~ 
[chapter 3] The Wandering Ascetic and the Magical Seed
toc-entry:       The Wandering Ascetic
header-title:    The Wandering Ascetic
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~



Headings 
--------

### Style 

**{h1|h2|h3...|ph}**

family: <string>

font: <string>

size: <value>

color: <string>

underscore: <weight><gap>

underscore2: <weight><gap>

adjust: <value><units>

color: <string>

quad: left|right|center|justify

numbered //To number the headings

caps //For ALL CAPS

smallcaps //For Smallcaps



### Usage 

**[h1] <String>**



'Headings' refer to `[h1]`, `[h2]`, `[h3]`
and `[parahead]`. Headings provide various levels of
hierearchical delineation of a document. For example:



~~~~ 
[h1] Level 1
Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. 

[h2] Level 1.1
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 

[h3] Level 1.1.1
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~



`[p``h``]` is used to create a
paragraph-level heading:



~~~~ 
[ph Things to remember] Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~



will produce:



~~~~ 
Things to remember Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~

Epigraphs 
---------

### Style 

**{epigraphs}**

family: <string>

font: <string>

size: <value>

color: <string>

lead: <value>



### Usage 

**[epigraph]**

**...**

**[end]**



The `epigraph` element is used to create an epigraph. An
epigraph is typically found after a chapter title and the start of
running text, and often used for quotes or explanatory text. In its most
simple form is used in the following way:



~~~~ 
[chapter 1] Daylight
[epigraph]
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
[end]

The running text begins here. Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus. 
~~~~



Although it is best practice to set document-wide style options with the
`{epigraph}` directive, the following options are also
available for `[``epigraph``]`:



**[****epigraph****]**

family: <string>

font: <string>

size: <string>

lead: <string>

color: <string>

*...text...*

**[end]**



For example, if we would like to have an epigraph with font differing
from what was set for document-wide occurances of `[epigraph]`
by the style `{epigraphs}`:



~~~~ 
[epigraph]
font: italic
Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh, lobortis gravida massa libero vitae metus.
[end] 
~~~~



Epigraph Blocks 
---------------

### Style 

**{epigraph-blocks}**

family: <string>

font: <string>

size: <value>

color: <string>

lead: <value>

indent: <value><units>



### Usage 

See **[epigraph-****block****]**

Paragraphs 
----------

### Style 

**{paragraphs}**

indent: <value><units>

space: <value><units>

indent-first-paragraphs //To indent the first paragraphs as well.



### Usage 

Paragraphs are identified by starting the line of text with any of the
following:

-   -   -   -   -   

A space after the paragraph tag / character is optional.

For example, all of the examples below identify the start of a
paragraph:

~~~~ 
> Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. Curabitur eu sapien nisi. Donec in ipsum id ipsum dignissim tristique eget non justo.

.p Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh.
 
p> Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh.

[p] Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh.

,,Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. Donec et auctor nisi. Suspendisse pellentesque, magna in consectetur fringilla, augue nisi venenatis nibh.
~~~~



Blockquotes 
-----------

### Style 

**{blockquotes}**

family: <string>

font: <string>

size: <value>

color: <string>

lead: <value>

indent: <value><units>

quad: left|right|center|justify



### Usage 

**[blockquote]**

...

**[end]**

Quotes 
------

### Style 

**{quotes}**

family: <string>

font: <string>

size: <value>

color: <string>

lead: <value>

indent: <value><units>

quad: left|right|center|justify





### Usage 

**[quote]**

...

**[end]**

Footnotes 
---------

### Style 

**{footnotes}**

family: <string>

font: <string>

size: <string>

color: <string>

lead: <value>

quad: left|right|center|justify

padding: <value><units>

marker: star|number

spacing: <value><units>

rule-weight:<value>

rule-length:<value><units>

rule-adjust:<value><units>

no-rule //If you don't want a horizontal rule.

reset-on-new-page //To restart note numbering on each page.



### Usage 

<text>**[*]**.

...

**[footnote]**

...

**[end]**



Example:

~~~~ 
He was a manager[*] while she was a leader[*].

[footnote]
A manager is someone who manages other people.
[end]

[footnote]
A leader is someone who leads other people.
[end]
~~~~

Endnotes (coming...) 
--------------------

{endnotes}

to do...

### Usage 

<text>**[****+****]**.

...

**[endnote]**

...

**[end]**



Example:

~~~~ 
He was a manager[+] while she was a leader[+].

[endnote]
A manager is someone who manages other people.
[end]

[endnote]
A leader is someone who leads other people.
[end]
~~~~

Lists 
-----

### Style 

**{lists}**

type: alpha|ALPHA|numbered|roman|ROMAN|bullet|dash

start-at: <value>

prefix: <char>

enumerator: <char>

space-before: <value><units>

space-after: <value><units>

item-spacing: <value><units>

padding: <value><units>

family: <string>

font: <string>

size: <value>

autolead:

quad: left|right|center|justify

indent: <value><units>

auto-indent:

color: <string>

padding: left|right



### Usage 

**[list]**

@ item 1

@ item 2

**[end]**



### Options 


 

### List styles 

[list] <by itself will use the default which was set in {lists}>
(coming...)

[list 1] <numbered>

[list a] <alpha>

[list A] <ALPHA>

[list i] <roman>

[list I] <ROMAN>

[list -] <dash>

[list *] <bullet>



### Prefix and Enumerators 

A prefix and enumerator characters can be specified for lists of type
numbered, alpha, ALPHA, roman and ROMAN. Examples of commonly used
prefix characters: # ( > and enumerator characters: ) . >

Examples:



  ------------------------------------------------------------- -------------
  Input                                                         Output

  *//Numbered with . As enumerator.*                            ​1. apple
                                                                
  [list 1.]                                                     ​2. orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  [end]                                                         

  *//Numbered starting at 3, with ( prefix and ) enumerator.*   ​(3) apple
                                                                
  [list (3)]                                                    ​(4) orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  [end]                                                         

  *//Bulleted list*                                             ● apple
                                                                
  [list *]                                                     ● orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  [end]                                                         

  *//Dashed list*                                               - apple
                                                                
  [list -]                                                      - orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  [end]                                                         
                                                                
                                                               
                                                                

  *//Alpha list with ) as enumerator*                           ​a) apple
                                                                
  [list a)]                                                     ​b) orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  [end]                                                         
                                                                
                                                               
                                                                

  *//Roman list starting at 3 with ) as enumerator*             ​iii) apple
                                                                
  [list iii)]                                                   ​iv) orange
                                                                
  @ apple                                                       
                                                                
  @ orange                                                      
                                                                
  *[end]*                                                       
  ------------------------------------------------------------- -------------





Now some examples of additional list options:



  -------------------------------------------- --------
  Input                                        Output

  *//**Nested lists, the second is indented*   
                                               
  **[list 1.]**                                
                                               
  @ apple                                      
                                               
  @ orange                                     
                                               
  **[list a)]**                                
                                               
  **indent: 18p**                              
                                               
  @ trees                                      
                                               
  @ rocks                                      
                                               
  **[end]**                                    
                                               
  **[end]**                                    

  *//Increase the space between items*         
                                               
  **[list a)]**                                
                                               
  **item-spacing: 20p**                        
                                               
  @ apple                                      
                                               
  @ orange                                     
                                               
  @ pear                                       
                                               
  **[end]**                                    

  *//Set space before and after the list*      
                                               
  **[list a)]**                                
                                               
  **space-before: 20p**                        
                                               
  **space-after: 20p**                         
                                               
  @ apple                                      
                                               
  @ orange                                     
                                               
  @ pear                                       
                                               
  **[end]**                                    
  -------------------------------------------- --------





Table of Contents 
-----------------

### Style 

**{contents}**

**#general**

family: <string>

font: <string>

size: <value>

lead: <value>

pagination-style: digit|alpha|ALPHA|roman|ROMAN|none

spaced-entries //To space entries automatically, best as possible

recto-verso //For recto-verso

no-pagination //Same as pagination-style: none

**#header**

vertical-position: <value><units>

string: <string>

family: <string>

font: <string>

size: <value>

quad: left|right|center|justify

color: <string>

caps //For ALL CAPS

underline //For underlining the TOC Heading string

**#titles**

family: <string>

font: <string>

size: <value>

color: <string>

indent: <value><units>

caps //For ALL CAPS

**#h****x** *(where x is heading level number 1, 2, 3 etc...)*

family: <string>

font: <string>

size: <value>

color: <string>

indent: <value><indent>

prefix-number-style: full|truncate|none

caps //For ALL CAPS

**#entry-page-numbers**

family: <string>

font: <string>

size: <value>

padding:<value>



### Usage 

**[contents]**

The `contents` tag is used to insert a table of contents into
the working document.

Example:

~~~~ 
{contents}
#general
  family: berling
  font:   bold
  size:   10
  lead:   12  
  pagination-style: roman
  spaced-entries
  recto-verso
#header
  vertical-position:  1cm
  string: Contents
  family: berling
  font:   italic
  size:   14
  quad:   left
  color:  blue
  caps
  underline
#titles
  family: berling
  font:   roman
  size:   13
  color:  red 
  indent: 1cm
  caps
#h1
  family: times
  font:   italic
  size:   10
  color:  green
  indent: 1.5cm
  prefix-number-style: full
#page-numbers
  family: times
  font:   bold
  size:   -2

[cover]
...
[end]

[copyright]
...
[end]

[contents]

[chapter 1] The Light
Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. 
~~~~









Dropcaps 
--------

### Style 

**{dropcaps}**

family: <string>

font: <string>

adjust: +/-<value>

color: <string>

gutter: <value><units>

condense%: <value>

expand%: <value>

linespan: <value>

### Usage 

**[char]**<string>

Example:

~~~~ 
{dropcaps}
font:   bold
color:  red
linespan:   3

[chapter 1] The Light
[I]n the begining there was light. Ut eu arcu porttitor, molestie libero ac, condimentum sem. Sed in orci sed erat egestas euismod. Donec euismod sagittis dictum. 
~~~~