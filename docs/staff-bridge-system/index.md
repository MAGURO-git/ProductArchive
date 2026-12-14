# Staff Bridge System

<span class="badge badge--vrc">VRChat World</span>

<div class="product-hero" markdown>
![Staff Bridge System](images/icon.png){ .product-icon }

VRChatワールド用のイベント運営支援ギミック一式です。テレポート・インカム・一斉メッセージ・進行タイマーなどの機能を、スタッフ専用メニュー「SBSメニュー」にまとめています。
</div>

- 商品ページ: [BOOTH](https://maguro-vrc.booth.pm/items/8682451)
- サンプルワールド: [Staff Bridge System Sample（VRChat）](https://vrchat.com/home/world/wrld_01cbbb48-44ce-4761-9baa-6f4ef87fbbfd/info)

!!! info "利用規約について"
    本製品には専用の [Staff Bridge System 利用規約（PDF）](https://drive.google.com/file/d/1udZaWP37aN14rFh5DS4WfA0J7ZAQSaax/view?usp=sharing) が適用されます（全体の区分は [利用規約](../terms.md) を参照）。価格などの販売条件はBOOTHの商品ページをご確認ください。

## できること

スタッフになったプレイヤーの前に、専用のSBSメニューが表示されます。メニューの機能は次の4つに分かれています。

- 移動と連絡: テレポート／インカム／メガホン／一斉メッセージ
- 進行: 共有タイマーと自分用タイマー／ノート／通知ログ／入退室ログ
- 運営: 当日スタッフの追加と削除／ワールド内のギミックへイベントを送るスイッチ／プロップインベントリ（[追加方法](install.md#prop-enable)）
- 各自の調整: 音量・UIサイズ・発話方式・通知ログの位置（再入場後も保持）

ワールド側にはスタッフ限定オブジェクトなどを設置でき、イベントごとの作り込みはUnity上の専用ウィンドウから行います。各機能の詳細、設定ページへの入口、できないことは [機能一覧](features.md) を参照してください。

## 必要環境

| 項目 | 内容 |
|---|---|
| Unity | 2022.3.22f1：対応（動作確認済み） |
| VRChat SDK | Worlds SDK 3（3.10.x以降）：対応（動作確認済み） |
| 上記以外のUnity・SDKバージョン | 未検証（サポート対象外） |
| 必須アセット（別途導入が必要） | [FukuroUdon](https://github.com/mimyquality/FukuroUdon)（GitHub）・動作確認済み3.19.5。VCC / ALCOMから導入できます（手順は[導入](install.md)） |
| 対応プラットフォーム | PC |

!!! tip "当日スタッフへ渡すページ"
    [スタッフの操作ガイド](usage.md) は、ワールド内での操作だけを説明したページです。Unityの用語は出てきません。当日スタッフにはこのURLを渡してください。

## ご購入・導入前の確認事項 { #before-you-buy }

- **他の音声ギミックとの併用不可（排他仕様）**:
  防音室・個室・ボイスゾーンなど、プレイヤーの発話距離や音量を動的に制御する他ギミックとは同時に使用できません。インカム機能か他ギミックのどちらか一方を選択してください。詳細は[運用ガイド](operation.md#incom-power)を参照してください。
- **確認済み動作規模（40人）**:
  40人規模のイベントでの運用実績があります。それを大幅に超える大規模インスタンスでの動作は未確認です。
- **本番前の実機確認**:
  ワールドの構成や他ギミックとの組み合わせによって、動作が変化する場合があります。本番環境で事前に一通りの動作を確認してください。詳細は[本番前の確認](operation.md#pre-event-check)を参照してください。
- **ライセンス区分**:
  個人版（P）とチーム版（T）の区分は [よくある質問（FAQ）](faq.md) を参照してください。専用の利用規約は、このページ上部の案内から確認できます。

## ドキュメントの読み進め方

あなたの役割や目的に合わせてガイドをご案内します。

<div class="guide-nav-grid">
  <a href="install/" class="guide-nav-card">
    <div class="title">ワールド制作者 <span>→</span></div>
    <div class="desc">前提パッケージの導入からセットアップ、Unity上でのカスタマイズ手順を確認できます。</div>
  </a>

  <a href="usage/" class="guide-nav-card">
    <div class="title">当日スタッフ <span>→</span></div>
    <div class="desc">ワールド内でのメニュー操作・インカム・タイマーの使い方をUnity用語なしで説明しています。</div>
  </a>

  <a href="for-developers/" class="guide-nav-card">
    <div class="title">ギミック開発者 <span>→</span></div>
    <div class="desc">自作UdonスクリプトとSBSのスイッチやスタッフ判定を連携させる方法を解説しています。</div>
  </a>

  <a href="faq/" class="guide-nav-card">
    <div class="title">購入前・ライセンス <span>→</span></div>
    <div class="desc">個人・チームライセンスの数えかたや、よくある質問を視覚的にまとめています。</div>
  </a>
</div>

## スタッフの付与について

スタッフの付与方法は「表示名ホワイトリスト」「スタッフ切替スイッチ」「メニューのスタッフ管理タブ」の3通りです。スイッチは触れた本人がスタッフON / OFFできるため、設置場所にはご注意ください。詳しくは [運用ガイド](operation.md#staff-detection) を参照してください。
