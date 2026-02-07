# World Generation Architecture (Unity, Initial Bake)

## 全体構成
- Unityクライアントが中心。
- 初回生成のみGPU推論サービスを呼び出す。
- 生成後はローカルに保存し、再推論はしない。

## コンポーネント
- `WorldConfig`。
- `StyleExtractor`。
- `HeightmapGenerator`。
- `WaterAndRoadGraph`。
- `LandmarkPlacer`。
- `ChunkManager`。
- `InferenceClient`。
- `WorldBaker`。
- `WorldStore`。
- `Exporter`。

## データフロー（初回生成）
- 参照画像とシードを受け取る。
- `StyleExtractor` が色・素材・植生・光を抽出。
- `HeightmapGenerator` が地形を生成。
- `WaterAndRoadGraph` が水域と動線を配置。
- `LandmarkPlacer` が主要ランドマークを配置。
- `ChunkManager` がチャンク分割。
- 未確定チャンクに対し `InferenceClient` がGPU推論を実行。
- `WorldBaker` がUnity用アセットを生成。
- `WorldStore` に保存。

## ワールドメモリ
- 生成済みチャンクは必ず保存し再利用。
- 保存されていない領域のみ推論対象。
- 再訪時は保存済みデータのみで描画。

## Unity保存仕様
- Editor Bake 保存先: `Assets/Worlds/{worldId}/`。
- `WorldConfig.asset` にシード、スタイル特徴、サイズ、生成バージョンを保存。
- `WorldIndex.asset` にチャンクの位置と参照を保存。
- `Chunks/Chunk_x{xx}_z{zz}.prefab` に確定済みチャンクを保存。
- `Meshes/`, `Materials/`, `Textures/` にアセットを整理保存。
- `worldId = w_{seed}_{imgHash8}_{ver}` を採用。
- Runtime Cache: `Application.persistentDataPath/Worlds/{worldId}/`。
- `Application.persistentDataPath/Worlds/{worldId}/world.json` を必ず出力。

## チャンクストリーミング
- `ChunkStreamManager` がプレイヤー位置からロード対象を決定。
- ロード範囲: `loadRadius`、アンロード範囲: `unloadRadius`。
- `ChunkResolver` が `prefabPath`（Editor Bake）優先、なければ `cachePath` を使用。
- `ChunkLoader` は Additive Scene か Addressables（任意）で読み込み。
- ロード順序: 近距離優先、視線方向の優先度補正。

## world.json生成（Unity最小実装スケッチ）
- 生成タイミング: 初回生成の最後（`WorldBaker`完了後）。
- データソース:
  - `WorldConfig.asset`: `seed`, `specVersion`, `style`。
  - `WorldIndex.asset`: チャンク一覧と参照。
  - `WorldConfig`: ワールドサイズ、チャンクサイズ、パディング、座標系。
- 出力先: `Application.persistentDataPath/Worlds/{worldId}/world.json`。
- 形式: UTF-8, pretty print（デバッグ用）。リリースはminify可。

### 擬似コード（C#）
```csharp
WorldJson BuildWorldJson(WorldConfig cfg, WorldIndex index) {
    var w = new WorldJson();
    w.worldId = cfg.worldId;
    w.seed = cfg.seed;
    w.specVersion = cfg.specVersion;
    w.size = new Size(100, 100);
    w.origin = new Vec3(0, 0, 0);
    w.axis = new Axis("Y", "Z", "X");
    w.bounds = new Bounds(new Vec3(-50, 0, -50), new Vec3(50, 50, 50));
    w.chunk = new ChunkInfo(cfg.chunkSize, cfg.chunkPadding, cfg.chunkValidSize, 10, 10);
    w.style = cfg.style;
    w.assets = new AssetsPath(cfg.materialsPath, cfg.texturesPath, cfg.meshesPath, cfg.gltfPath);
    w.export = new ExportInfo($"World_{cfg.worldId}", cfg.naming);
    w.chunks = index.items.Select(c => new ChunkEntry {
        cx = c.cx, cz = c.cz, pos = c.pos, prefabPath = c.prefabPath
    }).ToList();
    return w;
}

void SaveWorldJson(WorldJson w, string path) {
    var json = JsonUtility.ToJson(w, true);
    Directory.CreateDirectory(Path.GetDirectoryName(path));
    File.WriteAllText(path, json, Encoding.UTF8);
}
```
## 推論サービスのI/O設計（暫定）
- Input: 参照画像、スタイル特徴、シード、チャンク境界条件（高さ、法線、水域/道路マスク、隣接チャンク端の色/材質）。
- Output: テクスチャ、プロップ候補、地表マスク（確定領域のみ）。

## チャンク設計
- 推奨サイズ: 10m × 10m。
- 境界条件は隣接チャンクから共有。
- 境界パディング: 1m（縫合用の余白）。
- 有効領域: 中央8m × 8mのみを確定領域として保存。
- 縫合: 境界1mは隣接チャンクとブレンドし、継ぎ目を抑制。
- プロップ配置: 確定領域内に限定し、境界は重複回避。
- 座標系: UnityのY-up、Z-forward、X-right。
- 原点: ワールド中心 `(0,0,0)`、境界は `x,z ∈ [-50, 50)`。
- チャンク索引: `cx,cz ∈ [0,9]`、最小角 `x0 = -50 + cx*10`、`z0 = -50 + cz*10`。
- チャンクノード: `(x0,0,z0)` に配置し、ローカルは `0..10`（パディングは `-1..11`）。

## エクスポート
- `Exporter` が glTF 2.0 に変換。
- 必要時のみ FBX も出力。
- glTF階層は `World_{worldId}` -> `Chunks` -> `CHUNK_x{xx}_z{zz}` -> `Terrain/Water/Roads/Landmarks/Props/Foliage`。
- 命名規則は `SPEC.md` の規約に従う。
- 材質とテクスチャ命名も `SPEC.md` に準拠する。
- 地形、建物、プロップを分離した階層構造で出力。

## 可観測性
- 生成ログとシードを保存。
- ワールドIDで再生成可能。

## 拡張ポイント
- スタイル別モデルの切り替え。
- 追加の視点モード（俯瞰など）。
- イベント生成や季節変化の後処理。

## 未確定事項
- GPU推論の実装選定。
- Unity側の最終的なアセット構成。
- Blenderワークフローの確定。
