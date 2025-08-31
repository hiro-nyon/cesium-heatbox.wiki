# Class: VoxelRenderer（VoxelRendererクラス）

[English](#english) | [日本語](#日本語)

## English

> English translation pending. See Japanese section below.

### Constructor

#### new VoxelRenderer(viewer, options)

### Methods

#### clear()

> English translation pending. See Japanese section below.

#### createVoxelDescription(voxelInfo, voxelKey) → {string}

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| voxelInfo | Object | Voxel info / ボクセル情報 |
| voxelKey | string | Voxel key / ボクセルキー |

#### getSelectionStats() → {Object|null}

> English translation pending. See Japanese section below.

#### interpolateColor(normalizedDensity, rawValueopt) → {Cesium.Color}

> English translation pending. See Japanese section below.

| Name | Type | Attributes | Default | Description |
|---|---|---|---|---|
| normalizedDensity | number |  |  | Normalized density (0-1) / 正規化された密度 (0-1) |
| rawValue | number | <optional> | null | Raw value for diverging scheme / 生値（二極性配色用） |

#### render(voxelData, bounds, grid, statistics) → {number}

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| voxelData | Map | Voxel data / ボクセルデータ |
| bounds | Object | Bounds info / 境界情報 |
| grid | Object | Grid info / グリッド情報 |
| statistics | Object | Statistics / 統計情報 |

#### setVisible(show)

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| show | boolean | true to show / 表示する場合は true |


## 日本語

Class responsible for 3D voxel rendering.
3Dボクセルの描画を担当するクラス。

### コンストラクタ

#### new VoxelRenderer(viewer, options)

### メソッド

#### clear()

描画されたエンティティを全てクリア

#### createVoxelDescription(voxelInfo, voxelKey) → {string}

Create description HTML for a voxel.
ボクセルの説明文を生成します。

| 名前 | 型 | 説明 |
|---|---|---|
| voxelInfo | Object | Voxel info / ボクセル情報 |
| voxelKey | string | Voxel key / ボクセルキー |

#### getSelectionStats() → {Object|null}

Get selection statistics.
選択統計を取得します。

#### interpolateColor(normalizedDensity, rawValueopt) → {Cesium.Color}

Interpolate color based on density (v0.1.5: color maps supported).
密度に基づいて色を補間（v0.1.5: カラーマップ対応）。

| 名前 | 型 | 属性 | 既定値 | 説明 |
|---|---|---|---|---|
| normalizedDensity | number |  |  | Normalized density (0-1) / 正規化された密度 (0-1) |
| rawValue | number | <optional> | null | Raw value for diverging scheme / 生値（二極性配色用） |

#### render(voxelData, bounds, grid, statistics) → {number}

Render voxel data (simple implementation).
ボクセルデータを描画（シンプル実装）。

| 名前 | 型 | 説明 |
|---|---|---|
| voxelData | Map | Voxel data / ボクセルデータ |
| bounds | Object | Bounds info / 境界情報 |
| grid | Object | Grid info / グリッド情報 |
| statistics | Object | Statistics / 統計情報 |

#### setVisible(show)

Toggle visibility.
表示/非表示を切り替えます。

| 名前 | 型 | 説明 |
|---|---|---|
| show | boolean | true to show / 表示する場合は true |
