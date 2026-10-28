# Changelog

## Unreleased

### Security

- External entities and the external DTD subset are never loaded, and no option, property or
  parameter turns loading on. `XmlParserOptions` adds `XML_PARSE_NO_XXE` to every set.
  `DefaultParserOptions` substitutes entities (`XML_PARSE_NOENT`), which without that flag also
  loads external ones: a document could make `xmlDoc.Create`, `CreateFromFile`, the DOM `Load*`
  methods and the SAX parser read any file or URL its entities named, the content ending up in
  the parsed tree. Entities declared in the document itself are still expanded.
  `xmlParseNoXXE` stays in `TXmlParserOption` and is always on; `xmlParseExternalDTD` reads
  nothing; `xmlParseDTDAttrs` and `xmlParseDTDValidation` use the internal subset only.
  - `IXMLDocument.ResolveExternals` is kept for MSXML compatibility and changes nothing. Set to
    True, it used to drop `XML_PARSE_NO_XXE` and add `XML_PARSE_DTDLOAD` for every load after
    the first.
  - XSLT: libxslt parses the modules of `xsl:import` and `xsl:include` and the documents of
    `document()` itself, with entity substitution and the external DTD. `XSLTLib.Load` now
    installs a document loader that adds `XML_PARSE_NO_XXE`, and a transformation passes it to
    the documents XInclude reads.
  - `IXMLSchemaCollection`: libxml2 parses the schema documents of a collection again with
    entity substitution of its own. While a collection compiles, the external entity loader
    serves only the collection's documents, so an external entity of a schema document is not
    read.
  - DTD validation (`xmlDocHelper.Validate`, `IXMLDocument.Validate`) no longer reads the
    external subset the document names. It comes only from the `ResourceLoader` passed to
    `xmlDocHelper.Validate`; without one, a document that needs its external subset fails
    validation.

### Added

- `libxslt.API`: `xsltSetLoaderFunc`, `xsltSetCtxtParseOptions` and the `xsltDocLoaderFunc` and
  `xsltLoadType` types.

- `LX2.Reader`: a pull reader after `System.Xml.XmlReader` over the libxml2 xmlTextReader. The
  caller moves a cursor through the nodes, memory stays constant whatever the size of the
  document, and the positioning rules are those of .NET (`MoveToContent`, `ReadTo*`,
  `Read*Element`, `ReadElementContentAs*`, `ReadSubtree`, `ReadInnerXml`/`ReadOuterXml`).
  - `IXmlReader` is reference counted and late-bindable, like the DOM interfaces; `XmlReader`
    creates it from a string, bytes, a stream, a file or a loaded `IXMLDocument` and initialises
    `LX2Lib` itself, as the DOM and SAX layers do; `TXmlReaderSettings` holds the options, with
    no DTD by default.
  - `Elements(Name)` walks records as readers of their subtrees and `ReadElements(Name)` as DOM
    copies (`IXMLElement`). Either finds every record, whatever the loop body reads, where a
    `while Read` loop around `ReadElementContentAs*` misses every second record of minified XML.
  - `ReadElement` copies the current element into a document of its own (`XNode.ReadFrom`) and
    declares there every namespace in scope, so prefixes in values (`xsi:type="t:Code"`) keep
    their meaning; `ReadElement(Doc)` makes the copy in a given document.
  - `Expand` gives the current element as DOM nodes of the reader's own tree, without a copy, in
    less than half the time of `ReadElement`; the nodes live until the reader moves.
  - Typed content (`Integer`, `Int64`, `Double`, `Currency`, `Boolean`, `TDateTime`) is read in
    the lexical space of XML Schema, the same on every locale; base64 content is decoded into a
    stream as the reader goes.
  - Whitespace-only text is `Whitespace` or, under `xml:space="preserve"`, `SignificantWhitespace`
    (libxml2 alone calls all of it significant); `IgnoreWhitespace`, `IgnoreComments` and
    `IgnoreProcessingInstructions` pass over such nodes.
  - Validation while reading against an `IXMLSchemaCollection`, with `OnValidationError` or, without
    it, an exception at the first validation error.
- `xmlTextReaderHelper` in `LX2.Helpers`: the reader on the level of the C API, with UTF-8 names
  and values, name atoms compared by pointer, `Read` that raises `EXmlParserError` on malformed
  XML, the .NET positioning methods, `CopyNode`/`ReadNode` and `SetSchema`. Errors are not printed
  to stderr, and an exception of an error handler or of the input stream is raised from the
  call that met it instead of unwinding through libxml2. A reader over a `RawByteString`, a
  `string` or `TBytes` parses the buffer in place, holding a reference to it.
- `XmlConvert` in `LX2.Types`: conversions between Delphi values and the lexical forms of XML
  Schema (`xs:boolean`, `xs:int`, `xs:long`, `xs:double`, `xs:decimal` as `Currency`,
  `xs:dateTime` and `xs:date`), with overloads that read UTF-8 in place.
- `EXmlReaderError` in `LX2.Types`, `TXMLSchemaCollection.CompiledSchema`, `TXMLErrors.Add` and
  `NodeWrapper` in `LX2.DOM.Classes`. A node of a document that no `IXMLDocument` holds (the
  tree of a reader, a document built through the helpers) gets a wrapper with a nil
  `OwnerDocument`, and the `ParentNode` of its root is nil.
- `libxml2.API`: `xmlTextReaderMode`.

### Changed

- `IXMLElement.SetAttribute(Name, TDateTime)` writes `xs:date` (`2026-01-05`) or `xs:dateTime`
  (`2026-01-05T09:03:07`); it wrote `2026-1-5 9:3:7`, which neither XML Schema nor ISO 8601
  accepts.
