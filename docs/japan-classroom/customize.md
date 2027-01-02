# 夕方シーンの光調整

夕方シーン（`Classroom_Evening.unity`）の西日とライトシャフトを調整する方法です。

---

## 太陽光と西日の設定パラメータ

Hierarchyの`Sun`（Directional Light）を選択して調整します。

| パラメータ | 内容 |
|---|---|
| Color | 光の色。赤みやオレンジを強めると夕景の印象が強くなります。 |
| Intensity | 光の強さ |
| TransformのRotation | 光が差し込む角度。影の向きも変わります。 |

!!! note "`Sun`を変更した後はライトを再ベイクします"
    ベイク済みの間接光は自動では更新されません。**Window > Rendering > Lighting**を開き、**Generate Lighting**を実行します。

---

## ライトシャフトの設定パラメータ

Hierarchyの`LightShaft`にある2つの子オブジェクト（`Particle System`、`Particle System_01`）を選択して調整します。

| パラメータ | 内容 |
|---|---|
| TransformのRotation | 光の筋の向き。`Sun`の向きに近づけると自然に見えます。 |
| Start ColorとColor over Lifetimeのそれぞれのアルファ | 光の筋の濃さ |
