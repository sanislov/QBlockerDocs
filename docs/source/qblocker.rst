Qblocker 0.2.3
##############

.. toctree::
   :maxdepth: 1
   :caption: Changelog

   qblocker_changelog


Preferences
***********

General settings
================
* **Active mouse button:** Select your preferred mouse button.
* **Show help text:** Turn off and on the help section.
* **Show parameters at cursor:** Toggle tool parameters display at the mouse cursor.
* **Show orientation axis:** Show or hide the orientation axis while moving the mouse.
* **UI scale:** Adjust the relative scale of addon UI elements.
* **Help offset:** Set the distance between help text and the viewport edge.
* **Colors:** Customize the colors used for tool text.

.. image:: _static/img_preferences_general.png
   :width: 480px

RayCast settings
================
* **Hit settings:** Set the default filter for raycast hits.
* **Ignore Wire and Bounds objects:** Exclude objects shown as "Wire" or "Bounds" from raycasts.

.. image:: _static/img_preferences_raycast.png
   :width: 480px

Working Plane settings
======================
* **Grid lines color:** Color of the working plane grid.
* **X axis color:** Color of the X axis.
* **Y axis color:** Color of the Y axis.
* **Fade distance:** Set how far the grid fades from the mouse position.
* **Line width:** Set grid line thickness.
* **Align 3D cursor:** Optionally align the 3D cursor to the working plane center.

.. image:: _static/img_preferences_wplane.png
   :width: 480px

Snap Settings
=============
* **Turn off snapping in height stage:** Disable snapping when adjusting object height.
* **Snap Distance:** Minimum distance for snapping to occur.
* **Dot size factor:** Adjust the size of snap dots.
* **Colors:** Customize colors for snap indicators.

.. image:: _static/img_preferences_snap.png
   :width: 480px

Object settings
===============
* **Default segments:** Set the default number of segments for cylindrical objects.

.. image:: _static/img_preferences_object.png
   :width: 480px

Set Origin settings
===================
* **Colors:** Customize colors for origin display elements.
* **Base line width:** Set rectangle line thickness in the viewport.
* **Dot size factor:**  Adjust dot size for origin markers.

.. image:: _static/img_preferences_setorigin.png
   :width: 480px

Key settings
============

The keymap options allow you to customize how QBlocker operators are called.

* **Hotkey assignment** - Each action can be set from a dropdown list.
* **Number key operators** - Define which QBlock object types can be created directly from inside another modal operator using the number keys (1-9).

.. image:: _static/img_preferences_keys.png
   :width: 480px

.. raw:: html

   <hr>

Where to find
*************
* View3D -> Add -> QBlocker
* Shift + A -> QBlocker

.. image:: _static/v02/img_addmenu_02.png
   :width: 336px

.. raw:: html

   <hr>

Working Plane
*************

Place Working Plane
===================

Hotkey: **W**

Create an aligned working plane on the surface of existing geometry, and use it as a grid for placing new objects.

* The grid center can snap to points for precise alignment.
* The working plane is remembered by the addon, so new objects use the last placed plane.
* Grid size follows Blender's original grid step settings.
* If enabled in Preferences, the 3D cursor is aligned to the working plane center.

.. image:: _static/gif_workingplane1.gif
   :width: 320px

.. image:: _static/gif_workingplane2.gif
   :width: 320px

Resize Working Plane
====================

Hotkey: **Hold CTRL + W**

When the working plane is active, hold **Ctrl + W** and drag to change the grid size.
This also works together with snapping.

Reset the Working Plane size
============================

Hotkey: **Shift + W**

Press **Shift + W** to reset the grid size to its default value.

.. raw:: html

   <hr>

Create Objects
**************

Available object types:

* **Plane / Cube** - Standard cube or a flat plane.
* **Circle / Cylinder** - Cylinder or flat circle.
* **Cone** - Like a cylinder, but the top radius can be adjusted after setting the height.
* **Tube** - Like a cylinder, but with thickness controlled by a second radius.
* **Capsule** - Rounded capsule shape.
* **Sphere** - Standard UV sphere.
* **SphereCube** - Subdivided cube reshaped into a sphere, with evenly distributed segments.
* **Pyramid** - Simple pyramid mesh.
* **Linked** - Uses the active object's geometry as the source for the tool.


Quick switch object type
========================

Hotkey: **1-9**

Switch the current object type without stopping the active operator.
The object type assigned to each number key can be changed in the preferences.

1. Cube
2. Cylinder
3. Sphere
4. Cone
5. Tube
6. Capsule
7. SphereCube
8. Pyramid
9. Not defined


Orientation
===========

Hotkey: **Q**

Change the axis alignment of newly created objects.

* **Axis align:** Aligns the object rotation to Blender's global axes.
* **Oriented align:** If the target is an object, rotation is based on the smallest bounding box of the target polygon.

.. image:: _static/gif_alignments.gif
   :width: 320px

Hit filter
==========

Hotkey: **E**

* All: Hits the closest surface or grid under the mouse.
* Front Grid: Only hits surfaces in front of the grid.
* Grid Only: Only the working plane grid is hit.

