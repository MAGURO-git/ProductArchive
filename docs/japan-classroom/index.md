# Japan Classroom

<span class="badge badge--vrc">VRChat World</span>

<div class="product-hero" markdown>
日本の高校の教室をイメージしたVRChat向けワールドです。朝・夕・夜の3つの独立したシーンを同梱しています。窓の外には、校庭、別棟、並木、街並みが広がります。チョークで書ける黒板や、触れる小道具を備えています。
</div>

- 商品ページ: [BOOTH](https://maguro-vrc.booth.pm/items/5464478)

## サンプルワールド

時間帯ごとの光と空気感を、VRChat内で確認できます。

- [朝シーン（ASA）](https://vrchat.com/home/world/wrld_9fc456f8-753a-4a23-ac02-cbb1f4650fdd) — 青空と日差しが入る朝の教室
- [夕方シーン（YU）](https://vrchat.com/home/world/wrld_b3bc231e-bee7-400a-98f9-f31b45a05919) — 西日と窓からのライトシャフト（光条）が入る夕方の教室
- [夜シーン（YORU）](https://vrchat.com/home/world/wrld_6b904d32-3355-49b8-a694-74389c4dcecc) — 月明かりが差し込み、照明を3段階に切り替えられる放課後の教室

<!-- 要確認: サンプルワールド。夜シーンの説明は、公開中の1.0.1のサンプルワールドではなく1.1.0の内容。サンプルを1.1.0へ更新してから公開する -->
<!-- 要確認: 朝・夕方シーンの説明（青空と日差し、西日とライトシャフト）が、窓の外の空を作り直した後の見え方と合っているか（スクリーンショットで確認） -->

## ギミック

特記のないものは同梱済みです。

- [VizVid](https://github.com/JLChnToZ/VVMW) — 別途導入（VPM）
- [KineL Player Counter](https://vpm.niri.la/howtouse/) — 別途導入（VPM）
- [TextMesh Pro VRC Fallback Font JP](https://github.com/Narazaka/tmp-fallback-fonts-jp) — 別途導入（VPM）。操作メニューと出席名簿の文字に使用
- 操作メニュー（ミラー、ポストプロセッシング、パーティクル、動画プレイヤーの切り替えとリセット）
- チョークで書ける黒板（前後2枚、チョーク入れ付き）
- 出席名簿
- ロッカー
- つかめる小道具
- 壁のスイッチ（エアコン、扇風機、蛍光灯。夜のシーンは照明を3段階に切り替え）

操作方法と同期仕様は[ギミック一覧](gimmicks.md)を参照してください。

## 必要環境・制作環境

| 項目 | 内容 |
|---|---|
| 制作時Unity | Unity 2022.3.22f1 |
| 制作時SDK | Worlds SDK 3（3.10.6） |
| ワールド容量 | 朝`<容量>`MB / 夕`<容量>`MB / 夜`<容量>`MB（圧縮後） |
| 必須アセット | [VizVid](https://github.com/JLChnToZ/VVMW) / [KineL Player Counter](https://vpm.niri.la/howtouse/) / [TextMesh Pro VRC Fallback Font JP](https://github.com/Narazaka/tmp-fallback-fonts-jp)（[導入ガイド](install.md)） |
| プラットフォーム | PC専用 |

<!-- 要確認: ワールド容量 -->

## ご購入・導入前の確認事項

- 動作保証:
  制作時の環境で動作確認済みです。今後のWorlds SDKアップデートへの継続的な追従は保証外です。
- 旧版を導入済みの場合:
  旧版（1.0.1以前）を導入したプロジェクトには上書きせず、新しいプロジェクトにインポートしてください（[導入ガイド](install.md)）。
- ライティング:
  VRC Light Volumesには対応していません。
- シーンごとのアップロード:
  朝・夕・夜は別々のシーンです。アップロードしたい時間帯のシーンを開いてビルドしてください。
- 利用規約:
  ワールドの利用条件は[利用規約](../terms.md)に準拠します。

## ドキュメント一覧

- [導入ガイド](install.md) — zipの展開、必須アセットの導入からアップロードまで
- [ギミック一覧](gimmicks.md) — 操作メニュー、黒板とチョーク入れ、出席名簿、ロッカー、つかめる小道具、壁のスイッチの操作方法と仕様
- [夕方シーンの光調整](customize.md) — 西日の角度やライトシャフトの調整方法
- [トラブルシューティング](troubleshoot.md) — よくある不具合と解決策
- [使用アセット](credits.md) — 同梱・使用アセットのクレジット
- [更新履歴](changelog.md) — バージョン履歴
- [開発状況](roadmap.md) — 開発中・対応予定の機能
