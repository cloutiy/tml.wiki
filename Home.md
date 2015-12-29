The Typesetting Markup Language
===============================
*TML v0.1.7*

TML is an attempt to create a typesetting language that is simple, elegant and easy to understand and use.

The current implementation targets **groff** as the target output, which can then be used to generate professional quality postscipt and PDF documents.

Groffers will rejoice in knowing that since **groff** is under the hood, you may also include groff code in TML documents. The parser will simply pass over and include them in the generated output.  Note however the current implementation depends heavilty on Peter Schaffter's **MOM macros**.

Although usable, it is still a proof of concept, an experiment and an attempt to attract more users to the world of `groff.`  After more than a year of secrecy, Peter and I thought it was time to share with other what we had been up to, and how an elegant markup could help make things easier for new users.

## Samples
As a starting point, I recommend you have a look at the `tests` folder to see examples of what TML markup looks like.
Examples of complete works typeset using `TML`, or a combination of `TML` and `groff` will be added shortly.

Extensive documentation can be found in the sidebar to the right of this page ->

## Conventions used in this manual

Following is an example of the conventions used throughout this
document:

### Style
```
{epigraphs}
family: <string>
font: <string>
size: <value>
color: <string>
lead: <value>
```
### Usage
```
[epigraph]
...
[end]
```
In this example, *Style* refers to an element's *style definition*. A
*style* *definition* describes how a particular element will look like
throughout the document. *Style definitions* should be defined at the
top of an *TML* document, prior to the introducing any *document
structure elements*.

*Usage* refers to how the element would be used in a document. They
describe a document's *structure*. Although it is best practice to set
an element's style once for the entire document, it is possible to set
the style for an individual occurance of an element by specifying these
options immediately after the element's `[tag]`. For example,
to set the color for this instance of `[epigraph]`:
```
[epigraph]
color: blue
...text...
[end]
```
In this example, the scope of the `color: blue` begins at
`[epigraph] ` and ends at `[end]`. This differs from
the *style definition* for `{epigraph}`, which applies
globally to all occurances of `[epigraph]`, unless overwridden
by *local* options as in the example above.

In most cases the options which can be set locally are the same that can
be set in its *style* *definition.* Exceptions to this rule will be
pointed out where it applies.

In the *style definition* in the example above, we see
`{epigraphs}` followed by a list of
`option: value` pairs. This particular The table below
describes the conventions used when listing
`option: value pairs`.

```
  Identifier    Description
  <string>    A string of text. For example, a chapter or heading title, or perhaps a font name. Strings do not need to be enclosed in quotation marks. A quotation character within a string will need to be preceeded enclosed by square brackets [”]
  <value>     A numerical value.
  <unit>      A unit of measure. *TML*recognizes centimeters (cm), inches (in), points (p), picas (P).
  <no-args>   This means this means this option does not take any arguments, in which case the option is invoked without any colon. (i.e.: caps vs caps:)
```