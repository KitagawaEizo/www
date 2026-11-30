---
title: ためになる放課後
description: 色々知ってる人とおしゃべり好きな人の二人で繰り広げる、身の回りの様々な物事についてちょっと詳しくなれるかもしれないトーク番組「ためになる放課後」の紹介ページです。
image: /assets/youtube/houkago/tw_bannar_1500x500.png
---

{% assign ch = site.data.houkago.channel %}
{% assign general_form = site.data.forms.houkago | where: "id", 1 | first %}

<img class="channel-banner" src="{{ ch.banner | relative_url }}" alt="{{ ch.name }} チャンネルバナー" width="1500" height="500">

# {{ ch.name }}

「{{ ch.name }}」は、クラスに一人は居たような色々知ってる人と、これまたクラスに一人は居たようなおしゃべり好きな人の二人で繰り広げる、もしかしたら身の回りの様々な物事についてちょっと詳しくなれるかもしれないトーク番組です。  
普段なんとなく使っている技術や仕組みの裏側を、さまざまな分野から取り上げます。

各回の補足や参考資料は、このサイトで公開していきます。

{% comment %}
  表示する動画の決め方
  1. _houkago/ 内に featured: true の回があれば「おすすめの動画」としてその回
  2. なければ episode が最大の回を「最新の動画」として表示
  3. 動画ページが 1 件もなければ、YouTube のアップロード一覧（UC→UU）を埋め込む
{% endcomment %}
{% include houkago-episodes.html %}
{% assign episodes = houkago_eps %}
{% assign featured = houkago_eps | where: "featured", true | first %}
{% if featured %}
  {% assign pick = featured %}
  {% assign pick_label = "おすすめの動画" %}
{% elsif episodes.size > 0 %}
  {% assign pick = episodes.last %}
  {% assign pick_label = "最新の動画" %}
{% endif %}

{% if pick %}
## {{ pick_label }}

{% include youtube-embed.html id=pick.youtube_id title=pick.title %}

第 {{ pick.episode }} 回「{{ pick.title }}」の補足・参考資料は[こちら]({{ pick.url | relative_url }})
{% else %}
{% capture uploads_id %}UU{{ ch.youtube_channel_id | slice: 2, 100 }}{% endcapture %}
## 最新の動画

{% include youtube-embed.html list=uploads_id title="ためになる放課後 の最新動画" %}
{% endif %}

## リンク

- YouTube：[{{ ch.handle }}]({{ ch.youtube_url }})
- Twitter：[{{ ch.handle }}]({{ ch.twitter_url }})
- [おたよりフォーム]({{ general_form.url }})：ご意見・ご感想・取り上げてほしい話題などをお寄せください。
