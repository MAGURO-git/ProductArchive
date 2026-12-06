# 導入

GRAY OASISのワールドプロジェクトを作成し、VRChatへアップロードするまでの手順です。

## 準備するもの

- [必要環境](index.md)を満たしたUnity環境（Unity 2022.3.22f1、VCCまたはALCOM）
- 購入データ（2つのzipと、展開方法のPDF）

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>VRChatワールド用プロジェクトの作成</h3>
</div>
<div class="step-body" markdown="1">

VCC（VRChat Creator Companion）またはALCOMから、VRChatワールド用の新規プロジェクトを作成します（Unity 2022.3.22f1）。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>必須アセット（QvPen、VizVidなど）の導入</h3>
</div>
<div class="step-body" markdown="1">

ワールド内のギミックやシェーダーが参照しているため、パッケージをインポートする前に、次のアセットを導入してください。Bakeryは任意です。

| アセット | 用途 | 入手先 |
|---|---|---|
| VizVid | ビデオプレイヤー | [VPMリポジトリ](https://xtlcdn.github.io/vpm/) |
| QvPen | ペンギミック | [VPMリポジトリ](https://vpm.ureishi.net/install) |
| VRC Light Volumes | アバターライティング | [GitHub](https://github.com/REDSIM/VRCLightVolumes) |
| Visitors Information Board | 入退室ログ表示 | [BOOTH](https://booth.pm/ja/items/5403376) |
| Mochies-Unity-Shaders | 水・エフェクト用シェーダー | [GitHub](https://github.com/MochiesCode/Mochies-Unity-Shaders) |
| Bakery - GPU Lightmapper | ライティングベイク（任意） | [Unity Asset Store](https://assetstore.unity.com/packages/tools/level-design/bakery-gpu-lightmapper-122218?locale=ja-JP) |

!!! tip "Bakeryを導入していない場合"
    Bakeryを導入していない場合は、同じパッケージに入っているビルトインライトマッパー版のシーンを使用できます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>取り出したunitypackageのインポート</h3>
</div>
<div class="step-body" markdown="1">

1. 購入データの `GRAY_OASIS_v1.2.1_展開方法.pdf` の手順で、2つのzipから `GRAY_OASIS_v1.2.1.unitypackage` を取り出します。
2. 取り出した `GRAY_OASIS_v1.2.1.unitypackage` を、プロジェクトにインポートします。

シーンとテクスチャはすべてこのパッケージに入っています。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>シーンの選択（Bakery版 / ビルトインライトマッパー版）</h3>
</div>
<div class="step-body" markdown="1">

**Project**ウィンドウから次のシーンを開きます。

- Bakery版: `Assets/MGR/GrayOasis/GrayOasis.unity`
- ビルトインライトマッパー版: `Assets/MGR/GrayOasis/GrayOasis_builtinLightmapper.unity`

!!! note "ビルトインライトマッパー版は、導入後に再ベイクします"
    ビルトインライトマッパー版は、導入後に[ライティングの再ベイク](customize.md)の手順で再ベイクしてください。Bakery版は、再ベイクが不要です。

    このパッケージにはBakery版とビルトインライトマッパー版の2つのシーンが入っています。モデルの .metaファイルは2つのシーンで共通のため、ライトマップ用のUVがずれて見えることがあります。ビルトインライトマッパー版は、導入後に一度ライトを再ベイクした状態が、意図した見た目です。

![シーンの場所](images/scene-location.png)

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 5</span>
<h3>動作確認とアップロード</h3>
</div>
<div class="step-body" markdown="1">

1. UnityのPlayモード（ClientSim）に入り、スポーン位置、ライティング、ギミックの動作を確認します。
2. 問題がなければ、VRChat SDKコントロールパネルの**Builder**タブで、ワールドのタイトル、説明文、サムネイル画像を設定します。
3. **Build and Upload**を実行します。

</div>
</div>

</div>
