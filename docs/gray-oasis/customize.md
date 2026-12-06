# ライティングの再ベイク

内装の改変やオブジェクトを追加した場合に、ライティングを再計算（ベイク）する手順です。

---

## Bakery でベイクする場合

Bakery - GPU Lightmapperを導入している場合の推奨設定です。

![Bakeryの設定](images/bakery-settings.png)

1. メニューバーの**Bakery > Render Lightmap**を開きます。
2. **Render Mode**や**Resolution**をシーンの規模に合わせて調整します（既定値は同梱設定を参照）。
3. **Render**を実行してベイクを開始します。

---

## ビルトインライトマッパーでベイクする場合

ビルトインライトマッパー版のシーンは、Unity標準のProgressive CPU/GPU Lightmapperで再ベイクします。導入後に一度再ベイクした状態が、意図した見た目です。

1. **Window > Rendering > Lighting**を開きます。
2. **Generate Lighting**を実行してベイクを開始します。
