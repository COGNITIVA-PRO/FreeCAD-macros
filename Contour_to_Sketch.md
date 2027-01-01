# **Contour_to_Sketch.FCMacro**

<p>
<img src="https://raw.githubusercontent.com/COGNITIVA-PRO/FreeCAD-macros/refs/heads/main/Contour_to_Sketch_icon.png" alt="Contour_to_Sketch_icon.png" width="256" align="left">
This FreeCAD macro is used to extract the projected shape (contour) of a 3D object or an SVG image file and store it in a new sketch1. It was developed and tested using FreeCAD 26.3 and is very useful for extracting geometries from imported STL or 3MF objects or from an SVG file.</p>

The resulting sketch will be created using simple geometries (no B-splines). Additionally, it will always have two construction geometry lines running between the farthest top-bottom and left-right edges, with their intersection serving as the reference center. While some effort is made to determine these edges accurately, some complex figures may appear off-center (eccentric).

The user interface expects the flowing parameters:

![Contour_to_Sketch_Screenshot.png](https://raw.githubusercontent.com/COGNITIVA-PRO/FreeCAD-macros/refs/heads/main/Contour_to_Sketch_Screenshot.png)

- **Extract contour from:** radio button specifying the type of the source object, accompanied by the respective selection box or browse window. 

- ****Plane view (only for 3D objects)<sup>2</sup>:**** if a 3D object is selected, you must also specify one of the three plane views: Top (X-Y plane), Front (X-Z plane), or Right (Y-Z plane). The 3D object will be rotated to that plane view, and the projected 2D outline profile will be extracted.

- **Extract the outmost contour only:** if ticked, only the external contours of the picture or object will be extracted. If unticked, all visible edges will be extracted, resulting in a much more detailed sketch. <u>Please note that the resulting sketch will always be a 2-D projection of the selected view</u>. No elevation (Z-axis) data will be present!

- **Unit of measure:** specifies the unit of measure to be used when processing the extracted data and producing the resulting sketch: **mm, cm**, or **in**.

- **Fit arcs and circles to curved parts<sup>3</sup>:** if checked, the algorithm will try to turn curved runs into arcs, and fully round outlines into circles or ellipses (connected arcs). Straight edges and sharp corners stay as lines.

- **Merge segments shorter than (0 = no merge):** all segments (arcs, lines, etc.) that are shorter than the informed value will be merged<sup>4</sup>, resulting in a flatter drawing. This is useful when you want to reduce the total number of segments in complex or highly detailed drawings. Use it with care. A value of 0 means no short segment merging.
  
  - **Maximum merge angle (degrees):** when merging small curved segments, only those with an angle below the specified limit will be merged. This helps control segment merging and prevents curves from becoming too square. The default is 8. Lower values keep curves smoother, while larger values tend to "square" curves up.

- **Close gaps smaller than (0=none):** when a value is entered, any identified gaps smaller than this limit will be closed. The value is specified as multiples of your chosen unit of measure you selected. <u>Be careful with the value entered here, as it may connect geometries that should remain separate</u>. Use it with care!

- **Scale factor (1=none):** if you want the resulting sketch to be resized, you can provide the scale factor here. A factor of 1 means no scaling at all; a factor of 2 results in a sketch twice the original size. Similarly, a factor of 0.5 results in a sketch half the original size. Thus, values greater than 1 scale up, and values less than 1 scale down. If left at 1, you can still resize the resulting sketch by entering X and Y constraints:
  
  - **Maximum X width:** if present, the resulting sketch's **width** will be stretched or shrunk to this value.
  
  - **Maximum Y height:** if present, the resulting sketch's **height** will be stretched or shrunk to this value.
    
    **Any Scale factor other than "1" disables the X/Y limits.**
    
    You can enter one or both values. If you enter one value and leave the other blank, the algorithm will resize the sketch to reach the specified dimension and scale the blank one proportionally. If both values are present, **a construction geometry box will be added to the resulting sketch** to show that dimension constraining.

- **Re-center the sketch:** if ticked, the algorithm will move the entire sketch so its reference center is at 0,0. Please note that it will always use the intersection point of the farthest top-bottom and left-right construction geometry lines as the reference center of the resulting sketch.

- **Add V/H constraints to the sketch:** if ticked, all data points will have their vertical and horizontal coordinates set in relation to the X and Y axes. This may result in heavily constrained geometry for complex objects. Use it with care!

## **Notes on the resulting sketch**

1) **The resulting sketch** is generated with simple geometries (no B-splines) and **will always have two crossing construction geometry lines added to it**, representing the best estimate connecting the farthest X and Y edge points, their intersection point being used to center the drawing at 0,0 — which is helpful when you need to reposition the entire sketch later.

