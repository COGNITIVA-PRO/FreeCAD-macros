# **Extract-Contour-Shapes.FCMacro**

This FreeCAD macro is used to extract the external shape (contour) of a 3D object or an SVG image file and store it into a new sketch<sup>1</sup>. It was developed and tested using FreeCAD 26.3 and is very useful to extract the external dimensions of objects imported from STL, 3MF or to extract shapes from SVG files.

![](C:/Users/cesar/AppData/Roaming/marktext/images/2026-12-30-16-32-54-image.png)**Extract-Contour-Shapes.FCMacro** user interface presents the flowing fields:

- **"Extract from SVG file" / "Object in this project":** radio button specifying what the source object would be, accompanied by a browsing box/window to select it. 

- **Extract the outmost contour only:** If ticked, only the external contours of the picture or object would be extracted. If unticked then all visible edges would be extracted, resulting in a much more detailed sketch.

- ****Plane view (only for 3D objects)<sup>2</sup>:**** If a 3D object is selected, then you should also specify one of the three plane views: Top or X-Y plane, Front or X-Z plane, or Right or Y-Z plane. The 3D object will be rotated to that plane view and the projected 2D outline profile will be extracted. 

- **Unit of measure:** you can specify what is the unit of measure to be applied to the resulting sketch: **mm, cm** or **in**. The same unit is used for the X/Y limits and the merge length.

- **Scale factor (1=none):** If you want the resulting sketch to reflect a resized projection profile of the SVG/object, you can provide the scale factor here. A factor of 1 means no scaling at all; a factor of 2 would result in a sketch that is double the original's size. Similarly, a factor of 0.5 would result in a sketch with half of the original's size. So, values greater than 1 scale up; values less than 1 scale down.

- **Maximum X width<sup>3</sup>:** If informed, the resulting sketch's **width** will be stretched to this value. **Note:** Any **Scale factor** other than 1 disables the X/Y limits.

- **Maximum Y height<sup>3</sup>:** If informed, the resulting sketch's **height** will be stretched to this value. **Note:** Any **Scale factor** other than 1 disables the X/Y limits.
  
  You can inform one or both values. If both values are present, then a construction geometry box will be added, constraining the resulting sketch to these values.

- **Merge segments shorter than (0 = no merging):** all segments (arcs, lines, etc.) that are shorter than the informed value will be merged<sup>4</sup>, resulting in a more flattened drawing. This is useful when you want to reduce the total number of segments in complex or highly detailed drawings. Use with care. A value of 0 means no short segment merging.

- **Maximum merge angle (degrees):** When merging curves, it will merge only the ones that present an angle up to the informed value. This helps to control the segment merging and prevent curves to be too flatten. The default is 8. Lower values keep curves smoother, while larger values tend to 'square' curves up.

- **Fit arcs and circles to curved parts (optional)<sup>4</sup>:** If checked then curved runs are replaced by arcs, and fully round outlines by circles. Straight edges and sharp corners stay as lines.

## **Notes on the resulting sketch**

1) The resulting sketch is generated with simple geometries (no B-Splines) and will always have two construction geometry lines added to it. These two lines represent the best guess connecting the farest X and Y edge points and their crossing point will be used to center the drawing at 0,0, something helpful when you need to reposition the entire sketch.

2) 3D objects can be tricky: if you select the top view of a bottle, for example, the resulting sketch would resemble a circle with the diameter of the bottle's body, assuming the body is wider than the cap. The macro traces the widest outline visible from the specified view, at any height or lenght, so the narrower cap and neck fall inside it and are discarded. If the cap were wider than the body, you'd get the cap's diameter instead. Besides, since the algorithm would prefer "simpler" geometries, unless the **Fit arcs and circles to curved parts** is checked the "circle" might be made of short line or arc segments rather than a true circle object. A handle, spout or label that sticks out past the body would also show in the outline. Same rules apply to other views.

3) You can enter one or both Maximum X/Y length values. The limit fields accept either a comma or a point as the decimal separator. Curved outlines can still differ from the exact figure by a few hundredths of the given unit of measure. If you inform both constraints, then a construction geometry box with the specified limits is added to the resulting sketch. Any informed value will result in the shrinking or stretching of the resulting sketch, in a manner similar to scaling the sketch, **but potentially not proportional or distorted** since the X and Y values you enter can differ largely in proportion from each other in the original object. This means, if the original file or object has a 30X40 proportion and you inform 20x30 for X and Y, the resulting sketch will be deformed, since the width proportion is 0.67 (or 20/30) and the height is 0.75 (or 30/40). Bare this in mind when using this macro and supplying the X/Y constraints. If you want the resulting sketch to be proportional, use the scaling option or, if you really need it to be fit into a particular size, inform X/Y according to the same scaling values compared to the original X/Y lengths. 

4) All outlines come out closed, with no conflicting or redundant constraints, but please take these aspects into consideration:
   
   - **Accuracy:** expect differences of a few hundredths of a millimetre (or thousandths of an inch). A 20 mm cylinder could come out as 19.99 mm.
   - **Moving the sketch:** use a box selection, so arc endpoints are selected along with the curves.
   - **Gentle polygons:** a regular shape with 18 or more sides may be read as a circle. Untick **Fit arcs and circles to curved parts** if that is an issue for you.
   
   </div>

