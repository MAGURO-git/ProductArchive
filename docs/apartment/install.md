# 導入

Apartment for VRCのワールドプロジェクトを作成し、VRChatへアップロードするまでの手順です。

## 準備するもの

- [必要環境](index.md)を満たしたUnity環境（VCCまたはALCOM）
- BOOTHからダウンロードした `Apartment_SDK3.unitypackage`

導入手順の流れは動画でもご確認いただけます。

<https://youtu.be/DsbDUshHiPU>

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>新規プロジェクトを作成する</h3>
</div>
<div class="step-body" markdown="1">

VCC / ALCOMからVRChatワールド用プロジェクト（Unity 2022.3.22f1推奨）を作成します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>必須アセットを導入する</h3>
</div>
<div class="step-body" markdown="1">

本ワールドが参照している外部アセットを導入します。

| アセット | 用途 | 入手先 |
|---|---|---|
| UdonToolkit | ギミック制御基盤 | [GitHub Releases](https://github.com/orels1/UdonToolkit/releases) |
| iwaSync3 | メディアプレイヤー | [BOOTH](https://booth.pm/ja/items/2666275) |
| Crystal Water FX | 水面シェーダー | [BOOTH](https://tsunamoo.booth.pm/items/3469326) |

!!! warning "UdonSharpの重複に注意"
    旧バージョンの単体UdonSharpパッケージを上書きインポートしないでください。VCC環境ではUdonSharpが最初から組み込まれています。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>Apartment_SDK3.unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

BOOTHからダウンロードした `Apartment_SDK3.unitypackage` をプロジェクトにインポートします。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>UdonToolkitの設定を確認する</h3>
</div>
<div class="step-body" markdown="1">

メニューバーの**Edit > Project Settings > UdonToolkit**を開き、必要なレイヤー設定や初期化設定が完了していることを確認します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 5</span>
<h3>シーンを開いてアップロードする</h3>
</div>
<div class="step-body" markdown="1">

同梱のシーンファイルを開き、Playモードで動作確認後、VRChat SDKコントロールパネルからアップロードを実行します。

</div>
</div>

</div>
