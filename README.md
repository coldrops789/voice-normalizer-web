# 音量ノーマライザー（ブラウザ版）

アプリ版（VoiceNormalizer）と同じ処理を、ブラウザの中だけで行うページです。
インストールが要らないので、起動時の警告も出ません。

ファイルはインターネットに送りません。ページを開いた人のパソコンの中で処理します。
置き場所（GitHub や Cloudflare）に届くのはページの部品だけで、動画や音声は届きません。

---

## 公開のしかた（GitHub Pages）

1. GitHub で新しいリポジトリを作ります（名前の例：`voice-normalizer-web`）。
   無料プランでは **Public（公開）** にしてください。Private だとページを公開できません。
2. できたリポジトリの画面で「uploading an existing file」を押し、
   このフォルダの**中身**（`index.html`・`README.md`）をまとめてドラッグして、
   「Commit changes」を押します。
3. 「Settings」→ 左の「Pages」→ Source を「Deploy from a branch」、Branch を「main」「/ (root)」にして「Save」。
4. 1〜2 分待つと、次の場所で開けるようになります。
   `https://coldrops789.github.io/voice-normalizer-web/`

## 公開のしかた（Cloudflare Pages）

1. Cloudflare のダッシュボードで「Workers & Pages」→「Create」→ Pages の「Upload assets」（直接アップロード）を選びます。
2. プロジェクト名を決め、このフォルダをドラッグして「Deploy」。
3. `https://（プロジェクト名）.pages.dev` で開けるようになります。

画面の表記は、サービス側の変更で変わることがあります。

---

## 中身

| ファイル | 役割 |
|---|---|
| `index.html` | これ 1 つでページが動きます。画面・変換処理・変換エンジンを動かす仲介役がすべて入っています。**音の設計値と対応形式の表はアプリ版 `pipeline.rs` と同じ** |
| `.nojekyll` | GitHub Pages に余計な加工をさせないための空ファイル（無くても動きます） |

次の 2 つは、初回だけ jsDelivr（オープンソースの公開配信）から読み込みます。
決まったファイルかどうかを指紋（SHA-256）で確かめてから使い、違うものは使いません。
2 回目からはブラウザに残っているものを使うので、すぐに始まります。

| 読み込むもの | 出どころ |
|---|---|
| 変換エンジン ffmpeg-core 0.12.10（約 30MB） | npm の @ffmpeg/core |
| ノイズ除去のモデル std.rnnn（約 300KB） | GitHub の richardpl/arnndn-models（アプリ版に同梱しているものと同じファイル） |

`index.html` と同じ場所に `std.rnnn` を置くと、そちらを優先して使います。

**変換エンジンも自分の置き場所から配りたい場合**は、`core` フォルダを作り、次の 2 つを入れてください。そちらを優先して使います。
`https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.10/dist/esm/ffmpeg-core.js`
`https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.10/dist/esm/ffmpeg-core.wasm`
ただし wasm は 30.7MB あり、GitHub のブラウザからのアップロード（25MB まで）と
Cloudflare Pages（1 ファイル 25MiB まで）には載りません。GitHub に git で上げる場合だけ使えます。

---

## アプリ版との違い

| | アプリ版 | ブラウザ版 |
|---|---|---|
| 保存先 | 元と同じフォルダ | ブラウザのダウンロード先（ふだんは「ダウンロード」フォルダ） |
| 速さ | 速い | 遅め（下の実測を参照） |
| 大きさ | 制限なし | 2GB を超えると途中で止まることがある |
| ffmpeg の版 | 9.0.2 | 5.1.4（ブラウザで動く版） |
| 3ch 以上の音声 | そのまま | 最初にステレオにまとめる（ブラウザ版 ffmpeg の制約） |
| opus・webm の音声 | libopus | ffmpeg 内蔵の Opus エンコーダ（ブラウザ版では libopus が動かないため） |

処理の中身（3 パス、前段ゲイン → ノイズ除去 → EQ → コンプ二段 → ラウドネス → 合間を下げる → リミッター -5dB）は同じです。
「合間を下げる」は「ノイズを減らす」がオンのときだけ働き、声のない所（話の合間）のザー音を最大 10 dB 下げます。
音量は最初から最後まで同じ量で上げ、ピークは最後のリミッター（192kHz で処理）だけで抑えます。途中で声が一時的に下がることはありません。
できあがりは元と同じ長さ・同じ位置になります（ノイズ除去とリミッターの遅れを取り除き、元のサンプル数に切りそろえる）。mkv・mts・m2ts・avi・aac・webm・wma・wmv は形式の都合で、0.02〜0.04 秒ほどの差が出ることがあります（映像と音はずれません）。
ノイズ除去には「声の見張り」が付いていて、ノイズ除去が雑音と間違えて消した低く小さいぼそぼそ声を元に戻します（声は低い音が強く、ザー音は低い音から高い音まで平らなので、その比で見分けます）。

### 実測

| 素材 | 結果 |
|---|---|
| 収録音声 24 秒（mp3） | アプリ版と同じ **-14.9 LUFS / ピーク -5.0 dB** |
| 全 19 形式（自己診断と同じ組み合わせ） | すべて変換でき、動画の映像は 1 ビットも変わらない |
| ピーク | wav・flac・aiff・mp3 は -5.0 dB ちょうど。aac（mp4 など）は書き出しの圧縮で -4.9 dB、ogg・opus・webm・wma は -4.6〜-4.8 dB まで出ることがある |
| 速さ（検証環境） | 10 分の音声（mp3）で約 2 分半、18 分・1GB の動画（mp4）で約 8 分 |

---

## ライセンス

- 変換エンジン ffmpeg-core（@ffmpeg/core）は GPL-2.0-or-later です。ページはこれを jsDelivr から読み込んで使います。
  ffmpeg のソースは https://ffmpeg.org 、ffmpeg.wasm のソースは https://github.com/ffmpegwasm/ffmpeg.wasm にあります。
- `index.html` の中の「ffmpeg.wasm を動かす仲介役」は、@ffmpeg/ffmpeg 0.12.15（MIT ライセンス、Copyright (c) 2019 Jerome Wu）の一部を元にしています。
