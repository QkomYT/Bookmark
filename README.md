Bookmark

A platform for knowledge, documentation, game wikis, and community content.

Bookmark is a website project designed to provide a place for publishing and organizing articles, game wikis, asset documentation, written tutorials, and community resources.

At the heart of Bookmark is DTF (Document Text Format), a custom markup language designed specifically for creating structured documents.

About the Project

Bookmark aims to make creating, organizing, and sharing documentation simple.

The platform will support different types of content, including:

Game wikis and encyclopedias.
Game asset documentation.
Written tutorials and guides.
General articles.
Community documentation.
Forum posts and discussions.

The project includes a custom document format, a parser, and a graphical editor.

DTF — Document Text Format

DTF is a custom markup language developed for Bookmark.

Its purpose is to provide a consistent and structured way of writing documents while remaining readable and easy to edit.

File extension: .dtf

Document Structure

Every DTF article consists of two primary sections:

<<Thumbnail>> — Contains article metadata, such as its image, description, category, and tags.
<<Content>> — Contains the actual document.
Current Syntax
Element	Syntax
Document title	<<#Title:"Title">>
Heading	<<#Heading:(1), "Heading">>
New line	</n>
Empty line	<#e>
Bold	**"Text"**
Italic	~//*"Text"*\\~
Underline	~_"Text"_~
Strikethrough	`§§"Text"§§
Paragraph	Ordinary text
Heading Hierarchy

DTF uses numerical identifiers to define heading hierarchy.

Examples:

1 — Main heading.
1.1 — Subheading.
1.2 — Another subheading.
2 — Second main heading.
2.1.1 — Nested subheading.

Bookmark will automatically generate a hierarchical table of contents from these headings, similar to Wikipedia.

Planned Insert Elements

DTF is intended to support:

Tables.
Hyperlinks.
Code blocks.
Images.
Videos.
Audio.
Chemical formulas.
Mathematical expressions.
Charts.
Information sections.

The syntax for these elements will be defined as the language develops.

Graphical Editor

Bookmark will include a graphical editor for creating and editing DTF documents.

Planned features:

Visual document editing.
Direct DTF source editing.
Live article preview.
Automatic heading numbering.
Automatically generated table of contents.
Text formatting tools.
Media insertion.
Table and code block creation.
DTF import and export.

The graphical editor and DTF source will operate on the same underlying document structure.

Technical Architecture

The planned architecture separates document editing, parsing, and rendering.

Component	Purpose
TypeScript	Application and parser logic
HTML	Application structure
CSS	Interface styling
DTF Parser	Reads and interprets DTF documents
DTF Serializer	Converts document structures into DTF
HTML Renderer	Converts parsed documents into displayable content
AST / Document Model	Represents document structure
Project Goals
Develop a complete DTF language specification.
Implement a TypeScript tokenizer and parser.
Build a DTF graphical editor.
Implement document rendering and preview.
Develop the Bookmark website.
Add article management and navigation.
Support game wikis and documentation.
Introduce community features and forums.
