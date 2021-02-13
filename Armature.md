
### ◆ "3D View" Area > "Edit" Mode with Armature > "Select" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/BASE_armature_select_EG.png)

</details>


#### Function in Menu
----------------------------------

* **Select Bones to Mouse**<br>
    Select bones which exist between selected bones and mouse position.<br>
    　<br>

* **Change Selection (Flipped-Name)**<br>
    Select bones which have left-right-flipped name of currently selected and deselect old one.<br>
    　<br>

* **Select Bones (Flipped-Name)**<br>
    Select bones which have left-right-flipped name of currently selected.<br>
    　<br>

* **Select Bone (Dot-Number)**<br>
    Select bones which names end with dot-number.<br>
    　<br>

* <details><summary><strong>Select Bones (One Side)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_side_EG.png)
    </details>
    Select bones on one side.<br>
    　<br>

* <details><summary><strong>Select Bones (All Children)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_child_EG.png)
    </details>
    Select all children of selected bones.<br>
    　<br>

* <details><summary><strong>Select Bones (All Parent)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_parent_EG.png)
    </details>
    Select all parents of selected bones.<br>
    　<br>

* <details><summary><strong>Select Bones (All Parent & Children)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_both_EG.png)
    </details>
    Select all parents and children of selected bones.<br>
    　<br>

* **Select Bones (Between Two)**<br>
    Select bones which exist between two selected bones.<br>
    　<br>


### ◆ "3D View" Area > "Edit" Mode with Armature > "Armature" Menu
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/BASE_armature_armature_EG.png)

</details>

* **Delete Bone (without confirming)**<br>
    Remove all selected bones without displaying the confirmation message.<br>
    　<br>


### ◆ "3D View" Area > "Edit" Mode with Armature > Context Menu (W key)
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/BASE_armature_special_EG.png)

</details>

* <details><summary><strong>Extend Bone</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_extend_EG.png)
    </details>
    Stretch new bone in the direction of selected bone.<br>
    　<br>

* <details><summary><strong>Add Suffix + Symmetrize</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_add_name_EG.png)
    </details>
    Add left-right suffix to selected bones' names, and make their copies at the symmetric positions.<br>
    When "Copy 'Connected'" option is enabled, partly symmetrizing directly connected bones will cause copied root bone's undesired positioning.<br>
    　<br>

* <details><summary><strong>Manipulate Symmetric Bones' Names</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_symmetric_EG.png)
    </details>
    Change names of selected bones and its opposite side ones in a specific way.<br>
    　<br>

* **Copy Bone Name to Clipboard**<br>
    Copy the active bone's name to Clipboard.<br>
    　<br>

* <details><summary><strong>Rename Bones by Regular Expression</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_rename_regular_EG.png)
    </details>
    Replace selected bones' names by using regular expression.<br>
    　<br>


### ◆ "3D View" Area > "Edit" Mode with Armature  > "Toggle Bone Options" Menu (Shift + W key)
---------------------------------------

<details open="True"><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/BASE_armature_bone_option_EG.png)

</details>

* <details><summary><strong>Rename Selected Bones</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_rename_EG.png)
    </details>
    Change selected bones' names together.<br>
    　<br>

* <details><summary><strong>Set Selected Bones' Roll</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_set_roll_EG.png)
    </details>
    Change selected bones' roll together.<br>
    　<br>

* <details><summary><strong>Set 'Bendy Bones' of selected Bones</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_armature/SUB_set_bendy_EG.png)
    </details>
    Change selected bones' Bendy Bones together.<br>
    This function can execute in both Edit and Pose Mode, but different properties of same bone are changed (Edit-bone's bendy / Pose-bone's bendy).<br>
    　<br>

