# Paste an Image into Canvas

いよいよ okoze 本体の実装に入ります。

## Overall plan

v0.1.0 では数独に対応します。
実装予定の機能は次のとおりです。
詳細は [docs/features.md ](...)をご覧ください。

| 🟧 | ID | Description | Implementation | Notes |
| --- | --- | ------------------------------------------------------ | ---- | ---- |
| 🟧 | 1A | Development environment | 🟢 |  |
| 🟧 | 1B | Basic puzzle play |  |  |
| 🟧 | 1C | Saving and resuming puzzles |  |  |
| 🟧 | 1D | Undo/redo |  |  |
| 🟧 | 1E | Sudoku rules |  |  |
| 🟧 | 1F | Built-in solving techniques |  |  |
| 🟧 | 1G | Solver |  |  |

## Unfinished tests from the previous episode

前回やり残した課題です。
今回は実装せず、忘れないように docs/features.md に記録しておきます。

    🟧 1B1 Canvas positioning
    🔴 The Canvas can fill the available window
    🔴 The Canvas can be resized when the window size changes

## This episode

今回はこれを作ります。

    🟧 1B2 Image import and display adjustment
    🔴 "paste"を実行するとcanvasにクリップボードのimageを表示する
    🔴 クリップボードにimageがない場合は何も起きない
    🔴 imageはcanvasの大きさにfitする(imageを自動で拡大、縮小する。canvas本体はスケールしない)
    🔴 imageの縦横比は変化しない

## 🔴 "paste"を実行するとcanvasにクリップボードのimageを表示する

[実際に設計 → テスト → 実装]

## 🔴 クリップボードにimageがない場合は何も起きない

[実際に設計 → テスト → 実装]

and so on

## Test results

"git log --oneline -4 --reverse" の出力

## Links

[source code](...), [Live demo](...)

## Next step

    🟧 1B3 Puzzle frame drawing

貼り付けた画像の上に9x9のマス目を描きます

