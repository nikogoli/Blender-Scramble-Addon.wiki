
### ◆ "3D View" Area > "Pose" Mode > "Pose" Menu > "Constraints" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_const_EG.png)

</details>

* <details><summary><strong>Convert IK Rotation Limit to Constraint</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_ik_to_const_EG.png)
    </details>
    Add to selected bones limit rotation constraints which limits are same as their IK settings.<br>
    　<br>

* <details><summary><strong>Convert Limit Rotation Constraint to IK Limit</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_const_to_ik_EG.png)
    </details>
    Set selected bones' IK limit rotation settings based on their limit rotation constraints.<br>
    　<br>


### ◆ "3D View" Area > "Pose" Mode > "Pose" Menu > "Show/Hide" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_show_EG.png)

</details>

* **Restrict Selecting (Selected)**<br>
    Make selected bones unselectable.<br>
    　<br>

* <details><summary><strong>Restrict Selecting (Non-Selected)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_restrict_EG.png)
    </details>
    Make unselected bones unselectable.<br>
    　<br>

* **Allow Selecting (All)**<br>
    Make all bones selectable.<br>
    　<br>


### ◆ "3D View" Area > "Pose" Mode > "Select" Menu
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_select_EG.png)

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

* **Similar**<br>
    Same as "Similar" Menu in Edit mode.<br>
    　<br>
    　<br>


#### Functions in "Grouped (Extra)" Menu
-------------------------------

* <details><summary><strong>Select Bones (Sharing Name)</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_name_EG.png)
    </details>
    Select bones which names are same as active bone except dot-number and left-right suffix.<br>
    　<br>

* **Select Bones (Flipped-Name)**<br>
    Select bones which have left-right-flipped name of currently selected.<br>
    　<br>

* **Select Bones (Constraint)**<br>
    Select bones which have same constraints as active bone.<br>
    　<br>

* **Select Bones (All Constraint)**<br>
    Select bones all of which constraints are same as active bone.<br>
    　<br>


### ◆ "3D View" Area > "Pose" Mode > Context Menu (W Key)
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_special_EG.png)

</details>

#### Function in Menu
------------------------------

* **Copy Constraints to Flipped-Name Bones**<br>
    Copy selected bones' constraints to bones which have left-right-flipped name.<br>
    　<br>

* **Switch Position**<br>
    Switch pose / rest position of armature.<br>
    　<br>
    　<br>

#### Functions in "Advanced Manipulation" Menu
---------------------------------

* <details><summary><strong>Place Bones along Grease Pencil</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_pose_grease_EG.png)
    </details>
    Place selected bones along designated grease pencil or annotation.<br>
    　<br>

* <details><summary><strong>Create Chain-like Rigid Body Objects</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_rigid_EG.png)
    </details>
    Create chain-like rigid body objects from selected bones, and make these bones follow the objects.<br>
    　<br>

* <details><summary><strong>Create Custom Shape</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_custom_EG.png)
    </details>
    Creates custom shapes of selected bones.<br>
    　<br>

* <details><summary><strong>Set Slow Parent</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_slow_parent_EG.png)
    </details>
    Set slow parent to selected bone.<br>
    　<br>

* <details><summary><strong>Convert Current Rotation to Limit</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_convert_limit_EG.png)
    </details>
    Create limit rotation constraint or set IK's rotation limit based on selected bones' current rotation.<br>
    　<br>

* **Create Mesh for Weight Cop**<br>
    Creates mesh to use with copy of selected bone weight.<br>
    　<br>
    　<br>


#### Functions in "Change Bone Name" Menu
------------------------------

* **Remove Dot-Number from Names**<br>
    Try to remove right-most dot-number from select bones' names.<br>
    　<br>

* <details><summary><strong>Rename Bones by Regular Expression</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_rename_regular_EG.png)
    </details>
    Replace selected bones' names by using regular expression".<br>
    　<br>

* <details><summary><strong>Change Suffix</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_change_suffix_EG.png)
    </details>
    Change selected bones suffixes to designated ones.<br>
    　<br>

* **Copy Bone name to Clipboard**<br>
    Copy the active bone's name to Clipboard.<br>
    　<br>

