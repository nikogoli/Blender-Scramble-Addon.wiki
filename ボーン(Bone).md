<details><summary><strong>English</strong></summary><div>

### ◆"Properties" Area > "Bone Constraints" Tab
---------------------------------------

<details><summary>Buttons' positions (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_const_EG.png)

</details>

* **Quick child**<br>
    Add child constraint to the active bone setting the selected bone as parent.<br>
    (You need to select two bones)<br>
    　<br>

* **Set Chain Length of IK**<br>
    Set chain length of the active bone's IK so that the chain's end is the selected bone.<br>
    (You need to select two bones)<br>
    　<br>

* **Set Pole Target of IK**<br>
    Set the selected bone as Pole Target of the active bone's IK.<br>
    (You need to select two bones)<br>
    　<br>

* **Set Pole Angle of IK**<br>
    Set pole angle of the selected bone so that its location is equal to the rest position's one.<br>
    (You need to select bones that have IK constraints)<br>
    　<br>


### ◆"Properties" Area > "Bone" Tab
---------------------------------------
<details><summary>Buttons' positions (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_name_EG.png)

</details>

* **To Clipboard**<br>
    Copy the active bone's name to Clipboard.<br>
    (You need to hold something different at Clipboard)<br>
    　<br>

* **Flip Axis Suffix**<br>
    Flip the axis suffix of the active bone's name.<br>
    When the bone name had a number such as "Bone_L.001", the suffix can be flipped.<br>
    However, when the number doesn't use period such as "Bone_L_001", or there exist two or more number such as "Bone_L.001.001", the suffix cannot be flipped.<br>
    　<br>

* **Add Axis Suffix**<br>
    Adds an axis suffix to the active bone's name.<br>
    　<br>


### ◆"Properties" Area > "Bone" Tab > "Inverse Kinematics" Panel
---------------------------------------

<details><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_IK_EG.png)

</details>

* **Reverse min & max**<br>
    Choose axes and reverse their minimum and maximum angles for IK Limit.<br>
    (Maximum and minimum need to be different)<br>
    　<br>

* **Copy to other axes**<br>
    Choose an axis and copy its IK settings to other axes.<br>
    (IK settings need to be changed)<br>
    　<br>

* **Reset IK Settings**<br>
    Reset all of IK settings.<br>
    (IK settings need to be changed)<br>
    　<br>

* **Copy IK Setting to selected bones**<br>
    Copy active bone's IK settings to other selected bones.<br>
    (You need to select two or more bones)<br>
    　<br>


### ◆"Properties" Area > "Bone" Tab > "Relations" Panel
---------------------------------------

<details><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_relations_EG.png)

</details>

* **Copy Relations Settings**<br>
    Copy axtive bone's relations settings to other selected bones.<br>
    (You need to select two or more bones)<br>
    　<br>


### ◆"Properties" Area > "Bone" Tab > "Transform" Panel

---------------------------------------

<details><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_trans_EG.png)

</details>

* **Copy Bone Transform**<br>
    Copy active bone's location / rotation / scale to other selected bones.<br>
    (You need to select two or more bones)<br>
    　<br>

* **Copy Transform Locks Settings**<br>
    Copy active bone's lock of location / rotation / scale to other selected bones.<br>
    (You need to select two or more bones)<br>
    　<br>

### ◆"Properties" Area > "Armature" Tab > "Bone Groups" Panel

---------------------------------------

<details><summary>Buttons' positions (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/arma_group_EG.png)

</details>

* **Show bone in the bone group**<br>
    Show or hide the bones in the active Bone Group.<br>
    　<br>

* **Show only bone in the bones group**<br>
    Show only the bones in the active Bone Group and hide other bones, or hide only the bones' in the group and show others.<br>
    　<br>


</div></details>







<details open="True"><summary><strong>日本語</strong></summary><div>

### ◆「プロパティ」エリア > 「ボーンコンストレイント」タブ 
---------------------------------------

<details><summary>ボタンの位置(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_const.png)

</details>

* **クイック・チャイルド**<br>
    第二選択ボーンを親として、アクティブなボーンにチャイルドコンストレイントを追加します。<br>
    ※ボタン有効化条件：2つのボーンが選択されている<br>
    　<br>

