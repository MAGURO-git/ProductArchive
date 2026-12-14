# Apartment for VRC

<span class="badge badge--vrc">VRChat World</span>

<div class="product-hero" markdown>
モダンで落ち着いた高級マンション・アパートの一室をイメージしたVRChat向けワールドです。リビング、ベッドルーム、バスルームを備え、購入者を含む2名までデータを共有して制作できる「シェア可能ライセンス」に対応しています。
</div>

- 商品ページ: [BOOTH](https://maguro-vrc.booth.pm/items/1509768)

## サンプルワールド

部屋の広さや家具の質感、落ち着いた照明の雰囲気をVRChat内で体験できます。

- [Apartment for VRC（VRChat）](https://vrchat.com/home/world/wrld_fbc99e97-1a85-4f5d-b3e3-80d800823322)

## 主なギミック { #_2 }

ワールド内に設定されている主なギミック・設備です。別途導入が必要なものは、取得元を併記しています。それ以外は商品データにあらかじめ組み込まれています。

- [iwaSync3](https://booth.pm/ja/items/2666275) — 別途導入（BOOTH）
- [Crystal Water FX](https://tsunamoo.booth.pm/items/3469326) — 別途導入（BOOTH）
- [UdonToolkit](https://github.com/orels1/UdonToolkit/releases) — 別途導入（GitHub）
- 個別照明スイッチ（リビング、ベッドルーム、バスルーム）
- 玄関ドア開閉
- 各種ミラー
- 環境BGM

操作仕様の詳細は [ギミック一覧](gimmicks.md) を参照してください。

## 必要環境・制作環境

| 項目 | 内容 |
|---|---|
| 制作時Unity | Unity 2019.4.31f1（制作・Worlds SDK 3対応当時）：対応（動作確認済み） |
| 制作時SDK | Worlds SDK 3（当時のスタンドアロン版 / UdonSharp v0.20.3）：対応（動作確認済み） |
| 上記以外のUnity・SDKバージョン | 未検証（サポート対象外） |
| ワールド容量 | 約85MB |
| 必須アセット（別途導入が必要） | UdonToolkit / iwaSync3 / Crystal Water FX（導入順序は[導入ガイド](install.md)） |
| 対応プラットフォーム | PC |

## ご購入・導入前の確認事項

- **旧環境制作・ギミックの動作保証**:
  制作時点（Unity 2019 / スタンドアロン版Worlds SDK 3 / UdonSharp v0.20）の環境に基づいています。現行のVCC環境（Unity 2022 / 最新Worlds SDK）ではパッケージ仕様やUdonToolkitの差異により一部ギミックが動作しない可能性があり、現行環境での動作や追従アップデートは保証外です。
- **2名までの制作データ共有に対応**:
  購入者本人を含む「2名まで」であれば、同じデータを共有して共同制作できます（追加購入不要）。3名以上のチームで共有する場合は、人数分の購入が必要です。
- **同梱再配布アセットの制限**:
  本製品には他の制作者様によるテクスチャ・BGM・効果音が含まれています。これらの再配布素材は改変できません。また、一部の素材はR-18/R-18Gコンテンツでの利用が認められていません（一覧は[使用アセット](credits.md)）。
- **利用規約**:
  本製品には専用の規約が適用されます。詳細は [Apartment for VRC 利用規約](terms.md) をご確認ください。

## ドキュメント一覧

- [導入ガイド](install.md) — 必須アセットの導入順序、unitypackageのインポートとアップロード手順
- [ギミック一覧](gimmicks.md) — メディアプレイヤーや照明スイッチ、水面エフェクトの仕様
- [トラブルシューティング](troubleshoot.md) — VCC環境でのコンパイルエラーや水シェーダーの解決策
- [使用アセット](credits.md) — 同梱再配布アセットの一覧と利用条件
- [利用規約](terms.md) — 本製品専用の利用規約全文
- [更新履歴](changelog.md) — バージョン履歴
