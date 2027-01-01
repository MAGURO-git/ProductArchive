# トラブルシューティング

---

## リフト横の画面を押しても昇降リフトが動かない

原因: UdonBehaviourのAnimator参照が外れているか、Udonのコンパイルエラーが発生しています。

対処:

1. `LiftDisplaySystem`のGameObjectを選択し、Inspectorの`UdonBehaviour`にMissingやエラーが出ていないか確認します。
2. リフトの操作は、画面上部の状態文字（INACTIVE / ACTIVE）をクリックします。
3. **VRChat SDK > Utilities > Re-compile All Program Sources**を実行して再コンパイルします。

---

## 展示したアバターやモデルが昇降リフトと一緒に動かない

原因: 展示オブジェクトが、`DisplayObjectHERE!!　昇降するオブジェクトを子に配置`の子オブジェクトになっていません。

対処:

1. Hierarchyウィンドウで、展示したいオブジェクトが`DisplayObjectHERE!!　昇降するオブジェクトを子に配置`の子オブジェクト（下にインデントされた状態）になっているか確認します。
2. 子オブジェクトになっていない場合は、ドラッグ＆ドロップで`DisplayObjectHERE!!　昇降するオブジェクトを子に配置`の下に配置します。

---

## 旧版を導入したプロジェクトへのインポート時にアセットが重複する

原因: 旧版のフォルダ（`Assets/MAGURO雑貨店/`）が残っています。

対処:
新しいプロジェクトを作成して1.2.0をインポートしてください。手順は[導入ガイド](install.md)を参照してください。
