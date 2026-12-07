# カスタマイズ

---

## 展示物のサイズとアニメーション連動

背の高いアバターや大型のメカモデルを展示する場合、ハッチが開ききる前にモデルの頭頂部が床を貫通することがあります。

1. **モデルのスケール調整**: 展示オブジェクトのTransform Scaleを空間に収まるサイズに調整します。
2. **初期Y座標の調整**: `DisplayObjectHERE!!　昇降するオブジェクトを子に配置`の子オブジェクトにした展示オブジェクトのローカルY座標を下げ、ハッチの下に隠れるように調整します。
3. **アニメーションの微調整**: リフト上昇のAnimator Controllerで、ハッチ開閉とリフト上昇のタイミングを調整できます。

---

## スポットライトの調整

1. Hierarchyで`RealtimeSpotLight`の子オブジェクト（`Spot Light LeftFront` / `Spot Light RightFront` / `Spot Light LeftBack` / `Spot Light RightBack`）を選択します。
2. **Lightコンポーネント**:
   - `Color`: ライトの色を変更します。
   - `Intensity`: 照度を変更します。
   - `Spot Angle`: 照らす範囲の角度を変更します。
   - 4つすべてを変更する場合は、それぞれ同じ値を設定します。
