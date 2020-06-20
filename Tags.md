Tags file format
================

The .tags files in the [data] directory provide details about various
(La)Tex packages, notably command signature and documentation.  The
files should be named `<TeX file name>.tags`, so, for instance,
`amsmath.sty.tags` for the `amsmath` LaTeX package.

As a rule of thumb, the tags files should reflect a package's user
interface, and not the implementation details.  So, for instance, a
package that is split into several files should be represented by a
unique tags file.  See the tags file for base [LaTeX][latex.tags] for
a good example.

The schema
----------

The tags files follow the Lua syntax.  By “lists” and “dictionaries”
we refer to Lua tables with only numeric respectively string keys.

### Top level

The top level of the file is a sequence of assignments, all of which
may be omitted

- `comments`: a string, indicating the source of the information.
- `ctan_package`: a string, the name of the package on CTAN.  The URL
   `https://ctan.org/pkg/<ctan_package>` should be valid.
- `summary` (string) a one-line description of the package.
  If absent, this information is pulled from the CTAN.
- `details`: (string) a paragraph with more details.
  If absent, this information is pulled from the CTAN.
- `documentation`: either a string, or a list of [documentation
  items][doc] (see below).  If absent, this information is pulled from
  the CTAN.
- `dependencies`: a list of strings, denotes other packages
  automatically included by the present one (but not necessarily the
  “under the hood” dependencies).
- `commands`: a dictionary of [commands][cmd] defined by the package.
- `environemnts`: a dictionary of environments defined by the package.
  This follows the same schema as commands.
- `options`: a dictionary of [keys descriptors][key] representing the
  load-time options of the package.

### Commands

A command descriptor is a dictionary with the following entries, all
of which are optional.  The name of the command is not represented
here, and is rather given by the associated key in the commands
dictionary.

- `summary`: a one-line description.
- `details`: a paragraph with more details.
- `documentation`: a string or a list of [documentation items][doc].
- `arguments`: a list of [argument descriptors][arg].
- `action`: a string describing the command's purpose.
- `symbol`: the symbol inserted by this command, as a Unicode
  character, if applicable.

An `action` only needs to be supplied to commands which affect the
structure of the document.  The value is the name of the prototypical
LaTeX command.  Allowed values are:
- `section`: all sectioning commands, e.g. `\section`, `\chapter`,
  `\subsection`, etc.  Such commands should include an additional
  `section_level` property (a number).
- `input`: commands that include a subdocument of package.  Such
  commands should include an additional `filename` property, for
  instance `?.tex`, `?.bib` or `?.sty`.
- `ref`
- `label`
- `cite`
- `bibitem`
- `newcommand`
- etc. pp.

### Arguments

An argument descriptor is a dictionary with the following entries, all
of which are optional.

- `meta`: the argument's name, for display in the command's signature.
- `summary`: a one-line description.
- `details`: a paragraph with more details.
- `delimiters`: a list of two strings, if the argument has some
  special delimiters, or `false` if no delimiters are allowed.  If
  omitted, indicates a normal argument, delimited by braces.
- `optional`: boolean, indicates argument can be omitted.
- `literal`: stipulates that the argument is a literal text; usually
  combined with `optional = true`.  Example: *-argument of some LaTeX
  commands.
- `list`: boolean, indicates that the argument is a comma-separated
  list of items.  The allowed values are not specified in advance.
- `values`: a list of strings, indicates that the argument is a
  comma-separated list of items.  Only the listed items are allowed.
- `keys`: a dictionary of [key descriptors][key], indicates the
  argument is a list of keyword or key-value arguments.
  
### Keys

A key descriptor is a dictionary with the following entries, all of
which are optional.

- `meta`: if present, indicates that the key takes a value; meta is a
  generic display name for the value.
- `summary`: a one-line description.
- `details`: a paragraph with more details.
- `documentation`: a string or a list of [documentation items][doc]
- `values`: a list of strings.  If present, indicates the key can take
  one of these values.
- `keys`: a dictionary of [key descriptors][key].  If present,
  indicates that this key can take values (namely, the entries of this
  dictionary).  Deeply nested listing of keys is allowed.

A `values` entry is equivalent to a `keys` entry where all the
corresponding [key descriptors][key] are all empty tables.

### Documentation items

A documentation item descriptor is a dictionary with the following
entries:

- `summary`: a one-line description.
- `uri`: the location of the documentation item.  This URI have one of
  the following schemes:
  - `http`(`s`)
  - `info`, refers to an info node.  Example: `info:latex2e#Counters`.
  - `texmf`, refers to a file known by TeX.  Example: “TeX for the
    Impatient” is typically installed at
    `/usr/share/texmf/doc/plain/impatient/book.pdf` or similar
    location.  The texmf URI for page 10 of this document is
    `texmf:doc/plain/impatient/book.pdf#page=10`

Alternatively, a documentation item can be given by just a string, the
URI.

Cross-references
----------

It is possible to copy an entry in one tags file to another location
with a cross-reference marker, a string with the following format:
```
$DIGESTIFDATA/<tags-file>/<entry>/<...>/<subentry>
```


[data]: https://github.com/astoff/digestif/tree/master/data
[latex.tags]: https://github.com/astoff/digestif/blob/master/data/latex.tags
[cmd]: #commands
[arg]: #arguments
[key]: #keys
[doc]: #documentation-items
