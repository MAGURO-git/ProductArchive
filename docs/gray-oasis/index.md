# GRAY OASIS

<span class="badge badge--vrc">VRChat World</span>

<div class="product-hero" markdown>
![GRAY OASIS](images/key-visual.png){ .product-icon }

地下の秘密基地をイメージした、重厚なインダストリアルデザインのVRChat向けワールドです。
</div>

- 商品ページ: [BOOTH](https://maguro-vrc.booth.pm/items/5749183)

## サンプルワールド

実際のワールド空間やライティング、ギミックの動作をVRChat内で体験できます。

- [通常版（Bakeryベイク）](https://vrchat.com/home/world/wrld_a62dd01c-80ad-4bf6-a651-166a0a395482)
- [ビルトインライトマッパー版](https://vrchat.com/home/world/wrld_00fab39d-75bb-4b3f-b7a5-c948db3edf61)

## 主なギミック { #_2 }

ワールド内に設定されている主なギミックです。別途導入が必要なものは、取得元を併記しています。それ以外は商品データにあらかじめ組み込まれています。

- [VizVid](https://github.com/JLChnToZ/VVMW) — 別途導入（GitHub）
- [QvPen](https://vpm.ureishi.net/install) — 別途導入（VPM）
- [[VRCSDK3] Visitors Information Board](https://booth.pm/ja/items/5403376) — 別途導入（BOOTH）
- [VRC Light Volumes](https://github.com/REDSIM/VRCLightVolumes) — 別途導入（GitHub）
- [Smart Mirror](https://booth.pm/ja/items/3292060)
- [VRCPlayersOnlyMirror](https://booth.pm/ja/items/2685621)
- メイン操作パネル（パーティクル、環境音、ポストプロセッシング等）
- ベッド周りスイッチ（ベッドコライダー、掛け布団、ベッド正面ミラー）
- 常時演出（蛍光灯の明滅、リバーブゾーン、フェードイン）

操作場所や同期仕様の詳細は [ギミック一覧](gimmicks.md) を参照してください。

## 必要環境・制作環境

| 項目 | 内容 |
|---|---|
| 制作時Unity | Unity 2022.3.22f1 |
| 制作時SDK | Worlds SDK 3（3.10.6）：対応（動作確認済み） |
| 上記以外のSDKバージョン | 未検証（サポート対象外） |
| ライティング | [Bakery - GPU Lightmapper](https://assetstore.unity.com/packages/tools/level-design/bakery-gpu-lightmapper-122218?locale=ja-JP) でベイク済み（Bakeryを導入していない場合は、ビルトインライトマッパー版のシーンを使用可） |
| 主要シェーダー | [Filamented Standard for Unity](https://booth.pm/ja/items/3250389) |
| 必須アセット（別途導入が必要） | QvPen / VizVid / VRC Light Volumes / Visitors Information Board / Mochies Shaders（導入順序は[導入](install.md)） |
| 対応プラットフォーム | PC |

## ご購入・導入前の確認事項

- **ギミックの動作保証・互換性**:
  制作時点の環境で動作確認済みです。今後のWorlds SDKアップデートへの継続的な対応は保証外です。
- **Bakeryを導入していない場合**:
  同梱のビルトインライトマッパー版シーン（`GrayOasis_builtinLightmapper.unity`）を使用できます。導入後に一度ライトを再ベイクした状態が、意図した見た目です（[ライティングの再ベイク](customize.md)）。
- **利用規約**:
  ワールドの利用条件は [利用規約](../terms.md) に準拠します。

## ドキュメント一覧

- [導入](install.md) — 必須アセットの準備、パッケージのインポート、シーンの展開とアップロード手順
- [ギミック一覧](gimmicks.md) — 各スイッチ・ミラー・ビデオプレイヤーの位置と操作仕様
- [ライティングの再ベイク](customize.md) — Bakeryとビルトインライトマッパーでの再ベイク手順
- [トラブルシューティング](troubleshoot.md) — マテリアルがピンク色になる場合と、部屋が暗い場合の対処
- [使用アセット](credits.md) — 同梱・使用アセットのクレジット
- [更新履歴](changelog.md) — バージョン履歴
- [開発状況](roadmap.md) — 開発中・対応予定の機能