.. image:: _static/gif_ignore_grid.gif
   :width: 320px

.. note:: With **Front Grid**, if a surface lies directly on the grid, the tool will hit the grid instead of the surface.

Base type
=========

Hotkey: **Hold CTRL, SHIFT, CTRL + SHIFT, ALT, ALT + SHIFT**

For all object types, there are four variations to lay down the base of the mesh. There are two additional type for cylindrical objects.

* Corner to corner ( Default )
* Centered Rechtangle ( Ctrl )
* Centered Square ( Shift )
* Uniform All ( Ctrl + Shift )
* Radius Base (Alt)
* Radius Base Uniform (Alt + Shift)

.. image:: _static/gif_basetype_1.gif
   :width: 320px

.. image:: _static/gif_basetype_2.gif
   :width: 320px

.. image:: _static/gif_basetype_3.gif
   :width: 320px

.. image:: _static/gif_basetype_4.gif
   :width: 320px

.. image:: _static/gif_basetype_radius.gif
   :width: 320px

Increment Height
================

Hotkey: **Hold Shift**

Force the object's height to increase in grid step increments.

.. image:: _static/gif_increment.gif
   :width: 320px

Origin position
===============

Hotkey: **O**

Switch the object origin between ground-based and centered placement.

.. image:: _static/gif_centered.gif
   :width: 320px

Flat Mesh variants
==================

Hotkey: **H**

Quickly toggle between flat and solid mesh variants.

.. image:: _static/gif_flat.gif
   :width: 320px


Smooth Geometry
===============

Hotkey: **D**

Toggle smooth shading on supported objects.

.. image:: _static/gif_smooth.gif
   :width: 320px

Change Segments
===============

Hotkeys:

* **Hold S + Mouse Wheel Up/Down** ,
* **Hold S + Mouse move left/right**

Adjust the segment count of radial objects (e.g., cylinder, sphere).

* Move your mouse left and right.
* Scroll with the mouse wheel.

.. image:: _static/gif_segments.gif
   :width: 320px

Vertices and Edges Snap
=======================

Hotkey: **Y, Z**

Snap to vertices or edges of polygons, based on the current snap division.

.. image:: _static/gif_snap_base.gif
   :width: 320px


Oriented Grid Snap
==================

Hotkeys: **X**

Align polygons to surfaces using the smallest possible rotation of their oriented bounding box.

.. image:: _static/gif_snap_orient.gif
   :width: 320px

Change Snap Subdivision
=======================

Hotkeys:

* **Hold C + Mouse Wheel Up/Down** ,
* **Hold C + Mouse move left/right**

Change the snap subdivision level:

* For simple snap, it multiplies snap points along edges.
* For oriented snap, it increases the grid's subdivision.

.. image:: _static/gif_snap_segments.gif
   :width: 320px

.. raw:: html

   <hr>

Create Linked Object
********************

.. admonition:: v0.2

    A new operator has been added to the right-click context menu.

.. attention:: If the origin of the source object lies outside its mesh volume, the operator may fail to calculate a proper bounding box.


This operator uses the active object as the source instead of generating a new mesh.


Alternative Base types
======================

Hotkey: **A**

By default, the operator uses alternative base types.
Press **A** to switch back to the original mode.

With alternative base types, the new object is rotated toward the second point after you click and hold the mouse button.

| **Origin to Point ( Default ):**
| The object origin is placed at the first point and scaled to reach the second.
| **Between two Points ( Ctrl ):**
| The object is placed midway between the two points.
| **Place( Shift ):**
| The object is placed on the first point, rotated toward the second, and scaled to match its original size.

.. image:: _static/v02/gif_linked_CtoP.gif
   :width: 320px

.. image:: _static/v02/gif_linked_PtoP.gif
   :width: 320px

.. image:: _static/v02/gif_linked_TurnTo.gif
   :width: 320px


Change Axis
===========

Hotkey: **F**

Switch the alignment axis between **X+** and **Y+** for the direction of new meshes.

.. image:: _static/v02/gif_linked_axis.gif
   :width: 320px


Linked or Copy
==============

Hotkey: **L**

Choose whether the tool creates new mesh data or links to the source object.

* Copy <-> Linked

.. raw:: html

   <hr>


Convert to QObject
******************

**Object Mode Context Menu -> Convert to QObject**

This operator converts any mesh object into a QObject.
The tool calculates QObject parameters based on the volume of the source mesh.

.. image:: _static/v02/img_convertqobject_02.png
   :width: 285px

.. raw:: html

   <hr>

Parametric Objects
******************

**Properties Panel-> Object Data-> QObject Properties**

After creating a QBlocker object, you can adjust its parameters and regenerate the mesh.

.. image:: _static/img_parametric.png
   :width: 328px


**Object Mode Context Menu -> QObject Properties**

.. admonition:: v0.2

    A new operator has been added to the right-click context menu.

Opens a floating window to edit QObject parameters.
Changing values immediately recalculates and updates the mesh.

.. image:: _static/v02/gif_floater_params_02.gif
   :width: 320px


Object parameters
=================

