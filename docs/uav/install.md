# 導入

UAVをUnityプロジェクトへインポートし、シーンへ配置する手順です。

## 準備するもの

- [仕様](index.md)を満たしたUnityプロジェクト（Unity 2022.3.22f1、2022.3.6f1以降）
- BOOTHからダウンロードしたunitypackage

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

unitypackageをUnityプロジェクトへインポートします。
`Assets/` 配下にモデル・テクスチャ・Prefab・アニメーションクリップが展開されます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>Prefabをシーンに配置する</h3>
</div>
<div class="step-body" markdown="1">

ProjectウィンドウからUAVのPrefabをSceneまたはHierarchyにドラッグ＆ドロップして配置します。
お好みの位置や向きにTransformを調整してください。調整すると、Sceneビューで機体が動きます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>アニメーションを設定・再生する</h3>
</div>
<div class="step-body" markdown="1">

機体にはプロペラ回転やランディングギア（着陸脚）格納のアニメーションが含まれています。

- **自動ループ再生**:
  同梱のAnimator ControllerをPrefabのAnimatorコンポーネントに割り当てると、Playモードで自動的にアニメーションがループ再生されます。
- **Timelineでの制御**:
  Unity Timelineやアニメーションイベントから再生タイミングを制御することもできます。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>コライダーの追加（ワールド用途）</h3>
</div>
<div class="step-body" markdown="1">

VRChatワールドに設置してプレイヤーが乗ったり触れたりできるようにする場合は、機体の形状に合わせて `Box Collider` や `Mesh Collider`（Convex推奨）を適宜追加してください。追加すると、機体の形状に沿った枠がSceneビューに表示されます。

</div>
</div>

</div>
