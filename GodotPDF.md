The original GodotPDF plugin included documentation in **plugin.cfg**, as well as an example of how to use it in the form of **sample.gd**. I'll be including all of that information here.

# Singleton
GodotPDF adds a new singleton to the editor with the alias `PDF`. This singleton contains all of the functionality of the plugin, accessible by the methods that are listed below.


### PDF.newPDF( title, creator )
Defines the new PDF to create and adds the first page via `PDF.addPage`. This must be used before any other changes are made.

If the title and creator of the document are not set here, they can be set later with `PDF.setTitle` and `PDF.setCreator`.


### PDF.setTitle( title )
Sets the title of the document.


### PDF.setCreator( creator )
Sets the creator of the document.


### PDF.newPage() -> bool
Adds a new page to the PDF. `PDF.newPDF` creates the first page automatically. Returns true if successful.


### PDF.newLabel( pageNum : int, labelPosition : Vector2i, labelText : String, labelSize : int = 12, font : String = "Helvetica" ) -> bool
Adds text to the document. Returns true if successful.

Labels do not add line breaks or any other style of formatting. Text is always black. They are not bounded by any border, and will print well off the page. Labels are therefore only single line.

Changing the font face via `font` to anything other Helvetica (which is included in the plugin) requires importing that font into Godot and adding it to the document via `PDF.newFont`.


### PDF.newBox( pageNum : int, boxPosition : Vector2i, boxSize : Vector2i, fill : Variant = Color(0,0,0,1), border : Variant = null, borderWidth : int = 2) -> bool
Draws a box in the document. `fill` and `border` must either be a `Color` or `null`. Returns true if successful.


### PDF.newImage( pageNum : int, imagePosition : Vector2i, baseImage : Image, imageSize = null ) -> bool
Adds an image to the document. If `imageSize` is `null`, the image is applied at its current size; otherwise, it should be set as a `Vector2i`.

`baseImage` is an `Image`; the easiest way to set this parameter is with `Image.load_from_file(image_path)`.

Returns true if successful.

[b]NOTE:[/b] Fonts and images must have their export types set to KEEP. To change file export types, click on the file in the FileSystem dock, click the Import tab (usually next to the Scene tab), click the dropdown below "Import As:" and select "Keep File (exported as is)"


### PDF.newFont( fontName : String, fontPath : String ) -> bool
Embeds a given font into the document. Must include the absolute path to the font file. Returns true if successful.

Embedding a system font is not necessary if the document is going to be exported from the system where the system font resides. Instead, you can just set the font face in `PDF.newLabel` using its `font` parameter.

[b]NOTE:[/b] Fonts and images must have their export types set to KEEP. To change file export types, click on the file in the FileSystem dock, click the Import tab (usually next to the Scene tab), click the dropdown below "Import As:" and select "Keep File (exported as is)"


### export( path : String ) -> bool
Exports the document to a PDF file at `path`. Paths must be absolute. No file type checking is done; make sure the path points to a .pdf.