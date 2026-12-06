# 導入

Light SetをUnityプロジェクトへインポートし、シーンへ配置してベイクする手順です。

## 準備するもの

- [仕様](index.md)を満たしたUnityプロジェクト（Unity 2019 / 2022.3.22f1）
- BOOTHからダウンロードしたunitypackage
- Bakeryでベイクする場合は、導入済みのBakery

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

unitypackageをUnityプロジェクトへインポートします。
`Assets/` 配下にモデル・テクスチャ・Prefabが展開されます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>照明Prefabをシーンに配置する</h3>
</div>
<div class="step-body" markdown="1">

Projectウィンドウからお好みの照明PrefabをSceneまたはHierarchyにドラッグ＆ドロップして配置します。
天井面や壁面に合わせてTransform（Position / Rotation）を調整してください。調整すると、Sceneビューで照明が動きます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>ライトの光量・色を調整する</h3>
</div>
<div class="step-body" markdown="1">

Prefab内に含まれる `Light` コンポーネントを選択し、Inspectorからお好みの設定に変更します。変更は、次のSTEP 4のベイクに反映されます。

- **Mode**: `Baked`（推奨）または `Mixed`
- **Color**: 昼光色、温白色、電球色など部屋の雰囲気に合わせて調整
- **Intensity**: 空間の明るさに応じた光量調整
- **Range / Spot Angle**: 光が届く範囲や照射角度の調整

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>ライティングをベイクする</h3>
</div>
<div class="step-body" markdown="1">

配置した照明オブジェクトをStatic（Contribute GI / Lightmap Static）に設定します。
Unity標準のライトマッパーまたはBakeryで、ライティングをベイクします。ベイクが完了すると、ライトマップがシーンに反映されます。

</div>
</div>

</div>
