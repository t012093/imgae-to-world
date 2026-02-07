# World Generation Spec (Unity, Initial Bake)

## 目的
- 1枚の参照画像から「雰囲気」を抽出し、100m四方のワールドを初回だけ生成して固定する。
- 一人称 / 三人称を切り替え可能な、空間的に破綻しない3Dワールドを作る。
- Blenderへ持ち出せる形式でエクスポート可能にする。

## 非目的
- リアルタイムでの無限生成や常時推論は行わない。
- 物理的に厳密な3D再構成は目指さない。
- マルチプレイ同期や大規模同時接続は本仕様の範囲外。

## 想定UX
- 参照画像を1枚指定し、ワールド生成を開始する。
- 生成完了後は通常のゲームとして動作し、再訪時に同じ景観が再現される。
- 視点は一人称・三人称を切り替え可能。

## 入力
- 参照画像: 写真を想定。将来的に他スタイルへ拡張可能。
- ワールドサイズ: 100m × 100m。
- シード: 再生成や比較検証用。
- 最小条件セット: 境界、主要水域、メイン動線、ランドマーク数。

## 出力
- Unityで使用するワールドデータ一式。
- Blender連携用のエクスポートデータ。

## 制約
- 生成は初回のみ。
- 生成後は固定データを参照し、再推論を行わない。
- 視点切り替えのため、地形・配置は3Dで確定させる。

## ワールド生成の概要
- 参照画像から色・素材感・植生・光の特徴を抽出する。
- 低解像度の地形と水域をプロシージャル生成する。
- 動線とランドマークを配置する。
- GPU推論で見た目要素を生成する。
- Unity側でワールドを確定し、保存する。

## チャンク設計
- チャンクサイズ: 10m × 10m。
- 境界パディング: 1m（周辺1mは縫合用の余白として生成）。
- 有効領域: 中央8m × 8mを確定領域とし、境界はブレンド専用。
- 境界条件: 高さ・法線・道路/水域マスクは隣接チャンクと一致させる。
- プロップ配置: 既定領域内のみ確定配置し、境界は重複回避する。

## 座標系とチャンク索引
- Unity座標系: Y-up、Z-forward、X-right（左手系）。
- ワールド原点: 100m四方の中心を `(0,0,0)`。
- ワールド境界: `x,z ∈ [-50, 50)`。
- チャンクインデックス: `cx,cz ∈ [0,9]`。
- チャンク最小座標: `x0 = -50 + cx*10`、`z0 = -50 + cz*10`。
- チャンクノードの配置: `(x0, 0, z0)`（最小角を原点とする）。
- チャンク内ローカル座標: 基本範囲 `0..10`、境界パディングは `-1..11` を許容。

## 破綻回避の基本方針
- 位置や地形などの「構造」はプロシージャル生成で固定。
- 推論は「見た目」に限定。
- 再訪時は保存済みのデータのみ使用。

## ランタイムストリーミング
- チャンクはプレイヤー位置に応じてロード/アンロードする。
- `loadRadius` と `unloadRadius` を分離し、スラッシングを防止。
- 既定値（暫定）: `loadRadius=2` チャンク、`unloadRadius=3` チャンク。

## エクスポート要件
- 採用形式: glTF 2.0。
- 代替形式: FBX（必要時のみ）。

## glTF階層と命名規則
- ルート: `World_{worldId}`。
- チャンクグループ: `Chunks`。
- チャンクノード: `CHUNK_x{xx}_z{zz}`。
- チャンク内ノード: `Terrain`, `Water`, `Roads`, `Landmarks`, `Props`, `Foliage`。
- メッシュ命名: `terrain_cx{xx}_cz{zz}`、`water_cx{xx}_cz{zz}`、`road_cx{xx}_cz{zz}`。
- オブジェクト命名: `landmark_{type}_cx{xx}_cz{zz}_id{n}`、`prop_{type}_cx{xx}_cz{zz}_id{n}`。
- マテリアル命名: `mat_terrain_{biome}`、`mat_prop_{type}`。
- 座標系と単位: 1 unit = 1m、Y-upを前提。

## glTF材質とテクスチャ命名規則
- テクスチャ命名: `tex_{category}_{key}_{map}`。
- `category`: `terrain` | `prop` | `foliage` | `water` | `road`。
- `key`: `biome` または `type` の識別子。
- `map`: `basecolor` | `normal` | `orm` | `emissive` | `height`。
- 例: `tex_terrain_forest_basecolor`、`tex_prop_house_normal`。
- ORMパック: `orm` は `occlusion(R), roughness(G), metallic(B)` の統合テクスチャ。
- マテリアルとテクスチャの対応は `world.json` に記録する。

## Unity保存形式
### Editor Bake（推奨）
- 保存先: `Assets/Worlds/{worldId}/`。
- `WorldConfig.asset` にシード、スタイル特徴、サイズ、生成バージョンを保存。
- `WorldIndex.asset` にチャンクの位置と参照を保存。
- `Chunks/Chunk_x{xx}_z{zz}.prefab` に確定済みチャンクを保存。
- `Meshes/`, `Materials/`, `Textures/` にアセットを整理保存。
- `Exports/` に glTF を保存。
### Runtime Cache（ビルド後の初回生成）
- 保存先: `Application.persistentDataPath/Worlds/{worldId}/`。
- `world.json`、生成済みテクスチャ、メッシュ、バイナリキャッシュを保存。
- Editor Bakeが無い場合はRuntime Cacheが唯一の真実になる。

