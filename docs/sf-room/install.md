# 導入

[必要環境](index.md)を確認してから始めてください。

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>ダウンロードしたファイルを展開する</h3>
</div>
<div class="step-body" markdown="1">

BOOTHからダウンロードしたzipを展開し、`SF-Room_for_VRC_1.2.0.unitypackage`を取り出します。
展開手順はBOOTHの`SF-Room_for_VRC_1.2.0_展開方法.pdf`にもあります。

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

!!! warning "旧版を導入済みの場合"
    旧版（1.1.1以前）を導入したプロジェクトには上書きせず、新しいプロジェクトにインポートしてください（上書きすると旧版の不要ファイルが約500MB残ります）。やむを得ず旧版のプロジェクトを使う場合は、先に`Assets/MGR/SF-Room`と`Assets/MAGURO雑貨店`を削除してからインポートします。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

STEP 1で取り出した`SF-Room_for_VRC_1.2.0.unitypackage`を、プロジェクトにインポートします。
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
TMP Importerのウィンドウが表示されたら、**Import TMP Essentials**を押します。表示されないときは、**Window > TextMeshPro > Import TMP Essential Resources**を実行します。インポートしないと、リフト横の画面の文字が空白になります。
Playモードで動作を確認した後、VRChat SDKコントロールパネルからアップロードします。

!!! note "Build Panelの情報について"
    Build PanelのInfoに、床ガラスのテクスチャ3枚のmipmap設定（Box filter→Kaiser filter）の項目が表示されることがあります。**Auto Fix**で変更できますが、そのままでもアップロードできます。

</div>
</div>

</div>
