# カスタマイズ

---

## 展示物のサイズとアニメーション連動

背の高いアバターや大型のメカモデルを展示する場合、ハッチが開ききる前にモデルの頭頂部が床を貫通することがあります。次の方法で調整できます。

1. **モデルのスケール調整**: 展示オブジェクトの`Transform`の`Scale`を空間に収まるサイズに変更します。
2. **初期Y座標の調整**: 展示オブジェクト（`DisplayObjectHERE!!　昇降するオブジェクトを子に配置`の子）のローカルY座標を下げ、ハッチの下に隠れる位置にします。下げた分は上昇後の位置も低くなるため、上昇後と下降後の両方の位置を確認してください。
3. **アニメーションの微調整**: `Assets/MGR/SF-Room/animation/`の`lift_Open.anim`と`lift_Close.anim`でハッチの開閉と展示台（`UpDownFloor`）の昇降のタイミングを変更できます。同じファイルでリフト横の画面、コライダー、ライト、効果音も切り替えています。タイミングを変えるときはこれらのキーも確認してください。

---

## スポットライトの調整

1. Hierarchyで`RealtimeSpotLight`の子オブジェクト（`Spot Light LeftFront` / `Spot Light RightFront` / `Spot Light LeftBack` / `Spot Light RightBack`）を選択します。
2. Inspectorの`Light`で次の項目を変更します。
    - `Color`: ライトの色
    - `Intensity`: 照度
    - `Spot Angle`: 照らす範囲の角度
3. 4つのライトの見え方をそろえる場合は、それぞれに同じ値を設定します。
