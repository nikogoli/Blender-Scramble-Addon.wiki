
* **「3Dビュー」エリア > 「ポーズ」モード > 「ポーズ」メニュー > 「コンストレイント」メニュー**
* **―("3D View" Area > "Pose" Mode > "Pose" Menu > "Constraints" Menu)**
    * **IK回転制限をコンストレイント化**
    * **―(IK Rotation Limit to Constraints)**
        * IKの回転制限設定をコンストレイントの回転制限設定にコピー
        * ―(Copy rotation constraint restrictions IK rotation restriction settings)

* **「3Dビュー」エリア > 「ポーズ」モード > 「ポーズ」メニュー > 「表示/隠す」メニュー**
* **―("3D View" Area > "Pose" Mode > "Pose" Menu > "Show/Hide" Menu)**
    * **選択しているものを選択不可に**
    * **―(Selected to Unselectible)**
        * 選択しているボーンを選択不可能にします
        * ―(Choose bone has selected impossible)
    * **全ての選択不可を解除**
    * **―(Unlock All Unselect)**
        * 全ての選択不可設定のボーンを選択可能にします
        * ―(non-selection of all bone)

* **「3Dビュー」エリア > 「ポーズ」モード > 「W」キー**
* **―("3D View" Area > "Pose" Mode > "W" Key)**
    * **カスタムシェイプを作成**
    * **―(Create CustomShape)**
        * 選択ボーンのカスタムシェイプを作成します
        * ―(Creates choice bone shape)
    * **ウェイトコピー用メッシュを作成**
    * **―(Create mesh for weight copy)**
        * 選択中のボーンのウェイトコピーで使用するメッシュを作成します
        * ―(Creates mesh to use with copy of selected bone weight)
    * **ボーン名をクリップボードにコピー**
    * **―(Bone name to Clipboard)**
        * アクティブボーンの名前をクリップボードにコピーします
        * ―(Copies Clipboard name of active bone)
    * **チェーン状ボーンをグリースペンシルに沿わせる**
    * **―(Fit chain of bones to grease pencil)**
        * チェーンの様に繋がった選択ボーンをグリースペンシルに沿わせてポーズを付けます
        * ―(Select bones linked like chain of threading to grease pencil, pose)
    * **ボーン名を正規表現で置換**
    * **―(Replace bone names by regular expression)**
        * (選択中の)ボーン名を正規表現に一致する部分で置換します
        * ―(In bone name (of choice) to match regular expression replace)
    * **スローペアレントを設定**
    * **―(Set SlowParent)**
        * 選択中のボーンにスローペアレントを設定します
        * ―(Sets selected bone slow parent)
    * **ボーン名の XXX.R => XXX_R を相互変換**
    * **―(Bone name XXX. R => XXX_R juggling)**
        * ボーン名の XXX.R => XXX_R を相互変換します
        * ―(Bone name XXX. R => conversion XXX_R)
    * **ボーン名の XXX.R => 右XXX を相互変換**
    * **―(Bone names XXX.R => 右XXX)**
        * ボーン名の XXX.R => 右XXX を相互変換します
        * ―(Bone names XXX.R => 右XXX)
    * **ポーズの有効/無効を切り替え**
    * **―(Enable/Disable Pose)**
        * アーマチュアのポーズ位置/レスト位置を切り替えます
        * ―(Toggles pose/rest position of armature)
    * **対のボーンにコンストレイントをコピー**
    * **―(Copy constraints to mirror bone)**
        * 「X.L」なら「X.R」、「X.R」なら「X.L」の名前のボーンへとコンストレイントをコピーします
        * ―("X.L" If "X.R", "X.R" bone "X.L" name copy constraints)
    * **ボーン名の連番を削除**
    * **―(Remove bone name serial number)**
        * 「X.001」など、連番の付いたボーン名から数字を取り除くのを試みます
        * ―(Attempts to get rid of numbers from bone with sequential number, such as "X.001)
    * **物理演算を設定**
    * **―(Set Rigid Body)**
        * 選択中の繋がったボーン群に、RigidBodyによる物理演算を設定します
        * ―(Sets by RigidBody physics led of selected bone set,)
    * **現ポーズを回転制限に**
    * **―(Now pose to rotation limit)**
        * 現在のボーンの回転状態を、IKやコンストレイントの回転制限へと設定します
        * ―(Current bone rotation sets to rotation limit constraints and IK)


## 選択



* **「3Dビュー」エリア > 「ポーズ」モード > 「選択」メニュー**
* **―("3D View" Area > "Pose" Mode > "Select" Menu)**
    * **連番の付いたボーンを選択**
    * **―(Select Numbered Bone)**
        * X.001 のように番号の付いた名前のボーンを選択します
        * ―(Select bones with number names (example x.001))
    * **対称のボーンへ選択を移動**
    * **―(Symmetrical bones move select)**
        * X.Rを選択中ならX.Lへ選択を変更、X.LならX.Rへ
        * ―(If you select X.R change selection to X.L, X.L if to X.R)
    * **同じコンストレイントのボーンを選択**
    * **―(Select bone same constraints)**
        * アクティブボーンと同じ種類のコンストレイントを持ったボーンを追加選択します
        * ―(Select additional bone with active bone and same kind of constraint)
    * **同じ名前のボーンを選択**
    * **―(Select bone of same name)**
        * X X.001 X.002 などのボーン名を同じ名前とみなして選択します
        * ―(Select bones same names (example X X.001 X.002))
    * **名前が対称のボーンを追加選択**
    * **―(Select add name symmetrical bone)**
        * X.Rを選択中ならX.Lも追加選択、X.LならX.Rも選択
        * ―(If you select X.R X.L also selected X.R X.L you select additional)
    * **ボーンの末端まで選択**
    * **―(Select end of bone)**
        * 選択ボーンの子 → 子ボーンの子...と最後まで選択していきます
        * ―(Select bones child-child child's bones. And we will select to end)
    * **ボーンの根本まで選択**
    * **―(Select root of bone)**
        * 選択ボーンの親 → 親ボーンの親...と最後まで選択していきます
        * ―(Choice bones parent => parent of parent bone. And we will select to end)
    * **ボーンの経路を選択**
    * **―(Select path of bones)**
        * 2つの選択ボーンの経路を選択します
        * ―(Select bones path)
    * **右半分を選択**
    * **―(Select Right Half)**
        * ボーン群の右半分を選択します(その他設定も有り)
        * ―(Select right half of bone (other settings are also available))
    * **ボーンとその経路を選択**
    * **―(Select bone and path)**
        * カーソル部分のボーンを選択し、そこまでの経路も選択します
        * ―(Select path to it, select cursor part bone and)
