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
    🔴 When "paste" is executed, the clipboard contents are pasted onto the canvas.
    🔴 Nothing happens if the clipboard does not contain an image.
    🔴 The image is fit to the canvas size (the image is automatically scaled up or down; the canvas itself is not scaled).
    🔴 The image's aspect ratio is preserved.


今回から main branch に直接 push できないように Rulesets を設定しておきます。
変更は branch で行い、テストが通ったら Pull Request で main に取り込みます。
今回の branch name は `feat/paste-image` とします。

## 🔴 When "paste" is executed, the clipboard contents are pasted onto the canvas.

テスト手順
- スクリーンショットを撮り、クリップボードに貼り付ける(macの場合は⌘+Shift+5です)
- okozeをactiveにしてpasteします(macの場合は⌘+vです)
- スクリーンショットがcanvasに表示されることを確認する

処理内容
- pasteが実行されるとcanvasにクリップボードの中身を配置する
- 配置位置は原点とする
- スケールは1とする

CanvasのAPIはまだよく知りませんが、こんなもんでしょう。
これでAIにcodeを作ってもらいます。

```main.js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
document.addEventListener("paste", (event) => {
    const item = event.clipboardData.items[0];
    const file = item.getAsFile();
    if (file) {
        const image = new Image();
        image.onload = () => {
            ctx.drawImage(image, 0, 0);
        };
        image.src = URL.createObjectURL(file);
    }
});

```

空行は取り除きました。
コードの内容はよくわからないのでAIに少し尋ねてみました。答えを簡単に書いておきます。
詳しくはAIに尋ねてみてください。

- クリップボードは配列ですか: データの種類ごとに入るので複数入ることがあります
- getAsFileは何が返ってきますか: スクリーンショットならFileオブジェクトが返ります
- 再描画しても消えないのはなぜですか: Canvasが覚えているからです
- クリップボードはブラウザ、OSに依存しないのですか: Web API が吸収します
- APIのドキュメントはどこにありますか: https://developer.mozilla.org/en-US/docs/Web/API

テストはgreenです。

🟢 When "paste" is executed, the clipboard contents are pasted onto the canvas.

## 🔴 Nothing happens if the clipboard does not contain an image.

テキストをcopyしてpasteしても何も起きません。codeでは `if (file)` の処理でしょうか？
一応AIに聞いてみると、通常のfileをコピーするとFileが変える可能性があります、とのことです。
fileをcopy & pasteしても何も起きませんが、一応安全サイドに修正してもらいます。

```javascript
  if (item.type.startsWith("image/")) {
```

🟢 Nothing happens if the clipboard does not contain an image.

## 🔴 The image is fit to the canvas size (the image is automatically scaled up or down; the canvas itself is not scaled).

AIに作ってもらいました。

```javascript
  ctx.drawImage(image, 0, 0, canvas.width, canvas.height);
```

テストしてみるとうまく動いている様です。小さな画像と、大きな画像でテストしてみると良いです。
拡大・縮小のアリゴリズムと端のピクセルがどう表示されるか気になるところです。
しかしそういうアプリではないので見た目で問題なければOKです。

🟢 The image is fit to the canvas size (the image is automatically scaled up or down; the canvas itself is not scaled).

## 🔴 The image's aspect ratio is preserved.

AIに作ってもらいました。

```javascript
  const scale = Math.min(
      canvas.width / image.width,
      canvas.height / image.height
  );
  const width = image.width * scale;
  const height = image.height * scale;
  ctx.drawImage(image, 0, 0, width, height);
```

テストしてみるとうまく動いている様です。縦長画像と、横長画像でテストしてみると良いです。

🟢 The image's aspect ratio is preserved.

画像が片側によってしまうのでセンタリングをしておきましょう。

🔴 画像を中央に表示する

```javascript
  const xPos = (canvas.width - width) / 2;
  const yPos = (canvas.height - height) / 2;
  ctx.drawImage(image, xPos, yPos, width, height);
```
うまくいきました。

🟢 画像を中央に表示する

将来巨大パズルを取り込む時は画像の拡大とか移動の機能が必要になるかもしれません。
ですが今の数独は9x9のマス目です。拡大などははいらない機能です。
TODOリストに入れておくのも一つの方法ですが、不要な機能は登録しません。
機能が必要になった時に登録します。

## Test results

"git log --oneline -4 --reverse" の出力をはる

## Links

[source code](...), [Live demo](...)

## Next step

    🟧 1B3 Puzzle frame drawing

貼り付けた画像の上に9x9のマス目を描きます

