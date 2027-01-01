# トラブルシューティング

Apartment for VRCの導入・運用時によくある問題と解決策です。

---

## 最新のVCC環境でコンパイルエラー（赤字）が出る

**原因**: 旧バージョンのUdonSharpやパッケージが競合している可能性があります。

**対処**:

1. VCCのManage Projectから、UdonSharpやClientSimが最新の公式バージョンに更新されているか確認してください。
2. インポート時に `Assets/UdonSharp/` などの古いフォルダが重複して展開されている場合は、バックアップをとった上で古いスクリプトフォルダを整理してください。

---

## バスタブの水がピンク色になる・透明にならない

**原因**: `Crystal Water FX` シェーダーがプロジェクトに未インポート、またはシェーダーエラーが発生しています。

**対処**:

1. [Crystal Water FX](https://tsunamoo.booth.pm/items/3469326) がプロジェクトに正しくインポートされているか確認してください。
2. マテリアルを選択し、Inspectorで指定されているShaderを確認・再設定してください。

---

## 部屋のライティングが不自然（暗すぎる / 明るすぎる）

**原因**: Unity 2022への移行に伴い、カラースペースや環境光の設定が変化した可能性があります。

**対処**:

1. **Edit > Project Settings > Player**で、Color Spaceが「Linear」になっているか確認してください。
2. **Window > Rendering > Lighting**を開き、「Generate Lighting」を実行してライトマップを再ベイクしてください。
