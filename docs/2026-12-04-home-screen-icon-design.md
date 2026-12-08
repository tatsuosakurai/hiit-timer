# ホーム画面アイコン 設計

作成日: 2026-12-04

## 背景・目的

HIIT タイマーは iPhone のホーム画面に追加して使うが、アイコンと名前の指定が
無かった。このためホーム画面には iOS が自動で作った絵が出て、名前の初期値も
アプリの名前にならなかった(`<title>` は静的側が「Bundled Page」、起動後は存在しない)。

ホーム画面に追加したとき、専用のアイコンと「HIIT」の名前が付くようにする。

## 決めたこと

- **絵柄**: 起動時サムネイル(`__bundler_thumbnail`)と同じ図案。コーラルの地に
  白いタイマーリング。サムネイルにある「18」「HIIT」の文字は、ホーム画面の
  大きさでは潰れるので外した。
- **色**: 地は `--color-accent-3`、リングは `--color-surface`。PNG は sRGB なので、
  sRGB の外にある `--color-accent-3` は色相と明度を保ったまま彩度を下げて
  `#FF5065` にした。`--color-surface` は `#FDFCF6`。
- **名前**: `apple-mobile-web-app-title` で「HIIT」。
- **対象**: iPhone。Android 向けの Web App Manifest は入れていない。

## 2026-12-08 改訂: 派手な絵柄に変更

実行画面の格闘ゲーム風デザインに合わせて描き直した。

- 地はピンクから紫へのグラデーションに、黄色の集中線とグロー。
- 紫の太縁のタイマーリング(進みは黄、残りはピンク)と、中央に黄色の稲妻(ピンクのずれ影付き)。
- 四隅にキラッと光る星と丸。
- 下に少し傾けたピンクの帯を敷き、黄色の太い斜体で「HIIT」と入れた(シアンのずれ影付き)。リングと稲妻はその分だけ上に寄せて縮めた。
- 文字は書き出し時のフォント(Inter Display Black)で PNG に焼き込む。SVG を直接使う場面では手元のフォントで描かれる。
- 色は実行画面と同じ 紫 `#241535`・黄 `#ffda32`・ピンク `#ff4e9b`・シアン `#7ceee5`。
- PNG の透過除去の背景色は `#241535`。

rsvg-convert が無い環境では、Playwright の Chromium で 180×180 のビューポートに
`icon.svg` を開いてスクリーンショットを撮り、下の magick(または convert)で透過を消す。

## ファイル

- `icon.svg`: 元絵。角丸は付けない(iOS が自前のマスクをかけるため)。
- `apple-touch-icon.png`: `icon.svg` から書き出した 180px の PNG。iOS は
  このアイコンに SVG を使えない。

絵柄を変えたら、次のコマンドで PNG を書き出し直す。

```sh
rsvg-convert -w 180 -h 180 icon.svg -o /tmp/icon-raw.png
magick /tmp/icon-raw.png -background '#241535' -alpha remove -alpha off -strip apple-touch-icon.png
```

## タグの設置場所

次の2行を3箇所に入れている。1箇所だけ直すと食い違うので、変えるときは3箇所とも直す。

```html
<link rel="apple-touch-icon" href="./apple-touch-icon.png">
<meta name="apple-mobile-web-app-title" content="HIIT">
```

1. `docs/HIITタイマー.dc.html` の `<head>`(ソース)
2. `index.html` の `__bundler/template` に埋め込まれたテンプレートの `<head>`
3. `index.html` の静的な `<head>`

`index.html` のローダーは起動時に `<html>` を丸ごとテンプレートのものへ差し替える。
ホーム画面に追加する時点の画面は差し替え後なので、効くのは 2 のタグである。
3 は差し替え前の HTML だけを読む相手のために入れてあり、`index.html` を
再生成すると消える。再生成したら 3 を入れ直す。

## 検討した案

- **`<helmet>` に入れる**: `support.js` の helmet は `<link>` と `<meta>` を
  `<head>` へ複製するので動く。ただし DC ランタイムが動くまでタグが現れない。
  テンプレートの `<head>` に直接書けば差し替えた時点で揃うので、こちらを採った。
  `viewport` の `<meta>` が同じ場所にあり、バンドラがそのまま残している前例もある。
- **Web App Manifest を足す**: Android でのアイコンと名前にも効くが、利用者が
  iPhone なので見送った。Android でも使うようになったら足す。

## 確認したこと・していないこと

- ローカルで配信した `index.html` をヘッドレスの Chrome で起動し、差し替え後の
  `<head>` に上の2行が1つずつあること、`apple-touch-icon.png` が `image/png` で
  返ることを確認した。
- iPhone 実機でホーム画面に追加したときの見え方は確認していない。
- すでにホーム画面に追加済みのアイコンは変わらない。一度消して追加し直す。
