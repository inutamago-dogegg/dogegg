---
name: dogegg-site
description: どぐえぐのポートフォリオサイト (Astro + React + Tailwind, GitHub Pages) で作業するときの手順と注意点。作品・経歴・記事・趣味の追加/編集、タグやバッジ追加、ローカルビルド・確認、コミット/デプロイのときに使う。
---

# dogegg ポートフォリオサイト

Astro 7 + React 19 + Tailwind 4 の静的サイト。`main` への push と毎日0時 (UTC) の cron で `.github/workflows/pages.yml` がビルドし、GitHub Pages (https://inutamago-dogegg.github.io/dogegg/) に公開される。

## コマンド

```sh
npm install       # 初回
npm run dev       # http://localhost:4321
npm run build     # astro check (型チェック) → astro build、出力先は dist/
npm run preview   # dist/ をローカルで確認
```

変更後は必ず `npm run build`（最低でも `npx astro check`）を通す。CI は Linux 上で `npm ci && npm run build` を実行する。

## データの置き場所

ほぼすべてのコンテンツは `src/data/content.ts` にある。

| 内容 | 定数 / 型 |
|---|---|
| 作品 (Works) | `PROJECTS: ProjectYearGroup[]`（年ごと、新しい順）/ `ProjectItem` |
| 経歴 | `CAREERS: CareerItem[]` |
| 趣味 | `HOBBIES: HobbyItem[]` |
| スキル | `SKILL_SECTIONS` |
| 記事 | `ARTICLES: ArticleItem[]` |
| プロフィール・About | `PROFILE`, `ABOUT_CONTENT`, `SOCIAL_LINKS` |
| 技術タグ・ジャンル・リンク名 | `TECH`, `GENRE`, `LABELS`（文字列直書きではなくこれらを使う。無ければ追加する） |

- 作品の詳細本文は `src/data/projects/<slug>.md` に書き、`content.ts` で `?raw` を付けて import して `detailMarkdown` に渡す。
- 画像は `src/images/` に置き、`@/images/...` で import して `headerImage` 等に渡す。
- 関連リンクの OGP メタデータは `src/data/relatedLinkMetadata.ts` に置く。

## 作品カード / 詳細ダイアログ

- カード: `src/app/components/ProjectCard.tsx`
- 詳細ダイアログ: `src/app/components/ProjectDetailDialog.tsx`
- ジャンル別の配色: `src/data/projectPresentation.ts`

バッジ類（`ProjectItem` のフィールド）:
- `status?: '制作中' | '完成'`: カードのジャンルの横に表示される
- `onSale?: boolean`: 「販売中」のアンバー色バッジ。カードとダイアログの両方に表示され、`status` とは独立している
- `awards?: string[]`: 受賞歴

新しいバッジやフィールドを追加するときは、型 → データ → カード → ダイアログの順に、既存の `Badge variant="static"` のパターンに合わせて実装する。

## 注意点

- **import パスの大文字・小文字は実ファイル名と完全に一致させる。** Windows ではずれていてもビルドが通るが、Linux の CI では失敗する。画像を追加したら `git ls-files src/images` で実ファイル名を確認する。
- **依存を更新したら、Linux でも `npm ci` が通るか確認する。** Windows で作った `package-lock.json` からは wasm 系の optional 依存 (`@emnapi/*` など) が抜けることがあり、CI の `npm ci` が "Missing: ... from lock file" で落ちる。直すときは WSL (Ubuntu) で `npm install --package-lock-only` を実行して lock を作り直す。
- `src/images/desktop.ini` などの Windows のゴミファイルはコミットしない。
- このリポジトリでは、コミットと push を毎回確認せずに行ってよい（ユーザーの許可済み）。
