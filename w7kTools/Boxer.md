---
layout: page
title: Boxer
permalink: /tools/boxer/
---

Boxer for Autodesk Revit helps you move between 2D and 3D views, crop a 3D view around the part of the model you're working on, and save that section box for later. The Boxer panel sits on the **W7k Tools** ribbon.

- [Get Boxer on Autodesk Marketplace](https://marketplace.autodesk.com/apps/20663fcb-baca-4799-a4b2-d822ca0b13a9)
- [Read the Boxer 1.3 release post](/Boxer13/)

## What's new in Boxer 1.3

**Level to Section Box** sets the vertical limits of a 3D section box from one or more Revit levels, with reusable top and bottom offsets. Find it under **Various** in the compact Boxer panel, which groups **Section Boxer**, **Scope Boxer**, **Various**, and **Free** into two stacks.

Boxer 1.3 supports Autodesk Revit 2020–2027. If you already subscribe to another W7k tool, download the trial and email [apps@w7k.pl](mailto:apps@w7k.pl) with your Marketplace login email to have Boxer added to your account.

## Commands

![](/images/Tools/Boxer/Icons/SectionBoxer.png) **Section Boxer**

- ![](/images/Tools/Boxer/Icons/SectionBoxByRect.png) [1.1. Section Box by Rectangle](#section-box-by-rectangle)
- ![](/images/Tools/Boxer/Icons/SectionBoxBy2Points.png) [1.2. Section Box by 2 points - Precise](#section-box-by-2-points-precise)
- ![](/images/Tools/Boxer/Icons/SectionBoxFaceTo2d.png) [1.3. Section Box's Face to 2d View](#section-boxs-face-to-2d-view)
- ![](/images/Tools/Boxer/Icons/Remake2dViewAs3dView.png) [1.4. 2d View to 3d](#2d-view-to-3d)
- ![](/images/Tools/Boxer/Icons/Toggle.png) [1.5. Toggle a Section Box On/Off](#toggle-a-section-box-onoff)
- ![](/images/Tools/Boxer/Icons/UpgradedBX_32.png) [Upgraded BX](#upgraded-bx)
- ![](/images/Tools/Boxer/Icons/UpgradedBX_E_32.png) [Upgraded BX – Keep Editing](#upgraded-bx-keep-editing)
- ![](/images/Tools/Boxer/Icons/SectionBoxEditWithContext_32.png) [Edit Section Box With Context](#edit-section-box-with-context)

![](/images/Tools/Boxer/Icons/ScopeBoxer_32.png) **Scope Boxer**

- ![](/images/Tools/Boxer/Icons/ScopeBoxMenu_32.png) [Scopebox Menu](#scopebox-menu)

![](/images/Tools/Boxer/Icons/Various.png) **Various**

- ![](/images/Tools/Boxer/Icons/SectionBoxAlignToPoint.png) [2.1. Section Box - Move Corner to Point (in XY)](#section-box-move-corner-to-point)
- ![](/images/Tools/Boxer/Icons/Levels.png) [2.2. Section Box - Set Levels](#section-box-set-levels)
- ![](/images/Tools/Boxer/Icons/Levels.png) [Level to Section Box](#level-to-section-box)
- ![](/images/Tools/Boxer/Icons/SectionBoxSetSize.png) [2.3. Section Box - Set Size](#section-box-set-size)
- ![](/images/Tools/Boxer/Icons/SectionBoxRotation_32.png) [Section Box - Rotate](#section-box-rotate)
- ![](/images/Tools/Boxer/Icons/SectionBoxResetRotation.png) [2.4. Section Box - Reset Rotation](#section-box-reset-rotation)
- ![](/images/Tools/Boxer/Icons/SectionBoxRotateToLine.png) [2.5. Section Box - Rotate to Line](#section-box-rotate-to-line)
- ![](/images/Tools/Boxer/Icons/SectionBoxAlignToLineW.png) [2.6. Section Box - Align To Line (W)](#section-box-align-to-linew)
- ![](/images/Tools/Boxer/Icons/SectionBoxAlignToLineL.png) [2.7. Section Box - Align To Line (L)](#section-box-align-to-linel)
- ![](/images/Tools/Boxer/Icons/SectionBoxMirror.png) [2.8. Section Box - Mirror](#section-mirror)
- ![](/images/Tools/Boxer/Icons/SectionBoxSaveToMemory.png) [2.9. Section Box - Memory](#section-memory)
- ![](/images/Tools/Boxer/Icons/SectionBoxReset.png) [2.10. Section Box - Reset Transformation](#section-reset-transformation)

![](/images/Tools/Boxer/Icons/BoxerFree.png) **Free**

- ![](/images/Tools/Boxer/Icons/SectionBoxSaveToText.png) [Save Section Box to Text](#save-section-box-to-text)
- ![](/images/Tools/Boxer/Icons/SectionBoxLoadFromText.png) [Load Section Box from Text](#load-section-box-from-text)

## ![](/images/Tools/Boxer/Icons/SectionBoxer.png) Section Boxer
{: #section-boxer}

### <a id="section-box-by-rectangle"></a> ![Section Box by Rectangle](/images/Tools/Boxer/Icons/SectionBoxByRect.png) 1.1. Section Box by Rectangle

In a 2D model view, draw a rectangle to crop the corresponding area in 3D. In a 3D view, run the same command and follow the prompts to draw a section box on a model face. Adjust the preview and click **Accept** to apply it.

![A section box drawn on a model face in 3D](/images/Tools/Boxer/SectionBoxIn3d.jpg)

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/rGnaVoynR0E?si=_QlYTEp-dqnBO3qx" 
        title="W7k Tools: Boxer - Section Box By Rectangle" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>


### <a id="section-box-by-2-points-precise"></a> ![Section Box by 2 points - Precise](/images/Tools/Boxer/Icons/SectionBoxBy2Points.png) 1.2. Section Box by 2 points - Precise

Creates a section box based on two points.  

How to use the tool:  

To use the tool you need to be in a 2d view (plan, rcp or section). Simply select two points.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/-MjcJU1f38c?si=u5vn1JHh-kOT3VxV" 
        title="W7k Tools: Boxer - Section Box By 2 Points" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-boxs-face-to-2d-view"></a> ![Section Box's Face to 2d View](/images/Tools/Boxer/Icons/SectionBoxFaceTo2d.png) 1.3. Section Box's Face to 2d View

Creates a new view based on the selected section box face.  

How to use the tool:  

In a 3D view with an active section box, run the command and select the face you want to turn into a 2D view.

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/waMHQchnU8k?si=h1s3vhVW7jerjHB_" 
        title="W7k Tools: Boxer - Section Box's Face to 2d View" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>


### <a id="2d-view-to-3d"></a> ![2d View to 3d](/images/Tools/Boxer/Icons/Remake2dViewAs3dView.png) 1.4. 2d View to 3d

Start from a 2D model view such as a plan or section. Boxer uses its extents to set a section box in your default 3D view.


<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/RqBbesdl1bY?si=crYCdXtgIVselwuu" 
        title="W7k Tools: Boxer - 2d To 3d" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>


### <a id="toggle-a-section-box-onoff"></a> ![Toggle a Section Box On/Off](/images/Tools/Boxer/Icons/Toggle.png) 1.5. Toggle a Section Box On/Off

Simply toggle a section box On/Off.  

How to use the tool:  

To use the tool you need to be in a 3d view. Use the tool to hide or show the section box. Use it again to toggle the status of your section box.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/i1myaC44PoA?si=VUtz8K7E-d6XFYlb" 
        title="W7k Tools: Boxer - Toggle Section Box On / Off" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### ![](/images/Tools/Boxer/Icons/UpgradedBX_32.png) Upgraded BX
{: #upgraded-bx}

Select one or more elements in a 2D or 3D model view and run **Upgraded BX**. Boxer fits a section box around the selection in the current or default 3D view. Linked elements are supported in Revit 2023 and later.

Use the popup to show or hide the box, fit it to a new selection, isolate elements, duplicate the view, or adjust the box's size, rotation, and individual faces.

![Upgraded BX popup above a section-boxed building](/images/Tools/Boxer/UpgradedBX.jpg)

### ![](/images/Tools/Boxer/Icons/UpgradedBX_E_32.png) Upgraded BX – Keep Editing
{: #upgraded-bx-keep-editing}

Run this command in a 3D view with an active section box to reopen the Upgraded BX controls for that box.

### ![](/images/Tools/Boxer/Icons/SectionBoxEditWithContext_32.png) Edit Section Box With Context
{: #edit-section-box-with-context}

Start in a 3D view with an active section box. Boxer temporarily shows the surrounding model and draws the box as an editable preview. Move a face, set the top or bottom to a level, resize or rotate the box, and click **Accept** to apply the crop. **Cancel** restores the original box.

![Editable section box shown in blue within the surrounding model](/images/Tools/Boxer/SectionBoxTo3d.jpg)

## ![](/images/Tools/Boxer/Icons/ScopeBoxer_32.png) Scope Boxer
{: #scope-boxer}

### ![](/images/Tools/Boxer/Icons/ScopeBoxMenu_32.png) Scopebox Menu
{: #scopebox-menu}

Open **Scopebox Menu** to see a sortable list of scope boxes in the project and its loaded Revit links. Filter by model, check where a box is used, or open the associated views directly from the list.

Use a scope box to size the section box in your active 3D view, or duplicate it into the current model. You can rename and delete boxes in the current model. In Revit 2025 and later, you can also edit their base, top, or height.

![Scopebox Menu listing scope boxes and the views that use them](/images/Tools/Boxer/ScopeboxMenu.jpg)

## ![](/images/Tools/Boxer/Icons/Various.png) Various
{: #various}

### <a id="section-box-move-corner-to-point"></a> ![Section Box - Move Corner to Point (in XY)](/images/Tools/Boxer/Icons/SectionBoxAlignToPoint.png) 2.1. Section Box - Move Corner to Point (in XY)

Moves section box corner to selected point.  

How to use the tool:  

In a 3D view with an active section box, pick a point to move the nearest corner there in plan (XY).

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/yI54Nn1-gUM?si=F18N5ryjkRKn-4I-" 
        title="W7k Tools: Boxer - Section Box - Move Corner to Point in XY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-box-set-levels"></a> ![Section Box - Set Levels](/images/Tools/Boxer/Icons/Levels.png) 2.2. Section Box - Set Levels

Sets Top and Base of section box.  

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the form to set top and base of your section box.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/m0de5KrKVHM?si=pORJNKqDh6BaPNc2" 
        title="W7k Tools: Boxer - Section Box - Set Levels" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### ![](/images/Tools/Boxer/Icons/Levels.png) Level to Section Box
{: #level-to-section-box}

Select one or more Revit levels before running the command, or run it with nothing selected and tick levels in the sortable, filterable table. Boxer uses the lowest chosen level for the bottom and the highest for the top. In **Settings**, save offsets to extend the box above and below those levels. For a single level, give the box height with at least one nonzero offset.

The command uses the active 3D view. If you start from a 2D view, it opens your default 3D view.

### <a id="section-box-set-size"></a> ![Section Box - Set Size](/images/Tools/Boxer/Icons/SectionBoxSetSize.png) 2.3. Section Box - Set Size

In a 3D view with an active section box, use the form to set its width, length, and height.

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/fN3cmK5svRo?si=pyI-OEGQD3K_GfQZ" 
        title="W7k Tools: Boxer - Section Box - Set Size" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### ![](/images/Tools/Boxer/Icons/SectionBoxRotation_32.png) Section Box - Rotate
{: #section-box-rotate}

In a 3D view with an active section box, enter an angle or pick a preset. You can also align the box to Project North or True/Survey North before rotating it.

### <a id="section-box-reset-rotation"></a> ![Section Box - Reset Rotation](/images/Tools/Boxer/Icons/SectionBoxResetRotation.png) 2.4. Section Box - Reset Rotation

Resets rotation of a section box.

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box.Use the tool to reset the section box.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/LMBNZjKIjZw?si=wACnHKx7LMvHe3Qe" 
        title="W7k Tools: Boxer - Reset Rotation" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-box-rotate-to-line"></a> ![Section Box - Rotate to Line](/images/Tools/Boxer/Icons/SectionBoxRotateToLine.png) 2.5. Section Box - Rotate to Line

Sets rotation of section box to the selected line.

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the tool and pick the line.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/0iNfL1MZdm4?si=JKAFDEwO2bHJ65U4" 
        title="W7k Tools: Boxer - Rotate To Line" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-box-align-to-linew"></a> ![Section Box - Align To Line (W)](/images/Tools/Boxer/Icons/SectionBoxAlignToLineW.png) 2.6. Section Box - Align To Line (W)

Align section box (width of the box) to the selected line.

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the tool and pick the line.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/bgvVQJQPNU8?si=-p1WVBjVjBuKjutk" 
        title="W7k Tools: Boxer - Align To Line (W)" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-box-align-to-linel"></a> ![Section Box - Align To Line (L)](/images/Tools/Boxer/Icons/SectionBoxAlignToLineL.png) 2.7. Section Box - Align To Line (L)

Align section box (length of the box) to the selected line.  

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the tool and pick the line.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/nELvcxOUzw8?si=1GyYSsvvMeuAf-tl" 
        title="W7k Tools: Boxer - Align To Line (L)" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>


### <a id="section-mirror"></a> ![Section Box - Mirror](/images/Tools/Boxer/Icons/SectionBoxMirror.png) 2.8. Section Box - Mirror

Mirrors section box on the selected face.  

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the tool and select the face of you want to use.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/8jYfqL-2blg?si=Rrbureo8qvrSr4UB" 
        title="W7k Tools: Boxer - Mirror" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-memory"></a> ![Section Box - Memory](/images/Tools/Boxer/Icons/SectionBoxSaveToMemory.png) 2.9 Section Box - Memory

Manages memory of saved section boxes.  

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Use the form to save, load or delete the sections boxes.  

<div style="padding-bottom:56.25%; position:relative; display:block; width: 100%">
  <iframe width="100%" height="100%" 
        src="https://www.youtube.com/embed/-H52NI2iQQE?si=38RjotgwYDQiAMbo" 
        title="W7k Tools: Boxer - Memory" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
        referrerpolicy="strict-origin-when-cross-origin" allowfullscreen
        style="position:absolute; top:0; left: 0" >
  </iframe>
</div>

### <a id="section-reset-transformation"></a> ![Section Box - Reset Transformation](/images/Tools/Boxer/Icons/SectionBoxReset.png) 2.10. Section Box - Reset Transformation

Resets transformations.  

How to use the tool:  

To use the tool you need to be in a 3d view with an active section box. Click and it should be done!  


## ![](/images/Tools/Boxer/Icons/BoxerFree.png) Free
{: #free}

Both text commands remain available after the trial.

### ![](/images/Tools/Boxer/Icons/SectionBoxSaveToText.png) Save Section Box to Text
{: #save-section-box-to-text}

Copy the active section box to your clipboard as text. Paste it into a note or share it with a colleague.

### ![](/images/Tools/Boxer/Icons/SectionBoxLoadFromText.png) Load Section Box from Text
{: #load-section-box-from-text}

Apply the pasted section-box text to the active 3D view. Boxer turns on its section box if needed.

## Right-click menu

In Revit 2025 and later, Boxer adds commands to the right-click menu in 2D and 3D model views. The available commands depend on the active view. You can run **Level to Section Box** from either kind of view.

## Troubleshooting

If Revit stops applying the crop correctly, try recreating the section box in the 3D view. For help, email [apps@w7k.pl](mailto:apps@w7k.pl).

## Original Boxer walkthrough

<div>
  <div style="position:relative;padding-top:56.25%;">
    <iframe src="https://www.youtube.com/embed/tfJmv0xxzK0?si=tk5V7LLzAdqkhwrr" frameborder="0" allowfullscreen
      style="position:absolute;top:0;left:0;width:100%;height:100%;"></iframe>
  </div>
</div>

## Versions

### Version 1.3

Released on Autodesk Marketplace on November 10, 2026. Added Level to Section Box and the compact ribbon layout. [Release post](/Boxer13/)

### Version 1.2

Added Upgraded BX, section-box drawing in 3D, and updated dialogs. [August 19, 2026 announcement](/Boxer12/)

### Version 1.1

Added the free commands for sharing section boxes as text. [July 7, 2025 announcement](/BoxerNew/)

### Version 1.0

First release, April 24, 2025. [Original announcement](/Boxer/)

<br>
<div class="backToTools">
    <a href="https://w7k.pl/tools/">Go Back to W7k Tools</a>
</div>
<div class="terms">
    <a href="https://w7k.pl/terms/">Disclaimers, Policies, Terms & Conditions</a>
</div>


{% include disqus.html %}
