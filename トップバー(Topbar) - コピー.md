<details><summary><strong>English</strong></summary><div>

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

</div></details>


<details open="True"><summary><strong>日本語</strong></summary><div>


### ◆ トップバー> 「ファイル」メニュー
---------------------------------------

<details open='True'><summary>ボタンの位置(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_file.png)
</details>

#### メニュー内の機能
-----------------------------

* **最後に使ったファイルを開く**<br>
    「最近使用したファイル」の一番上のファイルを開きます。<br>
    　<br>

* **最新の自動保存の読み込み**<br>
    復元するために最新の「自動的に保存したファイル」を開きます。<br>
    　<br>

* **確認せずに上書き保存**<br>
    確認メッセージを表示せずに上書き保存します。<br>
    　<br>

* **再起動**<br>
    Blenderを再起動します。<br>
    　<br>
    　<br>


#### 「データをまとめて処理」メニュー内の機能
--------------------------

* <details><summary><strong>特定のデータをまとめてリネーム (使用には注意を)</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_rename_together.png)
    </details>
    指定したタイプのデータをまとめてリネームします。<br>
    　<br>

* **全てのテクスチャ名を画像ファイル名に揃える**<br>
    全てのテクスチャの名前を、リンク先の画像ファイルの名前に変更します。<br>
    リンク先がないテクスチャの名前は変更されません。<br>
    　<br>

* **全ての画像名をファイル名に揃える**<br>
    全ての画像の名前を、リンク先の画像ファイルの名前に変更します。<br>
    リンク先がない画像の名前は変更されません。<br>
    　<br>

* <details><summary><strong>全ての物理演算の開始/終了をレンダリングに揃える</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_physics.png)
    </details>
    全ての物理演算の開始/終了フレームを、レンダリングの開始/終了フレームに一致させます。<br>
    　<br>
    　<br>


#### 「オブジェクトをまとめて処理」メニュー内の機能
------------------------

* <details><summary><strong>「すべての辺を表示」をまとめて設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_edge.png)
    </details>
    全てのオブジェクトにおいて、「すべての辺を表示」を設定します。<br>
    　<br>

* <details><summary><strong>ビューポートでの表示形式をまとめて設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_view.png)
    </details>
    指定したタイプの全てのオブジェクトについて、ビューポートでの表示設定をまとめて設定します。<br>
    　<br>

* **データ名をオブジェクト名にまとめて揃える**<br>
    全てのオブジェクトのリンクされたデータを、それぞれのオブジェクト名に一致させます。<br>
    　<br>
    　<br>


#### 「マテリアルをまとめて処理」メニュー内の機能
----------------------------

* <details><summary><strong>FreeStyleのラインカラーを他の全マテリアルにコピー</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_copy_linecolor.png)
    </details>
    アクティブなマテリアルのFreeStyleのラインカラーを、他の全てのマテリアルにコピーします。<br>
    選択されたオブジェクトのマテリアルのみにコピーすることも可能です。<br>
    　<br>

* <details><summary><strong>全てのFreeStyleのラインカラーをディフューズ色に揃える</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_match_linecolor.png)
    </details>
    全てのマテリアルのFreeStyleのラインカラーを、ビューポートでのディフューズ色に一致させます。<br>
    選択されたオブジェクトのマテリアルのみに適用することも可能です。<br>
    <strong>注意</strong>：「ディフューズ色」とはマテリアルタブの「ビューポート表示」で設定する色であり、「マテリアルの色」とは異なります。<br>
    　<br>

* <details><summary><strong>全てのマテリアルのディフューズ色を設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_color.png)
    </details>
    全てのマテリアルのビューポートでのディフューズ色を設定します。<br>
    <strong>注意</strong>：「ディフューズ色」とはマテリアルタブの「ビューポート表示」で設定する色であり、「マテリアルの色」とは異なります。<br>
    　<br>


### ◆ トップバー > 「ファイル」メニュー > 「外部データ」メニュー
---------------------------------------

