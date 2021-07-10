Welcome to the manual for BtoA, the unofficial Blender add-on for Arnold.

# Requirements
* Blender 2.83 LTS or later
* Arnold SDK 6.0.4.0 or later

# Installation instructions
1. Download and unzip the Arnold SDK to a folder on your hard drive. Although there is no hard rule for where to put it, we recommend the following directories for consistency, depending on your OS:

    **Windows:** `C:\Program Files\Autodesk\Arnold-6.*.*.*-windows\`

    **macOS:** `/Applications/Autodesk/Arnold-6.*.*.*-darwin/`

    **Linux:** `/opt/Arnold-6.*.*.*-linux/`

2. Optionally, add an environment variable called `ARNOLD_ROOT` that points to the root directory of the Arnold SDK. If this variable is set, BtoA will find your Arnold installation automatically. If not, you will be given the option to set the root folder in the add-on preferences after install. Here's an example of what a `.bash_profile` might look like.

    ```
    # On macOS
    ARNOLD_ROOT=/Applications/Autodesk/Arnold-6.0.4.0-darwin
    export ARNOLD_ROOT

    # On Linux
    ARNOLD_ROOT=/opt/Arnold-6.0.4.0-linux
    export ARNOLD_ROOT
    ```

4. Download BtoA as a zip file and install in Blender through `Preferences > Add-ons > Install`. Don't forget to set your Arnold root folder here if you skipped step 3 above.

5. Enable BtoA and start rendering!

# Disclaimer
BtoA is not endorsed or supported by Autodesk or Arnold. For bug reports, please open a new issue on the BtoA GitHub page - _do not_ open issues for support questions. We're a small team at Luna Digital, but if you have any technical questions you can either refer to this manual or email us at support@lunadigital.tv. 