Each QBlock object type has its own adjustable parameters.
Some can be changed interactively during creation, while others are only available afterwards in the operator panel.

Cube
----
* **Flat** - Switch between a cube and a single flat plane.
* **Centered** - Place the cube centered or on the base.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Scale (X/Y/Z)** - Set object dimensions.
* **Taper** - Adjust top face relative to base.
* **Subdivisions (X/Y/Z)** - Number of divisions along each axis.

Cylinder / Disk
---------------
* **Flat** - Switch to a flat disk.
* **Centered** - Place the cylinder centered or on the base.
* **Smooth** - Shade faces smooth or flat.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Depth** - Cylinder height.
* **Radius** - Cylinder radius.
* **Close caps** - Fill the top and bottom.
* **Segments** - Number of sides (minimum 3).
* **Height Segments** - Subdivisions along the height.
* **Slice on / Start / End** - Cut the mesh by angle.
* **UV Stretch** - Control UV scaling.
* **Aspect (X/Y)** - Adjust aspect ratio.

Tube / Ring
-----------
* **Flat** - Switch to a flat ring.
* **Centered** - Place tube centered or on base.
* **Smooth** - Shade faces smooth or flat.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Depth** - Tube height.
* **Radius** - Outer radius.
* **Thickness** - Inner radius difference.
* **Close caps** - Fill the ends.
* **Segments** - Number of sides (minimum 3).
* **Height Segments** - Subdivisions along height.
* **Slice on / Start / End** - Cut the mesh by angle.
* **UV Stretch** - Control UV scaling.
* **Aspect (X/Y)** - Adjust aspect ratio.

Cone
----
* **Centered** - Place cone centered or on base.
* **Smooth** - Shade faces smooth or flat.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Depth** - Cone height.
* **Radius** - Base radius.
* **Top Radius** - Top radius.
* **Close caps** - Fill the top and bottom.
* **Segments** - Number of sides (minimum 3).
* **Height Segments** - Subdivisions along height.
* **Slice on / Start / End** - Cut the mesh by angle.
* **UV Stretch** - Control UV scaling.
* **Aspect (X/Y)** - Adjust aspect ratio.

Capsule
-------
* **Centered** - Place capsule centered or on base.
* **Smooth** - Shade faces smooth or flat.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Depth** - Capsule height.
* **Radius** - Capsule radius.
* **Segments** - Number of sides (minimum 3).
* **Height Segments** - Subdivisions along height.
* **Slice on / Start / End** - Cut the mesh by angle.
* **UV Stretch** - Control UV scaling.
* **Aspect (X/Y)** - Adjust aspect ratio.

Sphere
------
* **Centered** - Place sphere centered or on base.
* **Smooth** - Shade faces smooth or flat.
* **Mark Sharp Edges** - Toggle automatic sharp-edge marking.
* **Radius** - Sphere radius.
* **Segments** - Number of divisions.
* **Slice on / Start / End** - Cut the mesh by angle.
* **UV Stretch** - Control UV scaling.
* **Aspect** - Adjust scaling of X/Y/Z.

SphereCube
----------
* **Centered** - Place SphereCube centered or on base.
* **Smooth** - Shade faces smooth or flat.
* **Radius** - SphereCube radius.
* **Subdivisions (X/Y/Z)** - Number of subdivisions.
* **Aspect** - Adjust scaling of X/Y/Z.

Pyramid
-------
* **Centered** - Place pyramid centered or on base.
* **Scale (X/Y/Z)** - Set dimensions.
* **Taper** - Adjust top size (default 1.0 for pyramid).
* **Subdivisions (X/Y/Z)** - Number of divisions.

.. raw:: html

   <hr>

Slice parameter
***************

**Properties Panel-> Object Data-> QObject Properties**

Cylindrical objects include an optional **Slice** parameter, available in the properties panel.

.. image:: _static/gif_slice.gif
   :width: 320px

.. raw:: html

   <hr>

Set QObject origin
******************

**Object Mode Context Menu -> QObject origin**

.. admonition:: v0.2

    A new operator was added to the right-click options menu.

QObjects have an offset value that defines how the mesh is generated relative to its origin.
This operator moves the origin to corners or edge centers, automatically adjusting the offset and object location to avoid shifting.

* For cubes, targets are calculated from the bounding box.
* For cylindrical objects, the radius is used so that size and location remain consistent even if the segment count changes.

.. image:: _static/v02/gif_set_origin_v02.gif
   :width: 320px

.. warning:: The operator only takes into account the active object location. If the mesh data is linked, the location of related objects will change.

.. raw:: html

   <hr>


Visual helpers
**************

QBlocker now displays visual guides while creating objects.
These helpers make it easier to judge dimensions and placement in the viewport.

* **Outlines** - show the base shape of the object.
* **Circles** - indicate radius-based creation modes.
* **Arrows** - mark the height or length direction.
* **Tick marks** - optional ticks on arrows visible while increment height options is on.
* **Numeric dimensions** - live measurements are shown in system units.

These helpers are visible only during the creation process.
They can be toggled on or off in the help overlay with **Toggle Visuals**.

.. image:: _static/gif_visuals.gif
   :width: 320px