- DOM node wrappers cost less to create and free: the error lists of a document no longer
  carry a lock of their own, and the XSLT error list of a node and the success error object of
  a document are made on first use.
- `Binaries\Linux64`: `libxml2.so.16` and `libxslt.so.1` are linked by `Native\Build.ps1` from
  the objects of the Linux64 archive: libxml2 2.15.4 and libxslt 1.1.45 with the local patches
  and the feature set of the static build, glibc 2.34 or later. They replace development
  snapshots of libxml2 2.15 and libxslt 1.1.44 that needed glibc 2.38 and did not load on
  Ubuntu 22.04. `install.sh.sample` copies them into the directory of an application instead
  of `/usr/local/lib`, where they would take the place of a `libxml2.so.16` of the
  distribution.
- `Native\Build.ps1` compiles with `-fmacro-prefix-map`: `__FILE__` in the libxslt messages
  names the source relative to `Native`, so the objects no longer depend on, or carry, the
  directory of the build machine; `llvm-lib` gets the members of the WinARM64EC archive by name,
  without the temporary directory they are built in. The Linux64 and WinARM64EC archives and the
  three Win64 objects that named a source (`xslt_attrvt.o`, `xslt_preproc.o`, `xslt_transform.o`)
  are rebuilt this way; the other Win64 objects stay the profile-guided build.

### Fixed

- SAX: an exception raised by a handler (`DoStartElement`, `DoCharacters` and the rest) came out
  of `TLX2SAXParserWrapper.Parse` as an access violation, because the parser built a new exception
  by calling the constructor on the class reference; `ParseFile` raised a plain `Exception` with
  the message only. `Parse` and `ParseFile` now raise the object the handler raised, with its
  class, message and fields, and stop reading the source at it. The protected
  fields `FWasException`, `FExceptionClass` and `FExceptionMessage` are gone: a descendant that
  catches an exception in a handler leaves it to propagate, or calls `DoException` from its
  except block.
- `LX2Lib.Initialize` called from several threads at once could load the library twice, the
  second load unloading it first (`xmlCleanupParser`) under the parse of another thread. The
  first caller loads now, the others wait for it.
- `TXMLDocument.Create(Doc, DocOwner)` did not install the node callback of libxml2: when a
  document object made that way was the first in the process, the wrappers of nodes libxml2
  freed afterwards kept pointers to freed memory.
- `libxml2.API` declarations: `xmlReaderForMemory` took its URL and encoding as `Integer`,
  `xmlTextReaderCurrentDoc` returned `xmlNodePtr`, `xmlTextReaderPreservePattern` could not take a
  nil list of namespaces, and the result of `xmlGetNsListSafe` was declared as the array itself
  instead of a pointer to it.
- `IXMLNode.RemoveAllChildNodes` freed children that wrappers still held: `NodeName`, `Xml` or
  `AppendChild` on such a node then read freed memory. A child whose subtree has a wrapper is now
  detached as `RemoveChild` detaches it and stays usable; the others are discarded whole as before.
- `TDispatchInvokable`: `Unassigned`, `Null` and the integer 0 (the `nil` literal of a script)
  passed for an interface parameter are the nil interface, so `insertBefore(Node, nil)` appends
  instead of failing with `EInvalidCast`.

## v1.3.0 — 2026-10-13

### Added

- Static linking on Windows on ARM (the WinARM64EC platform of Delphi 13.1 and later): the archive
  `Native\Lib\WinARM64EC\liblx2native.a` with libxml2 and libxslt for Arm64EC and its section in
  `LX2.Static.pas`; `Native\Build.ps1` builds it (`-Platforms WinARM64EC`) and links the smoke test.
  The application puts `Native\Lib\WinARM64EC` on its unit search path. See `Native\README.md`.

- `IXMLNode.RemoveAllChildNodes`, with `xmlNodeHelper.RemoveAllChildNodes` and
  `xmlDocHelper.RemoveAllChildNodes` below it: removes and frees all children in one pass. A
  `RemoveChild` loop makes every removed subtree self-contained in namespaces, a walk per child;
  here the children are discarded whole, and live wrappers of the freed nodes are notified. On a
  namespace declaration node it raises `EXmlUnsupported`.

### Fixed

- `TDispatchInvokable` could not take an object as an argument. A late-bound caller passes it as
  `IDispatch` or `IUnknown`, and `TValue.Cast` converts interfaces only along the declared
  ancestry, so `node.appendChild(other)` and every other method with an interface parameter
  failed with `EInvalidCast` ("Invalid class typecast"). The argument is now asked for the
  parameter's interface; an object that does not support it raises `EInvalidCast` naming the
  interface. A `Variant` variable passed by reference is read through the reference (an argument
  other than a string used to reach the method empty). Only `var` and `out` parameters write
  their value back, and a `Variant` passed by reference gets it in the caller's variable: writing
  every argument back left a copy of the value in each by-reference slot, and nobody released it.

- `TDispatchInvokable` (late-bound calls through `IDispatch`) converted `UTF8String` and
  `AnsiString(N)` parameters with the platform code page: a `UTF8String` parameter lost every
  character outside the system ANSI page before the call. The value now carries the code page
  of the parameter type (`TRttiAnsiStringType.CodePage`), and a `var` parameter of such a type
  is written back in its own code page.

