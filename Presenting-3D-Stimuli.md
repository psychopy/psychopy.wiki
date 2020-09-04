*THIS IS A DRAFT, CONTENTS MAY CHANGE WITHOUT NOTICE [08/30/20]*

# Introduction

An exciting new feature of PsychoPy 2020+ is the ability to render 3D stimuli in real-time. This allows you to present 3D objects without the need to pre-render frames or use other software (i.e. game engines). This page will cover how to render 3D stimuli correctly and provide other related information.

# Known Issues

This section informs the reader of limitations surrounding PsychoPy's current 3D rendering capabilities. 

## Software Support

3D stimuli are currently unsupported in Builder and online experiments. Support for 3D rendering depends on your platform, requiring your graphics driver to support OpenGL 2.1 or greater. Platforms with incomplete or non-compliant OpenGL implementations may not be able render 3D stimuli or may experience bugs. 3D support has been extensively tested and used on Windows PCs using nVidia and Intel drivers. 

## Realism

PsychoPy’s 3D support out-of-the box is lacking in terms of visuals, particularly where lighting and materials look quite dated next to the latest version of Unity or Unreal. To get an idea of PsychoPy’s current graphics capabilities, think games published around the early 2000s. This may not a problem for most researchers but may be an issue for VR experiments where immersion is desired. If one is inclined, PsychoPy comes with tools to greatly simplify working with modern OpenGL directly (see the gltools module), where you can achieve nearly any level of visuals your hardware is capable of by writing your own GLSL shaders. Even with the tools provided handling all the boilerplate OpenGL stuff, it still requires an extensive knowledge of OpenGL and computer graphics in general to achieve. However, this situation will improve in the future, where work on physically based rendering (PBR) on-par with modern game engines is currently in development.
An intermediate solution to achieve realism is to use meshes obtained from photogrammetry or which have lighting baked onto its textures, then importing them into PsychoPy using the OBJ file format. 

## Animations

Currently, PsychoPy does not support skeletal animations and deformable meshes. This will feature is planned and will be added alongside support for the GLTF model format in a coming release.

# Creating and Drawing 3D Stimuli

Using 3D stimuli is similar to 2D stimuli, where one creates a new instance of a stimulus object and then calling the object’s `draw()` method to have it appear on-screen. There are some differences however, as 3D stimuli use a different coordinate system and means of specifying their pose (position and orientation). There also are some additional steps required to the setup the window to ensure objects appear with correct perspective and size.

## Coordinate System for 3D Objects

The world axes for the 3D coordinate system follows the same right-handed convention used by OpenGL, where +X is right, +Y is up, and -Z is forward (keep in mind these conventions differ from other popular software such as Unity and Blender). The origin is the point in space where all these axes intersect. This point is located at the centre of the screen by default when using a monitor. In VR, the origin is located where it has been configured during calibration. 

## Position

Units used to specify the position of objects in a 3D scene are always in meters, unlike 2D stimuli where you get a variety of options (e.g. height, norm, cm, etc.) to chose from. The coordinate for the position of an object (pos) is specified as a length-3 vector (x, y, z) instead of (x, y) with 2D stimuli to account for the additional dimension. You can set the position of an object at any time by calling `setPos`. The object will appear at the new position the next time its drawn. 

Units are setup in a way that virtual and physical spaces are mapped onto each other. This means that if a virtual object is placed 1 meter away from the viewer, it will appear like a physical object with similar dimensions placed at that distance. Since the origin is located at the screen, the position of the viewer is offset along the +Z axis by the screen distance defined in the monitor configuration. 


***

