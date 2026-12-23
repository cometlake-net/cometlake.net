# cometlake.net

sakimori の個人サイトです。プロフィールと各サービスへのリンクを掲載しています。
トップページ（`/`）は `/profile` にリダイレクトします。

## 開発

Node.js 22.23.4 以上が必要です。

```sh
npm ci
npm run dev -- --background
```

開発サーバーは `npm run astro -- dev status` で状態確認、`npm run astro -- dev logs` でログ確認、`npm run astro -- dev stop` で停止できます。

`npm run build` で静的サイトを `dist/` に出力します。

## 使用ライブラリとライセンス

| ライブラリ | 用途 | ライセンス |
| --- | --- | --- |
| [Astro](https://astro.build/) | サイトのビルド | [MIT](https://github.com/withastro/astro/blob/main/LICENSE) |
| [Terminal CSS](https://terminalcss.xyz/) 0.7.4 | サイトのスタイル（CDN） | [MIT](https://github.com/Gioni06/terminal.css/blob/master/LICENSE) |
| [Simple Icons](https://simpleicons.org/) | プロフィールのリンク用アイコン（CDN） | [CC0 1.0（プロジェクト全体）](https://github.com/simple-icons/simple-icons/blob/develop/LICENSE.md) |

Simple Icons の CC0 は、個々のロゴのライセンスや商標の使用許諾を示すものではありません。ロゴごとに適用される条件については、[Simple Icons の免責事項](https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md)を参照してください。