- `RemoveChild`, `ReplaceChild` and `xmlNodeHelper.RemoveAttributeNode` ran
  `xmlReconciliateNs` over the whole parent after the change, and `AppendChild`,
  `InsertBefore` and `setNamedItem` over the inserted subtree. That function declares every
  namespace declared within the subtree once more on its top and resolves the other
  references by URI: `<r><a xmlns:q="urn:q"><q:x/></a><b/></r>` with `b` removed became
  `<r xmlns:q="urn:q"><a xmlns:q="urn:q"><q:x/></a></r>`, a moved element got the
  declarations of its descendants, a node put in place by `ReplaceChild` had the namespace it
  brought declared on its new parent under the prefix found there, and where two prefixes
  were bound to one URI, removing a sibling turned `b:x` into `a:x`. The parent is no longer
  touched: a removal cannot break the references of what stays. A node put in place or moved
  is reconciled alone, as MSXML keeps it: `xmlNodeHelper.DeclareOuterNamespaces` now leaves a
  reference that holds as it is, points one whose declaration is out of scope to the
  declaration in scope with the same prefix and URI, and otherwise declares the namespace on
  the element that uses it under its own prefix. It no longer goes through
  `xmlDOMWrapReconcileNamespaces`, which resolves references to the declarations of the
  ancestors by URI, the outermost first, and changes a prefix that held.
- `RemoveChild` and `ReplaceChild` acted on the node they were given wherever it was: a
  grandchild was removed or replaced, `ReplaceChild` of a node in no tree returned nil and
  `RemoveChild` of one returned it, and `InsertBefore` inserted next to a reference node that
  is not a child. `AppendChild`, `InsertBefore` and `ReplaceChild` linked a node under itself
  or its descendant, which made the tree a loop: the next walk of it never ended. The DOM now
  raises `EXmlError` with the messages of MSXML (`SNotAChild`, `SRefNotAChild`,
  `SInsertUnderItself`) and changes nothing; `setNamedItem` of a node map refuses a node put
  under itself the same way. The helpers `RemoveChild`, `ReplaceChild`, `InsertBefore` and
  `AppendChild` return nil in these cases.
- An attribute taken from its element (`RemoveAttributeNode`, `RemoveNamedItem`,
  `RemoveQualifiedItem`) kept pointing at the declaration of its namespace on the element.
  Set on another element, it was written without a declaration (`<f p:a="1"/>`), and once
  the element went, its name and namespace were read from freed memory. The attribute now
  keeps its namespace in a declaration owned by the document (its `oldNs` list, where
  libxml2 keeps the namespaces of attributes adopted without an element), and an element it
  is set on declares the namespace, as in MSXML: `<f xmlns:p="urn:p" p:a="1"/>`. When that
  element binds the prefix to another URI, the attribute takes a new prefix (`p1`) where
  MSXML refuses with a namespace conflict.
- `xmlDocHelper.CreateRoot` and `CreateChild`, and `CreateRoot` and `CreateChild` of the DOM
  document, made the namespace of the element a declaration attached to no node. Nothing
  freed it, so each call with a namespace URI leaked one. `CreateRoot` also passed the
  qualified name together with a namespace of its prefix, so a root `p:r` was written
  `<p:p:r xmlns:p="urn:p">`. The namespace is now declared on the element itself, as MSXML's
  `createNode` declares it: `<p:r xmlns:p="urn:p"/>`, and `<r xmlns="urn:p"/>` for a name
  without a prefix.
- `CreateChild` did not keep the name it was given. A namespace bound in scope to another
  prefix gave the child that prefix (`p:c` became `q:c`). A namespace not in scope was
  declared under a made-up prefix (`<default:c xmlns:default="urn:q"/>`, `p1:d` when the
  parent bound `p` to another URI). A prefixed name without a namespace URI lost its prefix,
  because the prefix was looked up among namespace URIs (`xmlSearchNsByHref`). The child now
  gets the name it was given, as `createNode` followed by `appendChild` give it in MSXML: a
  declaration in scope of the parent serves it only if that declaration binds the same
  prefix to the same URI, and any other namespace is declared on the child. A prefix without
  a namespace URI takes the declaration in scope, or stays in the name when there is none.
  `ResolveNamespace` used to be ignored; it now gives the child the prefix bound to the
  namespace URI in scope, if there is one.
- `CreateRoot` of the DOM document freed the root it replaced, so a reference to that root
  lost its node. The root is now replaced the way setting `DocumentElement` replaces it, and
  the old root stays usable. `CreateChild` of the DOM document with a nil parent raised an
  access violation; it now creates the root, as `xmlDocHelper.CreateChild` does.
- A detached node (removed, replaced, or a replaced document element) was freed with its
  whole subtree as soon as the last reference to the node itself went, although references
  to its descendants were alive: any use of them raised an access violation. A replaced
  document element nothing referred to was freed at once, with the same effect on
  references into it, and so was the context node of a `SelectNodes` list. A detached
  subtree now lives while anything refers into it and goes with the last such reference,
  as in MSXML: a descendant keeps its parent chain up to the detached node, which has no
  parent, and can be put back into a document; a `SelectNodes` list holds the node it was
  selected from. Freeing a detached node walks its subtree once to look for such
  references; while none is kept, nothing else costs more than before.
- `CreateElementNs` of `xmlDocHelper` and of the DOM document did not split the prefix off the
  name: `CreateElementNs('urn:p', 'p:a')` made an element named `p:a` in a default namespace,
  written `<p:a xmlns="urn:p"/>` with the prefix `p` declared nowhere, and an empty namespace
  URI gave a declaration without a URI. The element is now made as MSXML's `createNode` makes
  it: `<p:a xmlns:p="urn:p"/>`, `<a xmlns="urn:p"/>` for a name without a prefix, and without
  a namespace URI the element `CreateElement` makes.
