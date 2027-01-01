# 導入

[必要環境](index.md)を確認してから始めてください。

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>ダウンロードしたファイルを展開する</h3>
</div>
<div class="step-body" markdown="1">

BOOTHからダウンロードしたzipを展開し、`SF-Room_for_VRC_1.2.1.unitypackage`を取り出します。
展開手順はBOOTHの`SF-Room_for_VRC_1.2.1_展開方法.pdf`にもあります。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>プロジェクト作成と必須アセットの導入</h3>
</div>
<div class="step-body" markdown="1">

VCC / ALCOMからUnity 2022.3.22f1でVRChatワールド用の新規プロジェクトを作成します。
Manage Packagesで`VRChat SDK - Worlds`のバージョンが3.10.6と異なる場合は、3.10.6に合わせてください。

次に、ビデオプレイヤー[VizVid](https://github.com/JLChnToZ/VVMW)をVPMで導入します。

1. VCC / ALCOMの設定（Settings）にあるPackagesのAdd Repositoryで、`https://xtlcdn.github.io/vpm/index.json`を追加します。
2. プロジェクトのManage Packagesで、`VizVid`を追加します。

動作確認済みのバージョンは1.8.3です。

!!! warning "1.1.1以前を導入済みの場合"
    1.1.1以前を導入したプロジェクトには上書きせず、新しいプロジェクトにインポートしてください。上書きすると、旧版の不要ファイルが残ります。やむを得ず同じプロジェクトを使う場合は、先に次のフォルダを削除します。版によっては、無いフォルダもあります。

    - `Assets/MGR/SF-Room`
    - `Assets/MAGURO雑貨店`
    - `Assets/シェア不可（Do not share ）`

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

作成したプロジェクトをUnityで開き、STEP 1で取り出した`SF-Room_for_VRC_1.2.1.unitypackage`をインポートします。
インポートのダイアログでは、すべて選択したまま**Import**を押します。取り込みには約4分かかります。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>シーンを開いて確認・アップロード</h3>
</div>
<div class="step-body" markdown="1">

`Assets/MGR/SF-Room/scene/SF-Room_for_VRC.unity`を開きます。
TMP Importerのウィンドウが表示されたら、**Import TMP Essentials**を押します。表示されないときは、**Window > TextMeshPro > Import TMP Essential Resources**を実行します。インポートしないと、リフト横の画面とミラーの操作パネルの文字が表示されません。
Playモードで動作を確認した後、VRChat SDKコントロールパネルからアップロードします。

!!! note "BGMのクレジット"
    同梱のBGMを使う場合は、[使用アセット](credits.md)にあるクレジットをワールドの説明欄などに記載してください。シーン内の`BGM(Credit)`の看板は、アップロードしたワールドには表示されません。

!!! note "Build Panelの情報について"
    Build PanelのInfoに、床ガラスのテクスチャ3枚のmipmap設定（Box filter→Kaiser filter）の項目が表示されることがあります。**Auto Fix**で変更できますが、そのままでもアップロードできます。

</div>
</div>

</div>

## 1.2.0から更新する

1.2.0を導入したプロジェクトには、1.2.1を上書きでインポートできます。必要なWorlds SDKとVizVidのバージョンは、1.2.0から変わっていません。

!!! warning "上書きで失われる変更"
    - `SF-Room_for_VRC.unity`: 配置した展示物やBlueprint IDなどの変更が失われます。編集している場合は、手順3で`scene`フォルダを除外してください。
    - `animation`フォルダの`lift_Open.anim`と`lift_Close.anim`: 編集内容が上書きされます。

1. Unityを閉じ、プロジェクトのバックアップを作成します。
2. プロジェクトをUnityで開き、`SF-Room_for_VRC_1.2.1.unitypackage`のインポートのダイアログを開きます。
3. `SF-Room_for_VRC.unity`を編集している場合は、ダイアログで`scene`フォルダのチェックを外します。
4. **Import**を押します。
5. 編集したシーンを使い続ける場合は、そのシーンを開きます。Hierarchyで`SF_Room_for_VRC/SfWorldInfo/BGM`を選択し、Audio Sourceの`Volume`を`0.1`に変更して保存します。
