Welcome to the manual for BtoA, the unofficial Blender add-on for Arnold.

# Requirements
* Blender 2.83 LTS or later
* Arnold SDK 6.0.4.0 or later

# Installation instructions
1. Download and unzip the Arnold SDK to a folder on your hard drive. Although there is no hard rule for where to put it, we recommend the following directories for consistency, depending on your OS:

    **Windows:** `C:\Program Files\Autodesk\Arnold-6.*.*.*-windows\`

    **macOS:** `/Applications/Autodesk/Arnold-6.*.*.*-darwin/`

    **Linux:** `/opt/Arnold-6.*.*.*-linux/`

2. Add Arnold's `bin` folder to the `LD_LIBRARY_PATH` environment variable. On Windows, you can edit the environment variables for your entire system or just your username, depending on your preference. On macOS and Linux, either create or edit the `.bash_profile` (that dot is important!) in your home directory and add the following lines.

    ```
    # On macOS
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/Applications/Autodesk/Arnold-6.0.4.0-darwin/bin

    # On Linux
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/Arnold-6.0.4.0-linux/bin
    ```

3. Optionally, add an environment variable called `ARNOLD_ROOT` that points to the root directory of the Arnold SDK. If this variable is set, BtoA will find your Arnold installation automatically. If not, you will be given the option to set the root folder in the add-on preferences after install. Here's an example of what a complete `.bash_profile` might look like.

    ```
    # On macOS
    ARNOLD_ROOT=/Applications/Autodesk/Arnold-6.0.4.0-darwin
    LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ARNOLD_ROOT/bin

    export ARNOLD_ROOT
    export LD_LIBRARY_PATH

    # On Linux
    ARNOLD_ROOT=/opt/Arnold-6.0.4.0-linux
    LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ARNOLD_ROOT/bin

    export ARNOLD_ROOT
    export LD_LIBRARY_PATH
    ```

4. Download BtoA as a zip file and install in Blender through `Preferences > Add-ons > Install`. Don't forget to set your Arnold root folder here if you skipped step 3 above.

5. Enable BtoA and start rendering!

# Dislaimer
BtoA is not endorsed or supported by Autodesk or Arnold. For bug reports, please open a new issue on the BtoA GitHub page - _do not_ open issues for support questions. We're a small team at Luna Digital, but if you have any technical questions you can either refer to this manual or email us at support@lunadigital.tv. 