# Kuwahara Filter Fuse for DaVinci Resolve

DaVinci Resolve 用のカスタム Fuse 実装による桑原フィルター。動画や画像に油絵風の効果を与えます。

## 桑原フィルターについて

桑原フィルターは、エッジを保持しながら非線形的に平滑化を行うフィルターで、芸術的で油絵のような効果を作り出します。桑原道良らによって開発され、本実装では DaVinci Resolve の Fusion 環境内でリアルタイム処理が可能です。

## インストール方法

1. `KuwaharaFilter.fuse` ファイルをダウンロード
2. DaVinci Resolve の Fuses ディレクトリへ移動
   - **Windows**: `C:\Users\[username]\AppData\Roaming\Blackmagic Design\DaVinci Resolve\Support\Fusion\Fuses`
   - **macOS**: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Fuses/`
   - **Linux**: `~/.local/share/DaVinciResolve/Fusion/Fuses/`
3. `.fuse` ファイルを Fuses ディレクトリにコピー
4. DaVinci Resolve を完全に再起動

## 使用方法

1. DaVinci Resolve を開き Fusion タブへ移動
2. Effects Library > Tools > Stylize に進む
3. KuwaharaFilter をノードグラフへドラッグ
4. メディアソースをフィルター入力へ接続
5. フィルター出力を MediaOut または他のノードへ接続
6. 必要に応じてパラメータを調整

## パラメータ

- **Radius (1–5)**: フィルターのカーネルサイズを制御。値を大きくすると効果が強くなるが処理が重くなる。
- **Strength (0.0–1.0)**: 元の画像とのブレンド。0 = 元の画像、1 = フィルター全適用。
- **Quality**:
  - **Fast (2x2)**: プレビュー向け、最速
  - **Normal (3x3)**: 品質と速度のバランス
  - **High (4x4)**: 高品質だが処理が遅い

## パフォーマンスに関する注意

- 初回レンダリング時はキャッシュ構築のため遅くなる場合あり
- 1080p を超える解像度では自動で最適化サンプリングを使用
- Fast 設定はリアルタイムプレビューに最適
- 最終レンダリングは High 設定を推奨
- Radius を大きくすると処理時間が大幅に増加

## 動作環境

- **動作確認バージョン**: DaVinci Resolve 20.2
- **互換性**: DaVinci Resolve 17.0 以降
- **対応 OS**: Windows / macOS / Linux
- 高解像度処理には十分な RAM を推奨

## トラブルシューティング

### よくある問題

- **フィルターが表示されない** → インストール先を確認し、Resolve を再起動
- **接続時にクラッシュする** → Radius を最小値 (1) に設定
- **処理が遅い** → Quality を下げる、または Radius を縮小
- **メモリ不足** → 短いクリップを処理するか解像度を下げる

### パフォーマンスのヒント

- **推奨設定**: Radius=2, Strength=0.8, Quality=Fast
- 複雑なプロジェクトはプロキシメディアを使用
- 長尺動画は分割レンダリング
- 他アプリを終了してメモリを確保

## 技術的詳細

- Lua で記述された DaVinci Resolve Fusion 用 Fuse
- パフォーマンス最適化のための適応サンプリングを実装
- 分散に基づく領域選択アルゴリズムを使用
- 8bit / 16bit 処理に対応
- アルファチャンネルを保持

## クレジット

本実装は桑原道良らの研究に基づいたもので、デジタルアートや映像処理においてよく使われる非写実的レンダリング効果を提供します。

## ライセンスと利用について

- 個人・商用プロジェクトで自由に利用可能
- 改変も自由
- 無保証（自己責任でご利用ください）
- 本ツールの利用による問題（クラッシュ、データ損失、プロジェクト破損等）に対して作者は一切の責任を負いません

## 貢献

不具合報告、改善案、改造など歓迎します。本プロジェクトは DaVinci Resolve コミュニティのためのオープンソースプロジェクトです。

## バージョン履歴

- **v2.0**: パフォーマンス最適化、品質設定、強度コントロール追加
- **v1.1**: 安定性改善、エラーハンドリング追加
- **v1.0**: 初回リリース