## Processing sequence

The extraction and processing follow this sequence:

1. **Input.** A dialog asks the user for:
   
   - Source: an SVG file, or an object in the project (sketch, solid, surface, wire or mesh)
   - View direction: Top, Front or Right (not used for SVG files or sketches)
   - Unit: mm, cm or in
   - Scale factor (default 1)
   - Maximum X width and Y height (blank = no limit; disabled when scale is not 1)
   - Merge length (0 = off) and maximum merge angle (default 8°)

2. **Reading of the source.**
   
   - **SVG:** reads paths, basic shapes and transforms. Hidden elements, definitions and full-canvas background rectangles are skipped.
   - **Sketch:** reads the non-construction geometry.
   - **Other objects:** projects the object onto the chosen view and keeps the edges that can form its silhouette.

3. **Setting the initial size.** The geometry is centered and either kept at its original size or fitted within the X/Y limits, keeping proportions. SVG files without physical units are read as 96 pixels per inch.

4. **Extraction of the external contour.** Lines are split where they cross or touch, and points within 0.05 mm are joined. Loose ends, holes and interior details are discarded. Separate shapes each keep their own outline.

5. **Size refining.** The contour is resized (if limits were given) and re-centered, ignoring discarded geometry. Outlines from 3D objects are also simplified to within 0.01 mm.

6. **First merge.** Short segments are merged, without exceeding the maximum merge angle.

7. **Scale and second merge.** The scale factor is applied, then merging runs again. The angle limit covers both passes combined.

8. **Fitting arc.** If the **Fit arcs and circles to curved parts** is checked then the algorithm tryes to turn curved parts into arcs, and inferred circular outlines are made into circles. All joints are kept coincident only, and there are should be no tangent constraints.

9. **Limits enforcing.** If X/Y limits were given, the result is adjusted to match them exactly.

10. **Centering the result.** Lines are drawn between the farthest top/bottom and left/right points, and their intersection becomes (0, 0). If they don't cross, the longer line is kept and a perpendicular is drawn through its midpoint, which becomes (0, 0).

11. **Creating the sketch**. It contains:
    
    a. The external contour as normal geometry
    
    b. The two centering lines as construction geometry
    
    c. A construction box, only when both X and Y limits were given.

## Sources with multiple visible parts (e.g. text)

The algorithm would try to extract all visible edges from the specified plane point of view. If the source is a composed object or SVG picture with multiple parts spaced apart from each other - like in a text - then each part would get its own outline present in the resulting sketch.

If you ticked **Extract the outmost contour only option** then the insides of the parts will be lost, even if it's a text. Suppose you provide an object that represents the text "BALL" and left this option ticked:

- **Holes are removed:** B and A come out as solid shapes, because the macro keeps only the external contour, so the letters would lose their inner openings.
- **Spacing:** letters stay separate as long as there's a gap. Letters that touch, overlap or are within 0.05 mm (0.002 in) in the output merge into one outline, so shrinking the text a lot can result in a joint text outline.

Also note that text paths along with other edges identified in the source image or object will be treated as a whole. The algorithm makes no distinction between geometries and text paths!

- **Sizing and centering:** these apply to the whole sketch. Maximum X is the width of all the entire sketch, and 0,0 is placed using the sketch as a whole, so it may fall in a gap between letters or not precisely centered at all.
- **Small text or details:** a high merge length can distort fine letter or small object details, so leave it at 0 if you need those details in your sketch.

When processing text, the source type also matters:

- **SVG paths or Skecher's ShapeString and Text elements:** These will be interpreted by the algorithm and should work just fine. Sketcher's Text elements would be rendered as lines and curves, though.

- **SVG text that's still text:**  Any tag enclosed text (`<text>`) is ignored, so convert it to a path first (in Inkscape, **Path → Object to Path**). As you know, an SVG file is plain text that you can open in Notepad, and it can store letters in two different ways:
  
  - **As text:** The file has html tags that hold the characters and the font name, but not the actual shapes of the letters. The program displaying it interpret those tags (in the same way a browser does with HTML code) and draws the letters using that font.
    
    ```xml
    <svg xmlns="http://www.w3.org/2000/svg" width="40mm" height="30mm" viewBox="0 0 40 30">  <text x="10" y="25" font-family="Arial" font-size="20">H</text></svg>
    ```
  
  - **As a path:** The file holds the actual outline of each letter as coordinates.
    
    ```xml
    <svg xmlns="http://www.w3.org/2000/svg" width="40mm" height="30mm" viewBox="0 0 40 30">  <path d="M10,5 h3 v8 h6 v-8 h3 v20 h-3 v-9 h-6 v9 h-3 z"/></svg>
    ```
    
    Both show an "H" on screen, but the macro can only process the second. With the first, it finds nothing to trace and reports "No usable geometry found in the source". <u>If the file also has other shapes, the text is silently left out.</u>  
    To check how a desired text is rendered in the SVG file, open it in Notepad and search for `<text`. If it's there, open the file in Inkscape, select the text, use **Path → Object to Path** and save it before submitting it to the macro.

### Important!

Please note that the edge extraction process is not perfect and the resulting sketch could show some open outline segments as well as joined points that should be left apart from each other. Always doublecheck the resulting sketch for imperfections before using it to generate new features.
