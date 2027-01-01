# 導入

Japan Classroomのワールドプロジェクトを作成し、VRChatへアップロードするまでの手順です。

## 準備するもの

- [必要環境](index.md)を満たしたUnity環境（VCCまたはALCOM）
- BOOTHからダウンロードしたzip

<div class="step-container" markdown="1">

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 1</span>
<h3>ダウンロードしたファイルを展開する</h3>
</div>
<div class="step-body" markdown="1">

BOOTHからダウンロードしたzipを展開し、`JapanClassroom_1.2.0.unitypackage`を取り出します。

</div>
</div>

<div class="step-item" markdown="1">
<div class="step-item-head">
<span class="step-num">STEP 2</span>
<h3>プロジェクトを作成し、必須アセットを導入する</h3>
</div>
<div class="step-body" markdown="1">

VCC / ALCOMからUnity 2022.3.22f1でVRChatワールド用の新規プロジェクトを作成します。
Manage Packagesで`VRChat SDK - Worlds`のバージョンが3.10.6と異なる場合は、3.10.6に合わせてください。

次の必須アセットをSTEP 3のインポートより先に導入します。

| アセット | 用途 | 入手先 |
|---|---|---|
| VizVid | ビデオプレイヤー | [GitHub（VPM）](https://github.com/JLChnToZ/VVMW) |
| TextMesh Pro VRC Fallback Font JP | 操作メニューと出席名簿の文字 | [GitHub（VPM）](https://github.com/Narazaka/tmp-fallback-fonts-jp) |

ビデオプレイヤーのVizVidはVPMで導入します。

1. VCC / ALCOMの設定（Settings）にあるPackagesのAdd Repositoryで`https://xtlcdn.github.io/vpm/index.json`を追加します。
2. プロジェクトのManage Packagesで`VizVid`を追加します。

動作確認済みのバージョンはVizVidが1.8.2、TextMesh Pro VRC Fallback Font JPが1.0.2です。

TextMesh Pro VRC Fallback Font JPは次の手順で導入します。

1. ブラウザで<https://vpm.narazaka.net/>を開き、**Add to VCC**を押してリポジトリを追加します。ALCOMを使う場合は同じリポジトリをALCOMに追加します。
2. プロジェクトのManage Packagesで`TextMesh Pro VRC Fallback Font JP`を追加します。
3. Unityでプロジェクトを開き、**Window > TextMeshPro > Import TMP Essential Resources**を実行します。
4. **Tools > TextMesh Pro VRC Fallback Font JPを設定**を実行します。

必須アセットが導入できているかは、STEP 3のインポート後に**MGR > Japan Classroom > Check prerequisites**で確認できます。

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

STEP 1で取り出した`JapanClassroom_1.2.0.unitypackage`をプロジェクトにインポートします。
インポートのダイアログではすべて選択したまま**Import**を押します。

インポートにかかる時間の目安は約8分です（制作時のPCでのクリーンインポートの実測は484秒。お使いの環境によって前後します）。

!!! warning "1.1.0から更新する場合"
    1.1.0を導入したプロジェクトには上書きでインポートできます。`Assets/MGR/JapanClassroom`にある同名のファイルは、シーンやPrefabに加えた変更も含めて1.2.0の内容に置き換わります。

    1. プロジェクトをバックアップします。
    2. 変更したシーンやPrefabを残す場合は複製し、`Assets/MGR/JapanClassroom`の外に保存します。
    3. `JapanClassroom_1.2.0.unitypackage`をインポートします。
    4. 1.1.0のシーンを複製して使う場合は、操作メニューの**Time Of Day**を設定します。設定方法は[ギミック一覧](gimmicks.md#time-of-day)を参照してください。
    5. 1.1.0の夜のシーンを複製して使っている場合は、1.2.0の`Classroom_Night.unity`を複製し直し、変更した内容を移します。1.2.0では夜のライトと露出を調整しました。1.1.0の複製をそのまま使うと、操作メニューが暗く表示されます。Post-processingをOFFにして照明をすべて点けると、画面が白飛びします。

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

アップロードしたい時間帯のシーンを開き、VRChat SDKコントロールパネルの**Builder**タブから**Build & Publish**を実行します。

</div>
</div>

</div>
