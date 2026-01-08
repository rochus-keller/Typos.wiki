> Perplexity Deep Research created this document for me (as the second attempt) and as it seems it is the only document describing the core philosophy of DocBook, the element taxonomy and the conceptual classes and their relationships; don't ever try to understand "The Definitive Guide" without first reading this one.

# DocBook 5.2 Conceptual Framework
## A Hierarchical Element Taxonomy and Structural Model

**Version:** 1.0  
**Date:** January 2026  
**Purpose:** Comprehensive conceptual framework for DocBook 5.2 with complete hierarchical taxonomy, without XML/RELAX NG/DTD syntax

---

## Table of Contents

1. [Core Philosophy and Design Principles](#1-core-philosophy-and-design-principles)
2. [Complete Element Taxonomy](#2-complete-element-taxonomy)
3. [Formal Conceptual Class Definitions](#3-formal-conceptual-class-definitions)
4. [Relationship and Nesting Rules](#4-relationship-and-nesting-rules)

---

## 1. CORE PHILOSOPHY AND DESIGN PRINCIPLES

### 1.1 Design Philosophy

DocBook embodies several foundational principles that shape its structure and usage:

**Semantic Markup Over Presentation**  
DocBook elements represent *what* something is (a warning, a procedure step, a class name) rather than *how* it should look. This separation enables the same content to be rendered differently for print, web, mobile, or accessibility tools without changing the source.

**Domain Focus: Technical Documentation**  
While DocBook can document any subject, its element vocabulary is optimized for software, hardware, and technical system documentation. Elements like `function`, `command`, `guibutton`, and `errorcode` reflect this heritage.

**Hierarchical Document Structure**  
DocBook enforces a clear containment hierarchy (Set → Book → Part → Chapter → Section → Block → Inline), mirroring how technical documents are actually organized and consumed.

**Completeness and Precision**  
DocBook provides approximately 400 elements to capture fine-grained semantic distinctions. This allows tools to extract, query, and repurpose content intelligently (e.g., "find all GUI elements" or "extract all procedures").

**Extensibility Through Customization**  
Organizations can create DocBook subsets or extensions tailored to their documentation standards while maintaining compatibility with standard DocBook toolchains.

**Separation of Content and Metadata**  
The `info` element wrapper provides a consistent place for metadata (authors, revision history, copyright) across all structural levels, keeping it separate from content.

### 1.2 Historical Context

- **Origins (1991):** Created by HaL Computer Systems and O'Reilly & Associates for UNIX documentation
- **SGML Era (1992-1998):** Defined using SGML DTDs, DocBook 3.x and 4.x
- **XML Transition (1998-2005):** DocBook 4.x released as XML DTD
- **Modern Era (2006-present):** DocBook 5.x uses RELAX NG + Schematron as normative schema
  - **Key change in 5.0:** Namespace adoption (`http://docbook.org/ns/docbook`), single `info` element
  - **DocBook 5.2 (2024):** Added `danger` admonition, `formalgroup`, new synopsis elements, legal section support

### 1.3 Core Design Decisions

**Namespaces (DocBook 5.0+)**  
All DocBook elements reside in `http://docbook.org/ns/docbook`. This enables mixing DocBook with MathML, SVG, or other vocabularies without name collisions.

**RELAX NG + Schematron Validation**  
DocBook 5.x uses RELAX NG for structural constraints (what can contain what) and Schematron for semantic rules (e.g., "a `step` with `performance='required'` must have specific content").

**Modular Content Model**  
Elements are grouped into reusable patterns (e.g., `db.components`, `db.blocks`, `db.inlines`). This makes customization predictable and schema maintenance tractable.

**Topic-Based Authoring (DocBook 5.1+)**  
The `topic` element and Assembly schema support modular documentation where independent units are combined into different deliverables (single-sourcing).

---

## 2. COMPLETE ELEMENT TAXONOMY

### Hierarchical Classification

DocBook elements fall into seven primary structural categories, forming a containment hierarchy:

```
Level 0: SET (collections of books)
    ↓
Level 1: BOOK (complete works)
    ↓
Level 2: DIVISION (parts, references)
    ↓
Level 3: COMPONENT (chapters, appendices)
    ↓
Level 4: SECTION (nested subdivisions)
    ↓
Level 5: BLOCK (paragraphs, lists, tables)
    ↓
Level 6: INLINE (text-level markup)
```

---

### 2.1 LEVEL 0: SET ELEMENTS

**Container for multiple related books**, such as a product documentation suite.

#### 2.1.1 `set`
**Purpose:** The top-level container for a collection of books. Used when multiple books should be packaged, indexed, or cross-referenced together.

**Use Cases:**
- Complete documentation for a software product (Installation Guide, User Manual, API Reference as separate books)
- Book series (multi-volume encyclopedia, textbook series)
- Related works that share a common index or navigation

**Contains:**  
- Metadata (`info`)
- Optional front matter (`dedication`, `toc`, `lot`)
- One or more `book` or nested `set` elements
- Back matter (`index`, `setindex`, `colophon`)

**Example Context:**
```
SET: Complete PostgreSQL Documentation
  ├─ BOOK: PostgreSQL 16 User Guide
  ├─ BOOK: PostgreSQL 16 Administrator's Handbook
  └─ BOOK: PostgreSQL 16 SQL Reference
```

#### 2.1.2 `setindex`
**Purpose:** An index that spans multiple books within a `set`, providing unified lookup across all volumes.

**Use Cases:**
- Combined subject index for a multi-book documentation set
- Unified command index across multiple manuals

---

### 2.2 LEVEL 1: BOOK ELEMENTS

**Self-contained published works** with front matter, body, and back matter.

#### 2.2.1 `book`
**Purpose:** The root element for a complete book. DocBook's most flexible container, suitable for everything from short manuals to multi-volume references.

**Contains:**
- Metadata (`info`)
- Front matter: `dedication`, `preface`, `acknowledgements`, `toc`
- Body: `part` elements (divisions) OR `chapter`/`appendix` directly (components)
- Back matter: `appendix`, `glossary`, `bibliography`, `index`, `colophon`

**Structure Flexibility:**
```
BOOK (flat structure):
  ├─ Chapter 1
  ├─ Chapter 2
  └─ Appendix A

BOOK (divided structure):
  ├─ PART I: Introduction
  │   ├─ Chapter 1
  │   └─ Chapter 2
  └─ PART II: Advanced Topics
      ├─ Chapter 3
      └─ Chapter 4
```

#### 2.2.2 `article`
**Purpose:** A self-contained article, shorter than a book but more formal than a section. Can stand alone or appear as a component within a book.

**Differences from `book`:**
- Simpler structure (no parts)
- Uses `section` for internal hierarchy instead of `chapter`
- Often used for journal articles, technical papers, white papers

**Use Cases:**
- Conference papers
- Technical bulletins
- Journal articles embedded in a larger collection

#### 2.2.3 `dedication`
**Purpose:** A tribute or dedication, typically appearing in the front matter.

**Use Cases:**
- "To my family"
- "In memory of..."

#### 2.2.4 `acknowledgements`
**Purpose:** Recognition of contributors, reviewers, sponsors.

**Use Cases:**
- Thanking technical reviewers
- Acknowledging funding sources
- Crediting illustration artists

#### 2.2.5 `colophon`
**Purpose:** Publication information (printer, typeface, production details). Traditionally appears in back matter.

**Use Cases:**
- "This book was typeset using the Baskerville font family"
- Production credits for printed books

---

### 2.3 LEVEL 2: DIVISION ELEMENTS

**Major subdivisions of a book**, one level above chapters.

#### 2.3.1 `part`
**Purpose:** A major division of a book, containing related chapters. Parts provide thematic grouping without adding hierarchical depth to chapters.

**Structure:**
```
PART I: Getting Started
  ├─ CHAPTER 1: Installation
  └─ CHAPTER 2: Quickstart
PART II: Administration
  ├─ CHAPTER 3: User Management
  └─ CHAPTER 4: Backups
```

**Contains:**
- `info` (metadata)
- Optional `partintro` (introduction specific to this part)
- Multiple `chapter`, `appendix`, or `article` elements

**Use Cases:**
- Dividing a large manual into thematic sections
- Separating user-facing documentation from administrative content
- Grouping related reference chapters

#### 2.3.2 `partintro`
**Purpose:** An introduction to a `part`, explaining what the following chapters cover. Only allowed inside `part`.

**Use Cases:**
- Overview of part contents
- Prerequisites for the chapters in this part

#### 2.3.3 `reference`
**Purpose:** A collection of reference pages (`refentry` elements), typically for commands, functions, or API documentation.

**Distinction:** Unlike `part` which contains chapters, `reference` contains individual reference entries.

**Use Cases:**
- Unix manual pages (man pages)
- API function reference
- Command-line tool documentation

**Example:**
```
REFERENCE: PostgreSQL SQL Command Reference
  ├─ REFENTRY: ALTER TABLE
  ├─ REFENTRY: CREATE INDEX
  └─ REFENTRY: SELECT
```

---

### 2.4 LEVEL 3: COMPONENT ELEMENTS

**Chapter-level structural containers** that form the primary organization within a book or part.

Components contain block elements and sections, but cannot contain other components.

#### 2.4.1 `chapter`
**Purpose:** The standard component for narrative content. Chapters are numbered and appear in the table of contents.

**Use Cases:**
- Primary content units in books
- Tutorial sequences
- Narrative explanations

**Internal Structure:**
- Sections (`section`, `sect1`...`sect5`)
- Block elements (paragraphs, lists, figures directly)
- Refentries (in technical references)

#### 2.4.2 `appendix`
**Purpose:** Supplementary material that supports the main content but is not part of the primary narrative flow.

**Use Cases:**
- Reference tables (e.g., ASCII chart)
- Installation instructions
- Glossary expansions
- Migration guides
- License text

**Difference from `chapter`:** Labeled with letters (A, B, C) instead of numbers (1, 2, 3), signals "supplementary" status.

#### 2.4.3 `preface`
**Purpose:** Introductory material about the document itself, not the subject matter. Appears before Chapter 1.

**Use Cases:**
- Document scope and audience
- How to use this book
- Conventions used in the text
- Acknowledgments summary

**Difference from `chapter`:** Not numbered, appears in front matter, discusses the *book* not the *topic*.

#### 2.4.4 `glossary`
**Purpose:** A list of terms and their definitions.

**Structure:**
- Can be subdivided with `glossdiv` (e.g., alphabetical sections)
- Contains `glossentry` elements (term + definition)

**Use Cases:**
- Technical terminology definitions
- Acronym expansions
- Domain-specific vocabulary

#### 2.4.5 `bibliography`
**Purpose:** A list of referenced works (books, articles, standards).

**Structure:**
- Can be subdivided with `bibliodiv` (e.g., by category)
- Contains `biblioentry` or `bibliomixed` elements

**Use Cases:**
- Cited references in technical papers
- Further reading lists
- Standards references

#### 2.4.6 `index`
**Purpose:** Back-of-book subject index.

**Structure:**
- Can be subdivided with `indexdiv` (typically alphabetical)
- Contains `indexentry` elements (automatically generated or hand-crafted)

**Use Cases:**
- Subject index for printed books
- Searchable term index for online docs

#### 2.4.7 `toc` (Table of Contents)
**Purpose:** Explicit table of contents, typically auto-generated but can be manually authored.

**Use Cases:**
- Custom TOC for complex documents
- Partial TOC for a specific part

#### 2.4.8 `topic` (DocBook 5.1+)
**Purpose:** A modular, self-contained unit of documentation designed for reuse via the Assembly mechanism. Semantically neutral container similar to `chapter` but not tied to book hierarchy.

**Use Cases:**
- Single-source content reused in multiple deliverables
- Context-independent explanations
- Micro-content for assembly-based authoring

**Key Property:** Topics are stored in separate files and referenced by assemblies, not directly included in book hierarchy.

---

### 2.5 LEVEL 4: SECTION ELEMENTS

**Nested subdivisions within components**, providing hierarchical structure below the chapter level.

DocBook offers two sectioning paradigms:

#### 2.5.1 Numbered Sections (`sect1`...`sect5`)

**Fixed-depth sectioning** with explicit depth indication.

**Elements:**

**`sect1`** → First-level section (1.1, 1.2)  
**Purpose:** Top-level subdivision of a chapter. Contains `sect2` or blocks.

**`sect2`** → Second-level section (1.1.1, 1.1.2)  
**Purpose:** Subdivision of `sect1`. Contains `sect3` or blocks.

**`sect3`** → Third-level section (1.1.1.1)  
**Purpose:** Subdivision of `sect2`. Contains `sect4` or blocks.

**`sect4`** → Fourth-level section  
**Purpose:** Subdivision of `sect3`. Contains `sect5` or blocks.

**`sect5`** → Fifth-level section (deepest)  
**Purpose:** Subdivision of `sect4`. Terminal depth; contains only blocks.

**Nesting Rule:** Must be strictly sequential (`sect2` only in `sect1`, `sect3` only in `sect2`, etc.).

**Use Cases:**
- Predictable depth structure
- Enforced hierarchy
- Legacy DocBook 4.x compatibility

#### 2.5.2 Recursive Section (`section`)

**Infinitely nestable sectioning** without depth limits.

**`section`**  
**Purpose:** Recursive subdivision element. Can contain other `section` elements to arbitrary depth.

**Advantages:**
- No arbitrary depth limit
- Easier to refactor (moving sections doesn't require renaming)
- Modern DocBook 5.x standard practice

**Use Cases:**
- Deep hierarchies (>5 levels)
- Flexible document structures
- Easier content management

**Example:**
```
SECTION: Configuration
  ├─ SECTION: Basic Settings
  │   └─ SECTION: Network Configuration
  │       └─ SECTION: IPv6 Setup
  └─ SECTION: Advanced Settings
```

#### 2.5.3 Special Sections

**`simplesect`**  
**Purpose:** A terminal section that cannot contain subsections. Used for "leaf" content that should not be further subdivided.

**Key Property:** Does **not** appear in the table of contents.

**Use Cases:**
- Side notes
- Short explanatory sections
- Content that doesn't merit TOC inclusion

**`bridgehead`**  
**Purpose:** A section title *without* a containing section element.

**Use Cases:**
- Visual break in running text without creating a formal section
- Informal headings within complex lists or tables
- Legacy documents where formal sections can't be retrofitted

**Practical Note:** This is **not** a "free-floating heading" (the TDG description is misleading). It's a heading that creates visual separation without the semantic structure of a section. Use sparingly; formal sections are almost always better.

#### 2.5.4 Reference Sections (`refsect1`, `refsect2`, `refsect3`, `refsection`)

**Specialized sections for reference entries** (man pages, API documentation).

**`refsect1`** → Top-level reference section (NAME, SYNOPSIS, DESCRIPTION)  
**`refsect2`** → Second-level reference section  
**`refsect3`** → Third-level reference section  
**`refsection`** → Recursive reference section

**Use Cases:**
- Standard man page sections (SYNOPSIS, DESCRIPTION, OPTIONS, EXAMPLES)
- API reference organization

#### 2.5.5 Division Elements (Non-Sectioning)

**`glossdiv`**  
**Purpose:** Alphabetical or categorical division within a `glossary`.

**Example:**
```
GLOSSARY
  ├─ GLOSSDIV: A-C
  ├─ GLOSSDIV: D-F
  └─ GLOSSDIV: G-Z
```

**`bibliodiv`**  
**Purpose:** Categorical division within a `bibliography`.

**Example:**
```
BIBLIOGRAPHY
  ├─ BIBLIODIV: Books
  ├─ BIBLIODIV: Articles
  └─ BIBLIODIV: Standards
```

**`indexdiv`**  
**Purpose:** Alphabetical division within an `index`.

**Example:**
```
INDEX
  ├─ INDEXDIV: A
  ├─ INDEXDIV: B
  └─ ...
```

---

### 2.6 LEVEL 5: BLOCK ELEMENTS

**Paragraph-level containers** that form the content layer of documents. Block elements contain text, inline elements, and sometimes other blocks.

#### 2.6.1 Paragraph Elements

**`para`**  
**Purpose:** Standard paragraph containing text and inline elements.

**Use Cases:** Default prose container (95% of running text).

**`simpara`**  
**Purpose:** Simple paragraph that **cannot** contain other block elements (only text and inlines).

**Use Cases:**
- When you need to enforce simple content (no nested lists/tables)
- Tighter semantic control

**`formalpara`**  
**Purpose:** Paragraph with a required title.

**Use Cases:**
- Named paragraphs (e.g., "Important: Always check...")
- Defined term descriptions with labels

---

#### 2.6.2 List Elements

**`itemizedlist` (Unordered/Bulleted List)**  
**Purpose:** List where order doesn't matter (e.g., features, requirements).

**Contains:** One or more `listitem` elements.

**Attributes:** `mark` (bullet style: bullet, circle, square, etc.)

**`orderedlist` (Numbered List)**  
**Purpose:** List where sequence matters (e.g., installation steps).

**Contains:** One or more `listitem` elements.

**Attributes:** `numeration` (arabic, loweralpha, upperalpha, lowerroman, upperroman)

**`variablelist` (Definition/Description List)**  
**Purpose:** List of terms with definitions or descriptions.

**Contains:** One or more `varlistentry` elements.

**Structure:**
```
VARLISTENTRY
  ├─ TERM (one or more terms)
  └─ LISTITEM (definition/description)
```

**Use Cases:**
- Glossaries
- Parameter lists
- Command-line option descriptions

**`procedure` (Procedural Steps)**  
**Purpose:** Step-by-step instructions, semantically distinct from generic ordered lists.

**Contains:** One or more `step` elements.

**Step Structure:**
- `step` can contain `substeps` (nested steps)
- `step` can contain `stepalternatives` (conditional paths)
- `step` supports `performance` attribute (optional/required)

**Use Cases:**
- Installation procedures
- Configuration tasks
- Troubleshooting workflows

**`substeps`**  
**Purpose:** Nested steps within a `step`.

**Example:**
```
PROCEDURE: Install Software
  STEP 1: Download installer
    SUBSTEPS:
      STEP 1a: Verify checksum
      STEP 1b: Extract archive
  STEP 2: Run installer
```

**`stepalternatives`**  
**Purpose:** Alternative paths within a procedure (e.g., "If on Linux do X, if on Windows do Y").

**`segmentedlist`**  
**Purpose:** List of parallel data (like a simple table with labeled columns).

**Structure:**
- `segtitle` elements define column headers
- `seglistitem` elements contain rows
- `seg` elements are individual cells

**Use Cases:**
- State capitals (State | Capital)
- Product specifications (Feature | Value)
- Two-column quick reference

**`simplelist`**  
**Purpose:** Unadorned list without bullets or numbers, optionally arranged in columns.

**Attributes:** `type` (inline, horiz, vert) controls layout.

**Use Cases:**
- Comma-separated lists inline in text
- Multi-column glossaries
- Simple enumerations

**`calloutlist`**  
**Purpose:** Descriptions of `callout` annotations on code listings or diagrams.

**Structure:**
```
PROGRAMLISTING (with <co> markers)
  Line 1 <co id="marker1"/>
  Line 2 <co id="marker2"/>

CALLOUTLIST
  CALLOUT(marker1): Explanation of line 1
  CALLOUT(marker2): Explanation of line 2
```

**Use Cases:**
- Annotated code examples
- Labeled diagram explanations

**`glosslist`**  
**Purpose:** Simple list of glossary terms (lighter weight than full `glossary` component).

**`bibliolist`**  
**Purpose:** List of bibliographic entries (lighter weight than full `bibliography`).

---

#### 2.6.3 Admonition Elements

**Purpose:** Attention-drawing blocks that highlight important information.

**Semantic Levels (Increasing Severity):**

**`note`**  
**Purpose:** General information worth highlighting.

**Use Cases:** Helpful tips, related information, explanatory notes.

**`tip`**  
**Purpose:** Helpful suggestion or shortcut.

**Use Cases:** Productivity hints, best practices.

**`important`**  
**Purpose:** Information that should not be overlooked.

**Use Cases:** Critical configuration details, prerequisites.

**`caution`**  
**Purpose:** Advice to proceed carefully to avoid problems.

**Use Cases:** Potential data loss, performance impacts.

**`warning`**  
**Purpose:** Information about serious consequences if ignored.

**Use Cases:** System damage risk, security vulnerabilities.

**`danger` (DocBook 5.2)**  
**Purpose:** Highest severity—bodily harm or life-threatening situations.

**Use Cases:** Electrical hazards, physical safety warnings.

**Common Structure:**
- Optional `title`
- One or more block elements (paragraphs, lists, etc.)

---

#### 2.6.4 Verbatim (Line-Specific) Elements

**Purpose:** Preserve whitespace, line breaks, and formatting exactly as written.

**`screen`**  
**Purpose:** Text screen captures, command-line session output, terminal text.

**Use Cases:**
- Shell session transcripts
- Terminal output examples
- ASCII art

**`programlisting`**  
**Purpose:** Source code listings, scripts, configuration files.

**Attributes:** `language` (for syntax highlighting hints)

**Use Cases:**
- Code examples
- Configuration file contents
- SQL queries

**`literallayout`**  
**Purpose:** Preformatted text without specific semantic meaning (neither code nor screen).

**Use Cases:**
- Poetry (where line breaks matter)
- Aligned text columns
- Formatted addresses

**`synopsis`**  
**Purpose:** Command or function synopsis (usage summary).

**Use Cases:**
- Quick reference to syntax
- Command-line help text reproduction

**`programlistingco` / `screenco`**  
**Purpose:** Verbatim environments with callout annotations.

**Contains:** `areaspec` (defines callout locations) and callout markers (`<co>`).

---

#### 2.6.5 Example, Figure, Table Elements

**Formal vs. Informal:** Formal elements have titles and appear in generated lists; informal elements do not.

**`example` / `informalexample`**  
**Purpose:** Illustrative examples (can contain code, paragraphs, lists, etc.).

**Use Cases:**
- Multi-part tutorial examples
- Sample documents
- Worked solutions

**`figure` / `informalfigure`**  
**Purpose:** Wrapper for graphical content (images, diagrams).

**Contains:** `mediaobject` or `screenshot`.

**Use Cases:**
- Diagrams, screenshots, photos
- Architecture diagrams
- UML charts

**`table` / `informaltable`**  
**Purpose:** Structured tabular data.

**Models Supported:**
- CALS tables (complex, DocBook traditional)
- HTML tables (simpler, web-friendly)

**Use Cases:**
- Data comparison tables
- Reference matrices
- Specification tables

**`equation` / `informalequation`**  
**Purpose:** Mathematical equations (typically using MathML).

**`inlineequation`**  
**Purpose:** Inline mathematical expressions.

**`formalgroup` (DocBook 5.2)**  
**Purpose:** Container for related formal objects (e.g., subfigures, grouped tables).

**Use Cases:**
- Figure with multiple panels (Figure 1a, 1b, 1c)
- Related diagrams that should be numbered together

---

#### 2.6.6 Q&A and Task Elements

**`qandaset`**  
**Purpose:** Question and Answer sets (FAQs).

**Structure:**
```
QANDASET
  └─ QANDADIV (optional grouping)
      └─ QANDAENTRY
          ├─ QUESTION
          └─ ANSWER
```

**Use Cases:**
- Frequently Asked Questions
- Interview transcripts
- Socratic dialogues

**`task`**  
**Purpose:** Task-based documentation wrapper.

**Contains:**
- `tasksummary` (overview)
- `taskprerequisites` (requirements)
- `procedure` (steps)
- `example` (optional examples)
- `taskrelated` (see-also links)

**Use Cases:**
- User-centric procedural documentation
- Goal-oriented help

---

#### 2.6.7 Synopsis Elements

**Purpose:** Structured syntax summaries for commands, functions, and classes.

**`cmdsynopsis`**  
**Purpose:** Command-line syntax summary.

**Contains:** `command`, `arg` (arguments), `group` (grouped options), `sbr` (line breaks).

**Example:**
```
CMDSYNOPSIS: ls [-alR] [--color=always] [file...]
```

**`funcsynopsis`**  
**Purpose:** Function definition summary (C, C++, etc.).

**Contains:** `funcprototype`, `funcdef`, `paramdef`, `void`, `varargs`.

**Example:**
```
FUNCSYNOPSIS:
  int printf(const char *format, ...)
```

**`classsynopsis`**  
**Purpose:** Class definition summary (OOP languages).

**Contains:** `ooclass`, `oointerface`, `ooexception`, `methodsynopsis`, `fieldsynopsis`.

**`enumsynopsis`, `macrosynopsis`, `packagesynopsis`, `typedefsynopsis`, `unionsynopsis` (DocBook 5.2)**  
**Purpose:** Language-specific synopsis elements for enums, macros, packages, typedefs, unions.

---

#### 2.6.8 Specialized Block Elements

**`blockquote`**  
**Purpose:** Extended quotation from another source.

**Contains:** Optional `attribution`, one or more paragraphs or block elements.

**`epigraph`**  
**Purpose:** Short quotation at the start of a chapter/section (like a motto).

**`sidebar`**  
**Purpose:** Tangential content set apart from main flow.

**Use Cases:**
- Background information
- Historical notes
- Related concepts

**`msgset`**  
**Purpose:** Set of related error messages.

**Contains:** `msgentry` (message catalog entries).

**Use Cases:**
- Error message documentation
- System message reference

**`address`**  
**Purpose:** Postal address (preserves line breaks, can contain structured address elements).

**`screenshot`**  
**Purpose:** Screenshot of a GUI (wraps a `mediaobject`).

---

### 2.7 LEVEL 6: INLINE ELEMENTS

**Text-level markup** within paragraphs and other blocks. Inline elements do not cause line breaks.

#### 2.7.1 Emphasis and Highlighting

**`emphasis`**  
**Purpose:** General emphasized text (typically italic).

**Attributes:** `role` (strong for bold).

**`phrase`**  
**Purpose:** Generic inline span with no semantic meaning.

**Use Cases:**
- Custom styling hooks via `role` attribute
- Grouping text for processing

**`quote`**  
**Purpose:** Inline quotation (often rendered with smart quotes).

**`foreignphrase`**  
**Purpose:** Word or phrase in a language other than the document's primary language.

**`wordasword`**  
**Purpose:** A word discussed as a word itself ("The term *recursion* is often misunderstood").

**`footnote` / `footnoteref`**  
**Purpose:** Footnotes. `footnote` defines it, `footnoteref` creates additional references to the same note.

---

#### 2.7.2 Cross-References and Links

**`xref`**  
**Purpose:** Cross-reference to another part of the document. Link text is auto-generated from target.

**Attributes:** `linkend` (ID of target element).

**`link`**  
**Purpose:** Hypertext link with explicit link text.

**Attributes:** `linkend` (internal) or `xlink:href` (external URLs).

**`anchor`**  
**Purpose:** Invisible marker for linking (when there's no convenient element to attach an `xml:id` to).

**`olink`**  
**Purpose:** Link to content in another document (out-of-line link).

**`biblioref`**  
**Purpose:** Cross-reference to a bibliography entry.

**`citation`**  
**Purpose:** Inline bibliographic citation.

**`citerefentry`**  
**Purpose:** Citation to a reference page (man page).

**Contains:** `refentrytitle`, `manvolnum`.

**`citetitle`**  
**Purpose:** Title of a cited work.

**`firstterm`**  
**Purpose:** First occurrence of a term (often links to glossary).

**`glossterm`**  
**Purpose:** Reference to a glossary term.

---

#### 2.7.3 Technical Inline Elements

**Programming Elements:**

**`function`** → Function or subroutine name  
**`parameter`** → Function parameter or variable  
**`varname`** → Variable name  
**`returnvalue`** → Value returned by a function  
**`classname`** → OOP class name  
**`methodname`** → OOP method name  
**`type`** → Data type  
**`constant`** → Programming constant  
**`symbol`** → Symbolic value  
**`literal`** → Literal value (generic)  
**`token`** → Unit of information  
**`property`** → Object property

**System Elements:**

**`command`** → Executable command name  
**`filename`** → File or directory path  
**`envar`** → Environment variable  
**`option`** → Command-line option  
**`prompt`** → Command-line prompt (e.g., `$` or `#`)  
**`userinput`** → User-entered text  
**`computeroutput`** → Computer-generated output  
**`systemitem`** → System-related item (generic)  
**`application`** → Software application name  
**`database`** → Database name  
**`hardware`** → Hardware component

**Error Elements:**

**`errorcode`** → Numeric or symbolic error code  
**`errorname`** → Error name  
**`errortype`** → Error classification  
**`errortext`** → Error message text (deprecated use `msgtext`)

**GUI Elements:**

**`guibutton`** → Button label (e.g., OK, Cancel)  
**`guimenu`** → Menu name  
**`guimenuitem`** → Menu item  
**`guisubmenu`** → Submenu name  
**`guilabel`** → General GUI label  
**`guiicon`** → Icon label  
**`menuchoice`** → Sequence of menu selections  
**`accel`** → Keyboard accelerator  
**`keycap`** → Key label (e.g., Enter, F1)  
**`keycombo`** → Key combination (e.g., Ctrl+C)  
**`keysym`** → Symbolic key name  
**`shortcut`** → Keyboard shortcut  
**`mousebutton`** → Mouse button name

**Markup/Document Elements:**

**`markup`** → String of markup (e.g., XML tags in prose)  
**`tag`** → Specific markup tag  
**Attributes:** `class` (attribute, attvalue, element, starttag, endtag, etc.)  
**`replaceable`** → Placeholder content to be replaced  
**`optional`** → Optional information

---

#### 2.7.4 Publishing and Metadata Inlines

**`author`** → Author name  
**`editor`** → Editor name  
**`othercredit`** → Other contributor  
**`personname`** → Person's name  
**`orgname`** → Organization name  
**`publishername`** → Publisher name  
**`productname`** → Product name  
**`productnumber`** → Product version/serial  
**`trademark`** → Trademarked term  
**Attributes:** `class` (copyright, registered, service, trade)

**`abbrev`** → Abbreviation  
**`acronym`** → Acronym  
**`date`** → Date  
**`email`** → Email address  
**`jobtitle`** → Job title  
**`uri`** → Uniform Resource Identifier

---

#### 2.7.5 Mathematical Inlines

**`inlineequation`** → Inline equation (use MathML or simple markup)  
**`mathphrase`** → Simple mathematical phrase  
**`subscript`** → Subscript text  
**`superscript`** → Superscript text

---

#### 2.7.6 Indexing Inlines

**`indexterm`** → Index entry marker

**Contains:**
- `primary` (main term)
- `secondary` (sub-term)
- `tertiary` (sub-sub-term)
- `see`, `seealso` (cross-references)

**Attributes:** `zone` (IDs of elements to index), `significance` (preferred/normal)

---

## 3. FORMAL CONCEPTUAL CLASS DEFINITIONS

### 3.1 Content Model Patterns (EBNF-style)

```ebnf
(* Top-level document structures *)
Document ::= Set | Book | Article

Set ::= Info? FrontMatter* (Book | Set)+ BackMatter*

Book ::= Info? FrontMatter* Body BackMatter*
  where Body ::= (Part+ | Component+)

Article ::= Info? Section* Block* BackMatter*

(* Hierarchical patterns *)
Division ::= Part | Reference

Component ::= Chapter | Appendix | Preface | Article | 
              Glossary | Bibliography | Topic | Dedication |
              Acknowledgements | Colophon

Section ::= (Sect1 | Section | SimpleSect | BridgeHead)
  where Sect1 contains Sect2*
        Sect2 contains Sect3*
        Sect3 contains Sect4*
        Sect4 contains Sect5*
        Section contains Section*
        SimpleSect is terminal (no subsections)

(* Block-level patterns *)
Block ::= Paragraph | List | Admonition | Verbatim | 
          FormalObject | Synopsis | Specialized

Paragraph ::= Para | SimplePara | FormalPara

List ::= ItemizedList | OrderedList | VariableList | 
         Procedure | SegmentedList | SimpleList | 
         CalloutList | GlossList | BiblioList

Admonition ::= Note | Tip | Important | Caution | Warning | Danger

Verbatim ::= Screen | ProgramListing | LiteralLayout | Synopsis

FormalObject ::= (Example | Figure | Table | Equation | FormalGroup)
InformalObject ::= (InformalExample | InformalFigure | 
                     InformalTable | InformalEquation)

Synopsis ::= CmdSynopsis | FuncSynopsis | ClassSynopsis | 
             EnumSynopsis | MacroSynopsis | PackageSynopsis |
             TypedefSynopsis | UnionSynopsis

Specialized ::= BlockQuote | Epigraph | Sidebar | MsgSet | 
                Address | Screenshot | QandASet | Task

(* Inline patterns *)
Inline ::= #PCDATA | Emphasis | Technical | CrossRef | 
           Markup | Publishing | Math | GUI | Indexing

Emphasis ::= Emphasis | Phrase | Quote | ForeignPhrase | 
             WordAsWord | Footnote

Technical ::= Programming | System | Error
  where Programming ::= Function | Parameter | VarName | 
                        ClassName | MethodName | etc.
        System ::= Command | Filename | EnvVar | Option | etc.
        Error ::= ErrorCode | ErrorName | ErrorType

CrossRef ::= XRef | Link | Anchor | OLink | BiblioRef | 
             Citation | CiteRefEntry | CiteTitle | 
             FirstTerm | GlossTerm

GUI ::= GuiButton | GuiMenu | GuiMenuItem | GuiLabel | 
        GuiIcon | KeyCap | KeyCombo | MouseButton

Math ::= InlineEquation | MathPhrase | Subscript | Superscript

Indexing ::= IndexTerm
```

---

### 3.2 Common Attribute Classes

```ebnf
(* Core attributes available on most elements *)
CommonAttributes ::= [
  xml:id: ID?              (* Unique identifier *)
  xml:lang: LanguageCode?  (* Language *)
  xml:base: URI?           (* Base URI for relative references *)
  role: String?            (* Semantic or presentational role *)
  version: String?         (* DocBook version conformance *)
]

(* XLink attributes for linking *)
LinkingAttributes ::= CommonAttributes + [
  linkend: IDREF?          (* Internal link target *)
  xlink:href: URI?         (* External link target *)
  xlink:type: (simple | extended | locator | arc | resource)?
  xlink:role: URI?
  xlink:arcrole: URI?
  xlink:title: String?
  xlink:show: (new | replace | embed | other | none)?
  xlink:actuate: (onLoad | onRequest | other | none)?
]

(* Effectivity attributes for conditional processing *)
EffectivityAttributes ::= [
  arch: String?            (* Architecture *)
  audience: String?        (* Target audience *)
  condition: String?       (* General condition *)
  conformance: String?     (* Standards conformance *)
  os: String?              (* Operating system *)
  revision: String?        (* Revision or version *)
  security: String?        (* Security classification *)
  userlevel: String?       (* User experience level *)
  vendor: String?          (* Vendor-specific *)
  wordsize: Integer?       (* Processor word size *)
]
```

---

### 3.3 List Structures Formal Definition

```ebnf
(* Itemized List *)
ItemizedList ::= Info? ListItem+
ListItem ::= (Block | List)+

ItemizedList.attributes ::= CommonAttributes + [
  mark: (bullet | box | check | circle | dash | disc | square | none)?
  spacing: (normal | compact)?
]

(* Ordered List *)
OrderedList ::= Info? ListItem+

OrderedList.attributes ::= CommonAttributes + [
  numeration: (arabic | loweralpha | lowerroman | 
               upperalpha | upperroman)?
  startingnumber: Integer?
  continuation: (continues | restarts)?
  inheritnum: (inherit | ignore)?
  spacing: (normal | compact)?
]

(* Variable List *)
VariableList ::= Info? VarListEntry+
VarListEntry ::= Term+ ListItem

VariableList.attributes ::= CommonAttributes + [
  spacing: (normal | compact)?
  termlength: String?
]

(* Procedure *)
Procedure ::= Info? Step+
Step ::= (Block | SubSteps | StepAlternatives)+

Step.attributes ::= CommonAttributes + [
  performance: (optional | required)?
]

SubSteps ::= Step+
StepAlternatives ::= Step+

(* Callout List *)
CalloutList ::= Info? Callout+
Callout ::= (Block)+

Callout.attributes ::= CommonAttributes + [
  arearefs: IDREFS        (* IDs of <co> or <area> elements *)
]
```

---

### 3.4 Table Structures

DocBook supports two table models:

```ebnf
(* CALS Table Model *)
CALSTable ::= Info? TextObject? TGroup+

TGroup ::= ColSpec* SpanSpec* THead? TFoot? TBody

ColSpec ::= EMPTY
ColSpec.attributes ::= [
  colnum: Integer?
  colname: String?
  colwidth: String?
  colsep: (0 | 1)?
  rowsep: (0 | 1)?
  align: (left | right | center | justify | char)?
  char: Character?
  charoff: String?
]

THead ::= ColSpec* Row+
TFoot ::= ColSpec* Row+
TBody ::= Row+

Row ::= Entry | EntryTbl+
Entry ::= (Block | Para)+

Entry.attributes ::= [
  colname: String?
  namest: String?         (* Starting column for span *)
  nameend: String?        (* Ending column for span *)
  spanname: String?
  morerows: Integer?      (* Row span *)
  colsep: (0 | 1)?
  rowsep: (0 | 1)?
  align: (left | right | center | justify | char)?
  valign: (top | middle | bottom)?
]

(* HTML Table Model *)
HTMLTable ::= Info? Caption? Col* ColGroup* THead? TFoot? TBody+

Col ::= EMPTY
Col.attributes ::= [span: Integer?, width: String?, align: ..., valign: ...]

TBody ::= TR+
TR ::= (TH | TD)+
TD ::= (Block | Inline)+

TD.attributes ::= [
  colspan: Integer?
  rowspan: Integer?
  align: (left | center | right | justify | char)?
  valign: (top | middle | bottom | baseline)?
]
```

---

### 3.5 Synopsis Structures

```ebnf
(* Command Synopsis *)
CmdSynopsis ::= Info? Command (Arg | Group | SBR)+

Command ::= #PCDATA | Inline
Arg ::= (#PCDATA | Inline | Group | Option | Replaceable)+

Arg.attributes ::= [
  choice: (opt | plain | req)?     (* Optional, plain, required *)
  rep: (norepeat | repeat)?        (* Repeatable? *)
]

Group ::= (Arg | Group | Option | SynopFragment | SynopFragmentRef)+
Group.attributes ::= [
  choice: (opt | plain | req | reqexcl)?  (* Req-excl = pick one *)
  rep: (norepeat | repeat)?
]

(* Function Synopsis *)
FuncSynopsis ::= Info? FuncSynopsisInfo? FuncPrototype+

FuncPrototype ::= Modifier* FuncDef (Void | VarArgs | ParamDef+)

FuncDef ::= (#PCDATA | Type | Function)+
ParamDef ::= (#PCDATA | Type | Parameter | FuncParams)+

(* Class Synopsis *)
ClassSynopsis ::= Info? OOClass+ (ClassSynopsisInfo | 
                  FieldSynopsis | MethodSynopsis | 
                  ConstructorSynopsis | DestructorSynopsis)*

OOClass ::= Modifier* ClassName
MethodSynopsis ::= Modifier* (Void | MethodName) (Void | MethodParam+)
```

---

### 3.6 Media Objects

```ebnf
MediaObject ::= Info? Alt? (AudioObject | ImageObject | 
                 ImageObjectCO | TextObject | VideoObject)+

(* At least one object required, multiple allowed for alternatives *)

ImageObject ::= Info? ImageData
ImageObjectCO ::= Info? AreaSpec ImageData CalloutList?

ImageData ::= EMPTY
ImageData.attributes ::= [
  fileref: URI?            (* File location *)
  format: String?          (* MIME type or format *)
  width: Length?
  depth: Length?
  scale: Integer?
  scalefit: (0 | 1)?
  align: (left | right | center)?
  valign: (top | middle | bottom)?
]

AudioObject ::= Info? AudioData
AudioData.attributes ::= [fileref: URI?, format: String?]

VideoObject ::= Info? VideoData
VideoData.attributes ::= [
  fileref: URI?, 
  format: String?, 
  width: Length?, 
  depth: Length?
]

TextObject ::= Info? (TextData | (Phrase | TextObject))
```

---

## 4. RELATIONSHIP AND NESTING RULES

### 4.1 Containment Hierarchy (Top-Down)

```
SET
  └─ contains: book+, set*

BOOK
  ├─ optionally starts with: info?, dedication?
  ├─ optionally contains: acknowledgements*, preface*, toc*, lot*
  ├─ EITHER: part+ (divided book)
  │    └─ PART contains: info?, partintro?, (component+ | refentry+)
  └─ OR: component+ (flat book)
  └─ optionally ends with: appendix*, glossary*, bibliography*, 
                            index*, colophon*

COMPONENT (chapter, appendix, preface, etc.)
  ├─ contains: info?, (section | sect1)*,block*, refentry*
  └─ cannot contain: other components

SECTION
  ├─ section: contains section* (recursive)
  ├─ sect1: contains sect2*, block*
  ├─ sect2: contains sect3*, block*
  ├─ sect3: contains sect4*, block*
  ├─ sect4: contains sect5*, block*
  └─ sect5: contains block* (terminal)

BLOCK
  ├─ contains: inline+, other blocks (varies by element)
  └─ cannot contain: components or sections

INLINE
  ├─ contains: #PCDATA, other inlines
  └─ cannot contain: blocks
```

---

### 4.2 Key Nesting Constraints

#### Rule 1: Strict Sectioning Depth

```
sect1 must be direct child of: component
sect2 must be direct child of: sect1
sect3 must be direct child of: sect2
sect4 must be direct child of: sect3
sect5 must be direct child of: sect4

INVALID: chapter > sect3 (skips sect1, sect2)
VALID:   chapter > sect1 > sect2 > sect3
```

**Rationale:** Numbered sections enforce predictable hierarchy for automated processing (numbering, TOC generation).

#### Rule 2: Recursive Section Flexibility

```
section can contain: section (any depth)

VALID: section > section > section > section > ... (unlimited)
```

**Rationale:** Modern documents may exceed 5 levels; recursive sections provide flexibility.

#### Rule 3: Component Exclusivity

```
Components cannot contain other components.

INVALID: chapter > appendix
INVALID: chapter > chapter
VALID:   book > chapter, chapter
VALID:   part > chapter+
```

**Rationale:** Chapters/appendices are peers, not hierarchical.

#### Rule 4: Division Containment

```
part contains: chapter | appendix | article | preface | partintro

reference contains: refentry (only)

Parts and references are mutually exclusive containers.
```

#### Rule 5: List Nesting

```
Lists can nest within lists via listitem continuation:

itemizedlist
  └─ listitem
      └─ orderedlist  (* Nested list *)
          └─ listitem
              └─ para

Maximum practical depth: 5 levels
```

**Rationale:** Deeply nested lists become unreadable; DocBook doesn't enforce a limit, but best practice is ≤5.

#### Rule 6: Inline-Block Boundary

```
BLOCK elements CANNOT appear inside INLINE elements.

INVALID: emphasis > para
VALID:   para > emphasis

EXCEPTION: Certain inlines (e.g., footnote) can contain blocks:
  footnote > para (allowed)
```

**Rationale:** Inline elements are formatting hints; blocks define structure.

#### Rule 7: Formal Object Titles

```
Formal objects (example, figure, table, equation) have titles.
Informal objects (informalexample, etc.) do NOT.

Both can appear at the same level; formality affects numbering/LoT.
```

#### Rule 8: Info Element Scope

```
info can appear as the first child of:
  - Structural elements (set, book, part, chapter, section, etc.)
  - Block elements (table, figure, example, blockquote, etc.)
  - Lists (itemizedlist, orderedlist, variablelist, procedure)
  - Media objects (mediaobject, etc.)

info CANNOT appear:
  - Inside inline elements
  - After content has started (must be first)
```

---

### 4.3 Special Nesting Cases

#### Case 1: Article as Component

```
book
  └─ article (component-level, same as chapter)

article (standalone root)
  └─ section* (not chapter)
```

**Distinction:** When `article` is a component inside `book`, it behaves like `chapter`. When it's the root, it uses `section` for subdivision.

#### Case 2: Reference Entries

```
book > reference > refentry
book > chapter > refentry (also valid)

refentry internal structure:
  refentry
    ├─ refmeta (metadata)
    ├─ refnamediv (name/purpose)
    ├─ refsynopsisdiv (syntax)
    └─ refsect1+ (detailed sections)
```

#### Case 3: Procedure in Lists

```
orderedlist
  └─ listitem
      └─ procedure  (* Procedural substeps *)

procedure
  └─ step
      └─ substeps
          └─ step (not a list)
```

**Distinction:** `substeps` contain `step` elements, not `listitem`. Procedures are semantically richer than plain lists.

#### Case 4: Callouts

```
programlisting (contains <co> markers)
calloutlist (describes markers)

Constraint: <co> id must match callout arearefs.

Valid:
  programlisting: <co xml:id="mark1"/>
  callout arearefs="mark1"
```

#### Case 5: Q&A Sets

```
qandaset
  └─ qandadiv (optional grouping)
      └─ qandaentry
          ├─ question > para+
          └─ answer > para+

question and answer can contain block elements, not just text.
```

---

### 4.4 Content Model Decision Rules

When choosing elements, apply these rules:

#### Rule: Semantic Over Presentational

```
PREFER: command        (semantic: this is a command)
AVOID:  emphasis       (presentational: make this italic)

PREFER: firstterm      (semantic: first use of this term)
AVOID:  emphasis + footnote (workaround)
```

#### Rule: Formal When Numbered

```
USE formal if: The object should be numbered and appear in LoF/LoT.
USE informal if: The object is illustrative but not a numbered reference.

Example:
  figure: "Figure 3.2: System Architecture"  (formal)
  informalfigure: [diagram with no caption]  (informal)
```

#### Rule: List vs. Procedure

```
USE orderedlist if: Order matters but steps are informational.
USE procedure if: This is an actionable task with steps.

Example:
  orderedlist: "The three stages of deployment are..."  (informational)
  procedure: "To deploy the application, do..."  (actionable)
```

#### Rule: Section vs. SimpleSect

```
USE section if: This subsection might need its own subsections.
USE simplesect if: This is a terminal explanation (no further nesting).

SimpleSect does NOT appear in TOC.
```

#### Rule: Para vs. SimplePara

```
USE para if: Content might include lists, tables, examples (rich content).
USE simplepara if: Content is strictly text + inline (no blocks).

SimplePara enforces simpler content model (validation advantage).
```

---

### 4.5 Nesting Depth Recommendations

| Structure | Minimum | Recommended Max | Absolute Max |
|-----------|---------|----------------|--------------|
| Sections (sect1...sect5) | 1 | 3 | 5 |
| Sections (recursive) | 1 | 4 | ∞ (no limit) |
| Lists (nested) | 1 | 3 | 5 (readability) |
| Inline emphasis | 1 | 2 | 3 (avoid emphasis inside emphasis inside emphasis) |

**Rationale:** Deeper nesting reduces readability and complicates processing.

---

### 4.6 ID/IDREF and Linking

#### Linking Mechanisms

```
INTERNAL LINKS (within document):
  Target: <chapter xml:id="install">
  Reference: <xref linkend="install"/>
  Result: Auto-generated text ("Chapter 2, Installation")

EXTERNAL LINKS (to URLs):
  <link xlink:href="https://example.org">Website</link>

OUT-OF-LINE LINKS (to other documents):
  <olink targetdoc="api-ref" targetptr="function.printf"/>
```

#### ID Uniqueness Constraint

```
xml:id values must be unique within the entire document.

INVALID:
  <section xml:id="config">...
  <section xml:id="config">...  (* Duplicate ID *)

VALID:
  <section xml:id="config-intro">...
  <section xml:id="config-advanced">...
```

#### Anchor for Granular Linking

```
When you need to link to a specific point where no element exists:

<para>The critical step <anchor xml:id="critical-step"/> is...</para>
<para>Refer to the <xref linkend="critical-step"/> above.</para>
```

---

## SUMMARY: Element Count by Category

| Category | Element Count | Examples |
|----------|--------------|----------|
| **Set/Book/Article** | 3 | set, book, article |
| **Divisions** | 2 | part, reference |
| **Components** | 12 | chapter, appendix, preface, glossary, bibliography, index, topic, dedication, acknowledgements, colophon, toc, partintro |
| **Sections** | 10 | section, sect1-sect5, simplesect, bridgehead, refsection, refsect1-refsect3 |
| **Blocks** | ~120 | para, simpara, formalpara, itemizedlist, orderedlist, variablelist, procedure, table, figure, example, screen, programlisting, note, warning, etc. |
| **Inlines** | ~250 | emphasis, function, command, filename, guibutton, xref, link, etc. |
| **Total** | **~400** | |

---

## CONCLUSION

DocBook 5.2 provides a comprehensive semantic vocabulary organized in a strict containment hierarchy. Its design philosophy—semantic markup, domain specialization, hierarchical structure, and completeness—enables precise technical documentation authoring.

The seven-level taxonomy (Set → Book → Division → Component → Section → Block → Inline) provides clear organizational patterns while allowing flexibility through recursive sections, modular topics, and assembly-based authoring.

Understanding the conceptual classes (admonitions, lists, formal objects, synopses, technical inlines) and nesting rules enables authors to create valid, semantically rich, and processable documentation that serves both human readers and automated toolchains.
