---
layout: page
title: Leveler
permalink: /tools/leveler/
---

![MainTab](/images/Tools/Leveler/LevelerTab.png)

Leveler is a Revit add-in for managing level assignments, elevations and grid names. When you change the reference level of a supported element, Leveler recalculates its offset so it stays at the same elevation. Use the geometry tools when you want to move the element itself.

[Get Leveler on Autodesk Marketplace](https://marketplace.autodesk.com/apps/184e2969-cc5d-4e4c-a243-85b07ef224b1)

## What you can do with Leveler

- **Reassign levels.** Choose a level for the whole selection, find the nearest level to each element, or step up or down from its current reference. Use **Various**, **Various Top** or **Various Base** to pick categories beyond the dedicated buttons.
- **Review what changed.** The reassignment report shows each element's level, offset and elevation before and after the run. It explains skipped elements and lets you select or isolate a row in Revit or export the table.
- **Move, align and drop elements.** Under **Edit Geometry**, move whole elements or adjust just their tops or bases. Align to a reference such as another element or a picked face. **Gravity Down** lowers supported elements onto geometry below, with an optional gap. It uses geometry visible in a 3D view.
- **Prepare a level for removal.** Use **De-Level** to reassign supported references while preserving element positions. Review any remaining references and the views associated with the level before deleting it. **Detach Selected Elements** clears top or base attachments that can block level edits.
- **Edit levels and grids in batches.** Move several levels in one operation, rename levels and grids, or add prefixes and suffixes. When shifting level names, choose which number to change and keep its leading zeros. For example, `L00_02B` can become `L01_02B` or `L00_03B`. The rename report lists any names Revit rejected and gives the reason.
- **Change wall location lines.** Use [Wall Swap](/tools/wallswap/) to switch the location line of selected walls while keeping them in place.

## Level and grid documentation

The guides below cover the level and grid tools introduced in version 1.1.

### ![Level Names](/images/Tools/Leveler/Icons/Lev_Main.png) [1. Level Names](/tools/leveler11/#level-names)  
  
![Rename Levels  with Menu](/images/Tools/Leveler/Icons/Lev_RenameMenu.png) [1.1. Rename Levels with Menu](/tools/leveler11/#rename-levels-with-menu)  
![Find and Replace in Levels Names](/images/Tools/Leveler/Icons/Lev_FandR.png) [1.2. Find and Replace in Levels Names](/tools/leveler11/#find-and-replace-in-levels-names)  
![Rename Levels Up](/images/Tools/Leveler/Icons/Lev_Plus.png) [1.3. Rename Levels Up](/tools/leveler11/#rename-levels-up)  
![Rename Levels Down](/images/Tools/Leveler/Icons/Lev_Minus.png) [1.4. Rename Levels Down](/tools/leveler11/#rename-levels-down)  
![Add Prefix or Suffix to Levels](/images/Tools/Leveler/Icons/Lev_NamePrefixSuffix.png) [1.5. Add Prefix or Suffix to Levels](/tools/leveler11/#add-prefix-or-suffix-to-levels)  
  
### ![Edit Levels](/images/Tools/Leveler/Icons/Lev_Menu.png) [2. Edit Levels](/tools/leveler11/#edit-levels)  
  
![Move Multiple Levels](/images/Tools/Leveler/Icons/Lev_MoveAll.png) [2.1. Move Multiple Levels](/tools/leveler11/#move-multiple-levels-at-the-same-time)  

### ![Grid Names](/images/Tools/Grider/Icons/Grid_Main.png) [3. Grid Names](/tools/leveler11/#grid-names)  
  
![Rename Grids with Menu](/images/Tools/Grider/Icons/Grid_RenameMenu.png) [1.1. Rename Grids with Menu](/tools/leveler11/#rename-grids-with-menu)  
![Rename Grids Up](/images/Tools/Grider/Icons/Grid_RenamePlus.png) [1.2. Rename Grids Up](/tools/leveler11/#rename-grids-up)  
![Rename Grids Down](/images/Tools/Grider/Icons/Grid_RenameMinus.png) [1.3. Rename Grids Down](/tools/leveler11/#rename-grids-down)  
![Add Prefix or Suffix to Grids](/images/Tools/Grider/Icons/Grid_RenamePrefixSuffix.png) [1.4. Add Prefix or Suffix to Grids](/tools/leveler11/#add-prefix-or-suffix-to-grids)  

## Buttons by Options

![LevelerExtendedOptions](/images/Tools/Leveler/LevelerExtendedOptions.png)

The screenshots show an earlier ribbon layout. The six reassignment options are described below. 

### Default  

![FloorsLToSL](/images/Tools/Leveler/FloorsLToSL.png)
![RoofsLToSL](/images/Tools/Leveler/RoofsLToSL.png)
![CeilingsLToSL](/images/Tools/Leveler/CeilingsLToSL.png)
![PadsLToSL](/images/Tools/Leveler/PadsLToSL.png)
![VariousLToSL](/images/Tools/Leveler/VariousLToSL.png)
![WallsLToSLT](/images/Tools/Leveler/WallsLToSLT.png)
![WallsLToSLB](/images/Tools/Leveler/WallsLToSLB.png)
![ColumnsLToSLT](/images/Tools/Leveler/ColumnsLToSLT.png)
![ColumnsLToSLB](/images/Tools/Leveler/ColumnsLToSLB.png)
![VariousLToSLT](/images/Tools/Leveler/VariousLToSLT.png)
![VariousLToSLB](/images/Tools/Leveler/VariousLToSLB.png)
![WindowsLToSL](/images/Tools/Leveler/WindowsLToSL.png)
![DoorsLToSL](/images/Tools/Leveler/DoorsLToSL.png)
![CWindowsLToSL](/images/Tools/Leveler/CWindowsLToSL.png)
![CDoorsLToSL](/images/Tools/Leveler/CDoorsLToSL.png)
  
  
You will be prompted to choose <b>one level</b> and the tool will try to set it for all selected elements:  
   
![LevelerSelection](/images/Tools/Leveler/LevelerSelection.png)

### Set level to the Closest 

![FloorsLToCL](/images/Tools/Leveler/FloorsLToCL.png)
![RoofsLToCL](/images/Tools/Leveler/RoofsLToCL.png)
![CeilingsLToCL](/images/Tools/Leveler/CeilingsLToCL.png)
![PadsLToCL](/images/Tools/Leveler/PadsLToCL.png)
![VariousLToCL](/images/Tools/Leveler/VariousLToCL.png)
![WallsLToCLT](/images/Tools/Leveler/WallsLToCLT.png)
![WallsLToCLB](/images/Tools/Leveler/WallsLToCLB.png)
![ColumnsLToCLT](/images/Tools/Leveler/ColumnsLToCLT.png)
![ColumnsLToCLB](/images/Tools/Leveler/ColumnsLToCLB.png)
![VariousLToCLT](/images/Tools/Leveler/VariousLToCLT.png)
![VariousLToCLB](/images/Tools/Leveler/VariousLToCLB.png)
![WindowsLToCL](/images/Tools/Leveler/WindowsLToCL.png)
![DoorsLToCL](/images/Tools/Leveler/DoorsLToCL.png)
![CWindowsLToCL](/images/Tools/Leveler/CWindowsLToCL.png)
![CDoorsLToCL](/images/Tools/Leveler/CDoorsLToCL.png)

The tool will automatically choose <b>the closest level</b> (the one which will result in the smallest offset) for each selected elements.  

The levels will be calculated separately for all selected elements.

### Set level to the Closest Above

![FloorsLToCA](/images/Tools/Leveler/FloorsLToCA.png)
![RoofsLToCA](/images/Tools/Leveler/RoofsLToCA.png)
![CeilingsLToCA](/images/Tools/Leveler/CeilingsLToCA.png)
![PadsLToCA](/images/Tools/Leveler/PadsLToCA.png)
![VariousLToCA](/images/Tools/Leveler/VariousLToCA.png)
![WallsLToCAT](/images/Tools/Leveler/WallsLToCAT.png)
![WallsLToCAB](/images/Tools/Leveler/WallsLToCAB.png)
![ColumnsLToCAT](/images/Tools/Leveler/ColumnsLToCAT.png)
![ColumnsLToCAB](/images/Tools/Leveler/ColumnsLToCAB.png)
![VariousLToCAT](/images/Tools/Leveler/VariousLToCAT.png)
![VariousLToCAB](/images/Tools/Leveler/VariousLToCAB.png)
![WindowsLToCA](/images/Tools/Leveler/WindowsLToCA.png)
![DoorsLToCA](/images/Tools/Leveler/DoorsLToCA.png)
![CWindowsLToCA](/images/Tools/Leveler/CWindowsLToCA.png)
![CDoorsLToCA](/images/Tools/Leveler/CDoorsLToCA.png)

Similarly, The tool will automatically choose the closest level for your elements, but this time it will look only for a level which elevation is above the selected elements. 
The levels will be calculated separately for all selected elements.

<i>For example:  
if you have a floor between two levels, the tool will always assign the level above your floor - even if the offset would be comparable larger than to the level below. </i>


### Set level to the Closest Below

![FloorsLToCB](/images/Tools/Leveler/FloorsLToCB.png)
![RoofsLToCB](/images/Tools/Leveler/RoofsLToCB.png)
![CeilingsLToCB](/images/Tools/Leveler/CeilingsLToCB.png)
![PadsLToCB](/images/Tools/Leveler/PadsLToCB.png)
![VariousLToCB](/images/Tools/Leveler/VariousLToCB.png)
![WallsLToCBT](/images/Tools/Leveler/WallsLToCBT.png)
![WallsLToCBB](/images/Tools/Leveler/WallsLToCBB.png)
![ColumnsLToCBT](/images/Tools/Leveler/ColumnsLToCBT.png)
![ColumnsLToCBB](/images/Tools/Leveler/ColumnsLToCBB.png)
![VariousLToCBT](/images/Tools/Leveler/VariousLToCBT.png)
![VariousLToCBB](/images/Tools/Leveler/VariousLToCBB.png)
![WindowsLToCB](/images/Tools/Leveler/WindowsLToCB.png)
![DoorsLToCB](/images/Tools/Leveler/DoorsLToCB.png)
![CWindowsLToCB](/images/Tools/Leveler/CWindowsLToCB.png)
![CDoorsLToCB](/images/Tools/Leveler/CDoorsLToCB.png)

Similarly, The tool will automatically choose the closest level for your elements, but this time it will look only for a level which elevation is below the selected elements. 
The levels will be calculated separately for all selected elements.

<i>For example:  
if you have a floor between two levels, the tool will always assign the level below your floor - even if the offset would be comparable larger than to the level above.</i>

### Set level to the one above currently selected 

![FloorsLToOA](/images/Tools/Leveler/FloorsLToOA.png)
![RoofsLToOA](/images/Tools/Leveler/RoofsLToOA.png)
![CeilingsLToOA](/images/Tools/Leveler/CeilingsLToOA.png)
![PadsLToOA](/images/Tools/Leveler/PadsLToOA.png)
![VariousLToOA](/images/Tools/Leveler/VariousLToOA.png)
![WallsLToOAT](/images/Tools/Leveler/WallsLToOAT.png)
![WallsLToOAB](/images/Tools/Leveler/WallsLToOAB.png)
![ColumnsLToOAT](/images/Tools/Leveler/ColumnsLToOAT.png)
![ColumnsLToOAB](/images/Tools/Leveler/ColumnsLToOAB.png)
![VariousLToOAT](/images/Tools/Leveler/VariousLToOAT.png)
![VariousLToOAB](/images/Tools/Leveler/VariousLToOAB.png)
![WindowsLToOA](/images/Tools/Leveler/WindowsLToOA.png)
![DoorsLToOA](/images/Tools/Leveler/DoorsLToOA.png)
![CWindowsLToOA](/images/Tools/Leveler/CWindowsLToOA.png)
![CDoorsLToOA](/images/Tools/Leveler/CDoorsLToOA.png)

The tool will automatically change the reference level to one above currently selected.
The levels will be calculated separately for all selected elements.

<i>For example:  
if you have a floor on level 1, it will change its reference to level 2 and its offset to -3000 mm. </i>


### Set level to the one below currently selected 

![FloorsLToOB](/images/Tools/Leveler/FloorsLToOB.png)
![RoofsLToOB](/images/Tools/Leveler/RoofsLToOB.png)
![CeilingsLToOB](/images/Tools/Leveler/CeilingsLToOB.png)
![PadsLToOB](/images/Tools/Leveler/PadsLToOB.png)
![VariousLToOB](/images/Tools/Leveler/VariousLToOB.png)
![WallsLToOBT](/images/Tools/Leveler/WallsLToOBT.png)
![WallsLToOBB](/images/Tools/Leveler/WallsLToOBB.png)
![ColumnsLToOBT](/images/Tools/Leveler/ColumnsLToOBT.png)
![ColumnsLToOBB](/images/Tools/Leveler/ColumnsLToOBB.png)
![VariousLToOBT](/images/Tools/Leveler/VariousLToOBT.png)
![VariousLToOBB](/images/Tools/Leveler/VariousLToOBB.png)
![WindowsLToOB](/images/Tools/Leveler/WindowsLToOB.png)
![DoorsLToOB](/images/Tools/Leveler/DoorsLToOB.png)
![CWindowsLToOB](/images/Tools/Leveler/CWindowsLToOB.png)
![CDoorsLToOB](/images/Tools/Leveler/CDoorsLToOB.png)

The tool changes each element's reference to the level immediately below its current reference.
The levels will be calculated separately for all selected elements.

<i>For example:  
if you have a floor on level 2, it will change its reference to level 1 and its offset to 3000 mm. </i>

## Buttons by elements

Please find below a short description with information how each category works. We also included some information about limitations of this tool. 
By default the tool filters out all model-in-place families. 

## Levels - Objects With One Reference
![MainTab](/images/Tools/Leveler/LevelerTabOneRef.png)
  
This tab contains tools for elements with one reference level. 

### Floors  

![FloorsLToSL](/images/Tools/Leveler/FloorsLToSL.png)
![FloorsLToCL](/images/Tools/Leveler/FloorsLToCL.png)
![FloorsLToCA](/images/Tools/Leveler/FloorsLToCA.png)
![FloorsLToCB](/images/Tools/Leveler/FloorsLToCB.png)
![FloorsLToOA](/images/Tools/Leveler/FloorsLToOA.png)
![FloorsLToOB](/images/Tools/Leveler/FloorsLToOB.png)  

Works on default system floors. 

### Roofs  

![RoofsLToSL](/images/Tools/Leveler/RoofsLToSL.png)
![RoofsLToCL](/images/Tools/Leveler/RoofsLToCL.png)
![RoofsLToCA](/images/Tools/Leveler/RoofsLToCA.png)
![RoofsLToCB](/images/Tools/Leveler/RoofsLToCB.png)
![RoofsLToOA](/images/Tools/Leveler/RoofsLToOA.png)
![RoofsLToOB](/images/Tools/Leveler/RoofsLToOB.png)
  
Works on all 3 different system roofs (Roof by footprint, Roof by Extrusion and Roof by Face)

### Ceilings  

![CeilingsLToSL](/images/Tools/Leveler/CeilingsLToSL.png)
![CeilingsLToCL](/images/Tools/Leveler/CeilingsLToCL.png)
![CeilingsLToCA](/images/Tools/Leveler/CeilingsLToCA.png)
![CeilingsLToCB](/images/Tools/Leveler/CeilingsLToCB.png)
![CeilingsLToOA](/images/Tools/Leveler/CeilingsLToOA.png)
![CeilingsLToOB](/images/Tools/Leveler/CeilingsLToOB.png)

Works on standard system ceilings.

### Pads (for older versions of Revit (pre-2024))

![PadsLToSL](/images/Tools/Leveler/PadsLToSL.png)
![PadsLToCL](/images/Tools/Leveler/PadsLToCL.png)
![PadsLToCA](/images/Tools/Leveler/PadsLToCA.png)
![PadsLToCB](/images/Tools/Leveler/PadsLToCB.png)
![PadsLToOA](/images/Tools/Leveler/PadsLToOA.png)
![PadsLToOB](/images/Tools/Leveler/PadsLToOB.png)

Works on building pads. This function is included only in versions up to 2023.  

### Various With One Reference  

![VariousLToSL](/images/Tools/Leveler/VariousLToSL.png)
![VariousLToCL](/images/Tools/Leveler/VariousLToCL.png)
![VariousLToCA](/images/Tools/Leveler/VariousLToCA.png)
![VariousLToCB](/images/Tools/Leveler/VariousLToCB.png)
![VariousLToOA](/images/Tools/Leveler/VariousLToOA.png)
![VariousLToOB](/images/Tools/Leveler/VariousLToOB.png)

Use **Various** to choose categories for elements with a single reference level. Support depends on the family and on whether Revit allows its level and offset to be edited. Check the report for the reason if an element is skipped.

## Levels - Objects With Two References

![MainTab](/images/Tools/Leveler/LevelerTabTwoRef.png)
  
This tab contains tools for elements with two reference levels (Top and Bottom). The tool is also allowing to select <b> Unconnected Level </b> for them. 

### Walls

#### Bottom
![WallsLToSLT](/images/Tools/Leveler/WallsLToSLB.png)
![WallsLToCLT](/images/Tools/Leveler/WallsLToCLB.png)
![WallsLToCAT](/images/Tools/Leveler/WallsLToCAB.png)
![WallsLToCBT](/images/Tools/Leveler/WallsLToCBB.png)
![WallsLToOAT](/images/Tools/Leveler/WallsLToOAB.png)
![WallsLToOBT](/images/Tools/Leveler/WallsLToOBB.png)

#### Top
![WallsLToSLT](/images/Tools/Leveler/WallsLToSLT.png)
![WallsLToCLT](/images/Tools/Leveler/WallsLToCLT.png)
![WallsLToCAT](/images/Tools/Leveler/WallsLToCAT.png)
![WallsLToCBT](/images/Tools/Leveler/WallsLToCBT.png)
![WallsLToOAT](/images/Tools/Leveler/WallsLToOAT.png)
![WallsLToOBT](/images/Tools/Leveler/WallsLToOBT.png)

Works on system walls and curtain walls. 

### Columns  

#### Bottom
![ColumnsLToSLB](/images/Tools/Leveler/ColumnsLToSLB.png)
![ColumnsLToCLB](/images/Tools/Leveler/ColumnsLToCLB.png)
![ColumnsLToCAB](/images/Tools/Leveler/ColumnsLToCAB.png)
![ColumnsLToCBB](/images/Tools/Leveler/ColumnsLToCBB.png)
![ColumnsLToOAB](/images/Tools/Leveler/ColumnsLToOAB.png)
![ColumnsLToOBB](/images/Tools/Leveler/ColumnsLToOBB.png)

#### Top
![ColumnsLToSLT](/images/Tools/Leveler/ColumnsLToSLT.png)
![ColumnsLToCLT](/images/Tools/Leveler/ColumnsLToCLT.png)
![ColumnsLToCAT](/images/Tools/Leveler/ColumnsLToCAT.png)
![ColumnsLToCBT](/images/Tools/Leveler/ColumnsLToCBT.png)
![ColumnsLToOAT](/images/Tools/Leveler/ColumnsLToOAT.png)
![ColumnsLToOBT](/images/Tools/Leveler/ColumnsLToOBT.png)

Works on architectural and structural columns. 

### Various With Two References

#### Bottom
![VariousLToSLB](/images/Tools/Leveler/VariousLToSLB.png)
![VariousLToCLB](/images/Tools/Leveler/VariousLToCLB.png)
![VariousLToCAB](/images/Tools/Leveler/VariousLToCAB.png)
![VariousLToCBB](/images/Tools/Leveler/VariousLToCBB.png)
![VariousLToOAB](/images/Tools/Leveler/VariousLToOAB.png)
![VariousLToOBB](/images/Tools/Leveler/VariousLToOBB.png)

#### Top
![VariousLToSLT](/images/Tools/Leveler/VariousLToSLT.png)
![VariousLToCLT](/images/Tools/Leveler/VariousLToCLT.png)
![VariousLToCAT](/images/Tools/Leveler/VariousLToCAT.png)
![VariousLToCBT](/images/Tools/Leveler/VariousLToCBT.png)
![VariousLToOAT](/images/Tools/Leveler/VariousLToOAT.png)
![VariousLToOBT](/images/Tools/Leveler/VariousLToOBT.png)

Use **Various Top** or **Various Base** to change the corresponding reference for supported elements with two reference levels. Available categories depend on the command and model. See the report for any elements that could not be changed.

### Things to keep in mind:  
<strong>2 level based families</strong> - Top Level can't be set to "Unconnected". It is default Revit limitation so we can't do anything about it. I didn't know about it too.  
  
<strong>Ramps</strong> - Ramps are broken in Revit - For more info visit:  
<a href="/knowledge/revit/ramps/">Revit Ramps</a>  
In short : Please don't select "Unconnected" and do not use the tool on ramps where level is set to "None".   

## Levels - Other Objects  

![MainTab](/images/Tools/Leveler/LevelerTabOther.png)

### Doors  

![DoorsLToSL](/images/Tools/Leveler/DoorsLToSL.png)
![DoorsLToCL](/images/Tools/Leveler/DoorsLToCL.png)
![DoorsLToCA](/images/Tools/Leveler/DoorsLToCA.png)
![DoorsLToCB](/images/Tools/Leveler/DoorsLToCB.png)
![DoorsLToOA](/images/Tools/Leveler/DoorsLToOA.png)
![DoorsLToOB](/images/Tools/Leveler/DoorsLToOB.png)

Works on standard door families hosted on the walls. 

### Windows  

![WindowsLToSL](/images/Tools/Leveler/WindowsLToSL.png)
![WindowsLToCL](/images/Tools/Leveler/WindowsLToCL.png)
![WindowsLToCA](/images/Tools/Leveler/WindowsLToCA.png)
![WindowsLToCB](/images/Tools/Leveler/WindowsLToCB.png)
![WindowsLToOA](/images/Tools/Leveler/WindowsLToOA.png)
![WindowsLToOB](/images/Tools/Leveler/WindowsLToOB.png)

Works on standard window families hosted on the walls. 

### Experimental! Curtain Doors  
  
![CDoorsLToSL](/images/Tools/Leveler/CDoorsLToSL.png)
![CDoorsLToCL](/images/Tools/Leveler/CDoorsLToCL.png)
![CDoorsLToCA](/images/Tools/Leveler/CDoorsLToCA.png)
![CDoorsLToCB](/images/Tools/Leveler/CDoorsLToCB.png)
![CDoorsLToOA](/images/Tools/Leveler/CDoorsLToOA.png)
![CDoorsLToOB](/images/Tools/Leveler/CDoorsLToOB.png)

It is an experimental option. 

Did you know that Revit API allows you to change the level of curtain panel doors? It is a highly experimental option, so use it wisely. One thing to keep in mind is that editing curtain wall sometimes overwrites these settings back to default ones (base of curtain wall).

### Experimental! Curtain Windows  
  
![CWindowsLToSL](/images/Tools/Leveler/CWindowsLToSL.png)
![CWindowsLToCL](/images/Tools/Leveler/CWindowsLToCL.png)
![CWindowsLToCA](/images/Tools/Leveler/CWindowsLToCA.png)
![CWindowsLToCB](/images/Tools/Leveler/CWindowsLToCB.png)
![CWindowsLToOA](/images/Tools/Leveler/CWindowsLToOA.png)
![CWindowsLToOB](/images/Tools/Leveler/CWindowsLToOB.png)

It is an experimental option. 

Did you know that Revit API allows you to change the level of curtain panel windows? It is a highly experimental option, so use it wisely. One thing to keep in mind is that editing curtain wall sometimes overwrites these settings back to default ones (base of curtain wall).

# Video

<div>
  <div style="position:relative;padding-top:56.25%;">
    <iframe src="https://www.youtube.com/embed/cXdXycnS-VA" frameborder="0" allowfullscreen
      style="position:absolute;top:0;left:0;width:100%;height:100%;"></iframe>
  </div>
</div>

## Version history

| Version | Changes |
| --- | --- |
| 1.5 | Small ribbon icons, a setting for larger buttons in dropdown menus, and fixes for tool windows in Revit 2025. Restart Revit after changing the button size. |
| 1.4 | Revit 2027 support, a rebuilt reassignment engine and reports, floating tool windows with cancellable progress, Edit Geometry, De-Level and Detach Selected Elements. |
| [1.3](/leveler13/) | Added Revit 2026 support. Released November 10, 2026. |
| 1.2 | Added Revit 2025 support. |
| [1.1](/tools/leveler11/) | Added tools for renaming levels and grids and moving multiple levels together. |
| 1.0 | First public version. |

See the [Autodesk help page](https://apps.autodesk.com/RVT/en/Detail/HelpDoc?appId=7992073470185484796&appLang=en&os=Win64) for release details and [Autodesk Marketplace](https://marketplace.autodesk.com/apps/184e2969-cc5d-4e4c-a243-85b07ef224b1) for installer compatibility.

<br>
<div class="backToTools">
    <a href="https://w7k.pl/tools/">Go Back to W7k Tools</a>
</div>
<div class="terms">
    <a href="https://w7k.pl/terms/">Disclaimers, Policies, Terms & Conditions</a>
</div>


{% include disqus.html %} 