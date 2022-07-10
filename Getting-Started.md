Welcome to the manual for BtoA, the unofficial Blender add-on for Arnold.

# Requirements
* Blender 2.83 LTS or later
* Arnold SDK 7.1.2.0 or later

# Installation instructions
1. [Download](https://arnoldrenderer.com/download/#arnold-sdk) and unzip the latest Arnold SDK to a folder on your hard drive. Although there is no hard rule for where to put it, we recommend the following directories for consistency, depending on your OS:

    **Windows:** `C:\Program Files\Autodesk\Arnold-7.1.2.0-windows\`

    **macOS:** `/Applications/Autodesk/Arnold-7.1.2.0-darwin/`

    **Linux:** `/opt/Arnold-7.1.2.0-linux/`

2. Optionally, add an environment variable called `ARNOLD_ROOT` that points to the root directory of the Arnold SDK. If this variable is set, BtoA will find your Arnold installation automatically. If not, you will be given the option to set the root folder in the add-on preferences after install.

    On Windows, you can add a new system environment variable to your system settings. On macOS and Linux, you need to edit or create a `.bash_profile` file in your home directory.

    ```
    # On macOS
    ARNOLD_ROOT=/Applications/Autodesk/Arnold-7.1.2.0-darwin
    export ARNOLD_ROOT

    # On Linux
    ARNOLD_ROOT=/opt/Arnold-7.1.2.0-linux
    export ARNOLD_ROOT
    ```
3. If you're on Linux, you also need to add the path to Arnold's `bin` folder to the `LD_LIBRARY_PATH` variable in `.bash_profile`.

    ```
    LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/Arnold-7.1.2.0-linux/bin
    ```

4. [Download BtoA](https://github.com/lunadigital/btoa/releases) as a zip file and install in Blender through `Preferences > Add-ons > Install`. Don't forget to set your Arnold root folder here if you skipped step 2 above.

5. Enable BtoA and start rendering!

# Keep in mind
Arnold for Blender (BtoA) is a community-driven project and is not supported by Autodesk or Arnold. For bug reports, please open a new issue on the BtoA GitHub page - _do not_ open issues for support questions.