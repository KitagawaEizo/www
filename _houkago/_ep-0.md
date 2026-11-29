---
# ===== 「ためになる放課後」補足ページのテンプレート =====
# 使い方: このファイルをコピーして ep-<番号>.md（例: ep-2.md）にリネームし、各項目を埋める。
# ファイル名が「_」で始まるため、このテンプレート自体はサイトに出力されない。

# 動画のタイトル（YouTube と同じもの）
title: 動画タイトル
# 公開順の通し番号。数値で書き、ファイル名 ep-N の N と同じ値にする
episode: 0
# 動画 ID（https://youtu.be/<ここ>）。埋め込み・OGP のサムネイル・links.kitagawa-eizo.com の転送に使う
youtube_id: XXXXXXXXXXX
# 公開日時。これより前のビルドではページが出力されない（_config.yml の future: false）
date: 2026-01-01 17:00:00 +0900
# 動画の概要（概要欄の冒頭の文）。ページ上部と SNS 共有時の説明文に使う
description: 動画の概要

# ----- 以下は必要なときだけ、行頭の「# 」を外して使う -----
# トップページの「おすすめの動画」に固定する
# featured: true
# OGP のサムネイルを差し替える（未指定なら https://i.ytimg.com/vi/<youtube_id>/maxresdefault.jpg を使う）
# image: https://i.ytimg.com/vi/XXXXXXXXXXX/hqdefault.jpg
# 公開後の訂正・追記（ページ末尾の「訂正・追記」欄に表示される）
# errata:
#   - date: 2026-01-01
#     text: 訂正・追記の内容
---

## 補足① 見出し

本文

### 参考資料

- [資料名（掲載元）](https://example.com/)
  - 補足説明

## 補足② 見出し

本文

### 参考資料

- [資料名（掲載元）](https://example.com/)
