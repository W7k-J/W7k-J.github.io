---
layout: page
title: Leveler
permalink: /tools/leveler/
---

Leveler helps you reassign reference levels in Revit while keeping supported elements at the same elevation. It recalculates the offsets for you. The **Edit Geometry** commands let you move or align elements when you want to change their elevations.

[Get Leveler on Autodesk Marketplace](https://marketplace.autodesk.com/apps/184e2969-cc5d-4e4c-a243-85b07ef224b1)

[Reassign levels](#reassign-levels-across-categories) · [Edit Geometry](#edit-geometry) · [De-Level and detach](#de-level-and-detach) · [Reports](#review-and-export-reports) · [Version history](#version-history)

## Reassign levels across categories

<img src="/images/Tools/Leveler/Icons/VariousLToSL.png" width="32" height="32" alt="" style="vertical-align: middle"> Use **Various** for elements with a single reference or **Various Top** and **Various Base** for the corresponding ends of two-level elements.

1. Choose categories in the picker. Click **Use memory** to load a saved selection.
2. Use the existing Revit selection, pick elements on screen, or select all eligible elements visible in the active view.
3. Choose one of the [six level assignment options](#buttons-by-options) and click **Apply**.

Support depends on the family and its editable level and offset parameters. Leveler lets you review skipped elements and their reasons in the report.

<figure style="margin: 1.5rem 0">
  <a href="/images/Tools/Leveler/Exports/LevelerUpdate14_2.webp">
    <img src="/images/Tools/Leveler/Exports/LevelerUpdate14_2.webp" width="2000" height="2000" loading="lazy" decoding="async" alt="The Various category picker with discipline tabs, three selection methods and six level assignment options" style="width: 100%; height: auto">
  </a>
</figure>

## Edit Geometry

Open **Edit Geometry** on the **L-Extra** panel. Choose the command for the part of the element you want to move.

| Command | What it does |
| --- | --- |
| <img src="/images/Tools/Leveler/Icons/Leveler_MoveElementsUpDown.png" width="32" height="32" alt="" style="vertical-align: middle"> **Move Elements Up/Down** | Move supported elements vertically by a specified distance. |
| <img src="/images/Tools/Leveler/Icons/Leveler_MoveElements_Tops_UpDown.png" width="32" height="32" alt="" style="vertical-align: middle"> **Move Tops Up/Down** | Raise or lower the tops of supported two-level elements. |
| <img src="/images/Tools/Leveler/Icons/Leveler_MoveElements_Bottoms_UpDown.png" width="32" height="32" alt="" style="vertical-align: middle"> **Move Bases Up/Down** | Raise or lower their bases. |
| <img src="/images/Tools/Leveler/Icons/Leveler_AlignElement.png" width="32" height="32" alt="" style="vertical-align: middle"> **Align Element** | Align the top, centre or base of a whole element to a reference. |
| <img src="/images/Tools/Leveler/Icons/Leveler_AlignTop.png" width="32" height="32" alt="" style="vertical-align: middle"> **Align Top** | Align the tops of supported two-level elements. |
| <img src="/images/Tools/Leveler/Icons/Leveler_AlignBase.png" width="32" height="32" alt="" style="vertical-align: middle"> **Align Base** | Align their bases. |
| <img src="/images/Tools/Leveler/Icons/Leveler_GravityDown.png" width="32" height="32" alt="" style="vertical-align: middle"> **Gravity Down Selected Elements** | Lower elements onto geometry visible in a 3D view. Enter an offset to leave a gap or sink the elements into the surface. |

For the alignment commands, you can use another element or pick a horizontal face or edge as the reference.

<figure style="margin: 1.5rem 0">
  <a href="/images/Tools/Leveler/Exports/LevelerUpdate14_1.webp">
    <img src="/images/Tools/Leveler/Exports/LevelerUpdate14_1.webp" width="2000" height="2000" loading="lazy" decoding="async" alt="The L-Extra ribbon and the expanded Edit Geometry and Various menus" style="width: 100%; height: auto">
  </a>
</figure>

## De-Level and detach

- <img src="/images/Tools/Leveler/Icons/Leveler_Delevel.png" width="32" height="32" alt="" style="vertical-align: middle"> **De-Level** scans an existing level for connected elements and views. Choose a replacement level to reassign supported element references while preserving their elevations. Review any remaining references and related views before deleting the original level in Revit.
- <img src="/images/Tools/Leveler/Icons/Leveler_Detach.png" width="32" height="32" alt="" style="vertical-align: middle"> **Detach Selected Elements** removes top or base attachments from supported elements when those attachments block a level edit.

Both commands are in the **Various** menu on **L-Extra**. Use [Wall Swap](/tools/wallswap/) to change the location line of selected walls while keeping them in place.

## Review and export reports

After a reassignment, compare the before and after **level, offset and elevation** for each element. The report lists any elements that moved, were skipped, or encountered an error. Double-click a row to select its element in Revit. You can filter the table, isolate ticked rows in the model, or export all, visible, or ticked rows to CSV.

<figure style="margin: 1.5rem 0">
  <a href="/images/Tools/Leveler/Exports/LevelerUpdate14_3.webp">
    <img src="/images/Tools/Leveler/Exports/LevelerUpdate14_3.webp" width="2000" height="2000" loading="lazy" decoding="async" alt="The Leveler report comparing before and after values with controls to filter, select, isolate and export rows" style="width: 100%; height: auto">
  </a>
</figure>

## Leveler Settings

<img src="/images/Tools/Leveler/Icons/Leveler_Settings.png" width="32" height="32" alt="" style="vertical-align: middle"> Choose small or large ribbon menu icons in **Leveler Settings** and restart Revit to apply the change. You can also enable **Leveler Doctor** to record detailed diagnostics for troubleshooting. The floating tool windows let you work in the model while they’re open, and the progress bar lets you stop supported operations.

## Level and grid documentation

Use **Level Names** and **Grid Names** to rename and number references in batches. You can rename items directly, find and replace text in level names, or add prefixes and suffixes. When shifting level names, choose which number to change and keep its leading zeros. For example, `L00_02B` can become `L01_02B` or `L00_03B`. The report explains any names Revit rejected.

Use **Move Multiple Levels** to adjust several elevations in one operation, for example when changing the floor-to-floor height of a building.

<figure style="margin: 1.5rem 0">
  <a href="/images/Tools/Leveler/Exports/LevelerUpdate11.webp">
    <img src="/images/Tools/Leveler/Exports/LevelerUpdate11.webp" width="2000" height="2000" loading="lazy" decoding="async" alt="The Leveler 1.1 export showing the menus for level names, level elevations, and grid names" style="width: 100%; height: auto">
  </a>
</figure>

- [Level names](/tools/leveler11/#level-names), [rename with a menu](/tools/leveler11/#rename-levels-with-menu), [find and replace](/tools/leveler11/#find-and-replace-in-levels-names), [shift names up](/tools/leveler11/#rename-levels-up) or [down](/tools/leveler11/#rename-levels-down), and [add a prefix or suffix](/tools/leveler11/#add-prefix-or-suffix-to-levels).
- [Edit levels](/tools/leveler11/#edit-levels) and [move multiple levels](/tools/leveler11/#move-multiple-levels-at-the-same-time).
- [Grid names](/tools/leveler11/#grid-names), [rename with a menu](/tools/leveler11/#rename-grids-with-menu), [shift names up](/tools/leveler11/#rename-grids-up) or [down](/tools/leveler11/#rename-grids-down), and [add a prefix or suffix](/tools/leveler11/#add-prefix-or-suffix-to-grids).

## Buttons by Options

Choose the assignment rule that matches the change you want to make.

| Option | Which level it assigns |
| --- | --- |
| <a id="default"></a> A selected level | The same level you pick for all selected elements. |
| <a id="set-level-to-the-closest"></a> The closest level | The level that leaves the smallest offset for each element. |
| <a id="set-level-to-the-closest-above"></a> The closest level above | The nearest level above each element’s elevation. |
| <a id="set-level-to-the-closest-below"></a> The closest level below | The nearest level below each element’s elevation. |
| <a id="set-level-to-the-one-above-currently-selected"></a> One level above the current | The next level above each element’s existing reference level. |
| <a id="set-level-to-the-one-below-currently-selected"></a> One level below the current | The next level below each element’s existing reference level. |

For example, if a floor sits at Level 1 and Level 2 is 3,000 mm higher, choosing **One level above the current** assigns Level 2 and sets the offset to −3,000 mm. The floor stays at its original elevation.

## Buttons by elements

The ribbon has dedicated commands for common Revit categories. For other categories, start with the Various tools. Support depends on the family and its editable parameters. Leveler filters out model-in-place families by default.

### Levels - Objects With One Reference

| Category | Supported elements |
| --- | --- |
| <a id="floors"></a> Floors | Standard system floors. |
| <a id="roofs"></a> Roofs | Footprint, extrusion and face roofs. |
| <a id="ceilings"></a> Ceilings | Standard system ceilings. |
| <a id="pads-for-older-versions-of-revit-pre-2024"></a> Building pads | Available in Revit versions up to 2023. |
| <a id="various-with-one-reference"></a> Various | Use the category picker for supported elements with one reference level, such as furniture, mechanical equipment and generic models. |

### Levels - Objects With Two References

| Category | Supported elements |
| --- | --- |
| <a id="walls"></a> Walls | Standard and curtain walls. Use the top or base command for the corresponding constraint. |
| <a id="columns"></a> Columns | Architectural and structural columns. Use the top or base command for the corresponding constraint. |
| <a id="various-with-two-references"></a> Various Top and Various Base | Pick supported categories such as shafts and stairs, then choose which constraint to change. |

Some two-level families require a connected top level. For ramps, use a defined reference level and keep the top connected. See the [Revit ramp limitations](/knowledge/revit/ramps/) for details.

### Levels - Other Objects

- <a id="doors"></a> **Doors** and <a id="windows"></a> **Windows** support standard wall-hosted families.
- <a id="experimental-curtain-doors"></a> **Curtain Doors** and <a id="experimental-curtain-windows"></a> **Curtain Windows** are experimental. Editing the curtain wall can reset a panel door or window’s level to the wall base.

## Video

This walkthrough shows an earlier version of the Leveler ribbon.

<div>
  <div style="position:relative;padding-top:56.25%;">
    <iframe src="https://www.youtube.com/embed/cXdXycnS-VA" title="Leveler walkthrough in Revit" loading="lazy" frameborder="0" allowfullscreen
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