## worldIdルール
- `worldId = w_{seed}_{imgHash8}_{ver}`。
- `imgHash8` は参照画像のSHA-256先頭8文字。
- `ver` は生成仕様のバージョン文字列（例: `v1`）。
- 同一入力（画像+シード+仕様）なら同一の `worldId` を返す。

## world.json（必須）
- 目的: 外部ツール連携・再生成・検証用のメタデータ保持。
- 配置: `Application.persistentDataPath/Worlds/{worldId}/world.json`。
- 最小スキーマ:
  - `worldId`, `seed`, `specVersion`
  - `size`: `{ width: 100, height: 100 }`
  - `origin`: `{ x: 0, y: 0, z: 0 }`
- `chunk`: `{ size: 10, padding: 1, validSize: 8 }`
- `streaming`: `{ loadRadius: 2, unloadRadius: 3 }`
  - `chunks`: `[{ cx, cz, prefabPath }]`
  - `style`: `{ palette, biomeHints, light }`
  - `assets`: `{ materialsPath, texturesPath, meshesPath }`

## world.json詳細スキーマ（v1）
- `worldId`: string
- `seed`: int
- `specVersion`: string（例: `v1`）
- `size`: `{ width: number, height: number }`
- `origin`: `{ x: number, y: number, z: number }`
- `axis`: `{ up: \"Y\", forward: \"Z\", right: \"X\" }`
- `bounds`: `{ min: {x,y,z}, max: {x,y,z} }`
- `chunk`: `{ size: number, padding: number, validSize: number, countX: number, countZ: number }`
- `streaming`: `{ loadRadius: number, unloadRadius: number }`
- `chunks`: `[{ cx, cz, pos: {x,y,z}, prefabPath: string, cachePath?: string }]`
- `style`:
  - `palette`: `{ primary: [r,g,b], secondary: [r,g,b], accent: [r,g,b] }`
  - `biomeHints`: `[\"forest\" | \"coast\" | \"village\" | \"mountain\" | \"plains\"]`
  - `light`: `{ timeOfDay: \"day\"|\"sunset\"|\"night\", intensity: number, direction: [x,y,z] }`
- `assets`:
  - `materialsPath`: string
  - `texturesPath`: string
  - `meshesPath`: string
  - `gltfPath`: string
  - `cacheRoot`: string
- `export`:
  - `gltfRoot`: `World_{worldId}`
  - `naming`: `{ chunk: \"CHUNK_x{xx}_z{zz}\", mesh: \"terrain_cx{xx}_cz{zz}\" }`

## world.jsonサンプル（v1）
```json
{
  \"worldId\": \"w_42_a1b2c3d4_v1\",
  \"seed\": 42,
  \"specVersion\": \"v1\",
  \"size\": { \"width\": 100, \"height\": 100 },
  \"origin\": { \"x\": 0, \"y\": 0, \"z\": 0 },
  \"axis\": { \"up\": \"Y\", \"forward\": \"Z\", \"right\": \"X\" },
  \"bounds\": { \"min\": { \"x\": -50, \"y\": 0, \"z\": -50 }, \"max\": { \"x\": 50, \"y\": 50, \"z\": 50 } },
  \"chunk\": { \"size\": 10, \"padding\": 1, \"validSize\": 8, \"countX\": 10, \"countZ\": 10 },
  \"streaming\": { \"loadRadius\": 2, \"unloadRadius\": 3 },
  \"chunks\": [
    { \"cx\": 0, \"cz\": 0, \"pos\": { \"x\": -50, \"y\": 0, \"z\": -50 }, \"prefabPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Chunks/Chunk_x00_z00.prefab\", \"cachePath\": \".../persistentDataPath/Worlds/w_42_a1b2c3d4_v1/Chunks/Chunk_x00_z00.bin\" },
    { \"cx\": 0, \"cz\": 1, \"pos\": { \"x\": -50, \"y\": 0, \"z\": -40 }, \"prefabPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Chunks/Chunk_x00_z01.prefab\", \"cachePath\": \".../persistentDataPath/Worlds/w_42_a1b2c3d4_v1/Chunks/Chunk_x00_z01.bin\" }
  ],
  \"style\": {
    \"palette\": { \"primary\": [0.36, 0.58, 0.42], \"secondary\": [0.72, 0.64, 0.52], \"accent\": [0.90, 0.76, 0.40] },
    \"biomeHints\": [\"forest\", \"village\"],
    \"light\": { \"timeOfDay\": \"day\", \"intensity\": 1.0, \"direction\": [0.3, -1.0, 0.2] }
  },
  \"assets\": {
    \"materialsPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Materials\",
    \"texturesPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Textures\",
    \"meshesPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Meshes\",
    \"gltfPath\": \"Assets/Worlds/w_42_a1b2c3d4_v1/Exports/world.gltf\",
    \"cacheRoot\": \".../persistentDataPath/Worlds/w_42_a1b2c3d4_v1\"
  },
  \"export\": {
    \"gltfRoot\": \"World_w_42_a1b2c3d4_v1\",
    \"naming\": { \"chunk\": \"CHUNK_x{xx}_z{zz}\", \"mesh\": \"terrain_cx{xx}_cz{zz}\" }
  }
}
```

## 品質指標（初期目標）
- 一人称・三人称で破綻が目立たない。
- 同じ場所に戻っても景観が一致する。
- 生成時間は現実的な範囲（例: 数分以内）。

## リスクと対策
- 参照画像の多様性: スタイル抽出の精度が低い場合に破綻。
- 生成結果の一貫性: チャンク境界の不整合が起きる可能性。
- 推論コスト: 初回生成の計算資源が大きい。

## 未確定事項
- 推論モデルの具体的な種類と入出力仕様。
- glTF材質とテクスチャの詳細命名規則。
