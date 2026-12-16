# MapLibre GL JS v6.6の新機能「symbol-height-offset」でDJI WPMLの飛行計画を3D可視化してみた

この記事は MapLibre Advent Calendar 2026 の ○日目の記事です。

ドローンの自動航行で使う飛行計画ファイル（DJI の KMZ / WPML）を、MapLibre GL JS の `symbol-height-offset` を使って地図の上の空中に表示してみました。やってみると、表示そのものより「その高さは何から測った高さなのか」をそろえる部分に手間がかかったので、そこを中心に書きます。

- デモ: https://shinyanakashima.github.io/maplibre-symbol-height-offset-drone/
- ソース: https://github.com/shinyanakashima/maplibre-symbol-height-offset-drone

![デモ画面](./images/hero.jpg)

## 1. MapLibre GL JS v6.6 で追加された機能

v6.6.0 で、symbol レイヤーに次の 2 つのレイアウトプロパティが入りました。

| プロパティ | 内容 |
|---|---|
| `symbol-height-offset` | シンボルを置く高さ（m）。feature の属性を参照できる |
| `symbol-height-anchor` | 高さの基準。`ground`（地表から、既定）/ `absolute`（海面から） |

これまで MapLibre でアイコンを空中に置くには、Custom Layer（WebGL で自分で描画するレイヤー）を使うか、`fill-extrusion` で柱を立てるくらいしか方法がありませんでした。v6.6 からは普通の symbol レイヤーで、アイコンや文字を高さ付きで置けます。