<details open="True"><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_external.png)

</details>

* **全ての画像ファイルをtexturesフォルダに保存する**<br>
    blendファイルがあるディレクトリにある「textures」フォルダを選択する、あるいは新規に作成し、画像として使用されている全ての画像ファイルをその中にコピーします。<br>
    　<br>

* **texturesフォルダ内の未使用の画像ファイルを隔離する**<br>
    既存の「textures」フォルダの中に「backup」フォルダを作成し、「textures」フォルダの中にあるが使用されていない画像ファイルを「backup」フォルダに移動させます。<br>
    　<br>

* **「最近使用したファイル」のリストをテキストで表示**<br>
    「最近使用したファイル」のリストをBlenderのテキストエディターに表示します。<br>
    　<br>

* **「ブックマーク」のリストをテキストで表示**<br>
    ファイルブラウザのブックマークのリストをBlenderのテキストエディターに表示します。<br>
    　<br>



### ◆ トップバー > 「レンダー」メニュー
---------------------------------------

<details open='True'><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_render.png)

</details>

* <details><summary><strong>レンダリング画像のサイズ(%)を設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_size.png)
    </details>
    設定解像度に対するレンダリング結果の大きさをパーセンテージで設定します。<br>
    　<br>

* <details><summary><strong>レンダースロットを設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_slots.png)
    </details>
    レンダリングスロットを変更します。<br>
    　<br>

* <details><summary><strong>ファイルフォーマットを設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_format.png)
    </details>
    レンダリング結果のファイルフォーマットを変更します。<br>
    　<br>


* <details><summary><strong>スレッド数を切り替え</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_thread.png)
    </details>
    レンダリングに使用するCPUのスレッド数を変更します。<br>
    (レンダリングエンジンが Cycles であるときのみ実行可能)<br>
    　<br>

* <details><summary><strong>レンダリング時のサブサーフの細分化数を設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_render_subsurf.png)
    </details>
    全てのサブディビジョンサーフェスモディファイアの「レンダリング時の細分化数」をまとめて設定します。<br>
    　<br>

* <details><summary><strong>「簡略化」設定を変更</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_simplify.png)
    </details>
    レンダリングの「簡略化」設定を変更します。<br>
    　<br>
    　<br>


#### 「レンダリング時のサブサーフの細分化数を設定」メニュー内の機能
----------------------

* <details><summary><strong>ビューポートの細分化数を基準にして設定</strong></summary>

    ![サブパネル](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/SUB_set_subsurf.png)
    </details>
    全てのサブディビジョンサーフェスモディファイアの「レンダリング時の細分化数」を、「ビューポートでの細分化数」を基準にして設定します。<br>
    　<br>



### ◆ トップバー > 「ウィンドウ」メニュー
---------------------------------------

<details open="True"><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_window.png)

</details>

* **UIの言語を切り替え (英語⇔日本語)**<br>
    インターフェイスの表示言語を、英語と日本語で切り替えます。<br>
    　<br>

* **パイメニュー：エディター**<br>
    そのエリアのエディタータイプを切り替えます。<br>
    この機能はトップバーでは使えないため、ショートカットを登録して利用してください。<br>
    　<br>



### ◆ トップバー > 「ヘルプ」メニュー
---------------------------------------

<details open="True"><summary>ボタンの位置とサブメニュー(画像)</summary>

![ボタンの位置](https://github.com/nikogoli/Blender-Scramble-Addon/wiki/images/topbar/BASE_topbar_help.png)

</details>

* **「追加項目のオン/オフ」の表示を切り替え**<br>
    アドオンで追加されたメニューの末尾にある、「追加項目のオン/オフ」ボタンの表示/非表示を切り替えます。<br>
    　<br>

* **Blender-Scramble-Addonを更新**<br>
    Blender-Scramble-Addonをダウンロードし、更新します。<br>
    　<br>

</div></details>