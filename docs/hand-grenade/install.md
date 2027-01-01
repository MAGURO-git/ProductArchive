# 導入

Modular Avatarを使用したアバターへの導入手順です。配置とPhysBoneの設定はセットアップウィンドウで行います。

## 準備するもの

- [必要環境](index.md)を満たしたアバタープロジェクト（VCCまたはALCOM）
- Projectウィンドウにインポート済みのハンドグレネードギミックのデータ

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>必須アセットを導入する</h3>
</div>
<div class="step-body" markdown="1">

VCCまたはALCOMから[Modular Avatar](https://modular-avatar.nadena.dev/ja)と[lilToon](https://lilxyzw.github.io/lilToon/)をアバタープロジェクトに追加します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>セットアップウィンドウで設定する</h3>
</div>
<div class="step-body" markdown="1">

![セットアップウィンドウ](images/setup-window.png)

1. メニューの **Tools** > **MGR** > **ハンドグレネード セットアップ** を選びます。
2. **アバター** を選びます。
3. **発火に使う PhysBone** で、掴んで固定したときに爆発させたいPhysBoneを選びます。Hierarchyからウィンドウへのドラッグ＆ドロップでも追加できます。
4. **確定する** を押します。

![下のボタン](images/setup-window-buttons.png)

必須アセットが足りないときはウィンドウに不足しているパッケージが表示されます。追加して **もう一度確認** を押してください。

設定後に選び直したときはもう一度 **確定する** を押すと反映されます。爆発の見た目と **掴める人** の選択、爆発の位置の調整、設定の取り除きもこのウィンドウで行います。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>動作を確認する</h3>
</div>
<div class="step-body" markdown="1">

!!! warning "周囲の環境に配慮してください"
    音と光のエフェクトが発生します。周囲の迷惑にならない範囲でご使用ください。使い終わったらエクスプレッションメニューの `HandGrenade_ON` をOFFに戻しておくことを推奨します。

**Unityで確認する**

1. **確認用の床を追加** を押します。床がないと飛び出した本体が落ちていき、跳ね返る様子を確認できません。
2. Playモードにします。
3. Gesture Managerでエクスプレッションメニューの `HandGrenade_ON` をONにします。
4. GameビューのPhysBone上でマウスの左ボタンを押し続けて掴みます。押したまま右ボタンをクリックすると固定（Posing）されます。
5. 手榴弾が飛び出し、約3秒後に爆発すれば成功です。
6. **確認用の床を削除** を押します。床はアップロードに含まれません。

掴む操作はVRChat SDKの機能で、Gesture Managerの機能ではありません。

**VRChatで確認する**

アップロードしたアバターを着て、`HandGrenade_ON` をONにし、PhysBoneを掴んで固定します。

!!! note "PhysBoneを固定したまま `HandGrenade_ON` をONにしない"
    固定中にONにするとその場で発火します。PhysBoneを離してからONにしてください。

</div>
</div>

</div>