この機能は、2021 年に立てられた issue「[スタイルのプロパティで地物の高度を指定したい](https://github.com/maplibre/maplibre-gl-js/issues/644)」から始まっています。航空機の航跡、屋内の階ごとのルート案内、気球の GPS 記録など、地表に貼り付いた表現では困る用途が寄せられ、MapLibre Native 側でもドローンの可視化を例にした要望が出ていました。5 年近くかかって [#7827](https://github.com/maplibre/maplibre-gl-js/pull/7827) で実装され、v6.6.0 に入りました。対象は symbol だけで、高さ付きの線はまだありません。

今回は v6.19.0 を使いました。6.8.0 で、高い位置のシンボルの下のタイルが読み込まれずに消える問題が直っています。

## 2. symbol-height-offset の仕組み

使い方は普通のレイアウトプロパティと同じです。

```js
map.addLayer({
  id: 'waypoints',
  type: 'symbol',
  source: 'mission',
  layout: {
    'icon-image': 'wp',
    'symbol-height-offset': ['get', 'heightAGL'],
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

まとめると次のとおりです。Terrain は地図に起伏を付けて 3D で表示する機能です。

| | Terrain あり | Terrain なし |
|---|---|---|
| `ground` | 描画中の地形の高さ + offset | 0 + offset |
| `absolute` | offset | offset |

`getElevation` は地形の誇張（exaggeration）を掛けた後の値なので、offset 自体は誇張されません。この点は後で効いてきます。

## 3. DJI WPML とは

DJI の業務用ドローン（Matrice シリーズ、Mavic 3 Enterprise シリーズなど）の飛行計画は、WPML（WayPoint Markup Language）という、KML を拡張した形式で保存されます。ファイルは `.kmz`（中身は ZIP）です。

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

ウェイポイント（WP）ごとの高さ `executeHeight` の基準は `executeHeightMode` で決まり、[仕様](https://developer.dji.com/doc/cloud-api-tutorial/en/api-reference/dji-wpml/waylines-wpml.html)では次の 3 つです。

| executeHeightMode | 意味 |
|---|---|
| `WGS84` | 楕円体高（地球を近似した楕円体の面からの高さ） |
| `relativeToStartPoint` | 離陸地点からの高さ |
| `realTimeFollowSurface` | リアルタイム地表追従（M3E/M3T/M3M のみ） |

どれも「その地点の地表からの高さ」（AGL）ではありません。ここが今回の本題です。

## 4. KMZ の読み込みと解析

KMZ の展開は JSZip、XML の解析はブラウザ標準の DOMParser で行い、ファイルはサーバーに送りません。

注意したのは名前空間です。WPML の名前空間 URI は `http://www.dji.com/wpmz/1.0.2`、`1.0.6` のようにバージョンが入っていて、ファイルによって違います。そこで要素は「直下の子要素のローカル名」で探すことにしました。子孫まで検索すると、撮影アクションの中の要素などを拾ってしまうためです。

```ts
function child(el: Element | null, localName: string): Element | null {
  if (!el) return null;
  for (const c of Array.from(el.children)) {
    if (c.localName === localName) return c;
  }
  return null;
}
```

もう一つ、`template.kml` の離陸地点 `wpml:takeOffRefPoint` は「緯度,経度,楕円体高」の順で書かれています。KML の `coordinates`（経度,緯度）と逆なので、うっかりすると離陸地点が海の上に飛びます。

## 5. 空中ウェイポイントの表示

WP を GeoJSON の Point にし、高さを属性に入れて `['get', 'heightAGL']` で参照します。Three.js で同じ高さに線を引いてみると、シンボルの位置と線の頂点がきれいに一致しました。

![平坦な地形](./images/pitch-75.jpg)

真上から見ても、透視投影なので画面の端の方では空中の点が地表の位置から少し外側にずれて見えます。

![ピッチ 0°](./images/pitch-0.jpg)

アイコンの衝突判定は画面上の位置で行われるので、高さの違う点どうしでも画面で重なれば片方が消えます。空中の点は視点によって大きく動くため、`icon-allow-overlap: true` にして、`symbol-sort-key` で高い点を手前に描くようにしました。

## 6. Terrain と高度基準の問題

### 離陸地点相対高度は「地表からの高さ」ではない

帯広市の南、拓成町付近の谷で離陸して、西の尾根に向かう計画を作りました。高さは離陸地点相対 150m です。

この値をそのまま `symbol-height-offset`（ground）に入れると、すべての点が地表から 150m 上に並びます。見た目は安全そうです。

実際には、離陸地点の標高は 226m、尾根の WP の地表は 410m と 419m あります。

```
AGL = 離陸地点の標高 + 離陸地点相対高度 − ウェイポイント地点の地表標高
    = 225.9 + 150 − 419.4
    = −43.5 m
```

地面の中です。換算してから表示すると、この 2 点は地形に隠れて見えなくなります。

| Terrain あり | Terrain なし |
|---|---|
| ![](./images/terrain-on.jpg) | ![](./images/terrain-off.jpg) |

標高は国土地理院の[標高タイル](https://maps.gsi.go.jp/development/ichiran.html#dem)（DEM、数値標高モデル）から取りました。MapLibre の `raster-dem` は地理院タイルの形式（2 の補数・無効値あり）をそのまま読めないので、`addProtocol` で Terrarium 形式に変換して渡しています。離陸地点と WP の標高を同じ DEM から取れば、DEM の高さの基準は引き算で消えます。

### absolute を使う方法

`absolute` なら「離陸地点の標高 + 相対高度」をそのまま渡せば済み、WP ごとに地表標高を調べる必要がありません。地形より下の点は自然に隠れます。

![absolute・Terrain なし](./images/absolute-terrain-off.jpg)

ただし Terrain を切ると、平らな地図から標高分（このサンプルでは 376m）浮いてしまいます。また地形を誇張すると、`absolute` の点は誇張された地形に埋もれます。

| ground（誇張 ×2） | absolute（誇張 ×2） |
|---|---|
| ![](./images/exaggeration-ground.jpg) | ![](./images/exaggeration-absolute.jpg) |

Terrain の有無や誇張を切り替える画面では `ground` と換算済みの AGL、地形との位置関係を正確に見たい場面では誇張 ×1 で `absolute`、と使い分けるのがよさそうです。

### 楕円体高とジオイド高

`WGS84`（楕円体高）の場合は、標高に直すためにジオイド高が必要です。ジオイドは平均海面にあたる面で、楕円体との差がジオイド高です。帯広付近では約 29.5m あり、楕円体高をそのまま offset に入れると 30m 近く高く表示されます。

```
標高 = 楕円体高 − ジオイド高
```

国土地理院の[ジオイド高計算](https://vldb.gsi.go.jp/sokuchi/surveycalc/geoid/calcgh/calc_f.html)はブラウザから直接呼べない（CORS が許可されていない）ため、デモでは画面で入力する形にしました。入力がない間は、間違った高さで空中に置くのではなく、地表に「参考」として置いて注意書きを出します。

![ジオイド高未入力](./images/wgs84-no-geoid.jpg)

### 実運用で必要になる情報

ここまでをまとめると、WPML の高さを MapLibre で正しく表すには、次の情報が要ります。

| WPML の高度モード | `absolute` で置く場合 | `ground` で置く場合 |
|---|---|---|
| 離陸地点相対 | 離陸地点の標高 | 離陸地点の標高 + WP ごとの地表標高 |
| 楕円体高 | ジオイド高 | ジオイド高 + WP ごとの地表標高 |

離陸地点については注意が必要です。KMZ の `takeOffRefPoint` は計画時の参考値で、DJI の仕様にも「実行時は実際の離陸地点が優先される」とあります。機体は実際に飛び立った場所を基準に高さを測るため、計画と違う場所から飛ばすと空中の高さ全体がずれます。谷で計画して尾根から飛ばせば、数十 m 単位で変わります。

デモでは「地図で離陸地点を指定」で離陸予定地点を置き直せるようにしました。飛行後の確認であれば、フライトログに残る実際の離陸地点を使うのが確実です。

### DEM は何 m メッシュか

地理院の標高タイルで全国をカバーしているのは、地形図の等高線から作った 10m メッシュ（DEM10B）で、標高の誤差（標準偏差）は 5m 以内とされています。地域によっては航空レーザ測量の 5m メッシュ（DEM5A、標準偏差 0.3m 以内）や 1m メッシュもあります。今回のサンプル地点では両方とも提供されていたので比べてみました。

| 地点 | 10m メッシュ | 5m メッシュ | 1m メッシュ |
|---|---|---|---|
| 平坦地 離陸地点 | 92.20 | 89.81 | 89.77 |
| 起伏地 離陸地点 | 225.15 | 225.85 | 225.97 |
| 起伏地 WP4（尾根） | 401.73 | 410.30 | 410.02 |
| 起伏地 WP7（川沿い） | 223.23 | 207.88 | 提供なし |

（単位 m）

平坦な畑でも 10m メッシュは 2〜3m 高く、起伏地では 15m 違う点がありました。尾根の WP4 の AGL は、10m メッシュでは −26.6m、5m メッシュでは −34.4m です。5m と 1m の差は 1m 未満でした。

そこでデモでは、5m メッシュを優先して読み、データのない部分だけを 10m メッシュで埋めるようにしました。同じタイルを Terrain にも渡しているので、高度換算に使う地表と地図に描かれる地表は同じデータです。なお MapLibre の Terrain は表示ズームより 1 段粗いタイルを読むため、5m メッシュが地形に反映されるのはズーム 16 以上です。地表の高さを `map.queryTerrainElevation()` で取らずに DEM を直接読んだのは、この値が表示中のズームで変わり、Terrain を切ると取れなくなるためです。

航空レーザの DEM は建物や樹木を除いた地面の高さです。森や作物の上を飛ぶ場合、機体と実際の障害物との間隔は、この AGL よりさらに小さくなります。

## 7. 実機の飛行計画で確かめる

ここまではサンプルで作った計画を使いました。最後に、Mavic 3M で実際に使っている飛行計画（121 件）を読み込んでみました。場所や圃場の名前は伏せます。

### 飛行計画ファイルの置き場所

送信機（プロポ）の DJI RC Pro Enterprise では、DJI Pilot 2 の飛行計画が次の場所にありました。PC に USB でつなぐと見えます。

```
内部共有ストレージ\DJI\Mission\KML\
  └─ 0a1b2c3d4e5f60718293a4b5c6d7e8f9\     ← 計画ごとのフォルダ（32 桁の英数字。例は架空）
       └─ #U5703#U5834A.kmz                   ← 計画名.kmz（この例は「圃場A」）
```

フォルダ名は計画ごとに振られた ID です。KMZ のファイル名は計画名ですが、日本語が `#U65b0`（文字の Unicode 番号）のような形で保存されているので、エクスプローラーでは読めません。戻すのは 1 行で済みます。

```ts
const name = fileName.replace(/#U([0-9a-f]{4})/gi, (_, h) => String.fromCharCode(parseInt(h, 16)));
// "#U5703#U5834A" → "圃場A"
```

121 件はすべて今回のパーサーでそのまま読めました。

### 高度モードの内訳

| 計画の種類 | 件数 | 高度モード | 機体コード |
|---|---|---|---|
| 測量ルート（mapping2d） | 115 | 離陸地点相対 | 77-0 |
| ウェイポイント | 4 | 離陸地点相対 | 77-2 |
| ウェイポイント | 2 | 楕円体高（template.kml は EGM96） | 77-2 |

実際の運用では、121 件中 119 件が離陸地点相対でした。参考離陸地点 `takeOffRefPoint` が入っていたのは 26 件だけで、残りは離陸地点が分かりません。6 章で書いた「離陸地点が分からないと正確に表示できない」問題は、実際のデータでもそのまま当てはまります。

機体コード（`droneEnumValue`-`droneSubEnumValue`）は、ウェイポイントの計画では 77-2、測量ルートでは同じ機体でも 77-0 でした。DJI の製品一覧では 77-0 は Mavic 3E の値です。機体名をこの値から決めるときは注意が要ります。

### 海抜で作った計画が楕円体高で実行される

残りの 2 件は、`template.kml` では高さの基準が `EGM96`（海抜）、`waylines.wpml` の実行時は `WGS84`（楕円体高）になっていました。ところが中身を見ると、3 つの値が同じ数字です。

```xml
<!-- template.kml -->
<wpml:heightMode>EGM96</wpml:heightMode>
<wpml:height>75.3209391670229</wpml:height>
<wpml:ellipsoidHeight>75.3209391670229</wpml:ellipsoidHeight>

<!-- waylines.wpml -->
<wpml:executeHeightMode>WGS84</wpml:executeHeightMode>
<wpml:executeHeight>75.3209391670229</wpml:executeHeight>
```

海抜と楕円体高はジオイド高（このあたりで約 30m）だけ違うはずなので、どちらかの意味は合っていません。地表の標高（5m メッシュ）と比べると、値は地表より 28.6〜32.4m 高く、ジオイド高とほぼ同じ差です。つまりこの値は楕円体高として読むと地表すれすれ、海抜として読むと地表から約 30m 上になります。計画名には地表から 1.3m、2.7m の高さを示す文字が入っていたので、正しいのは楕円体高のほうです。

機体は `waylines.wpml` の `WGS84` に従って飛ぶので、実際の飛行は計画どおりになります。一方、`template.kml` の `EGM96` を信じて表示すると、約 30m 高い位置に描いてしまいます。デモのパーサーが `waylines.wpml` の `executeHeightMode` を優先して読むのはこのためです。

## 8. 3D 飛行経路への拡張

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

`renderingMode: '3d'` にすると MapLibre の深度バッファを共有するので、尾根の下をくぐる区間は地形に隠れます。なお、この線は WP 間を直線で結んだだけのもので、実際の飛行軌跡ではありません。

おまけで、WP 間を移動するドローンのアイコンも付けました。これも symbol レイヤーで、毎フレーム `setData` で位置と `heightAGL` を更新しているだけです。

## 9. まとめ

- `symbol-height-offset` のおかげで、空中の点を symbol レイヤーだけで表現できるようになりました。属性で高さを渡せるので、GeoJSON を作るだけで済みます。
- 一方で、渡す値の基準をそろえるのは使う側の仕事です。DJI WPML の高さは「離陸地点から」や「楕円体から」で、そのまま入れると起伏のある場所では地面の中の WP を見逃します。
- 実機の計画はほとんどが離陸地点相対で、離陸地点が記録されていないものが大半でした。`template.kml` の高さの基準が実際の値と合っていない例もあり、実行ファイルの `waylines.wpml` を基準に読む必要があります。
- `ground` と `absolute` は、Terrain の切り替えや誇張を使うかどうかで向き不向きがあります。
- 高さ付きの線はまだ Custom Layer の出番です。

デモでは手元の KMZ をドラッグ＆ドロップで読み込めます。ファイルはブラウザの中だけで処理されます。

### 参考

- [MapLibre Style Spec: symbol-height-offset / symbol-height-anchor](https://maplibre.org/maplibre-style-spec/layers/#symbol-height-offset)
- [maplibre-gl-js #644: Add ability to control feature altitude via a style spec property](https://github.com/maplibre/maplibre-gl-js/issues/644)
- [DJI Cloud API Documentation: DJI WPML](https://developer.dji.com/doc/cloud-api-tutorial/en/api-reference/dji-wpml/overview.html)
- [国土地理院: 地理院タイル一覧](https://maps.gsi.go.jp/development/ichiran.html)
- [国土地理院: 基盤地図情報（数値標高モデル）](https://www.gsi.go.jp/kibanjoho/kibanjoho40027.html)
- [国土地理院: ジオイド高計算](https://vldb.gsi.go.jp/sokuchi/surveycalc/geoid/calcgh/calc_f.html)