- `AddChildNs` of `xmlNodeHelper` and of the DOM element put the whole qualified name into a
  namespace found in scope, so `AddChildNs('q:total', 'urn:q')` under `xmlns:p="urn:q"` gave
  `<p:q:total/>`, and it created a child without a prefix in no namespace at all when its
  namespace URI was not in scope: `<total/>`, which a default namespace of the parent claimed
  once the document was read back. A prefixed name now keeps its prefix, as `createNode`
  followed by `appendChild` keep it in MSXML: a declaration in scope serves the child only if
  it binds that prefix to the URI, otherwise the namespace is declared on the child
  (`<q:total xmlns:q="urn:q"/>`). A name without a prefix still takes the prefix the URI has
  in scope, and gets `<total xmlns="urn:q"/>` when the URI has none. Without a namespace URI
  `AddChildNs` is `AddChild`.
- The attributes of an element (`IXMLNode.Attributes`, its enumerators) and a namespace
  declaration taken from them as an attribute (`xmlns:p`) kept bare libxml2 pointers and held
  nothing: once nothing else referred to the element, the element was freed under them and
  they read freed memory. So it went with `Doc.DocumentElement.Attributes` kept after the
  document was let go, with the attributes of a removed element or of one created and never
  inserted, and with the attributes of the root after a reload (`LoadXML`, `Load`). The list,
  its enumerators and a declaration that belongs to an element now hold the element, and
  with it its document and a detached subtree it is in, as in MSXML. A declaration removed
  from its element (`RemoveNamedItem('xmlns:p')`) is the same node and belongs to no element
  afterwards, like one made by `CreateAttribute('xmlns:p')`, whose `NextSibling` and
  `PreviousSibling` raised an access violation and now return nil. `OwnerDocument` of a
  declaration is the document of its element; it was nil for the declarations of a parsed
  document.
- The enumerator of `Attributes` and `Attributes.NextNode` stopped after the namespace
  declarations of an element that has any and never reached its ordinary attributes. They
  now go through the declarations and then the attributes, in the order of `Item`.

## v1.2.0 — 2026-10-08

### Changed

- `GetElementsByTagName` and `GetElementsByTagNameNS` select elements as MSXML and DOM
  Level 2 do. The list of an element holds its descendants at any depth (it held the direct
  children only), the list of a document holds the root element too (it was left out). By
  tag name the qualified name is compared, `'*'` matches every element and an empty name none
  (it matched every element). By namespace the namespace URI and the local name are compared,
  `'*'` matches any value of either and an empty URI means no namespace; the URI used to be
  ignored and the local name compared with the qualified one, so prefixed elements were never
  found. A document without a root element gives an empty list instead of nil.
- `IXMLElement.GetElementsByTagNameNS`: the same selection by namespace URI and local name
  among the descendants of an element, the element itself excluded, as in DOM Level 2.
- A transformation of a node other than the document (`TransformNode`, `Transform`,
  `TransformNodeToObject`, `TransformNodeToStream` of an element, attribute or text node, and
  `xmlNodeHelper.Transform`) starts at that node, as `transformNode` of MSXML does: the first
  template is chosen for the node itself, with `position()` and `last()` equal to 1, and a
  template matching `/` does not fire. It used to start at the document whatever node it was
  called on: libxslt replaces the start node with the document, and the
  `initialContextNode` that LX2 set never reached it. Global variables and parameters are
  still evaluated at the document node, and absolute paths address the whole document. The
  start node comes through `ctxt->node` of the transform context, which libxslt honours with
  the new local patch `Native\Patches\020-xslt-user-start-node.patch`; with a libxslt loaded
  from elsewhere (`XSLTLib.Load`) the processing of a node still starts at its document.

### Fixed

- `CreateElement` and `CreateNode(NODE_ELEMENT, ...)` with a prefixed name and no namespace
  URI dropped the prefix, so an element whose prefix was declared right after creation
  (`CreateElement('ns1:File')`, then `SetAttribute('xmlns:ns1', ...)`) was written out in no
  namespace and failed validation against its schema. The prefix is now kept, as in MSXML.
- Assigning `Value` to an attribute that had no owner element yet (`CreateAttribute('p:name')`)
  raised an access violation: the document was taken from the attribute's parent. It is now
  taken from the attribute itself. `CreateNode(NODE_ATTRIBUTE, ...)` with a prefixed name and
  no namespace URI keeps the prefix and binds it on attachment, like `CreateAttribute`.
- `CloneNode` wrapped the copy in a plain `TXMLNode` whatever the node type, so the copy of an
  element did not support `IXMLElement` and a cast to the element class failed. The copy now
  gets the wrapper of its node type.
- `IXMLSchemaCollection` compiled a schema file twice when it was both added to the collection
  (loaded with `Load`) and included by another added file, and the compilation failed with
  "A global complex type definition '...' does already exist": the include was resolved by
  `xmlBuildURI`, which writes a Windows path with `/`, so it did not match the URL of the
  added document. Locations relative to a document loaded from a file are now resolved by
  file system rules, and a file is one schema document however its path is spelled
  (separators, `.` and `..`, letter case on Windows); a file added twice is compiled once.
  The neighbours of a file in a directory with non-ASCII letters or braces in its path,
  which `xmlBuildURI` refuses, are found as well.
- `InsertBefore` of a node of the same document (one made by `CreateElement`, or one moved
  within the tree) released a reference to the document that the wrapper of the node still
  held, so the document could be freed while in use. The reference now moves only when the
  node changes documents or libxml2 frees it (adjacent text nodes merged), as in
  `AppendChild`.
- `xmlStrSame` read through nil when one of the strings was absent, as the prefix of a
  default namespace declaration is: looking up a namespace declaration by name
  (`GetAttribute('xmlns:p')`, `Attributes.GetNamedItem('xmlns:p')`) on an element that
  declares a default namespace raised an access violation. A nil string now equals only
  nil, as in libxml2.
