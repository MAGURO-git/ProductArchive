# 導入

Japan Classroomをプロジェクトにインポートし、VRChatへアップロードするまでの手順です。

## 準備するもの

- [必要環境](index.md)を満たしたUnity環境（VCCまたはALCOM）
- BOOTHからダウンロードしたzipファイル

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>ダウンロードしたファイルを展開する</h3>
</div>
<div class="step-body" markdown="1">

zipファイルを展開し、`JapanClassroom_1.2.0.unitypackage`を取り出します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>プロジェクトを作成し、必須アセットを導入する</h3>
</div>
<div class="step-body" markdown="1">

必須アセットはSTEP 3のインポートより先に導入します。

| アセット | 用途 | 動作確認済みのバージョン |
|---|---|---|
| [VizVid](https://github.com/JLChnToZ/VVMW) | ビデオプレイヤー | 1.8.2 |
| [TextMesh Pro VRC Fallback Font JP](https://github.com/Narazaka/tmp-fallback-fonts-jp) | 操作メニューと出席名簿の文字 | 1.0.2 |

**プロジェクトを作成する**

1. VCCまたはALCOMでUnity 2022.3.22f1のVRChatワールド用プロジェクトを作成します。
2. **Manage Packages**で`VRChat SDK - Worlds`のバージョンを3.10.6に合わせます。

**VizVidを導入する**

1. VCCまたはALCOMの設定（**Settings**）で**Packages**の**Add Repository**を開きます。
2. `https://xtlcdn.github.io/vpm/index.json`を追加します。
3. プロジェクトの**Manage Packages**で`VizVid`を追加します。

**TextMesh Pro VRC Fallback Font JPを導入する**

1. ブラウザで<https://vpm.narazaka.net/>を開き、**Add to VCC**を押します。ALCOMの場合は同じリポジトリをALCOMに追加します。
2. プロジェクトの**Manage Packages**で`TextMesh Pro VRC Fallback Font JP`を追加します。
3. Unityでプロジェクトを開きます。
4. **Window > TextMeshPro > Import TMP Essential Resources**を実行します。
5. **Tools > TextMesh Pro VRC Fallback Font JPを設定**を実行します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 3</span>
<h3>unitypackageをインポートする</h3>
</div>
<div class="step-body" markdown="1">

旧版を導入済みの場合は、先に下の「1.1.0から更新する場合」または「1.0.1以前から更新する場合」を確認してください。

1. `JapanClassroom_1.2.0.unitypackage`をプロジェクトにインポートします。
2. ダイアログではすべて選択したまま**Import**を押します。所要時間は環境によって異なりますが、約8分です。
3. **MGR > Japan Classroom > Check prerequisites**を実行し、必須アセットが導入されているか確認します。

!!! warning "1.1.0から更新する場合"
    上書きでインポートできます。`Assets/MGR/JapanClassroom`にある同名のファイルは、変更したシーンやPrefabも含めて1.2.0の内容に置き換わります。

    1. プロジェクトをバックアップします。
    2. 変更したシーンやPrefabがあれば複製し、`Assets/MGR/JapanClassroom`の外に保存します。
    3. このSTEPの手順でインポートします。

    1.1.0のシーンを複製して使っている場合は、次の作業も必要です。

    - **朝・夕方のシーン**: 操作メニューの[**Time Of Day**](gimmicks.md#time-of-day)でシーンの時間帯を選びます。選ぶまで、Post-processingなどの設定は保存されません。
    - **夜のシーン**: 1.2.0の`Classroom_Night.unity`を複製し直し、変更した内容を移します。1.1.0の複製のままでは操作メニューが暗く表示されます。Post-processingをOFFにして全点灯にしたときは、画面が白飛びします。

!!! warning "1.0.1以前から更新する場合"
    新しいプロジェクトにインポートしてください。上書きすると旧版の不要なファイルが残ります。旧版のプロジェクトをそのまま使う場合は、インポートする前に`Assets/MGR/JapanClassroom`を削除します。変更したシーンやPrefabは、削除する前にこのフォルダの外へ保存します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 4</span>
<h3>シーンを開いてアップロードする</h3>
</div>
<div class="step-body" markdown="1">

1. `Assets/MGR/JapanClassroom/Scene/`から、アップロードする時間帯のシーンを開きます。
    - 朝: `Classroom_Morning.unity`
    - 夕方: `Classroom_Evening.unity`
    - 夜: `Classroom_Night.unity`
2. VRChat SDKコントロールパネルの**Builder**タブで**Build & Publish**を実行します。

</div>
</div>

</div>
