
### ◆ Topbar> "File" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_file_EG.png)
</details>

#### Functions in Menu
----------------------------

* **Open Last Used File**<br>
    Open the file at the top of 'Open Recent'.<br>
    　<br>

* **Load Last AutoSave**<br>
    Open the LAST 'automatically saved file' to restore it.<br>
    　<br>

* **Save Without Confirm**<br>
    Save file without displaying the confirmation message.<br>
    　<br>

* **Restart**<br>
    Restart Blender.<br>
    　<br>
    　<br>


#### Functions in "Manipulate Data Together" Menu
------------------------------------

* <details><summary><strong>Rename all of specific Data (use cautiously)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_rename_together_EG.png)
    </details>
    Rename all of the designated type's data.<br>
    　<br>

* **Match All Texture Names to Image File Names**<br>
    Change all textures' names to their linked image files' names.<br>
    Names of textures that have no links are not changed.<br>
    　<br>

* **Match ALL Image Names to File Names**<br>
    Change all images' names to their linked files' names.<br>
    Names of images that have no links are not changed.<br>
    　<br>

* <details><summary><strong></strong>Match All Physics' Start/End to Rendering's ones</summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_physics_EG.png)
    </details>
    Change all physics' start / end frames to the rendering's start / end frames.<br>
    　<br>
    　<br>


#### Functions in "Manipulate Objects Together" Menu
---------------------------------

* <details><summary><strong>Set 'All Edges' Property Together</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_edge_EG.png)
    </details>
    Set 'All Edges' property of all objects.<br>
    　<br>

* <details><summary><strong>Set Display Method in Viewport Together</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_view_EG.png)
    </details>
    Set display method in viewport together for all of the designated type's objects.<br>
    　<br>

* **Match All Data Names to Objects' Names**<br>
    Change all objects' linked data names to their objects' names.<br>
    　<br>
    　<br>


#### Functions in "Manipulate Material Together" Menu
-------------------------------------------

* <details><summary><strong>Copy FreeStyle Line Color to All Other Materials</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_copy_linecolor_EG.png)
    </details>
    Copy the active material's FreeStyle line color to all other materials.<br>
    You can also copy it to only selected objects' material.<br>
    　<br>

* <details><summary><strong>Match All FreeStyle Line Colors to Diffuse Colors</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_match_linecolor_EG.png)
    </details>
    Change all materials' FreeStyle line colors to their diffuse colors in viewport.<br>
    You can also apply to only selected objects' material.<br>
    <strong>CAUTION</strong>: "diffuse color" is a color defined at 'Viewport Display' panel in Material Tab, NOT "material color".<br>
    　<br>

* <details><summary><strong>Set All Materials' Diffuse Colors</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_color_EG.png)
    </details>
    Set all materials' diffuse colors in viewport.<br>
    <strong>CAUTION</strong>: "diffuse color" is a color defined at 'Viewport Display' panel in Material Tab, NOT "material color".<br>
    　<br>


### ◆ Topbar > "File" Menu > "External Data" Menu
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_external_EG.png)

</details>

* **Reload All Images**<br>
    Reload all images from their linked files.<br>
    　<br>

* **Save All Image Files in 'textures' Folder**<br>
    Create 'textures' folder at the directory where the blend file exists, or Select the folder if it already exists, and then, copy all the image files used as images in it.<br>
    　<br>

* **Isolate Unused Image Files in 'textures' Folder**<br>
    Crate 'backup' folder in the existed 'textures' folder, and move image files that exist in the 'textures' folder but are not used into the 'backup' folder.<br>
    　<br>

* **Display List of 'Open Recent' as Text**<br>
    Display the list of recently-opened files in Blender's text editor.<br>
    　<br>

* **Display List of 'Bookmarks' as Text**<br>
    Display the list of bookmarked files at file browser in Blender's text editor.<br>
    　<br>



### ◆ Topbar > "Render" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_render_EG.png)

</details>

* <details><summary><strong>Set Rendering Image's Size (%)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_size_EG.png)
    </details>
    Set rendering's size as a percentage of the resolution settings.<br>
    　<br>

* <details><summary><strong>Set Render Slot</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_slots_EG.png)
    </details>
    Change the render slot.<br>
    　<br>

* <details><summary><strong>Set File Format</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_format_EG.png)
    </details>
    Change file format of the rendering's result.<br>
    　<br>

* <details><summary><strong>Change Number of Threads</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_thread_EG.png)
    </details>
    Toggles thread number of CPUS used to render.<br>
    (Enabled only when render engine is 'Cycles')<br>
    　<br>

* <details><summary><strong>Set Subsurfs' Subdivisions when Rendering</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_subsurf_EG.png)
    </details>
    Set "numbers of subdivisions when rendering" of all subdivision surface modifiers together.<br>
    　<br>

* <details><summary><strong>Change 'Simplify' Settings</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_simplify_EG.png)
    </details>
    Change render's 'simplify' settings.<br>
    　<br>
    　<br>

#### Function in "Set Subsurfs' Subdivisions when Rendering" Menu
----------------------------

* <details><summary><strong>Set Subdivisions Based on Number in Viewport</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_subsurf_EG.png)
    </details>
    Set "number of subdivisions when rendering" of all subdivision surface modifiers based on "number in viewport".<br>
    　<br>




### ◆ Topbar > "Window" Menu
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_window_EG.png)

</details>

* **Switch UI Language (English/Japanese)**<br>
    Switch interface language between English and Japanese.<br>
    　<br>

* **Pie menu : Editor Type**<br>
    Switch editor types of the area.<br>
    This function cannot use in Topbar, so please use this by assigning shortcut.<br>
    　<br>



### ◆ Topbar > "Help" Menu
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_help_EG.png)

</details>

* **Toggle Display of 'On/Off Additional Items'**<br>
    Show or hide 'turn on/off additional items' buttons displayed at end of menus added by the add-on.<br>
    　<br>

* **Update Blender-Scramble-Addon**<br>
    Download 'Blender-Scramble-Addon' and update to it.<br>
    　<br>
