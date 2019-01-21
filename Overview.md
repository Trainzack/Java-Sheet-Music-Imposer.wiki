Warning: The information on this page is incomplete and subject to change.

# Overview

The PageTemplate class contains the information needed to lay out each individual page of each piece. 
The Layout class controls how PageTemplates are laid out onto the pages.


# Class Inheritance Trees


## Metadata
* Instrument
* Piece
* Part
* PDFReference
## Layout
* Box
    * TextBox
    * PDFBox
* PageTemplate
* PageLayout
## GUI
TODO

# Class Specifications

## Metadata

Information relevant to the content of the pages.

### Instrument

Represents a type of instrument (for example: Tuba, Flute, Baritone TC). It contains the following information:
* Its name
* Its key and clef
* A list of other instruments that can be used as substitutes, in descending order

### Piece

Represents a piece of music. It contains the following information:
* The name of the piece
* The composer of the piece
* The arranger of the piece
* A list of Parts

### Part

Represents one part of a specific Piece. For example, Trombone 2 of Carry On Wayward Son. It contains the following information:
* The instrument(s) this part contains (combining both instrument and chair information, so you can have a Trombone 2/Baritone BC part)
* A list of PDFReferences, each one representing one page of the part.

### PDFReference
A reference to one part of a particular PDF file.
Contains the following information:
* The filepath of the PDF file
* The page number of the PDF we want
* The three points of a bounding box containing the part of the PDF we want (allowing for rotating if necessary).

Has a method to return an in-memory representation of this reference.

## Layout

Classes relevant to arranging the elements on the final output

### Box

Contains basic size, margin, padding, and border information. This is somewhat reminiscent of the model used by html and CSS web pages, but a lot simpler.

Contains position information for and a list of sub-Boxes.

### TextBox

A box containing a line (or several) of text.

### PDFBox

A box containing a reference to another PDF.
The PDF can either be a direct reference, or can depend on the content of this particular page.

### PageTemplate

Each instance of this template will be one page able to be cut out of the PDF.

### PageLayout

Stores information relevant to arranging PageTemplates in pages and assigning PDFReferences to PageTemplates. This information includes:
* The number of PageTemplates per page of output
* Whether or not the output is double-sided
* The margins of the PageTemplates
* The order of the PDFReferences

## GUI

Information relevant to the Graphical User Interface.
As the GUI is a secondary objective, this area will remain blank for now.