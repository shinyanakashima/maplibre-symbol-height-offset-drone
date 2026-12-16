:::note info
この記事は [MapLibre Advent Calendar 2026](https://qiita.com/advent-calendar/2026/maplibre) の16日目の記事です
:::

https://qiita.com/advent-calendar/2026/maplibre

ここ2, 3年で、ドローンの自動航行のハードルは一気に上がってしまいました。
- 以前は、オルソ画像（空撮写真を組み合わせた一枚の巨大画像）を作るための自動航行は、10万ちょいの機体でもできました
- いまは選択肢がほとんど無くなってしまい（[dronelink](https://www.dronelink.com/) + DJI Mini3の組み合わせくらい？）、100万円前後の産業用ドローンが必要になってしまいました。
- だから、自分で作れるものは自分で作りましょう！
- ということで、飛行計画ファイル（DJI の KMZ / WPML）を、MapLibre GL JS の `symbol-height-offset` を使って地図の上の空中に表示してみました
- 表示そのものより「その高さは何から測った高さなのか」をそろえる部分に手間がかかったので、そのあたりを中心に書きます。

DEMO
https://shinyanakashima.github.io/maplibre-symbol-height-offset-drone/

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/30994/2a8db0ba-e9ee-4790-812e-78f22061fcc0.png)


## 1. MapLibre GL JS v6.6 で追加された機能
まず、v6.6.0 で、symbol レイヤーに次の 2 つのレイアウトプロパティが入りました。

| プロパティ | 内容 |
|---|---|
| `symbol-height-offset` | シンボルを置く高さ（m）。data-driven（feature の属性を参照できる） |
| `symbol-height-anchor` | 高さの基準。`ground`（地表から、既定）/ `absolute`（海面から） |

これまで MapLibre でアイコンを「空中」に置くには、Custom Layer で自前で描くか、`fill-extrusion` で柱を立てるなど工夫が必要でしたが、v6.6 からは普通の symbol レイヤーで、アイコンや文字を高さ付きで置けます。

なお、スタイル仕様書の sdk-support 表では `symbol-height-anchor` の JS 対応が issue へのリンクのままですが、npm の 6.6.0 のソースにはすでに実装が入っています！
また 6.8.0 で、高い位置のシンボルが画面外のタイルに属していても読み込まれるようにする修正が入っています。今回は 6.19.0 を使っています。

## 2. symbol-height-offset の仕組み

使い方は普通のレイアウトプロパティと同じです。

```js
map.addLayer({
  id: 'waypoints',
  type: 'symbol',
  source: 'mission',
  layout: {
    'icon-image': 'wp',
    'symbol-height-offset': ['get', 'heightAGL'], // 👈ココ
    'symbol-height-anchor': 'ground',
    'icon-allow-overlap': true,
  },
});
```

実際にどの高さに置かれるかは、ソースの [`src/symbol/symbol_elevation.ts`](https://github.com/maplibre/maplibre-gl-js/blob/v6.19.0/src/symbol/symbol_elevation.ts#L21-L29) を読むのが早いです。

```ts
export function getSymbolElevation(getElevation, x, y, heightOffset, heightAnchorGround) {
    if (!heightAnchorGround) {
        return heightOffset;                 // absolute
    }
    if (!getElevation) {
        return heightOffset !== 0 ? heightOffset : undefined;  // Terrain なし
    }
    return getElevation(x, y) + heightOffset;  // ground
}
```

まとめると次のとおりです。

| | Terrain あり | Terrain なし |
|---|---|---|
| `ground` | 描画中の地形の高さ + offset | 0 + offset |
| `absolute` | offset | offset |

`getElevation` は地形の誇張（exaggeration）を掛けた後の値なので、offset 自体は誇張されません。この点は後で効いてきます。

## 3. DJI WPML ってなに？

DJI の業務用ドローン（[Matrice シリーズ](https://enterprise.dji.com/jp/matrice-4-series)、[Mavic 3 Enterprise シリーズ](https://enterprise.dji.com/jp/mavic-3-enterprise)など）では、どこをどういう感じで飛ばすという「飛行計画」データを作っておくと、現場での操縦の大半を自動化できます。そのデータは、WPML（WayPoint Markup Language）という KML を拡張した形式で、プロポに保存されます。ファイルの実体は `.kmz`（中身は ZIP）です。

```
mission.kmz
└─ wpmz/
   ├─ template.kml    編集用のテンプレート（測量エリア、重複率など）
   └─ waylines.wpml   機体が実際に実行する経路
```

今回見るのは `waylines.wpml` のこの部分です。

```xml
<Folder>
  <wpml:executeHeightMode>relativeToStartPoint</wpml:executeHeightMode>
  <wpml:waylineId>0</wpml:waylineId>
  <wpml:autoFlightSpeed>6</wpml:autoFlightSpeed>
  <Placemark>
    <Point><coordinates>143.04,42.6745</coordinates></Point>
    <wpml:index>0</wpml:index>
    <wpml:executeHeight>150</wpml:executeHeight>
    <wpml:waypointSpeed>6</wpml:waypointSpeed>
  </Placemark>
</Folder>
```

`executeHeight` の基準は `executeHeightMode` で決まり、[仕様](https://developer.dji.com/doc/cloud-api-tutorial/en/api-reference/dji-wpml/waylines-wpml.html)では次の 3 つです。

| executeHeightMode | 意味 |
|---|---|
| `WGS84` | 楕円体高 |
| `relativeToStartPoint` | 離陸地点からの高さ |
| `realTimeFollowSurface` | リアルタイム地表追従（M3E/M3T/M3M のみ） |

どれも「その地点の地表からの高さ」ではありません。ここが今回の本題です。

## 4. 空中ウェイポイントの表示

:::note warn
今回のアプリでは、KMZ の展開は JSZip、XML の解析はブラウザ標準の DOMParser で行い、ファイルはサーバーに送っていません。
:::

`waylines.wpml` のウェイポイントを GeoJSON の Point にし、高さを属性に入れて `['get', 'heightAGL']` で参照します。Three.js で同じ高さに線を引いてみると、シンボルの位置と線の頂点がきれいに一致しました。

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/30994/10a161d6-9cb9-4dd1-a27a-c9fe152a360a.png)


真上から見ても、透視投影なので画面の端の方では空中の点が地表の位置から少し外側にずれて見えます。

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/30994/a416a492-ae18-4eb6-9466-d266a8874c4e.png)

アイコンの衝突判定は画面上の位置で行われるので、高さの違う点同士でも画面で重なれば片方が消えます。空中の点は視点で大きく動くため、`icon-allow-overlap: true` にして、`symbol-sort-key` で高い点を手前に描くようにしました。

## 5. symbol-height-offset に渡す高さの決め方

### データの「高さ」は何から測った高さか

位置情報に付いている高さには、測り始めの面がいくつかあります。

| 高さの種類 | 測り始め | 例 |
|---|---|---|
| 対地高度（AGL） | その地点の地表 | 地表から 50m |
| 標高（海抜） | 平均海面（ジオイド） | 地図や DEM の高さ |
| 楕円体高 | 地球を近似した楕円体 | GNSS（GPS）の生の高さ、DJI WPML の `WGS84` |
| 相対高度 | ある基準点 | 離陸地点からの高さ、気圧高度計の高さ |

一方、`symbol-height-anchor` で選べるのは「地表から（`ground`）」と「海面から（`absolute`）」の 2 つだけです。そのまま渡せるのは対地高度と標高だけで、それ以外は換算が必要です。

| データの高さ | 渡し方 | 換算に必要なもの |
|---|---|---|
| 対地高度 | `ground` にそのまま | なし |
| 標高 | `absolute` にそのまま | なし |
| 楕円体高 | 標高に直して `absolute` | ジオイド高（標高 = 楕円体高 − ジオイド高） |
| 相対高度 | 基準点の標高を足して `absolute` | 基準点の標高 |

`ground` で使いたい場合は、どれも一度標高にしてから、その地点の地表の標高を引いて対地高度にします。

### そのまま渡すと何が起きるか

DJI WPML の離陸地点相対高度で試してみました。帯広市の南、拓成町付近の谷で離陸して、西の尾根に向かう計画です。高さは離陸地点相対 150m です。

この値をそのまま `ground` に入れると、すべての点が地表から 150m 上に並びます。見た目は良さそうですが、実際には、離陸地点の標高は 226m、尾根の WP の地表は 410m と 419m あります。

```
AGL = 離陸地点の標高 + 離陸地点相対高度 − ウェイポイント地点の地表標高
    = 225.9 + 150 − 419.4
    = −43.5 m
```

地面の中です。換算してから渡すと、この 2 点は地形に隠れて見えなくなります。高さの種類を取り違えると、危ないデータほど安全そうに見えてしまいます。

| Terrain あり | Terrain なし |
|---|---|
| ![](./images/terrain-on.jpg) | ![](./images/terrain-off.jpg) |

楕円体高も同じで、帯広付近ではジオイド高が約 29.5m あるため、そのまま `absolute` に入れると 30m 近く高く表示されます。換算に必要な値が分からないときは、間違った高さで空中に置くより、地表に置いて「高さ不明」と分かるようにしておくほうが安全です。

### ground と absolute のどちらを使うか

標高まで出せたら、あとは `ground` と `absolute` のどちらで渡すかです。

`absolute` は標高をそのまま渡せるので、点ごとに地表の標高を調べる必要がありません。地形より下の点も自然に隠れます。ただし Terrain を切ると、平らな地図から標高分（このサンプルでは 376m）浮いてしまいます。

![absolute・Terrain なし](./images/absolute-terrain-off.jpg)

また、2 章で見たとおり offset は誇張されないので、地形を誇張すると `absolute` の点は地形に埋もれます。`ground` の点は地表との間隔を保ったまま持ち上がります。

| ground（誇張 ×2） | absolute（誇張 ×2） |
|---|---|
| ![](./images/exaggeration-ground.jpg) | ![](./images/exaggeration-absolute.jpg) |

まとめるとこうなります。

| | `ground` | `absolute` |
|---|---|---|
| 渡す値 | 対地高度（点ごとに地表の標高が必要） | 標高 |
| Terrain なし | 平面から対地高度だけ浮く | 平面から標高分浮く |
| 地形の誇張 | 地表との間隔を保つ | 地形に埋もれる |
| 向いている場面 | Terrain の切り替えや誇張がある画面 | 3D 表示で固定、誇張なし |

### 地表の標高をどこから取るか

`ground` で使う場合や、相対高度の基準点の標高を出す場合は、地表の標高が要ります。ここで気をつけたいのは 3 つです。

- **Terrain と同じ DEM を使う。** 別の DEM の値で対地高度を出すと、描画される地形とずれます。基準点と各点の標高を同じ DEM から取れば、DEM の鉛直基準の違いも引き算で消えます。
- **`map.queryTerrainElevation()` は換算には使いにくい。** 描画中のタイルの値を返すので、ズームによって値が変わります（Terrain は表示ズームより 1 段粗いタイルを読みます）。Terrain を切ると `null` になります。換算には DEM のタイルを直接読み、`queryTerrainElevation()` は確認用にするのが無難です。
- **DEM の細かさで結果が変わる。** 国土地理院の[標高タイル](https://maps.gsi.go.jp/development/ichiran.html#dem)の 10m メッシュと 5m メッシュ（航空レーザ測量）を比べると、起伏のある場所では 15m 違う点がありました。地表すれすれの高さを確かめるなら、細かい DEM を使うのがおすすめです。

### 基準点が分からないとき

相対高度は、基準点の標高が分からないと位置が決まりません。DJI WPML には参考の離陸地点 `takeOffRefPoint` を書く欄がありますが、仕様には「実行時は実際の離陸地点が優先される」とあります。計画と違う場所から飛ばせば、空中の高さ全体がずれます。

手元の Mavic 3M の飛行計画 121 件を読み込んでみると、119 件が離陸地点相対で、`takeOffRefPoint` が入っていたのは 26 件だけでした。実際のデータでは、基準点が分からないことのほうが多いと考えておいたほうがよさそうです。表示するときは基準点を利用者に指定してもらう、飛行後ならログに残る実際の離陸地点を使う、といった手当てが必要です。

## 6. 3D 飛行経路への拡張

MapLibre の line レイヤーは高さを持てず、地表に沿って描かれます。空中の点を結ぶ線は Custom Layer で描く必要があるので、ここだけ Three.js（`Line2`）を使いました。

| 2D（line レイヤー） | 2D + 3D |
|---|---|
| ![](./images/route-2d.jpg) | ![](./images/terrain-on.jpg) |

v6 で一つはまったのが行列です。`render(gl, options)` の `options.modelViewProjectionMatrix` はワールドピクセル座標用で、`MercatorCoordinate`（0〜1）で頂点を置くなら `options.defaultProjectionData.mainMatrix` を使います。前者を使うと何も表示されず、しばらく悩みました。

```ts
render(gl, options) {
  const mvp = new THREE.Matrix4().fromArray(options.defaultProjectionData.mainMatrix);
  const model = new THREE.Matrix4()
    .makeTranslation(origin.x, origin.y, origin.z)
    .scale(new THREE.Vector3(s, -s, s));   // s = origin.meterInMercatorCoordinateUnits()
  camera.projectionMatrix = mvp.multiply(model);
  renderer.resetState();
  renderer.render(scene, camera);
}
```

`renderingMode: '3d'` にすると MapLibre の深度バッファを共有するので、尾根の下をくぐる区間は地形に隠れます。なお、この線はウェイポイント間を直線で結んだだけのもので、実際の飛行軌跡ではありません。

おまけで、ウェイポイント間を移動するドローンのアイコンも付けました。これも symbol レイヤーで、毎フレーム `setData` で位置と `heightAGL` を更新しているだけです。

## 7. わかった symbol-height-offset の挙動

| 確認したこと | 結果 |
|---|---|
| 属性による高さ指定 | `['get', ...]` で WP ごとに異なる高さに置ける |
| Terrain あり / なし（ground） | 地形 + offset / 0 + offset |
| absolute | 地形を無視。Terrain なしでは標高分浮く |
| 地形の誇張 | offset は誇張されない。absolute の点は埋もれる |
| 地表より下の点 | 地形に隠れて表示されない |
| クリック判定 | 空中に描かれた位置で当たる |
| ピッチ 0° | 透視投影で画面端の点は外側にずれる |
| 重なり | 画面上の位置で判定される |

## 8. まとめ

- `symbol-height-offset` のおかげで、空中の点を symbol レイヤーだけで表現できるようになりました。属性で高さを渡せるので、GeoJSON を作るだけで済みます。
- 一方で、渡す値の基準をそろえるのは使う側の仕事です。`ground` には対地高度、`absolute` には標高を渡します。楕円体高や相対高度はそのまま渡さず、ジオイド高や基準点の標高を使って換算します。DJI WPML の高さは「離陸地点から」や「楕円体から」で、そのまま入れると起伏のある場所では地面の中のウェイポイントを見逃します。
- `ground` と `absolute` は、Terrain の切り替えや誇張を使うかどうかで向き不向きがあります。地表の標高は Terrain と同じ DEM から取ります。
- 高さ付きの線はまだ Custom Layer の出番です。

### 参考

- [MapLibre Style Spec: symbol-height-offset / symbol-height-anchor](https://maplibre.org/maplibre-style-spec/layers/#symbol-height-offset)
- [DJI Cloud API Documentation: DJI WPML](https://developer.dji.com/doc/cloud-api-tutorial/en/api-reference/dji-wpml/overview.html)
- [国土地理院: 地理院タイル一覧](https://maps.gsi.go.jp/development/ichiran.html)
- [国土地理院: ジオイド高計算](https://vldb.gsi.go.jp/sokuchi/surveycalc/geoid/calcgh/calc_f.html)
- ソース: https://github.com/shinyanakashima/maplibre-symbol-height-offset-drone
