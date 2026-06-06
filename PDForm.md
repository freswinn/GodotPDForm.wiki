PDForm is the other half of the GodotPDForm plugin, added on top of GodotPDF. It provides the nodes discussed below to build a scene that creates a form that can be built directly into a PDF document.

![](https://github.com/freswinn/GodotPDForm/blob/main/img/NodeTree.png)

# Limitations, Prerequisites, and Notes
### Importing fonts and images
Fonts and images must have their export types set to KEEP. To change file export types, click on the file in the FileSystem dock, click the Import tab (usually next to the Scene tab), click the dropdown below "Import As:" and select "Keep File (exported as is)".

### Labels
Labels will not accept any formatting beyond setting the size and font face. They will not line break. They will not conform to any boundaries. They will simply write forever on one line in black text.

# Nodes


## PDFormBase
Base for the [b]PDForm[/b]s. Requires at least one `PDFormPage` as a child, and only takes `PDFormPage` nodes as its immediate children. This is the framework that is required for all [b]PDForm[/b]s. You should not have `PDFormBase` as the child of any other [b]PDForm[/b] node.

With the first `PDFormPage` added, this is the equivalent of `PDF.newPDF`.

### What it does
#### Page sorting
`PDFormBase` keeps and sorts the pages of the document. In the node inspector, change the Current Page property to reveal that page.

#### Document Title
In the node inspector, change the Doc Title property to set the document's title.

#### Document Author/Creator
In the node inspector, change the Doc Creator property to set the document's author/creator.

#### List fonts to embed
In the node inspector, add to the `Array[Dictionary]` using the format `{ "font name" : String, "font path" : String }`.

The font's path must be the absolute path to the font.

#### Exports the PDF document, based on the scene
Simply call the function `build_export( filepath : String )` to render the PDF document and export it. The filepath must be an absolute path, and must include the filename and `.pdf` extension.


## PDFormPage
Creates a page in the document. Must be a child of `PDFormBase`.

All other elements (`PDFormLabel`, `PDFormBox`, and `PDFormImage`) must be a child of the page you want the element added to.

Elements are sorted back-to-front according to their order in the scene tree, so if you have a `PDFormBox` followed by a `PDFormLabel` and they occupy the same location on the document, the label will be drawn on top of the box -- as it normally is in Godot.

Changing the color of the page **will not** change the color of the page saved in the document.

### What it does
#### Container
The `PDFormPage` acts only as a container for all of the other elements that would go on the page of the document, and a visual aid for the size of the document.


## PDFormLabel
Creates text in the document.

All labels are single line and continue writing forever on that one line. They do not regard the formatting of your text at all. Furthermore, all text is black and there is no way to change this (at least at this time).

To change the font and its size, you will need to provide the name of the font face as provided in `PDFormBase.fonts_to_embed`, and to preview the font you will need to actually set the font of this label (as through Theme Overrides/Font in the inspector).

_Author's note: I may come back and automate this a bit better, but for now this works._

### Notes about the Default Font Face
The default font face in GodotPDF is Helvetica. If you do not have Helvetica installed on your system, the label will display in the default font of the Godot editor, despite the fact that it will export in Helvetica.

### What it does
#### Draws text
Just set the text as normal for a `Label`.

#### Sets font size
Adjust the font size with the provided property in the inspector.

#### Sets font face
This part is a little convoluted, sorry.

The font face you set must be the name given to the font you are importing in the `PDFormBase`. Setting the name of this font is necessary to get it to render correctly on export, but does not actually change what the font looks like in the editor. To change the way the font looks in the editor, you must also set the font in Theme Overrides/Font.


## PDFormBox
Draws a box in the document, either filled or unfilled and with or without a border.

### What it does
#### Draw a filled box
Select "Fill Box" in the inspector to fill the box, and set the box's color via the ColorRect.Color property. NOTE: It will not apply alpha.

#### Draw an empty box or a border
Select "Draw Border" in the inspector to either draw a border around your filled box, or to draw an empty box if you do not have a filled box. Set the border's color via Border Color. NOTE: It will not apply alpha.

#### Self-centering
Provided are two tool buttons to center the box horizontally or vertically!


## PDFormImage
Draws an image in the document.

### What it does
#### Add an image
Simply add an image via the `TextureRect.Texture` property and resize the node as you see fit.