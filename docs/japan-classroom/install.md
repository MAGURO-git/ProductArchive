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

動作確認済みのバージョンは、VizVidが1.8.2、TextMesh Pro VRC Fallback Font JPが1.0.2、KineL Player Counterが1.5.3です。

<!-- TODO(確認): VizVid 1.8.2とTextMesh Pro VRC Fallback Font JP 1.0.2は、1.1.0のクリーンインポートの検証で確認した版。KineL Player Counter 1.5.3は、1.0.2の配布物のクリーンインストール検証で確認した版で、今回のクリーンインポートの雛形には未導入のため1.1.0では未検証。KineLをVPMから導入した経路も未確認（1.0.2の検証はGitHubのリリースのzip） -->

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

取り込みにかかる時間の目安は約8分です（制作時のPCでのクリーンインポートの実測は484秒。お使いの環境によって前後します）。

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
    3つのシーンとも、Build PanelはError 0件、Warning 0件、Info 1件です。Infoは、パーティクルのrollingを無効にする提案で、エラーや警告ではありません。

<!-- TODO(確認): Info 1件（パーティクルのrolling無効化の提案）にAuto Fixを押した場合の挙動は未確認のため、押す・押さないの案内は書いていない。1.0.2にあった標準UIシェーダー（Super-Sampled UI）のInfoは、1.1.0では解消済み -->

</div>
</div>

</div>