![psychopy_coord3d](https://user-images.githubusercontent.com/5150568/91669792-cc0c7400-eae5-11ea-94a5-dc8f024adb66.png)

**Figure 1** Configuration of coordinate system axes. In this example, the viewer is located 50 centimetres from the screen having a position of (0, 0, 0.5) in the 3D coordinate system. An object placed at position (0, 0, -0.5) will appear 1 meter away from the viewer since the difference is 1 meter along the Z-axis. The X and Y axis fall on the screen plane, bisecting the vertical and horizontal halves of the screen, respectively.


***

## Orientation

The orientation (ori) of a 3D object is not stored as an angle like 2D stimuli, but rather a length-4 vector known as a quaternion (x, y, z, w). Quaternions are a tricky subject and less intuitive than simply representing rotations as Euler angles, but its necessary to represent rotations this way when working with 3D objects (for reasons outside the scope of this document). Thankfully, PsychoPy comes with a large collection of well documented functions in the mathtools library for working with quaternions, including routines for converting between quaternions and more intuitive representations of rotation such as axis-angle. A 3D stimuli's orientation can be set by calling and passing a quaternion to `setOri`. For convienence, all 3D stimuli instances have a method called `setOriAxisAngle` which allows you to set the orientation using an angle in degrees and an axis vector to rotate about.

## View and Projection Transformations

Unlike 2D stimuli, you must also configure the Window to apply the appropriate view and projection transformations for 3D objects to appear at the intended distance and with correct perspective. The required math for view and projection is handled by PsychoPy, provided that a valid monitor configuration for the Window is specified. There are several methods associated with the Window class which automatically apply the necessary transformations. These functions need to be called prior to drawing any 3D stimuli at least once per frame. For basic rendering with perspective, calling `setPerspectiveView` will suffice. **Note that these transformation functions should only be used when the Window is in fullscreen mode!**

*Several other transform functions are available such as `setOffAxisView` intended for stereoscopic rendering, these will be covered at some point.*

Calling the method `setPerspectiveView` each frame prior to issuing any `draw()` calls on 3D stimuli will ensure they are drawn correctly, appearing as a physical object would with similar dimensions and location. You can inspect the view and projection matrices used through the Window’s `viewMatrix` and `projectionMatrix` attributes after calling `setPerspectiveView`. Alternatively, you can set `viewMatrix` and `projectionMatrix` yourself then calling `applyEyeTransform` prior to drawing 3D stimuli. The module `viewtools` contains many functions for computing various types of projection matrices to suit your needs.

## Mixing 2D and 3D Stimuli

It is possible to draw 2D and 3D stimuli and have them presented in the same frame. For instance, presenting instructional text or overlaying 2D stimuli over 3D objects. If a 3D transformation function was previously called (i.e. `setPerspectiveView`), you must call `resetEyeTransform` before attempting to draw 2D stimuli for them to appear correctly. Calling `flip` will automatically call `resetEyeTransform`, so you don't need to call it if you plan on drawing 2D objects before 3D ones on the next frame.

2D stimuli will always appear at the screen plane when drawn over a 3D scene. Presently, there is no recommended way to automatically offset 2D stimuli in depth.

## Minimal Example

The annotated example below shows how to render a 3D box:

    from psychopy import core
    import psychopy.visual as visual
    from psychopy.visual import BoxStim
    from psychopy import event

    # open a window, make sure that you are using the correct monitor configuration
    # view distance is 50 cm in our case
    win = visual.Window((600, 600), allowGUI=False, monitor='testMonitor')

    # create a new box stimulus
    boxSize = (.2, .2, .2)  # define the size of the box (20cm x 20cm x 20cm)
    boxStim = BoxStim(win, size=boxSize, useShaders=True)

    # set the position of the box in the scene, we want it 3 meters from the viewer
    boxStim.pos = (0, 0, -2.5)  # or boxStim.setPos((0, 0, -2.5))

    # set the orientation of the box, rotate about vector (1, 1, 0) by 45.0 degrees
    boxStim.setOriAxisAngle((1, 1, 0), 45.0)

    # text to overlay
    message = visual.TextStim(
        win, text='Any key to quit', pos=(0, -0.8), units='norm')

    # main drawing loop, exits when a key is pressed
    while not event.getKeys():
        win.setPerspectiveView()  # set the projection, must be done every frame

        # draw the stimulus
        boxStim.draw()

        win.resetEyeTransform()  # reset the transformation to draw 2D stimuli
        message.draw()  # draw the text

        win.flip()  # flip the window

    # called when the user hits a key
    win.close()
    core.quit()

Here is the result of running the above code:

![box_example](https://user-images.githubusercontent.com/5150568/91749582-b05da800-eb8f-11ea-82ed-3a688d116bca.png)

We can see an outline of a cube however, it appears flat and dark since we have not yet defined any light sources or materials.

## Rigid Bodies

The pose (position and orientation) of a 3D stimulus is represented by the `RigidBodyPose` instance which is accessible through the stimuli's `thePose` property. The `RigidBodyPose` class has two properties, `pos` and `ori` which contain vectors specifying the coordinate and quaternion that define the position and orientation of the object. For convenience, setters and getters of 3D classes for `pos` and `ori` update `thePose`.

```
myStim.thePose.pos = (0, 0, -10)

# same as ...

myStim.pos = (0, 0, -10)

```

Users can create their own instances of `RigidBodyPose` which don't have an associated stimulus and set them as `thePose` to update the pose of a stimulus.

```
rbPose = RigidBodyPose(pos=(1, 2, -5))
myStim.thePose = rbPose
```

*More on this topic soon!*

# Coming Soon

* Lighting and Materials
* Rigid Bodies
* Importing Meshes from Blender
* Bounding Boxes and Visibility Culling
* Raypicking
* Procedural Meshes


