# 導入

Modular Avatarを使用したアバターへの導入手順です。

## 準備するもの

- [必要環境](index.md)を満たしたアバタープロジェクト（VCCまたはALCOM）
- Projectウィンドウに取り込み済みの、ハンドグレネードギミックのデータ

同じ手順を動画でもご確認いただけます。

<https://youtu.be/VFBRsUQBYxI>

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>必須アセットを導入する</h3>
</div>
<div class="step-body" markdown="1">

VCC / ALCOMから次の2つのパッケージをアバタープロジェクトに追加します。

- [Modular Avatar](https://modular-avatar.nadena.dev/ja)
- [lilToon](https://lilxyzw.github.io/lilToon/)

追加すると、ProjectウィンドウのPackagesに2つのパッケージが表示されます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>Prefabをアバター直下に配置する</h3>
</div>
<div class="step-body" markdown="1">

Projectウィンドウから `MA_GranadeGimmick` Prefabを、アバターのルートオブジェクト直下にドラッグ＆ドロップして配置します。Hierarchyで、アバターの子オブジェクトとして表示されます。

![アバター直下に配置した状態](images/place-prefab.png)

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>パーティクルの発生位置を調整する</h3>
</div>
<div class="step-body" markdown="1">

配置した **`MA_GranadeGimmick` 自体のTransform**を動かして、手榴弾のエフェクトが出る位置をアバターの体格に合わせます。子オブジェクトではなく、このPrefabのルートを動かしてください。子オブジェクトは、`MA_GranadeGimmick` に合わせて一緒に移動します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>パラメータ名をコピーする</h3>
</div>
<div class="step-body" markdown="1">

配置した `MA_GranadeGimmick` を選択し、InspectorのMA Parametersにある**PBプレフィックス** のパラメータ名をクリップボードにコピーします。コピーすると、パラメータ名をそのまま貼り付けられます。

![MA Parameters](images/ma-parameters.png)

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 5</span>
<h3>発火させたいPhysBoneを選ぶ</h3>
</div>
<div class="step-body" markdown="1">

掴んで固定したときにギミックを動かしたいPhysBone（スカート、リボン、アホ毛など）を、Hierarchyで選択します。選択すると、InspectorにPhysBoneコンポーネントが表示されます。

![PhysBoneを選択](images/select-physbone.png)

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 6</span>
<h3>PhysBoneのパラメータを設定する</h3>
</div>
<div class="step-body" markdown="1">

選択したPhysBoneコンポーネントで、次の3項目を設定します。

| 場所 | 項目 | 設定値 |
|---|---|---|
| **Grab & Pose** | Allow Grabbing | **True**（チェックを入れる） |
| **Grab & Pose** | Allow Posing | **True**（チェックを入れる） |
| **Options** | Parameter | **STEP 4でコピーしたパラメータ名を貼り付け** |

![PhysBoneの設定](images/physbone-settings.png)

これで設定は完了です。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 7</span>
<h3>Playモードで動作を確認する</h3>
</div>
<div class="step-body" markdown="1">

!!! warning "周囲の環境に配慮してください"
    音と光のエフェクトが発生します。周囲の迷惑にならない範囲でご使用ください。使い終わったらメニューの `HandGrenade_ON` をOFFに戻しておくことを推奨します。

1. **セーフティを解除する**:
   アバターのエクスプレッションメニューから `HandGrenade_ON` をONにします（誤操作防止のため初期状態はOFFです）。
   ![メニューのセーフティ](images/menu-safety.png)

2. **PhysBoneを掴んで固定する**:
   Gameビューで設定したPhysBoneをマウスの左クリックで掴み、そのまま右クリックして固定（Posing）します。固定と同時に手榴弾の音とエフェクトが発生すれば成功です。

</div>
</div>

</div>
