A Fluid Preset is described by a series of sub-components of a curve object, that we call elements.
The following naming convention describes a Fluid Preset, some elements are optional.
Elements of a fluid preset share the following nomenclature:

Fluid_[name]_[element]

 * _ : Separator
 * Fluid : Suffix for each element.
 * [element] : Element type.
 * [name] : unique name of the preset, it's the same for each element.
 * [name+] : name with "+" means the target object must be assigned as drawing object to the geometry node (can be automated?).

Elements:
 * Object : defines the curve object
 * Curve : defines the element as a bezier curve
 * Mat : defines the element as a material, child of the bezier curve
 * ModGN : defines the element as a Geometry Node modifier that contains the Fluid Painter Geometry Node
 * ModS : defines the element as a Smooth Modifier


### Example of Cum Fluid Preset:

 * Fluid_Cum_Object
   * Fluid_Cum_Curve
       * Fluid_Cum_Material
   * Fluid_Cum_ModGn
   * Fluid_Cum_ModS

![](<a href="https://imgur.com/kiZ9HVx"><img src="https://i.imgur.com/kiZ9HVx.jpg" title="source: imgur.com" /></a>)