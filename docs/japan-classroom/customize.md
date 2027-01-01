# 夕方シーンの光調整

夕方シーン（`Classroom_Evening.unity`）の西日の角度と窓から差し込むライトシャフトを調整する手順です。

---

## 太陽光と西日の設定パラメータ

Hierarchyの`Sun`（Directional Light）を選択して調整します。

| パラメータ | 内容 |
|---|---|
| Color | 光の色。赤みやオレンジを強めると夕景の印象が強くなります。 |
| Intensity | 光の強さ |
| TransformのRotation | 光が差し込む角度。変えると影の向きも変わります。 |

!!! note "変更後はライトを再ベイクします"
    ベイク済みの間接光はパラメータを変えても更新されません。変更後に**Window > Rendering > Lighting**の**Generate Lighting**で再ベイクします。

---

## ライトシャフトの設定パラメータ

Hierarchyの`LightShaft`の子オブジェクト（`Particle System`、`Particle System_01`）を選択して調整します。窓から差し込む光の筋はこの2つのParticle Systemで表現しています。

| パラメータ | 内容 |
|---|---|
| TransformのRotation | 光の筋の向き。`Sun`の向きに近づけると自然な光の筋になります。 |
| 色のアルファ | 光の筋の濃さ。Particle Systemの色（Start Color、Color over Lifetime）のアルファで調整します。 |
