# Install and use experimental urho3d-renderer for linux/windows:

first some words:
  * I want to explicitly underline that all of this is still very experimental. There are tons of things I already want to change, some things might not work or not as expected and I have a lot of ideas I still want to do with this.
  * There was no real focus on usability
  * always make sure only one runtime is running at once
  * See this only as a sneak peak,...although it seems to start getting useful 

Ok, let's get started ( [Getting Started Video](https://www.youtube.com/watch?v=vyP0dXvh9Aw) )  : 
* Download [the latest release](https://github.com/dertom95/Urho3D-Blender/releases) with all dependencies and binaries and unzip it to location you can remember (let's call it unzip-location)
* install pyzmq in blender's python:
  * usually this is found at: [blender]/2.80/python/bin
  * we now need to install pip (python packagemanager) and install pyzmq with it
  * I created a script to simply this and that looks like this: 
    ```
       ./python3.7m -m ensurepip 
       ./python3.7m -m pip install --upgrade pip
       ./python3.7m -m pip install pyzmq
    ```
  * copy from the unzip-location install_pip_and_zmq.sh(linux) or .bat(win)
  * edit the script to fit the executable name if it doesn't match already
  * execute the script. afterwards pip and pyzmq should be installed

* start blender and install the plugins:
  * edit->preferences->Add-ons
  * Install... -> from Unzip-Location in this order:
    * addon_blender_connect.zip : this is an addon I wrote to connect to blender via zeromq
    * addon_jsonnodetree.zip    : this is an addon I wrote to be able to create nodetrees in blender by loading json-files
    * Urho3D-Blender.zip        : this is a fork of reattiva's blender-exporter with additional features like custom-renderer

* setup the exporter in the blender's rendertab:
  * check 'Use Urho3d runtime':
    * runtime: select UrhoSceneLoader-executable [unzip-folder]/runtime-... (make sure to use absolute path)
    * additional resource-dir: the folder in which you are going to export your scene
    * path: a filename where urho3d-runtime should export its json-file in which materials,textures and models are exported to be used from within blender. (e.g. [export-dir]/urho3d-components.json )
  * caution: starting the runtime now will crash it because there is no scene to load (see experimentail WIP)

  * set the output-path that you already used in the 'additional resource-dir'
  * check 'Use sub folders' and clcik the magnifier-icon on the right side to pop up the folders. If those are empty, hit the Reset-Path-Icon left from the magnifier-icon
  * scroll down and check 'Export Urho Prefabs':
    * Check 'Scene Prefab'
  * export the scene by hitting the 'Export'-Button
  * start the runtime
  * the exporter is setup

* using the urho3d-renderer:
  * In blender's Render-Panel on the very top switch to 'Urho3D'.
  * On the 3D-Viewport on the top-right at the viewport-shading-icons show the third or fourth one
    * This will enable viewport rendering of the **last exported scene**
    * That means changes are only applied on export. (One option for a quite ok workflow is to use the 'Export Data on Save'-Checkbox. At least as long as the export doesn't take to long)
    * **IMPORTANT**: If you need to **restart the runtime**:
      * before using the render view again: change the renderengine to something != urho3d and back
      * or change the viewport-shading to solid or wired and back
      * otherwise the runtime will crash atm

* Materials:
  * Split the screen
  * Change the type of one to 'Tree urho3dmaterial'
    * If that is not present choose the 'Compositor', use 'JSON-Nodes'-Tab on the right panel and hit 'load json'. If that doesn't work, check the upper path (which is the one, where the runtime should have save the json-file). 
  * Hit 'new' to create a new nodetree
  * give it a name and hit the fake-user-icon right be side to prevent blender from delete the nodetree if it wasn't referenced on the next load(or save?)
  * On the canvas:
    * SHIFT+A -> Material -> Material
    * SHIFT+A -> Material -> Technique
      * select a technique. ( those are all techniques that were in the sceneloaders resourcepath when it was started. If you want a new technique to be available you have to restart the runtime) e.g. Techniques/Diff.xml (if you want you can connect the technique to the node, but I doesn't have any effect atm)
    * SHIFT+A -> Material -> Texture
      * click the preview-pane and see the available textures(*.jpg,*.png,*.dds are detected). (Those are all textures that where available at startup of the runtime. Textures need to be in a folder named 'Textures')
      * There is a hot reload mechanism for textures. For this to work in your export-path:
        * create a folder named 'Textures'
        * Restart the runtime. From now on all textures you add and remove **should**(!!) be available directly
  * assign the material
    * select the 'misc'-tab on the nodetree-view 
    * select the object that should get the material
    * In the Material Nodetree's view create a new slot by hitting 'NEW' and select your material-nodetree
      * If going to edit-mode you can apply multiple materials to the mesh by selecting the slot and the pressing assign