2) **3D object views can be tricky:** if you select the top view of a bottle, for example, the resulting sketch will resemble a circle with the diameter of the bottle's body, assuming the body is wider than the cap. The macro traces the widest outline visible from the specified view at any height or length, so the narrower cap and neck fall inside it and are discarded. If the cap were wider than the body, you would get the cap's diameter instead. Furthermore, since the algorithm prefers simpler geometries, even if **Fit arcs and circles to curved parts** is checked, the "circle" might be made of short line or arc segments rather than a true circle object. A handle, spout, or label that projects out past the body will also show in the outline. The same rules apply to other views.

3) **Closed outline loops:** all outlines come out closed, with no conflicting or redundant constraints, but please take these aspects into consideration:
   
   - **Accuracy:** expect differences of a few hundredths of a millimeter (or thousandths of an inch). A 20 mm cylinder could come out as 19.99 mm.
   - **Moving the sketch:** use Ctrl-A to select all the geometries or a box selection so that arc endpoints are selected along with the curves before you apply moving tools.
   - **Gentle polygons:** a regular shape with multiple sides may be interpreted as a circle. Untick **Fit arcs and circles to curved parts** if that is an issue for you.
   - **Too close outline loops:** they may end up connected in the resulting sketch when they shouldn't be, particularly if you have chosen to merge small segments/curves, to close gaps, and/or to scale or dimensionally constrain the resulting sketch.

4) **Maximum X/Y:** you can enter one or both Maximum X/Y length values. The limit fields accept either a comma or a period as the decimal separator. Curved outlines can still differ from the exact figure by a few hundredths of the given unit of measure. If you enter both constraints, a construction geometry box with the specified limits is added to the resulting sketch. Any entered value will shrink or stretch the resulting sketch in a manner similar to scaling, **but potentially disproportionately or with distortion**, since the X and Y values you enter may differ significantly in proportion from the original object. For example, if the original file or object has a 30x40 proportion and you enter 20x30 for X and Y, the resulting sketch will be deformed, since the width ratio is 0.67 (20/30) and the height ratio is 0.75 (30/40). Bear this in mind when using this macro and supplying X/Y constraints. If you want the resulting sketch to be proportional, use the scaling option — or, if you really need it to fit a particular size, calculate and enter X/Y values using the same scaling factor relative to the original X/Y dimensions, or inform one dimension leaving the other blank, and the macro will do the math for you.

## Processing sequence

The extraction and processing follow this sequence:

1. Read the source according to the selected object and contour type.
2. Close small gaps, measured at the final size.
3. Extract the contours.
4. Scale, or fit to the maximum X/Y.
5. Merge small segments, once.
6. Fit arcs and circles.
7. Re-center, if selected.
8. Join the pieces and add V/H constraints, if selected.

## Sources with spaced parts and text

If the source is a composite object or SVG picture with multiple parts spaced apart from each other — such as text — each part will get its own outline in the resulting sketch.

If you ticked the **Extract the outermost contour only** option, the insides of the parts will be lost, even if it is text. Suppose you provide an object that represents the text "BALL" and leave this option ticked:

- **Holes are removed:** B and A come out as solid shapes because the macro keeps only the external contour, so the letters lose their inner openings.

- **Spacing:** letters stay separate as long as there is a gap. Letters that touch, overlap, or are within 0.05 mm (0.002 in) of each other in the output merge into a single outline, so shrinking text significantly can result in a joined text outline.

- **Mixed text and geometry paths:** also note that text paths, along with other edges identified in the source image or object, are treated as a whole. The algorithm makes no distinction between geometries and text paths!