* **IKのチェーンの長さを設定**<br>
    第二選択ボーンが終端になるように、アクティブなボーンのIKのチェーン数を設定します。<br>
    ※ボタン有効化条件：2つのボーンが選択されている<br>
    　<br>

* **IKのポールターゲットを設定**<br>
    第二選択ボーンをアクティブなボーンのIKのポールターゲットに設定します。<br>
    ※ボタン有効化条件：2つのボーンが選択されている<br>
    　<br>

* **IKのポール角度を設定**<br>
    選択したボーンの位置がレスト位置と同じになるように、IKのポール角度を設定します。<br>
    ポールターゲットの設定やポールターゲットの移動によってIKを設定したボーンの位置が変わった場合、この機能によってボーンを元の位置に戻すことができます。<br>
    ※ボタン有効化条件：選択されたボーンにIKが設定されている<br>
    　<br>


### ◆「プロパティ」エリア > 「ボーン」タブ
---------------------------------------

<details><summary>ボタンの位置(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_name.png)

</details>

* **クリップボードへ**<br>
    ボーン名をクリップボードにコピーします。<br>
    ※ボタン有効化条件：クリップボードの内容がボーン名と異なる<br>
    　<br>

* **接尾辞を反転**<br>
    アクティブなボーン名の最後尾の接尾辞を対象にして、その左右を反転します。<br>
    ボーン名に番号が付いている場合、"Bone_L.001"のような形式ならば接尾辞の反転は可能です。<br>
    ただし、"Bone_L_001"のようにピリオド区切りではない場合や、"Bone_L.001.001"のように2つ以上の番号がある場合は、接尾辞の反転はできません。<br>
    　<br>

* **接尾辞を追加**<br>
    アクティブなボーン名に左右を示す接尾辞を追加します。<br>
    　<br>


### ◆「プロパティ」エリア > 「ボーン」タブ > 「インバースキネマティクス (IK)」パネル
---------------------------------------

<details><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_IK.png)

</details>

* **最大/最小を反転**<br>
    軸を選び、その軸におけるIK制限の最小角と最大角を反転させます。<br>
    ※ボタン有効化条件：最大と最小が異なる<br>
    　<br>

* **他軸にコピー**<br>
    軸を選び、その軸のIK設定を他の軸にコピーします。<br>
    ※ボタン有効化条件：IK設定が初期状態ではない<br>
    　<br>

* **IK設定をリセット**<br>
    全てのIK設定を初期化します。<br>
    ※ボタン有効化条件：IK設定が初期状態ではない<br>
    　<br>

* **IK設定を他の選択ボーンにコピー**<br>
    アクティブなボーンのIK設定を、他の選択ボーンにコピーします。<br>
    ※ボタン有効化条件：2つ以上のボーンが選択されている<br>
    　<br>


### ◆「プロパティ」エリア > 「ボーン」タブ > 「関係」パネル
---------------------------------------

<details><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_relations.png)

</details>

* **関係設定をコピー**<br>
    アクティブなボーンの関係設定を、他の選択ボーンにコピーします。<br>
    ※ボタン有効化条件：2つ以上のボーンが選択されている<br>
    　<br>


### ◆「プロパティ」エリア > 「ボーン」タブ > 「トランスフォーム」パネル

---------------------------------------

<details><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/bone_trans.png)

</details>

* **ボーンの変形をコピー**<br>
    アクティブなボーンの位置・回転・スケールを、他の選択ボーンにコピーします。<br>
    ※ボタン有効化条件：2つ以上のボーンが選択されている<br>
    　<br>

* **トランスフォームのロック設定をコピー**<br>
    アクティブなボーンの位置・回転・スケールのロック設定を、他の選択ボーンにコピーします<br>
    ※ボタン有効化条件：2つ以上のボーンが選択されている<br>
    　<br>


### ◆「プロパティ」エリア > 「アーマチュアデータ」タブ > 「ボーングループ」パネル

---------------------------------------

<details><summary>ボタンの位置(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/arma_group.png)

</details>

* **このボーングループのボーンを表示**<br>
    アクティブなボーングループのボーンを表示、もしくは隠します。<br>
    　<br>

* **このボーングループのボーンのみ表示**<br>
    アクティブなボーングループのボーンのみを表示しそれ以外を隠す、もしくはアクティブなグループのボーンのみを隠しそれ以外を表示します。<br>
    　<br>

</div>
</details>
