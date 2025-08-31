# Class: Heatbox（Heatboxクラス）

[English](#english) | [日本語](#日本語)

## English

> English translation pending. See Japanese section below.

### Constructor

#### new Heatbox(viewer, options)

### Methods

#### clear()

> English translation pending. See Japanese section below.

#### (async) createFromEntities(entities) → {Promise.<Object>}

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| entities | Array.<Cesium.Entity> | Target entities array / 対象エンティティ配列 |

#### destroy()

> English translation pending. See Japanese section below.

#### dispose()

> English translation pending. See Japanese section below.

#### (async) fitView(bounds, options) → {Promise}

> English translation pending. See Japanese section below.

| Name | Type | Default | Description |
|---|---|---|---|
| bounds | Object | null | Target bounds (optional, uses current data bounds if not provided) / 対象境界 |
| options | Object |  | Fit view options / フィットビューオプション |

#### getBounds() → {Object|null}

> English translation pending. See Japanese section below.

#### getDebugInfo() → {Object}

> English translation pending. See Japanese section below.

#### getOptions() → {Object}

> English translation pending. See Japanese section below.

#### getStatistics() → {Object|null}

> English translation pending. See Japanese section below.

#### (async) setData(entities)

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| entities | Array.<Cesium.Entity> | Target entities array / 対象エンティティ配列 |

#### setVisible(show)

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| show | boolean | true to show / 表示する場合は true |

#### updateOptions(newOptions)

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| newOptions | Object | New options / 新しいオプション |

#### (static) filterEntities(entities, predicate) → {Array.<Cesium.Entity>}

> English translation pending. See Japanese section below.

| Name | Type | Description |
|---|---|---|
| entities | Array.<Cesium.Entity> | Entity array / エンティティ配列 |
| predicate | function | Predicate function / フィルタ関数 |


## Quick Start Example

```javascript
// 1. Initialize Heatbox
const viewer = new Cesium.Viewer('cesiumContainer');
const heatbox = new Heatbox(viewer, { voxelSize: 30, opacity: 0.8 });

// 2. Collect entities (example)
const entities = viewer.entities.values; // or build your own array

// 3. Create heatmap from entities
const stats = await heatbox.createFromEntities(entities);
console.log('rendered voxels:', stats.renderedVoxels);
```

## v0.1.6 New Features

```javascript
// Adaptive outline width control
const options = {
  outlineWidthResolver: ({ voxel, isTopN, normalizedDensity }) => {
    if (isTopN) return 6;           // TopN: thick outline
    if (normalizedDensity > 0.7) return 1; // Dense: thin
    return 3;                       // Sparse: normal
  },
  voxelGap: 1.5,        // Gap between voxels (meters)
  outlineOpacity: 0.8   // Outline transparency
};
```

## 日本語

Main class of CesiumJS Heatbox.
Provides 3D voxel-based heatmap visualization in CesiumJS environments.

CesiumJS Heatbox メインクラス。
CesiumJS 環境で 3D ボクセルベースのヒートマップ可視化を提供します。

### コンストラクタ

#### new Heatbox(viewer, options)

### メソッド

#### clear()

Clear the heatmap and internal state.
ヒートマップと内部状態をクリアします。

#### (async) createFromEntities(entities) → {Promise.<Object>}

Create heatmap from entities (async).
エンティティからヒートマップを作成（非同期 API）。

| 名前 | 型 | 説明 |
|---|---|---|
| entities | Array.<Cesium.Entity> | Target entities array / 対象エンティティ配列 |

#### destroy()

Destroy the instance and release event listeners.
インスタンスを破棄し、イベントリスナーを解放します。

#### dispose()

Alias for destroy() to match examples and tests.
互換性のための別名。destroy() を呼び出します。

#### (async) fitView(bounds, options) → {Promise}

Fit view to data bounds with smart camera positioning.
データ境界にスマートなカメラ位置でビューをフィットします。

| 名前 | 型 | 既定値 | 説明 |
|---|---|---|---|
| bounds | Object | null | Target bounds (optional, uses current data bounds if not provided) / 対象境界 |
| options | Object |  | Fit view options / フィットビューオプション |

#### getBounds() → {Object|null}

Get bounds info if available.
境界情報を取得します（未作成の場合は null）。

#### getDebugInfo() → {Object}

Get debug information.
デバッグ情報を取得します。

#### getOptions() → {Object}

Get current options.
現在のオプションを取得します。

#### getStatistics() → {Object|null}

Get statistics information.
統計情報を取得します（未作成の場合は null）。

#### (async) setData(entities)

Set heatmap data and render.
ヒートマップデータを設定し、描画を実行します。

| 名前 | 型 | 説明 |
|---|---|---|
| entities | Array.<Cesium.Entity> | Target entities array / 対象エンティティ配列 |

#### setVisible(show)

Toggle visibility.
表示/非表示を切り替えます。

| 名前 | 型 | 説明 |
|---|---|---|
| show | boolean | true to show / 表示する場合は true |

#### updateOptions(newOptions)

Update options and re-render if applicable.
オプションを更新し、必要に応じて再描画します。

| 名前 | 型 | 説明 |
|---|---|---|
| newOptions | Object | New options / 新しいオプション |

#### (static) filterEntities(entities, predicate) → {Array.<Cesium.Entity>}

Filter entity array (utility static method).
エンティティ配列をフィルタします（ユーティリティ・静的メソッド）。

| 名前 | 型 | 説明 |
|---|---|---|
| entities | Array.<Cesium.Entity> | Entity array / エンティティ配列 |
| predicate | function | Predicate function / フィルタ関数 |
