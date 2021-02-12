<details><summary><strong>English</strong></summary><div>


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

* <details><summary><strong>Create Mesh for Weight Copy</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_name_EG.png)
    </details>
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


</div></details>



<details open="True"><summary><strong>日本語</strong></summary><div>


### ◆ 「3Dビュー」エリア > 「ポーズ」モード > 「ポーズ」メニュー > 「コンストレイント」メニュー
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_const.png)

</details>

* <details><summary><strong>IKの回転制限をコンストレイントに変換</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_ik_to_const.png)
    </details>
    選択されたボーンのIKの回転制限設定を、回転制限コンストレイントとして設定します。<br>
    　<br>


* <details><summary><strong>回転制限コンストレイントをIKの回転制限に変換</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_const_to_ik.png)
    </details>
    選択されたボーンの回転制限コンストレイントを、IKの回転制限設定として設定します。<br>
    　<br>


### ◆ 「3Dビュー」エリア > 「ポーズ」モード > 「ポーズ」メニュー > 「表示/隠す」メニュー
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_show.png)

</details>

* **選択を制限 (選択)**<br>
    選択されたボーンを選択不可能に変更します。<br>
    　<br>

* <details><summary><strong>選択を制限 (非選択)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_restrict.png)
    </details>
    選択されていないボーンを選択不可能に変更します。<br>
    　<br>

* **選択を許可 (全て)**<br>
    全てのボーンを選択可能に変更します。<br>
    　<br>


### ◆ 「3Dビュー」エリア > 「ポーズ」モード > 「選択」メニュー
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_select.png)

</details>

#### メニュー内の機能
---------------------------

* **マウス位置までのボーンを選択**<br>
    選択されたボーンからマウス位置までのボーンを選択します。<br>
    　<br>

* **選択を変更 (対称な名前)**<br>
    選択されたボーンに対し、その左右が反転した名前のボーンを選択し、もとのボーンの選択を解除します。<br>
    　<br>

* **ボーンを選択 (対称な名前)**<br>
    選択されたボーンに対し、その左右が反転した名前のボーンを選択します。<br>
    　<br>

* **ボーンを選択 (ドット付き番号)**<br>
    名前の末尾がドット付き番号のボーンを選択します。<br>
    　<br>

* <details><summary><strong>ボーンを選択 (片側)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_side.png)
    </details>
    片側のボーンを選択します"。<br>
    　<br>

* <details><summary><strong>ボーンを選択 (全ての子)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_child.png)
    </details>
    選択されたボーンの全ての子ボーンを選択します。<br>
    　<br>

* <details><summary><strong>ボーンを選択 (全ての親)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_parent.png)
    </details>
    選択されたボーンの全ての親ボーンを選択します。<br>
    　<br>

* <details><summary><strong>ボーンを選択 (全ての親 & 子)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_both.png)
    </details>
    選択されたボーンの全ての親と子ボーンを選択します。<br>
    　<br>

* **ボーンを選択 (2つの間)**<br>
    選択されたボーンからもう1つの選択ボーンまでの間にあるボーンを選択します。<br>
    　<br>
    　<br>

#### 「グループで選択(拡張)」メニュー内の機能
-------------------------

* <details><summary><strong>ボーンを選択 (名前が共通)</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_select_name.png)
    </details>
    アクティブなボーンに対し、名前のドット付き番号や左右の接尾辞以外の部分が同じボーンを選択します。<br>
    　<br>

* **ボーンを選択 (対称な名前)**<br>
    選択されたボーンに対し、その左右が反転した名前のボーンを選択します。<br>
    　<br>

* **ボーンを選択 (コンストレイント)**<br>
    アクティブなボーンと同じコンストレイントを持つボーンを選択します。<br>
    　<br>

* **ボーンを選択 (全てのコンストレイント)**<br>
    アクティブなボーンとコンストレイントが全て同じボーンを選択します。<br>
    　<br>


### ◆ 「3Dビュー」エリア > 「ポーズ」モード > コンテクストメニュー (Wキー)
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/BASE_pose_special.png)

</details>

#### メニュー内の機能
----------------------

* **対称なボーンにコンストレイントをコピー**<br>
    選択されたボーンのコンストレイントを、左右が反転した名前のボーンにコピーします。<br>
    　<br>

* **位置切り替え**<br>
    アーマチュアのポーズ位置/レスト位置を切り替えます。<br>
    　<br>
    　<br>

#### 「特別な処理」メニュー内の機能
-------------------------------

* <details><summary><strong>グリースペンシルに沿ってボーンを配置</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_pose_grease.png)
    </details>
    選択されたボーンを指定したグリースペンシルやアノテーションに沿って配置します。<br>
    　<br>


* <details><summary><strong>鎖状のリジッドボディオブジェクトを作成</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_rigid.png)
    </details>
    選択されたボーンから鎖状のリジッドボディオブジェクトを作成し、ボーンをそれらに追随させます。<br>
    　<br>


* <details><summary><strong>カスタムシェイプを作成</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_custom.png)
    </details>
    選択ボーンのカスタムシェイプを作成します。<br>
    　<br>

* <details><summary><strong>スローペアレントを設定</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_slow_parent.png)
    </details>
    選択されたボーンにスローペアレントを設定します。<br>
    　<br>

* <details><summary><strong>現在の回転を制限に変換</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_convert_limit.png)
    </details>
    現在のボーンの回転に基づいて、回転制限コンストレイントやIKの回転制限を設定します。<br>
    　<br>

* **ウェイトコピー用メッシュを作成**<br>
    選択中のボーンのウェイトコピーで使用するメッシュを作成します。<br>
    　<br>
    　<br>

#### 「ボーン名を変更」メニュー内の機能
---------------------------------

* **名前からドット付き数字を削除**<br>
    選択されたボーンの名前に対し、末尾のドット付き数字の除去を試みます。<br>
    　<br>

* <details><summary><strong>ボーン名を正規表現で置換</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_rename_regular.png)
    </details>
    選択されたボーンの名前を、正規表現を使って置換します。<br>
    　<br>

* <details><summary><strong>接尾辞を変更</strong></summary>

    ![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/3d_pose/SUB_change_suffix.png)
    </details>
    選択されたボーン名の接尾辞を指定した形式に変換します。<br>
    　<br>

* **日本語の接尾辞に変更**<br>
    「.R/L」と「\_R/L」を「左/右」に変換します。<br>
    　<br>

* **ボーン名をクリップボードにコピー**<br>
   アクティブなボーン名をクリップボードにコピーします。<br>
    　<br>


</div></details>