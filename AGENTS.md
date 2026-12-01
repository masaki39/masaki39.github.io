# AGENTS.md

個人サイト「砂の書庫」（https://masaki39.net）。[Quartz 5](https://github.com/jackyzha0/quartz) の fork で、Obsidian の公開用ノートを GitHub Pages に配信している。

## 構成

- `v5` ブランチ: 本番。push すると `.github/workflows/deploy.yml` がビルドしてデプロイする（毎月2日にも定期実行）。
- `upstream` リモート: `jackyzha0/quartz`。`quartz/` と `docs/` は upstream のものなので、原則として編集しない。
- `content/`: ローカルでは Obsidian vault の公開フォルダへのシンボリックリンク。リポジトリには `pnpm quartz sync` で実体がコミットされる。直接編集しない。
- `quartz.config.yaml` / `quartz.lock.json`: サイト設定とプラグインのピン留め。
- `quartz-plugins/`: 自作のローカルプラグイン（kofi-support, terminal-hero, popular-posts）。`dist/` もコミットする。ソースを変えたら `node scripts/build-local-plugins.mjs` でビルドする。
- `quartz/styles/custom.scss`: サイト独自のスタイル。
- `scripts/`: このサイト独自の CI スクリプト。依存は `scripts/package.json` にある（Quartz の `package.json` には足さない）。
  - `fetch-popular.mjs`: GA4 から先月の人気記事を取得し、popular-posts プラグインのデータにする（CI のみ。`GA_CREDENTIALS` と `GA_PROPERTY_ID` が必要）。
  - `normalize-content-nfc.mjs`: CI 上でファイル名を NFC に揃える。

## パッケージマネージャー

npm ではなく **pnpm** を使う（`npm` / `npx` は使わない）。

- 依存のインストール: `pnpm install --frozen-lockfile`
- Quartz CLI: `pnpm quartz <command>`（ドキュメントの `npx quartz` は読み替える）
- `pnpm-workspace.yaml` で、公開から1日未満のバージョンの拒否（`@quartz-community/*` と `@quartz-themes/*` は除外）と、依存パッケージの install script の無効化を設定している。
- upstream の `package-lock.json` は、マージを楽にするため手を付けずに残す。pnpm は使わない。
- 例外: `quartz plugin install` は、各プラグインの依存を Quartz 本体が npm で `.quartz/plugins/` に入れる。upstream のコードなので変更しない。

## よく使うコマンド

```bash
pnpm install --frozen-lockfile
pnpm quartz plugin install        # quartz.lock.json どおりにプラグインを入れる
pnpm quartz build --serve         # ローカルプレビュー
pnpm quartz sync                  # content をコミットして push（デプロイされる）
```

## upstream の更新手順

`pnpm quartz upgrade` は内部で `npm i` を実行するので使わない。代わりに次の手順で行う。

1. `git fetch upstream && git merge upstream/v5`
   - `content` がシンボリックリンクなので、作業ツリーで merge すると stash の段階で失敗することがある。その場合は `git worktree add` で別の作業ツリーを作ってそこで merge し、`v5` を fast-forward する。
2. `pnpm import`: upstream の `package-lock.json` から `pnpm-lock.yaml` を作り直し、upstream と同じバージョンを使う。
3. `pnpm install --frozen-lockfile`
4. `docs/getting-started/upgrading.md` の該当バージョンの項目を読み、必要なら `pnpm quartz plugin doctor --fix` を実行する。
5. `pnpm quartz plugin install --latest` でプラグインを更新する。
6. `pnpm quartz build` で、警告と表示（特に popular-posts、terminal-hero、kofi-support）を確認する。

## 注意

- footer の `links.🐙 GitHub` について出る「unknown option」の警告は誤検知なので無視してよい。
- `quartz.lock.json` にローカルプラグインが無いという警告も、ローカルプラグインなので問題ない。