- **Scaling and centering:** these apply to the whole sketch. Maximum X and Y are the width and height of the entire sketch, and 0,0 is placed using the sketch as a whole, so it may fall in a gap between letters or not appear precisely centered.

- **Small text or details:** a high merge length can distort fine lettering or small object details, so leave it at 0 if you need to preserve those details in your sketch.

When processing text, the source type also matters:

- **Skecher's ShapeString and Text elements:** these are interpreted by the algorithm and should work just fine but will be rendered as lines and curves, though.

- **SVG text:** as you know, an SVG file is plain text that you can open in Notepad, and it can store text in two different ways:
  
  - **As editable text:** the file has XML/HTML tags that hold the characters and the font name, but not the actual shapes of the letters. The program displaying it interprets those tags (much like a browser does with HTML code) and draws the letters using that font.
    
    ```xml
    <svg xmlns="http://w3.org" width="40mm" height="30mm" viewBox="0 0 40 30">  <text x="10" y="25" font-family="Arial" font-size="20">H</text></svg>
    ```
  
  - **As text paths:** the file holds the actual outline of each letter as coordinates.
    
    ```xml
    <svg xmlns="http://www.w3.org/2000/svg" width="40mm" height="30mm" viewBox="0 0 40 30">  <path d="M10,5 h3 v8 h6 v-8 h3 v20 h-3 v-9 h-6 v9 h-3 z"/></svg>
    ```
    
    Both display an "H" on screen, but the macro can only process the second. With the first, it finds nothing to trace and reports "No usable geometry found in the source.". <u>If the file also contains other shapes, the text is silently omitted</u>.
    To check how desired text is stored in an SVG file, open it in Notepad and search for `<text>`. If it is there, open the file in Inkscape, select the text, use **Path → Object to Path**, and save it before submitting it to the macro.

### Extracting contours from complex images or 3D objects

The algorithm attempts to extract all visible edges from the object's specified plane view. Because this is always a 2D projection from the selected plane perspective, complex SVG pictures or 3D objects with multiple edges at different heights will result in a potentially complex, flat sketch that can be difficult to manipulate in the Sketcher workbench. Working with several simpler sketches in FreeCAD is faster than working with a single, feature-rich, complex one, and is less prone to issues that cause errors when building features. That said, if the source is a complex SVG or a multi-level 3D object, you may want to simplify it first.

To simplify an **SVG file**, edit it in **Inkscape** or your preferred SVG editor. Select the features you want, then copy and paste them into a new file. Use this method to generate as many SVG files as you need — one for each main feature or part of the picture — and then use the macro to convert each one into a sketch in FreeCAD.

Complex **3D objects**, on the other hand, can be processed using the **Part Workbench** to slice them into as many cross-sections as needed (such as one slice for each face along the Z-axis), and then using the macro to extract the sketch from each section. Each sketch can then be extruded to the desired height, and the resulting pads joined to resemble the original object. Features that remove material, such as **holes and pockets**, are easier to apply if they reside in their own sketches. You can achieve this by duplicating an extracted sketch and deleting — or converting into construction geometry — the unwanted elements on each copy. As for **chamfers and fillets**, it is best to have them **defeatured** in the original part using the Part Workbench, and added as the final step to the reconstructed object. The same approach can be used for any intricate, detailed 3D features — such as **grooves, threads, subtractive lofts, pipes, helices, or rounded primitives** — that are not properly captured from the specified plane view.

In any case, you may also need to adjust the "Attachment Support" and/or "Placement" properties for each resulting sketch to ensure each feature fits into the right position.

Additionally, always expect to make manual adjustments to the resulting sketch, as the contour extraction process is not perfect. The resulting sketch may still have some open outline segments, joined points that should remain separate, an undesired shape, or unexpected dimensions. Double-check for imperfections before using it to generate new features.

Be productive and have fun!

[![COGИITIVA logo](https://raw.githubusercontent.com/COGNITIVA-PRO/FreeCAD-macros/refs/heads/main/Cognitiva_logo_small.png)](https://www.cognitiva.pro.br/) © by [**COGИITIVA**](https://www.cognitiva.pro.br/)**.** Licensed under the provisions of GNU GPL-3.0.
