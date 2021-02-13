<details><summary><strong>English</strong></summary><div>


### ◆ "Propaties" Area > "Object Data" Tab > "Vertex Groups" Panel
---------------------------------------

<details open='True'><summary>Buttons' positions and sub menus (image)</summary>

![Buttons' positions](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/BASE_vertex_group_EG.png)

</details>

#### ◇ Functions on Panel
------------------------------------------

* ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_SortName.png) **Sort Vertex Groups by Name**<br>
    Sort vertex groups based on their names.<br>
    　<br>

* ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_BoneIcon.png) **Sort Vertex Groups by Bone-Hierarchy**<br>
    Sort vertex groups based on their referencing bones' hierarchy.<br>
    　<br>

* **Active Only**<br>
    Select vertices in the active group only.<br>
    　<br>

* **Add Mirrored**<br>
    For the active vertex group, add its copy with flipped weight and name.<br>
    　<br>

* **With Selected Vetices**<br>
    Create a new vertex group which selected vertices are assigned to.<br>
    　<br>
    　<br>


#### ◇ ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_ListSpecial.png) Functions in "List's Special Menu"
-----------------------------------------------------

* **Add Mirrored Vertex Group**<br>
    For the active vertex group, add its copy with flipped weight and name.<br>
    　<br>

* **Add Group with Left-Right-Flipped name**<br>
    For each vertex group with left-right suffixes, add an empty group with the flipped suffix.<br>
    　<br>

* **Select Top / Bottom**<br>
    Select the top / bottom vertex groups.<br>
    　<br>

* **Move to Top / Bottom**<br>
    Move the active vertex groups to top / bottom.<br>
    　<br>
    　<br>


#### ◇ ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_Cancel.png) Functions in "Remove Vertex/Groups" Menu
---------------------------------------

* <details><summary><strong>Remove Groups with Specific Name</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/SUB_remove_name_EG.png)
    </details>
    Remove all vertex groups that contain a designated text.<br>
    　<br>

* **Remove Empty Vertex Groups**<br>
    Remove vertex groups in which all vertices' assigned weights are zero.<br>
    　<br>

* **Remove Zero-Weight Vertices from All Groups**<br>
    Remove vertices which weights are zero from all vertex groups.<br>
    　<br>

* **Normalize All Vertex Groups**<br>
    Normalize all weights of all vertex groups.<br>
    　<br>

* <details><summary><strong>Remove Low-Weight Vertices</strong></summary>

    ![Sub Panel](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/SUB_remove_low_weight_EG.png)
    </details>
    Remove vertices which weights are below a limit from the active vertex group.<br>
    　<br>


</div></details>


<details open="True"><summary><strong>日本語</strong></summary><div>


### ◆ 「プロパティ」エリア > 「オブジェクトデータ」タブ > 「頂点グループ」パネル
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/BASE_vertex_group.png)

</details>


#### ◇ パネル上の機能
-----------------------------------------

* ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_SortName.png) **頂点グループをソート：名前**<br>
    名前を基準にして頂点グループを並べ替えます。<br>
    　<br>

* ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_BoneIcon.png) **頂点グループをソート：ボーンの階層**<br>
    ボーンの階層を基準にして頂点グループを並べ替えます。<br>
    　<br>

* **選択した頂点で作成**<br>
    選択している頂点が割り当てられた頂点グループを、新規に作成します。<br>
    　<br>

* **アクティブのみ**<br>
    アクティブな頂点グループの頂点のみが選択された状態にします。<br>
    　<br>

* **反転コピー追加**<br>
    アクティブな頂点グループについて、ウェイトおよび名前を反転したコピーを追加します。<br>
    　<br>
    　<br>


#### ◇ ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_ListSpecial.png)「リストのスペシャルメニュー」の機能
---------------------------------------------

* **頂点グループの反転したコピーを追加**<br>
    アクティブな頂点グループについて、ウェイトおよび名前を反転したコピーを追加します。<br>
    　<br>

* **左右を反転した名前のグループを追加**<br>
    左右を示す接尾辞を持つ各頂点グループについて、接尾辞を反転した名前の空の頂点グループを追加します。<br>
    　<br>

* **一番上 / 下を選択**<br>
    頂点グループの一番上 / 下の項目を選択します。<br>
    　<br>

* **一番上 / 下に移動**<br>
    アクティブな頂点グループを一番上 / 下へ移動させます。<br>
    　<br>
    　<br>



#### ◇ ![](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/icons/Icon_Cancel.png)「頂点/頂点グループ削除」メニューの機能
---------------------------------------

* <details><summary><strong>特定の名前の頂点グループを削除</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/SUB_remove_name.png)
    </details>
    指定した文字列が名前に含まれている頂点グループを全て削除します。<br>
    　<br>

* **空の頂点グループを削除**<br>
    グループ内の全ての頂点のウェイトが0である頂点グループを削除します。<br>
    　<br>

* **ウェイトがゼロの頂点を全グループから除去**<br>
    全ての頂点グループにおいて、ウェイトがゼロの頂点を除去します。<br>
    　<br>

* **全頂点グループを正規化**<br>
    全ての頂点グループのウェイトを正規化します。<br>
    　<br>

* <details><summary><strong>ウェイトが小さい頂点を除去</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/vertex_group/SUB_remove_low_weight.png)
    </details>
    アクティブな頂点グループにおいて、ウェイトが指定値より小さい頂点を除去します。<br>
    　<br>


</div></details>
