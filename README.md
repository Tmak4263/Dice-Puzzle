# Dice Puzzle

3Dグリッド上に積み上がるダイスを操作し、同じ向きの面の数字を3つ以上つなげて消すアクションパズルゲームです。

![消去前](docs/images/before_clear.png)
![消去後](docs/images/after_clear.png)

- [プレイ動画（YouTube）](https://www.youtube.com/watch?v=OhvArU6PyAk)
- Unreal Engine 5.2 / Blueprint
- 個人制作（2026年2月20日〜3月13日）

## ゲームルール・操作

5×5の盤面にダイスが高さ方向にも積み上がります。ダイスの上に乗り、端で入力を保持してスライドさせます。同じ向きの面・同じ数字が3つ以上連結すると消去候補になります。定期スポーンだけでは消去せず、プレイヤー操作を起点に消去・連鎖を判定します。一定の高さを超えるとゲームオーバーです。

| 操作 | 内容 |
| --- | --- |
| WASD / 矢印キー | 移動 |
| マウス | 視点移動 |
| スペース / マウスクリック | ジャンプ |

## システム構成

| Blueprint | 責務 |
| --- | --- |
| BP_BoardManager | 盤面状態、移動・消去判定、イベント生成 |
| BP_BoardEventPlayer | イベントキューに従った演出 |
| BP_Dice | 面の数字、外観、ハイライト |
| BP_ThirdPersonCharacter | 入力、搭乗・ホールド判定、移動要求 |

## 技術的な工夫

### 3次元グリッド管理

XYZ整数座標とワールド座標を GridToWorld / WorldToGrid で相互変換し、XYZToIndex で盤面データのインデックスを求めます。

![WorldToGrid](docs/images/world_to_grid.png)
![GridToWorld](docs/images/grid_to_world.png)

### Seed起点の消去判定

初回はプレイヤーが最後に動かしたダイス、連鎖時は落下由来のダイスを起点として探索します。EDiceOrigin で由来を区別し、定期スポーンだけで成立した一致を消去しないルールを表現しています。

![CE_TryResolve 前半](docs/images/resolve_1.png)
![CE_TryResolve 後半](docs/images/resolve_2.png)

上図は消去処理の呼び出し側であり、Build Resolve Events 内部の探索ノード全体ではありません。

### イベントキュー

移動・消去・落下・スポーンを FBoardEvent としてキューに積み、BoardEventPlayer が順番に再生します。bBoardBusy で演出中の操作を制限し、OnQueueFinished の通知を次の処理に利用します。

### キャラクターとダイスの移動

隣接ダイスの有無、端への到達、入力保持時間を段階的に判定し、通常歩行とスライドを区別します。ダイス移動中のキャラクター追従やコリジョンの切り替えを組み合わせています。

### ハイライトと難易度

2連結は枠表示、3連結以上は発光で示します。スポーン間隔は9秒から最短3秒へ段階的に短縮します。

![2連結](docs/images/highlight_2.png)
![3連結以上](docs/images/highlight_3.png)
![スポーンタイマー](docs/images/spawn_timer.png)

## Blueprint実装ファイル

制作プロジェクトから抜粋したBlueprint、Widget Blueprint、列挙型・構造体のファイルを、元のフォルダ構成のまま掲載しています。

- [Blueprint実装ファイル一覧](Content/DicePuzzle/Blueprints/)
- [BP_BoardManager.uasset](Content/DicePuzzle/Blueprints/BP_BoardManager.uasset)：盤面の管理、移動・消去判定、イベント生成
- [BP_BoardEventPlayer.uasset](Content/DicePuzzle/Blueprints/BP_BoardEventPlayer.uasset)：イベントの順序制御と演出
- [BP_Dice.uasset](Content/DicePuzzle/Blueprints/BP_Dice.uasset)：ダイスの面状態、外観、ハイライト
- [FBoardEvent.uasset](Content/DicePuzzle/Blueprints/FBoardEvent.uasset)：イベントキューに用いる構造体

UE 5.2のバイナリ形式（.uasset）のため、GitHub上ではノードグラフを直接表示できません。上記の技術説明とBlueprint画像で主な実装を確認できます。実ファイルにはUE標準素材や非掲載アセットへの参照が残るため、UE 5.2系のEditor側でも、依存不足による読み込み・コンパイルエラーが発生する可能性があります。この抜粋だけで閲覧・コンパイル・実行できることは保証しません。完全な制作プロジェクト、第三者素材の原本、UE標準素材の原本は掲載していません。

## 掲載範囲

本リポジトリは作品紹介・技術解説用です。画像は制作当時の記録から抜粋しています。完全なUnreal Engineプロジェクト、編集可能な第三者素材、実行ファイルは含みません。掲載資料および抜粋Blueprintだけではゲームを起動できません。技術説明は制作時の記録に基づきます。

## クレジット

制作：Tmak4263

Dice Puzzle uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.

Unreal® Engine, Copyright 1998–2026, Epic Games, Inc. All rights reserved.

オープンソースライセンスは付与していません。第三者の権利、適用法令およびGitHub利用規約に基づく権利を除き、再配布・改変の許諾を示すものではありません。
