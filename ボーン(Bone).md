<details　open="True"><summary>日本語</summary><div>

### 「プロパティ」エリア > 「ボーンコンストレイント」タブ 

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

* **IKのポールターゲットを設定 (Set Pole Target of IK)**<br>
    第二選択ボーンをアクティブなボーンのIKのポールターゲットに設定します。<br>
    ※ボタン有効化条件：2つのボーンが選択されている<br>
    　<br>

* **IKのポール角度を設定 (Set Paul Angle of IK)**<br>
    選択したボーンの位置がレスト位置と同じになるように、IKのポール角度を設定します。<br>
    ポールターゲットの設定やポールターゲットの移動によってIKを設定したボーンの位置が変わった場合、この機能によってボーンを元の位置に戻すことができます。<br>
    ※ボタン有効化条件：選択されたボーンにIKが設定されている<br>
    　<br>


### 「プロパティ」エリア > 「ボーン」タブ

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
    ただし、"Bone_L_001"のようにカンマ区切りではない場合や、"Bone_L.001.001"のように2つ以上の番号がある場合は、接尾辞の反転はできません。<br>
    　<br>

* **接尾辞を追加**<br>
    アクティブなボーン名に左右を示す接尾辞を追加します。<br>
    　<br>

### 「プロパティ」エリア > 「ボーン」タブ > 「インバースキネマティクス (IK)」パネル
* **―("Properties" Area > "Bone" Tab > "Inverse Kinematics" Panel)**
    * **このIK設定をコピー**
    * **―(Copy IK Setting)**
        * アクティブなボーンのIK設定を、他の選択ボーンにコピーします
        * ―(Copies of other selected bone IK settings Active)
    * **最小/最大角を反転**
    * **―(Invert Minimum/maximum Angle)**
        * このボーンのIK設定の最小角と最大角を反転させます
        * ―(Reverses minimum and maximum angle of IK setup this bone)
    * **軸設定を他の軸にコピー**
    * **―(Copy axis-setting to other axis)**
        * 1つの軸の設定を、他の軸にコピーします
        * ―(Copy settings other axis from one axis)
    * **IK設定をリセット**
    * **―(Reset IK Settings)**
        * このボーンのIK設定を初期化します
        * ―(Reset this bone IK settings)

* **「プロパティ」エリア > 「ボーン」タブ > 「関係」パネル**
* **―("Properties" Area > "Bone" Tab > "Relations" Panel)**
    * **関係設定をコピー**
    * **―(Copy Relations Settings)**
        * アクティブなボーンの関係設定を、他の選択ボーンにコピーします
        * ―(Copies of other selected bone affinity of active bone)

* **「プロパティ」エリア > 「ボーン」タブ > 「トランスフォーム」パネル**
* **―("Properties" Area > "Bone" Tab > "Transform" Panel)**
    * **ボーンの変形をコピー**
    * **―(Copy Bone Transform)**
        * アクティブなボーンの変形情報を、他の選択ボーンにコピーします
        * ―(Copy selected bones of other active bone deformation information)

* **「プロパティ」エリア > 「ボーン」タブ > 「トランスフォームのロック」パネル**
* **―("Properties" Area > "Bone" Tab > "Transform Locks" Panel)**
    * **トランスフォームのロック設定をコピー**
    * **―(Copy Transform Locks Settings)**
        * アクティブなボーンのトランスフォームのロック設定を、他の選択ボーンにコピーします
        * ―(Copies of other selected bone lock setting active bone transform)

* **「プロパティ」エリア > 「アーマチュアデータ」タブ > 「ボーングループ」パネル**
* **―("Properties" Area > "Armature" Tab > "Bone Groups" Panel)**
    * **このボーングループのボーンのみ表示**
    * **―(Show only bone in this bones group)**
        * アクティブなボーングループのみを表示し、その他のボーンを隠します
        * ―(Group active on bones and bones of other hide)
    * **このボーングループのボーンを表示**
    * **―(Show bone in bone group)**
        * アクティブなボーングループを表示、もしくは隠します
        * ―(Active bone group show or hide)
</div>
</details>
