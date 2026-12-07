# 導入

[必要環境](index.md)を確認してから始めてください。

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>ダウンロードしたファイルを展開する</h3>
</div>
<div class="step-body" markdown="1">

BOOTHからダウンロードしたzipを展開し、`JapanClassroom_1.1.0.unitypackage`を取り出します。
展開手順はBOOTHの`JapanClassroom_1.1.0_展開方法.pdf`にもあります。

<!-- TODO(確認): PDFのファイル名と、BOOTHでの置き方（zipに入れるか別ファイルか）は、アップロード時に確定する。vrc-productsの配布物の記録は1.0.2のファイル名なので、1.1.0の配布物を作るときに名前を合わせる -->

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

次の必須アセットを導入します。

| アセット | 用途 | 入手先 |
|---|---|---|
| VizVid | ビデオプレイヤー | [GitHub（VPM）](https://github.com/JLChnToZ/VVMW) |
| KineL Player Counter | 入室人数カウント | [nirila's VPM Repository](https://vpm.niri.la/howtouse/) |
| TextMesh Pro VRC Fallback Font JP | 操作メニューと出席名簿の文字 | [GitHub（VPM）](https://github.com/Narazaka/tmp-fallback-fonts-jp) |

ビデオプレイヤーのVizVidは、VPMで導入します。

1. VCC / ALCOMの設定（Settings）にあるPackagesのAdd Repositoryで、`https://xtlcdn.github.io/vpm/index.json`を追加します。
2. プロジェクトのManage Packagesで、`VizVid`を追加します。

KineL Player Counterの導入は、表のリンク先の案内に従ってください。

動作確認済みのバージョンは、VizVidが1.8.3、KineL Player Counterが1.5.3です。

<!-- TODO(確認): VizVid 1.8.3とKineL Player Counter 1.5.3は、1.0.2の配布物のクリーンインストール検証で確認した版。1.1.0の配布物での検証は未実施。KineLをVPMから導入した経路は未確認（検証はGitHubのリリースのzip）。TextMesh Pro VRC Fallback Font JPの版も未確認のため書いていない -->

TextMesh Pro VRC Fallback Font JPは、次の手順で導入します。unitypackageのインポートより先に行ってください。

1. ブラウザで<https://vpm.narazaka.net/>を開き、**Add to VCC**を押してリポジトリを追加します。ALCOMを使う場合は、同じリポジトリをALCOMに追加します。
2. プロジェクトのManage Packagesで、`TextMesh Pro VRC Fallback Font JP`を追加します。
3. Unityでプロジェクトを開き、**Window > TextMeshPro > Import TMP Essential Resources**を実行します。
4. **Tools > TextMesh Pro VRC Fallback Font JP を設定**を実行します。

導入できているかは、**MGR > Japan Classroom > Check prerequisites**で確認できます（unitypackageのインポート後に使えます）。

!!! warning "旧版を導入済みの場合"
    旧版（1.0.1以前）を導入したプロジェクトには上書きせず、新しいプロジェクトにインポートしてください（上書きすると旧版の不要ファイルが残ります）。やむを得ず旧版のプロジェクトを使う場合は、先に`Assets/MGR/JapanClassroom`を削除してからインポートします。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

STEP 1で取り出した`JapanClassroom_1.1.0.unitypackage`を、プロジェクトにインポートします。
インポートのダイアログでは、すべて選択したまま**Import**を押します。

<!-- TODO(確認): 取り込みの目安は、1.1.0の配布物で測ってから書く。1.0.2の配布物では、unitypackageが約630MB、制作時のPCで約2分20秒だった -->

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>シーンを開いてアップロードする</h3>
</div>
<div class="step-body" markdown="1">

`Assets/MGR/JapanClassroom/Scene/`に3つのシーンがあります。

- `Classroom_Morning.unity`（朝シーン）
- `Classroom_Evening.unity`（夕方シーン）
- `Classroom_Night.unity`（夜シーン）

アップロードしたい時間帯のシーンを開き、VRChat SDKコントロールパネルの**Builder**タブから**Build and Upload**を実行します。

!!! note "Build Panelの情報について"
    Build PanelのInfoに、UIのシェーダー（Super-Sampled UI）への切り替えの項目が表示されることがあります。**Auto Fix**を押して問題ありません（UIのマテリアルが変更されるだけです）。

<!-- TODO(確認): Auto Fixの案内は、1.0.2の配布物の検証結果。1.1.0の配布物でBuild Panelに出るInfoの内容は未確認 -->

</div>
</div>

</div>
