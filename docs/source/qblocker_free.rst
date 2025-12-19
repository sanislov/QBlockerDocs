QBlocker free 0.1.7
####################

.. toctree::
   :maxdepth: 1
   :caption: Changelog

   qblocker_free_changelog

Preferences
***********

General settings
================
* **Active mouse button:** Select your preferred mouse button.
* **Show help text:** Turn off and on the help section.
* **Show parameters at cursor:** Toggle tool parameters display at the mouse cursor.
* **Show orientation axis:** Show or hide the orientation axis while moving the mouse.
* **Colors:** Customize the colors used for tool text.

RayCast settings
================
* **Hit settings:** Set the default filter for raycast hits.
* **Ignore Wire and Bounds objects:** Exclude objects shown as "Wire" or "Bounds" from raycasts.

Working Plane settings
======================
* **Grid cell count:** The number of grid cells drawn on view.
* **Grid lines color:** Color of the working plane grid.
* **Align 3D cursor:** Optionally align the 3D cursor to the working plane center.

Snap Settings
=============
* **Turn off snapping in height stage:** Disable snapping when adjusting object height.
* **Snap Distance:** Minimum distance for snapping to occur.
* **Dot size factor:** Adjust the size of snap dots.
* **Colors:** Customize colors for snap indicators.


Object settings
===============
* **Default segments:** Set the default number of segments for cylindrical objects.

.. image:: _static/img_preferences5.png
   :width: 481px

.. raw:: html

   <hr>

Where to find
*************
* View3D -> Add -> QBlocker
* Shift + A -> QBlocker

.. image:: _static/img_addmenu3.png
   :width: 326px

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

Object List:

* **Plane / Cube** - Standard cube or a flat plane.
* **CornerCube** : Simple cube but the origin is positioned in the corner.
* **Circle / Cylinder** - Cylinder or flat circle.
* **Sphere** - Standard UV sphere.
* **SphereCube** - Subdivided cube reshaped into a sphere, with evenly distributed segments.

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

Hotkey: **Hold CTRL, SHIFT, CTRL + SHIFT**

For all object types, there are four variations to lay down the base of the mesh:

* Corner to corner ( Default )
* Centered Rechtangle ( Ctrl )
* Centered Square ( Shift )
* Uniform All ( Ctrl + Shift )

.. image:: _static/gif_basetype_1.gif
   :width: 320px

.. image:: _static/gif_basetype_2.gif
   :width: 320px

.. image:: _static/gif_basetype_3.gif
   :width: 320px

.. image:: _static/gif_basetype_4.gif
   :width: 320px

.. note:: From 0.15 version the uniform all option will wait for one more mouse click to finish the operation. In this way, you can set the segments of objects before finalizing.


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

Convert to QObject
******************

**Add -> Convert to QBlock**

This operator converts any mesh object into a QObject.
The tool calculates QObject parameters based on the volume of the source mesh.

.. image:: _static/img_turnintoqblock.png
   :width: 282px

.. raw:: html

   <hr>

Parametric Objects
******************

**Properties Panel-> Object Data->QBlock Properties**

After creating a QBlocker object, you can adjust its parameters and regenerate the mesh.

.. image:: _static/img_parametric.png
   :width: 328px

.. note:: From 0.15 the Plane and Circle types are merged into the Box and Cylinder with the Flat parameter.

.. raw:: html

   <hr>