- The SAX parser leaked the name and value strings of every attribute but the last one of
  each element: `NewUtf16String`, `NewRawString` and `NewUtf8String` overwrote the target
  variable without releasing what it held, and a string function's result arrives holding
  the variable it is assigned to (inside a loop, the previous iteration's string). A 220 MB
  document with a dozen attributes per element left about 850 MB allocated. The
  constructors now release the previous value (`out Result: Pointer` became `var`).
- `xmlEscapeString` of an empty value returned whatever the receiving variable held, for
  instance the previous iteration's escaped text; it now returns an empty (nil) string.
- `ChildNodes.Item[I]` walked from the first child on every call, so a walk over the list
  by index was quadratic: 100 000 children took about six minutes. The node now remembers
  the position of the last call and steps from the nearest of it, the first and the last
  child; the list stays live, because every change of a document whose lists remember a
  position moves `xmlTreeGeneration` (new `xmlDoc.KeepListPositions` and `TreeChanged`,
  called by the helpers and the DOM layer; xsl:strip-space, which libxslt applies to the
  source document, included). `Item[-1]` returned the first child instead of nil.
- `GetElementsByTagName(...).Item[I]` and `Length` walked the (sub)tree from the start on
  every call. The list now remembers its position the same way and steps between matching
  elements forward and backward in document order; renaming an element and changing its
  namespace move the generation too, since the list selects by the qualified name. The tag
  name is compared in place instead of being built for every node. Entity references and
  the DTD are leaves of the walk: libxml2 keeps the parsed text of an entity under its
  declaration, and the walk used to descend into it and end there.
- A `ChildNodes` list kept a raw pointer to its node, and a `GetElementsByTagName` list to
  the root element: the list of a document read after `LoadXML` or `Load` used the freed
  document. A list now holds the wrapper it was taken from, reads that node (the document
  itself for a document) on every call, and keeps it alive for as long as the list lives.
- `TransformNodeToObject` freed the source instead of the output's previous document: a
  transformed document was left without its tree, and a transformed element was passed to
  `xmlFreeDoc`, which ended in an access violation. The output's previous document leaked,
  and the result was not linked to the output wrapper, so `OwnerDocument` of its nodes was
  nil. The output now takes the result the way `LoadXML` takes a parsed document, and the
  source stays intact, as in MSXML.
- `TransformNode` of an element handed the element to libxslt as the source document, and
  libxslt read document fields from the element node. The internal subset of a document
  lies where an element keeps the document order index of XPath, so after any query that
  indexed the document (`SelectNodes`, any `SelectSingleNode` but a simple path) libxslt took
  the index for a DTD node and unlinked it: an access violation that killed the process.
  `xmlDocHelper.TreeChanged` read past the end of the node as well. The element is now
  transformed through `xmlNodeHelper.Transform`, like the `Transform` overloads of a node.
- `xmlNodeHelper.Transform` did not tag a `RawByteString` result with the code page of the
  `xsl:output` encoding, and its `string` overload decoded the result as UTF-8 whatever that
  encoding was: `IXMLNode.Transform` of an element with `encoding="windows-1251"` gave broken
  text. Both overloads now share the serialization of `xmlDocHelper.Transform`.
- `xsltTransformContext` in `libxslt.API` was declared `packed`, while C aligns the structure:
  every field after `type` lay 4 to 36 bytes before its C counterpart, and `lasttsize` was a
  pointer instead of an `Integer`. A field written through the record landed in a neighbour;
  the `initialContextNode` and `initialContextDoc` that LX2 wrote went into `tmpDoc`,
  `internalized`, `nbKeys` and `hasTemplKeyPatterns` (which libxslt happened to recompute or
  hold at the same truth value). The record now matches the C structure field for field on
  Win64 and Linux64; a test checks it against the values `xsltNewTransformContext` sets.
- A node still referenced from Delphi when its document took new content (`LoadXML`, `Load`,
  `LoadFromBytes`, `LoadFromMemory`, `LoadFromStream`, `TransformNodeToObject` into that
  document) outlived its libxml2 document, which was freed. A detached node (removed with
  `RemoveChild`, or created and never inserted) kept a dangling `doc` and names in the freed
  dictionary: releasing it ended in an access violation or a corrupted heap. A node of the
  old tree lost its libxml2 node, failed on any access and kept the document wrapper alive
  for good. The old libxml2 document now passes to an internal retired `TXMLDocument`, which
  takes over exactly the references the node wrappers hold through it and frees it with the
  last of them. As in MSXML, the nodes stay usable and can be moved into the new content;
  `OwnerDocument` gives the reloaded document, and the old top-level nodes show no parent
  and no siblings. A document that does not own its libxml2 document (the one
  `IXMLSchemaCollection.Get` returns) no longer frees it on reload. The list `SelectNodes`
  returns held no reference on its document at all, so its items read freed memory once the
  document was reloaded or released; it now holds the document as a node wrapper does.
- A node wrapper released its document reference through the document its node belonged to
  at that moment, not the one it had taken the reference on. A move to another document
  carried the reference of the moved node only (`AppendChild`, `InsertBefore`, `setNamedItem`)
  or none at all (`ReplaceChild`, `DocumentElement`), so wrappers of the subtree kept the
  source document for good and released the target once more than they had referenced it,
  which could free it while in use. `AppendChild` released the source before the adoption,
  freeing the dictionary of the node under it when that was the last reference. A wrapper now
  remembers the libxml2 document it holds (`TXMLNode.FHeldDoc`) and releases that one, every
  wrapper of a moved subtree takes its reference to the new document after the move, and a
  wrapper whose node libxml2 freed (merged text, a descendant of a freed detached node)
  releases its reference when it goes instead of never.
- `InsertBefore`, `ReplaceChild`, `DocumentElement`, `setNamedItem` and
  `IXMLAttributes.SetNamedItem` with a node of another document now adopt it before linking it,
  as `AppendChild` did (`xmlDOMWrapAdoptNode`): the namespaces it uses are declared in the new
  document. They used to leave a node pointing at namespace declarations of the old
  document; an attribute moved by `IXMLAttributes.SetNamedItem` was written without its
  declaration and read the freed old document once that went. `InsertBefore` and
  `ReplaceChild` refuse (nil) a fragment or DTD node of another document, as `AppendChild`
  does: libxml2 does not adopt them.
- Setting `DocumentElement` to the element that already is the root
  (`Doc.DocumentElement := Doc.DocumentElement`) freed the root while it stayed linked: an
  access violation or a corrupted heap. `xmlDocSetRootElement` of libxml2 2.15 returns the
  root itself when it is set again, and `xmlDocHelper.SetDocumentElement` freed whatever came
  back. The root set again now stays as it is. Setting another element no longer frees the
  replaced root either: as in MSXML, it stays detached and usable for as long as its wrapper
  lives and goes with the wrapper; a root without a wrapper is freed at once. The new
  `xmlDocHelper.ReplaceDocumentElement` returns the replaced root unlinked;
  `SetDocumentElement` frees it as before.
- `ReplaceChild` freed the child it returned, so the result had no libxml2 node and failed on
  any access. As in MSXML, the old child is now returned detached and usable, and goes with
  its wrapper. A child replaced by itself (`xmlReplaceNode` answers nil) freed a node still in
  the tree; it now stays in place and is returned. A replacement libxml2 does not make (an
  attribute and a node of another type) returns nil instead of freeing the child still in
  place.
- A node taken out of its tree by `RemoveChild` or `ReplaceChild`, and an element of the
  root's subtree set as `DocumentElement`, kept pointing at namespace declarations of the
  tree: the node was written out (`Xml`) without them and read freed memory once the element
  carrying them went. Such declarations are now made anew on the node
  (`xmlNodeHelper.DeclareOuterNamespaces`, over `xmlDOMWrapReconcileNamespaces`), as MSXML
  writes the node; declarations within its subtree stay as they are. The same path declares
  the namespace of the root `xmlDocHelper.CreateRoot` makes, which was written without it.

## v1.1.0 — 2026-09-21

### Changed

- Text with non-ASCII characters stays on the fast path of the libxml2 parser
  (`Native\Patches\010-chardata-utf8-fast-path.patch`, the first local patch to the
  imported sources; `Native\Patches.ps1` applies and verifies them). Before, the first
  byte of a Cyrillic letter sent the rest of the text node to the character-by-character
  path, which took about 40 % of a SAX parse of a Russian document.
- Single-byte code pages convert through tables built at `iconv_open` instead of
  `MultiByteToWideChar`/`WideCharToMultiByte` per 1024 characters: saving a document as
  windows-1251 no longer costs twice a save as UTF-8.
- `DefaultParserOptions` includes `xmlParseCompact` (new member of `TXmlParserOption`,
  `XML_PARSE_COMPACT`): text shorter than 16 bytes is stored inside the node, one
  allocation less per number, code or date.

### Fixed

- `SelectSingleNode` with a path made of names only (`a`, `a/b`, `/a/b`, `//a/b`) did not
  follow XPath: the fast evaluator matched the first step against the context node itself,
  so `element.SelectSingleNode('child')` returned nil while `SelectNodes('child')` found the
  node; an absolute path started at the context node instead of the document; `//a/b` missed a
  match nested in another `a` and could return a node that is not the first in document
  order. The evaluator is rewritten: a relative path starts at the children of the context
  node, `/` and `//` at its document, and steps after a `//` are checked against the ancestors
  of every candidate in document order. A test compares it with libxml2 over a set of paths
  and context nodes. Parsing no longer writes into the query string, and a path ending with
  `/` goes to libxml2. The namespace rule is unchanged: a name without a prefix fits any
  namespace.
- Late-bound calls (`IDispatch`) took the first method of the name whatever the arguments:
  `setAttribute(name, 42)`, `toString(True)`, `save(path)` reached the wrong overload or
  failed with "Wrong parameter count". The overload is now chosen by the number and types of
  the arguments. `IXMLDocument.LoadXML` has forms without `Options` instead of a default
  value, which RTTI does not keep: `doc.loadXML(text)` works late-bound. Reading a plain
  property with a bare method call no longer ends in "Method not found".
- Late-bound callers (`IDispatch`, a `Variant` in a script) could not reach members that the
  implementing class declared under another name than the interface, or not at all: interface
  properties carry no RTTI, so dispatch names come from the class. `item` of every node list
  but the attribute list (the class called it `Items`), `schemas` of a document,
  `ownerElement` of an attribute, `level` of a parse error, `next` and `_newEnum` of the error
  collection failed with a member-not-found error. `IXMLErrors` and `IXSLTErrors` gained `Item`
  next to the default `Items`, the MSXML name. A test now checks that every `Get_X`/`Set_X` of
  an implemented interface resolves as `X`.
- A property of a class type (`TXMLDocument.Errors`) came back to a late-bound caller as a
  value that could not be called; objects that implement `IDispatch` are now returned as
  `IDispatch`, like interfaces.
- A simple path (`//name`, `/a/b`, no predicates) queried on a document crashed with an
  access violation when the document had been parsed from memory, and an absolute path
  (`/a/b`) found nothing on any document: the fast evaluator compared the document node
  itself with the first step, and a document parsed from memory has no name. A query on a
  document now starts at its root element, and only elements are ever compared with a step.
- `IXMLNode.InsertBefore` with a nil reference node crashed instead of appending; the usual
  source of the nil is `parent.FirstChild` of an empty parent.
- `LX2.Types` did not compile for Linux64: the SSE2 routines are inline assembler written
  against the Win64 calling convention, and they were guarded by `CPUX64` alone. They are
  now compiled only for Win64 with the inline assembler available; every other target takes
  the Pascal path. `LX2.SAX` names `Posix.Unistd` on POSIX, which removes the H2443 hint
  about `FileClose`.
- XPath queries whose results need sorting were quadratic in documents with thousands of
  sibling elements: without an index libxml2 finds the order of two elements by walking
  the tree, and `//*[not(*)]` on a 7.6 MB payment packet took 26 seconds. The first query
  now indexes the elements in document order (`xmlXPathOrderDocElems`, 9 ms on that
  document, the same query 56 ms after it); `xmlDocHelper.OrderElements`,
  `ElementsChanged` and `ElementsOrdered` expose the mechanism. The helpers and the DOM
  layer drop the index when a node that may carry one is attached elsewhere, so a moved
  element cannot leave a stale order behind; after moving elements through libxml2
  directly, call `ElementsChanged`.

### Added

- Static build for Linux64: `Native\Build.ps1 -Platforms Linux64` compiles libxml2 and
  libxslt for `x86_64-linux-gnu` into `Native\Lib\Linux64\liblx2native.a`, and
  `LX2.Static.pas` gets a Linux half that declares the entry points as
  `external 'liblx2native.a'`. With `LX2.Static` in a uses clause a Linux executable needs
  neither `libxml2.so.16` nor `libxslt.so`; the application puts `Native\Lib\Linux64` on its
  library path. The same set of entry points is bound as on Win64. `-Test` links the smoke
  test with dcclinux64 and runs it in WSL.
- The Linux archive runs on glibc 2.33 and later (`stat64` is a function only since then);
  the oldest system it is meant for is Ubuntu 22.04 with glibc 2.35. The objects are built
  with `-std=gnu11` and without `_GNU_SOURCE`: with it the headers of glibc 2.38 redirect
  `sscanf` and `strtoul` to `__isoc23_*`, and the executable stops loading on older
  distributions. `Build.ps1` keeps a closed list of the glibc names the objects may
  reference. An application still has to be linked against the SDK of the oldest system it
  runs on: the symbol versions of the RTL calls come from there.
- `LX2StaticSmoke` loads a document by file name and checks that a directory and a missing
  file are refused; the file path of the C runtime was not covered before.
- `Native\Pgo.ps1`: profile-guided build of the objects with another LLVM (upstream or
  the one of Visual Studio) over a corpus of documents; `Build.ps1 -Clang`/`-Profile`
  underneath it. Measured on real documents: DOM parse −10 %, push parse −30 %, C14N −20 %.
- `Tests\LX2Bench`: the throughput benchmark (`Bench.ps1`), with a `--verify` mode that
  two builds of the objects must agree on.

- `LX2Lib.Load` no longer installs the libxml2 debug allocator in release builds: the
  library keeps the C runtime heap, and `LX2Lib.UseHostMemoryManager := True` before
  `Initialize` hands it to the Delphi memory manager instead (`xmlMemSetup` with wrappers
  over `GetMem`/`ReallocMem`/`FreeMem`). The debug allocator, with its per-block header
  and a global mutex on every call, stays only in builds with `DEBUG` defined, where
  `xmlMemUsed` feeds the leak tests. On a 31 MB document the release build parses 1.2×
  faster on the C heap and 1.5× on FastMM5, evaluates XPath and validates against a
  schema up to 2× faster; with four threads parsing at once the debug allocator had
  serialized them to an eighth of the single-thread throughput, and the Delphi manager
  scales worse than the C heap there, which is why the C heap is the default.

- The static Win64 build of libxml2 no longer includes RelaxNG, Schematron, XPointer,
  XInclude and the debug dumps: the binding exposes none of them, and dcc links every
  object whole, so `xmlreader` and `xmlschemas` dragged them into each executable. The
  code linked from `LX2.Static` shrinks by about a tenth. `xmlTextReaderRelaxNGSetSchema`,
  `xmlTextReaderRelaxNGValidate`, `xmlTextReaderRelaxNGValidateCtxt` and `xmlSchemaDump`
  stay `nil` in the static build; `XML_PARSE_XINCLUDE` and `xsltSetXIncludeDefault` are
  accepted and do nothing. A DLL built with these features still works through
  `LX2Lib.Load`.

## v1.0.3 — 2026-09-09

### Fixed

- Validation through `IXMLSchemaCollection` with a schema split over several documents
  held in memory. The collection wrote merged copies to temporary files, reloaded the last
  one and treated "no matching global declaration available for the validation root" as
  success, so a document checked against a multi-file schema passed whether it was valid
  or not. The set is now compiled the way `XmlSchemaSet` does in .NET: an `xs:import` of
  a namespace present in the collection is served from the collection regardless of its
  `schemaLocation`; other `xs:include`/`xs:import`/`xs:redefine` locations go through the
  `IXMLResolver` passed to `Add` (which was accepted and ignored before) or, for a document
  loaded from a file, to the file next to it; a location that resolves nowhere is skipped
  with a warning instead of an error, so the documents of one namespace added one by one
  form a single schema even when they include each other by file names. Every document of
  a namespace keeps its own `elementFormDefault` and prefixes: they are joined by an
  `xs:include` wrapper, not by copying nodes. All parts reach libxml2 from memory through
  the global external entity loader, because the resource loader set on the schema parser
  context is not passed to the nested contexts libxml2 creates for imported documents.
  A document whose root element no schema declares is now reported as invalid.
- The compiled schema is cached until the next `Add` or `Remove` instead of being rebuilt
  on every `Validate`.

### Added

- `IXMLSchemaCollection.Errors`: the diagnostics of the last compilation, warnings included.
  When the schema does not compile, `Validate` returns `False` and copies them into the
  document's `Errors` as well.

## v1.0.2 — 2026-09-06

### Fixed

- XPath queries without an explicit namespace list (`SelectNodes`, `SelectSingleNode`,
  `XPathEval`) saw only the namespace of the context node itself. Every prefix declared on
  the context node or on any of its ancestors is now registered, the nearest declaration
  winning, so `//p:item` works from an unprefixed root that carries `xmlns:p`.
- `xmlNodeHelper.GetElementsByTagName` never returned when called on an element with
  children: the walk restarted from the first child on every step instead of advancing
  from the current node. The DOM layer (`IXMLElement.GetElementsByTagName`) uses its own
  list and was not affected.
- Parsing single-byte encodings (`windows-1251`, ISO 8859, KOI8) through the static build
  was about 20 % slower than the DLL: the iconv shim probed every input byte for a DBCS
  lead byte. Single-byte code pages are recognised once per descriptor (`GetCPInfo`) and
  converted in 1024-character chunks; the same document now parses about 9 % faster than
  with the DLL.

## v1.0.1 — 2026-09-06

### Fixed

- `xmlNodeHelper.SelectSingleNode` (and therefore `IXMLNode.SelectSingleNode`) leaked the
  libxml2 `xmlXPathObject` when a valid XPath expression selected nothing: the early exit
  skipped `xmlXPathFreeObject`. Reported in
  [#5](https://github.com/apokroy/LX2/issues/5). The single-node query now evaluates
  through `XPathEval` like `SelectNodes`, which also registers the namespaces in scope, so
  a prefixed query such as `//p:item` works in `SelectSingleNode` too.
- Regression tests in `Tests\LX2APITests.pas` check `xmlMemUsed` across empty results and
  the namespace resolution.

## v1.0.0 — 2026-09-06

### Static linking of libxml2 and libxslt (Windows x64)

libxml2 and libxslt are now compiled into COFF objects that ship with the repository
(`Native\Lib\Win64`) and are linked into the executable by the new `LX2.Static` unit.
`libxml2.dll` and `libxslt.dll` are no longer required, no longer deployed and no longer
part of the repository. Building an application needs nothing but Delphi; the C compiler
(`bcc64x` from RAD Studio) is used only to update the libraries.

- New unit `Source\LX2.Static.pas`, generated by `Native\Build.ps1` from the declarations
  in `libxml2.API.pas` and `libxslt.API.pas`. Add it to the uses clause of the project or
  install the package, which contains it; `LX2Lib.Load`/`XSLTLib.Load` then bind to the
  objects and `LX2Lib.LibraryFileName` is empty. On platforms other than Win64 the unit is
  empty and late binding stays as it was.
- The C runtime comes from `ucrtbase.dll` (Windows 10 and later); the `printf` family,
  the POSIX file aliases, iconv (on top of `MultiByteToWideChar`, every Windows code page)
  and the Win32 declarations are provided by the small shims in `Native\Source\shim`.
- `Native\Import.ps1` fetches a libxml2/libxslt release from the GNOME mirrors on GitHub,
  `Native\Build.ps1` builds the objects with `-O3` for the x86-64 baseline (SSE2, no
  `-march`), checks that every unresolved symbol is covered, regenerates `LX2.Static.pas`
  and runs a smoke test. See `Native\README.md`.
- `LX2Lib` and `XSLTLib` gained a `StaticBinder` hook; `IsLoaded` now reflects the state
  (it was never set before); `Unload` works in both modes.

### Bundled libraries

- libxml2 2.15.4 (was 2.14.4), libxslt 1.1.45 (was 1.1.43). The bindings target the
  libxml2 2.15 API; the version series is pinned in `Native\Import.ps1`.
- Linux64 keeps the shared libraries in `Binaries\Linux64` (`libxml2.so.16`,
  `libxslt.so`); most distributions ship an older libxml2 with the `.so.2` soname that LX2
  cannot use, so deploy the bundled files with the application.

### Library changes since v0.9-beta.1

- Own XPath engine for simple location paths that ignores namespaces, the way MSXML does;
  everything else still goes to the libxml2 evaluator.
- Validation over several schema files (`IXMLSchemaCollection`), and a check against
  adding a schema collection to itself.
- Transformation results are converted to the default encoding when the stylesheet output
  is not UTF-8.
- SAX parser error handling; callbacks return defaults when an error occurs.
- Memory leak on `RemoveChild` fixed; an unneeded namespace release removed.
- `xsltSetGenericErrorFunc` was looked up under a misspelt name and stayed unassigned in
  DLL mode; fixed.
- Assorted bug and performance fixes in the helpers and the DOM classes.

### Repository

- `README.md` rewritten: layers, examples for the helpers, the DOM and SAX, static
  linking, encodings, error handling, updating the libraries.
- `Samples` removed; the README examples and the DUnitX suite in `Tests` cover the same
  ground.
- `Binaries\Win64` removed (see above).

### Upgrading

1. Add `LX2.Static` to the uses clause of every executable (or install the package).
2. Stop deploying `libxml2.dll` and `libxslt.dll`.
3. To keep loading a DLL instead, leave `LX2.Static` out and call `LX2Lib.Load` as before;
   the DLL must be libxml2 2.14 or later.

### Requirements

Delphi 10.3 Rio or later (developed with Delphi 13.1); Windows x64 with static linking,
Windows x64 or Linux64 with a shared library. Win32 compiles but is not tested.

## v0.9-beta.1 — 2025-07-18

First public release: raw API bindings with late binding, record helpers, SAX and DOM
layers, prebuilt libxml2/libxslt for Win64 and Linux64.
