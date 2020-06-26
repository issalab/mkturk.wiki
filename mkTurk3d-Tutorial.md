## Background
  So far, we have successfully run the objectome-style task on mkTurk (static stimuli with background). With the Three.JS library added to mkTurk, you can now create tasks with animated 3d stimuli. This tutorial will provide a guide on how to set up and run such tasks, and save the stimuli in png files in your hard drive.  

Please refer to _mkTurkfiles/scenebags/objectome3d/demo_ folder where you will find examples that will be used in this tutorial. You can navigate to this folder through mkfiles interface(https://mkturk.com/mkfiles/). 

## Part 1. How to set up a 3D task (Scenefile logic)
  Any task that involves a 3D stimulus is a "scene", and the scene is rendered according to the relevant **scenefile**. A scenefile has 5 main components: **CAMERAS**, **LIGHTS**, **OBJECTS**, **IMAGES**, and **durationMS**. 

```javascript
{
 "CAMERAS": {
  "camera00": {
   "type": "PerspectiveCamera",
   "fieldOfView": 45,
   "near": 0.1,
   "far": 2000,
   "position": {
    "x": [0],
    "y": [0],
    "z": [10]
   },
   "targetInches": {
    "x": [0],
    "y": [0],
    "z": [0]
   },
   "visible": [1]
  }
 },
 "LIGHTS": {
  "light00": {
   "type": "DirectionalLight",
   "color": "0xffffff",
   "intensity": [5],
   "position": {
    "x": [0],
    "y": [0],
    "z": [1]
   },
   "visible": [1]
  }
 },
 "OBJECTS": {
  "elias": {
   "meshpath": "mkturkfiles/scenebags/objectome3d/face/eliasapplefacepotatoheadnormalhires.glb",
   "objectdoc": "HeadEliasApplefacepotatohead",
   "sizeInches": [1],
   "positionInches": {
    "x": [0],
    "y": [0],
    "z": [0]
   },
   "rotationDegrees": {
    "x": [0],
    "y": [0],
    "z": [0]
   },
   "material": {
    "type": "MeshPhysicalMaterial",
    "color": "#7F7F7F",
    "metalness": 0.25,
    "roughness": 0.65,
    "reflectivity": 0.5,
    "opacity": [1],
    "transparent": true
   },
   "visible": [1],
   "morphTarget": []
  }
 },
 "IMAGES": {
  "imagebag": "",
  "imageidx": [],
  "imagesz": []
 },
 "durationMS": []
}
```

For mkTurk, we have selected a specific types of camera, light, and object material from an array of options ThreeJS provides. **CAMERAS** contains a default camera that is positioned at (x: 0,y: 0,z: 10) and looks at the origin (0,0,0). We picked a perspective camera to emulate human eyes. 

**LIGHTS** contains a default directional light object in which you can parameterize its position, intensity, and color. DirectionalLight simulates daylight, as it behaves as if the light source is infinitely far away. 

**OBJECTS** contains 3D meshes that will be rendered in the scene. As a default, we chose MeshPhsyicalMaterial which provides physically-based rendering of the mesh surface texture in response to light. A user must upload the appropriate 3D file in gltf format (extension .gltf or .glb) to the google cloud scenebags folder and add the path to the scenefile. GLTF format is preferred to other types of 3D formats such as OBJ due to its compactness, which affects rendering speed. 

If you want to learn more about different types of cameras, lights, and mesh materials that ThreeJS provides, please refer to [ThreeJS documentation](https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene). 

CAMERAS, LIGHTS, and OBJECTS are the three basic elements that ThreeJS requires to render a scene. If you wish to render 2d images as well, for example putting a background to a 3D object, you can populate **IMAGES** with the path to the imagebag and indices. Finally, **durationMS** determines how long in milliseconds a scene will be rendered on the screen.

Any parameter in the above example that is in [ ] means that it can be vectorized, meaning that within a scene, it can take different values. You can think of the length of this vector as the number of unique trials and the parameter value changes per trial. For example,
```javascript
...
 "OBJECTS": {
  "elias": {
   "meshpath": "mkturkfiles/scenebags/objectome3d/face/eliasapplefacepotatoheadnormalhires.glb",
   "objectdoc": "HeadEliasApplefacepotatohead",
   "sizeInches": [1,3,5,1],
   "positionInches": {
    "x": [0],
    "y": [0],
    "z": [0]
    ...
   },
...
```
In this case, the mesh "elias" can have size of 1, 3, or 5 in a single trial. If a parameter is a one-length vector, mkTurk automatically uses its first element for all trials. 

Here is the list of scene parameters that can be manipulated:
- camera position
- camera target (where the camera looks at)
- lighting position (where the light comes from)
- lighting intensity
- object size
- object position
- object rotation
- object opacity
- object visibility
- object morphTarget
- image ID
- image size 
- duration of a trial

## Part 2. Animation 
We have learned how to change the scene parameters "statically", but the true power of the Three.JS lies at the ability to create a 3D animation within a trial. Any scene parameter that can be animated takes the form of a nested vector. For example,
```javascript
...
 "OBJECTS": {
  "elias": {
   "meshpath": "mkturkfiles/scenebags/objectome3d/face/eliasapplefacepotatoheadnormalhires.glb",
   "objectdoc": "HeadEliasApplefacepotatohead",
   "sizeInches": [[1,3,5,1]],
   "positionInches": {
    "x": [0],
    "y": [0],
    "z": [0]
   },
...
```
Now, there is only 1 unique trial in which the size of the mesh "elias" changes from 1, 3, 5, and back to 1. mkTurk will interpolate between the values in the vector. Thus, a user must provide at least two values, the start and the end of an animation. 

You can view the static images vs. animation below.

![](https://github.com/issalab/mkturk/blob/master/images/wiki_demo.gif)

Following is a list of parameters that can be animated. This list includes most but not all the items in Part 1. 

- lighting position (where the light comes from)
- lighting intensity
- object size
- object position
- object rotation
- object opacity
- object visibility
- ***object morphTarget
- **images 

*camera position and target cannot be animated because they are equivalent to changing lighting position, object position, rotation or their combinations.

**images are not continuously animated (not linear interpolation). Instead, the code will transition between images (step function) at the interpolated timepoints.

***If you wish to morph between meshes using morphTarget parameter, you must include the target mesh information in the scenefile OBJECTS. Also, for a morph animation, mkTurk assumes that the start of the animation is the first object in OBJECTS (primary object) so the user can provide a single value as a target and the code will interpolate between the primary object mesh and the target mesh. 
For example, 
```javascript
 "OBJECTS": {
  "elias": {
   "meshpath": "mkturkfiles/scenebags/objectome3d/face/eliasapplefacepotatoheadnormalhires.glb",
   "objectdoc": "HeadEliasApplefacepotatohead",
   ...
   "visible": [1],
   "morphTarget": [["neptune"]]
  },
  "neptune": {
   "meshpath": "mkturkfiles/scenebags/objectome3d/face/neptuneapplefacepotatoheadnormalhires.glb",
   "objectdoc": "HeadNeptuneApplefacepotatohead",
   ...
   "visible": [1],
   "morphTarget": []
  }
 },
 "IMAGES": {
  "imagebag": "",
  "imageidx": []
 }
 ...
}
```
The mesh "elias" will morph into "neptune". 

Here are some demos. I have noted the corresponding scenefiles to the movies shown here. You can find the scenefiles in the _mkTurkfiles/scenebags/objectome3d/demo_ folder.
![](https://github.com/issalab/mkturk/blob/master/images/animation_lightingpos.gif)_(20200617_animation_lighting_elias.js)_

![](https://github.com/issalab/mkturk/blob/master/images/animation_objposition.gif)_(20200617_animation_position_elias.js)_

![](https://github.com/issalab/mkturk/blob/master/images/animation_objrotation.gif)_(20200617_animation_rotation_elias.js)_

![](https://github.com/issalab/mkturk/blob/master/images/animation_objtransparency.gif)_(20200617_animation_transparency_elias.js)_

![](https://github.com/issalab/mkturk/blob/master/images/animation_morph.gif)_(20200617_animation_morph_elias.js)_

You can also find the corresponding params files in the _mkTurkfiles/params/param_storage_ folder. You can change the Agent name and click _Make Active_ to inherit this param file to your own param file. 

## Part 3. Objectome-style Images
mkTurk has two canvases: (1) a regular canvas where it renders 2d images and (2) a webgl canvas where it renders 3d objects. The 2d canvas is behind the 3d canvas which is transparent otherwise the objects in the scene, so you can put natural images as the background to your 3d stimuli. You can populate the IMAGES and this information will be used to render 2d images in the regular canvas. I have created several different types of scenefiles in the demo folder. The scenefile name convention is _Date_typeofTask_set_numImages_object.js_, and _typeofTask_ contains letters that represent parameters that are changing in a scene. 

- v: object view (rotation)
- p: object position
- s: object size
- l: lighting
- b: background 

For example, _20200617_Var6vbsp_test_im100_camel.js_ is a scene created on 2020-06-17 and containing 100 images of the specific camel mesh with different views, background, size, and position. 

For this tutorial, I have created the following two-way tasks:

[1] basic-level progression for camel v wrench
- VSP: no background + view/size/position
- VBSP: background + view/size/position
- VBSPL: background + view/size/position/lighting

[2] subordinate level for elias v neptune (objectome-like variation)
- VSP: no background + view/size/position

<img src = "https://github.com/issalab/mkturk/blob/master/images/vsp_elias.png" width = "100">

- VBSP: background + view/size/position

<img src = "https://github.com/issalab/mkturk/blob/master/images/vbsp_elias.png" width = "100">

[3] subordinate level for elias v neptune (add lighting)
- VL: no background + view/lighting (*new)

<img src="https://github.com/issalab/mkturk/blob/master/images/vl_elias.png" width= "100">

- VSPL: no background + view/size/position/lighting

<img src = "https://github.com/issalab/mkturk/blob/master/images/vspl_elias.png" width = "100">

- VBSPL: background + view/size/position/lighting

<img src = "https://github.com/issalab/mkturk/blob/master/images/vbspl_elias.png" width = "100">

## Part 4. Saving out Images 
If you wish to save out your stimuli, in your param file (e.g. Youno_param.txt), change the value of Agent to **SaveImages** and when you run the task, you will see a Save Images button. When you click this button, a folder with the name of your scenefile plus param file will be created in the same directory as the scenefile. 

Since mkTurk renders 3d object and 2d image on separate canvases, you will see two image files per trial (or per frame if you are saving out an animation). The resolution of exported images is fixed as 96 dpi (using standard browser functions), so to get around the low resolution problem, mkTurk renders 3d stimuli on a bigger canvas (3.5x the regular canvas). But this also means that the resolution of the images might become different depending on the device, and the three.js might behave funky in a bigger screen. Currently, mkTurk runs well on pixel c environment so I would recommend saving images using this setting.

To download the folder from the google cloud, it's best to use gsutil tools. Please refer to [this page](https://cloud.google.com/storage/docs/gsutil_install) to install gsutil. In terminal, or command line, type _gsutil -m cp -r folderPath destinationPath_.
     
You can recreate the stimuli using your custom code or you can download the _ImageOverlay_ code from the google drive _~/issalab/presentations/20200625_LabPracticum_mkturk3d_Jeon_Kell/_
(https://drive.google.com/drive/folders/1kqLlHrrNBvXdcRL2AkrTpA6A-rgYS8x3?usp=sharing). You can find all of the objectome-style images mentioned in Part 3 and more in the google drive as well. 
