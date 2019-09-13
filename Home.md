Install experimental urho3d-renderer for linux/windows:

* Download [the pack](https://github.com/dertom95/Urho3D-Blender/releases/download/custom-renderer-preview/urho3d-blender.zip) with all dependencies and binaries and unzip it to location you can remember (let's call it unzip-location)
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
