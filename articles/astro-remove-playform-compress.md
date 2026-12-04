---
title: "@playform/compress を外したら Astro のビルドが十数秒になった"
emoji: "🗜️"
type: "tech"
topics: [astro, build, 画像圧縮]
published: true
publication_name: "port_inc"
---

:::message
この記事は [ポート株式会社 サービス開発部 Advent Calendar 2026](https://adventar.org/calendars/12982) の 4 日目です。
:::

## はじめに

Astro で作っている個人サイト ([tepbyte.dev](https://tepbyte.dev/)) では、ビルドの出力を `@playform/compress` という integration で圧縮していました。

https://github.com/PlayForm/Compress

compress は HTML や CSS、JS、画像、SVG、JSON をまとめて圧縮してくれる integration です。
サイトを Astro で作り直したときに、ノリで入れていました。

```js:astro.config.mjs
integrations: [
  solidJs(),
  compress({
    CSS: { csso: false },
  }),
],
```

ビルドは GitHub Actions で自動で走っていたので、かかる時間は気に留めていませんでした。
あるときデプロイのやり方を変えることになり、そのついでにビルドの時間を見てみると、3 分半〜7 分半ほどかかっていました。

23 ページしかない静的サイトのビルドにしては長すぎです。

今回は、その数分が何に使われていたのかを調べて、compress を外すまでの話です。

## ビルドのログを見る

まずは、ビルドのどこに時間がかかっているのか、Actions のログを見てみます。

ログには、compress が種類ごとに圧縮を終えるたびに出した行が残っていました。

```
07:55:18 ✓ Successfully compressed a total of 23 HTML files for 7.54 KB.
08:01:12 ✓ Successfully compressed a total of 9 Image files for 6.05 MB.
08:01:12 ✓ Successfully compressed a total of 1 JavaScript file for 54 Bytes.
08:01:12 ✓ Successfully compressed a total of 1 SVG file for 78 Bytes.
08:01:12 [build] 23 page(s) built in 6m 0s
```

compress は、HTML、画像、JavaScript、SVG と、1 種類ずつ前のものが終わってから次に取りかかります。
なので、HTML の行から画像の行までの 6 分近くは、画像の圧縮にかかった時間です。
最後の行は Astro がビルドの終わりに出したもので、このときの 6 分のビルドは、ほとんどが画像の圧縮だったことになります。

## 圧縮の中身を見る

では、画像の何にそんなに時間がかかっていたのか。
ほとんどは、Astro がページ用に作った WebP 535 件を、compress がエンコードし直す時間でした。

しかも、その結果は 1 件も使われていませんでした。
compress は、元より小さくなったものだけを書き込みます。
書き込んだファイルは、減った量とともに 1 件ずつログに出ます。
そこに出ていた画像は PNG の 9 件だけで、WebP は 1 件もありませんでした。
WebP はデフォルトで可逆 (`lossless: true`) でエンコードし直すので、どれも元より小さくならなかったのです。

9 件のうち 7 件は、記事に貼った画像の元の PNG です。

ページが読み込むのは、Astro がそこから作った WebP と JPEG です。
元の PNG は、どのページからも参照されていません。
画像の行の「6.05 MB」は減った量の合計で、ほとんどがこの 7 件の分です。

残りの 2 件は、`public/` に置いたアイコンと OGP の画像です。
これは、置く前に一度圧縮しておけば済みます。

compress は、画像のほかに HTML も圧縮していました。
ただ、HTML の空白は、Astro の `compressHTML` がデフォルトでもう詰めてくれています。

https://docs.astro.build/en/reference/configuration-reference/#compresshtml

そのうえ、このサイトの配信元は Cloudflare です。
ブラウザに届く HTML は、Cloudflare が品質 4 の Brotli でさらに圧縮しています。

https://blog.cloudflare.com/this-is-brotli-from-origin/

compress あり、なしでビルドした HTML に、同じ品質 4 の Brotli をかけて比べました。
compress を通しても、1 ページあたり 30〜100 バイトほどしか小さくなっていませんでした。

画像 2 件と HTML を合わせても、ブラウザに届く分は 4.3 KB ほどしか小さくなっていませんでした。

## 結果

時間を食っていたのは画像なので、画像の圧縮だけを `Image: false` で止める手もあります。
ただ、残る HTML も 1 ページあたり数十バイトしか小さくならないので、compress ごと外してしまいました。

```diff js:astro.config.mjs
-import compress from '@playform/compress'
 ...
-  integrations: [
-    solidJs(),
-    compress({
-      CSS: { csso: false },
-    }),
-  ],
+  integrations: [solidJs()],
```

Actions のビルドのステップは、3 分半〜7 分半ほどから 14〜16 秒と、10 倍以上速くなりました 🎉

## おわりに

compress は、ビルドの時間のほとんどを、Astro がもう作った WebP をエンコードし直しては捨てることに使っていました。
書き込んでいたのも、ほとんどがどのページも使っていない画像でした。

ブラウザに届くものは、サイト全体で数 KB しか変わっていませんでした。
外すと、ビルドは十数秒で終わるようになりました。

ノリで入れずに、ちゃんと効果を測ってから入れましょう。
