Overview
========

Besides the language server executable, Digestif provides an API in
Lua.  The main component is the `Manuscript` class, which represents a
single TeX file, possibly linked to parent and included files.
There is also a `Cache` class that helps manage the state of documents
as they change.  Here is a quick overview of how they work:

```lua
Manuscript = require "digestif.Manuscript"
Cache = require "digestif.Cache"

my_files = Cache {["foo.tex"] = "See \\ci"}
my_doc = Manuscript {
  filename = "foo.tex",
  format = "latex",
  files = my_files
}
items = my_doc:complete(#"See \\ci" + 1)

print(#items, items.prefix)
--> 3	ci
```

Above, we created a manuscript named `foo.tex` with content `See \ci`.
In the constructor of the `Manuscript` class, the `files` field is a
function that takes a file path as argument and returns the file
contents; the `Cache` class is a convenient way to create such a
function.  Next, we asked for completions at the very end of the file.
We found 3 candidates, corresponding to the common prefix `ci`.  To
further inspect the results, we can look at the `text` field of each
completion candidate:

```lua
for i, item in ipairs(items) do
  print(i, item.text)
end
--> 1	circ
--> 2	circle
--> 3	cite
```

Each item has further properties, such as signature and docstring, as
detailed below.

Now, suppose the user selected one of the completion options and the
new content of the file is `See \cite`.  Then we can use the
`Cache:put` method to update the stored content of `foo.tex` and
create a new manuscript object.  Using again the `Manuscript`
constructor would work fine in this case, but for large, multi-file
documents, it's important to reuse as much of the previously
calculated results as possible.  For this, the `Cache:manuscript`
method is provided.  It takes a file path and a TeX format as
arguments, and returns a Manuscript object.  The code to update our
document and get a docstring for the item at position 8 is as follows.

```lua
my_files:put("foo.tex", "See \\cite")
my_doc = my_files:manuscript("foo.tex", "latex")
help = my_doc:get_help(8)

print(help.label, help.summary)
--> \cite[subcite]{keys}	Refer to a bibliography item.
```

Class digestif.Manuscript
=========================

#### Manuscript(arg)

#### Manuscript:complete(pos)

#### Manuscript:describe(pos)

#### Manuscript:find_references(pos)

#### Manuscript:find_definition(pos)

Class digestif.Cache
====================

#### Cache()

#### Cache:put(path, str)

#### Cache:\_\_call(path)

#### Cache:forget(path)

#### Cache:manuscript(path, format, root_path)

Module digestif.config
======================

#### config.data\_dirs = {...}
#### config.extra\_snippets = {...}
#### config.fuzzy\_cite = true
#### config.fuzzy\_ref = true
#### config.info\_command = "info %q"
#### config.provide\_snippets = false
