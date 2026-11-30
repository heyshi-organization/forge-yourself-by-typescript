# テンプレートから払い出して学習を始める

このリポジトリは GitHub の**テンプレートリポジトリ**です。課題は払い出した先で進め、元の教材には学習中の変更を入れません。

以下の `<owner>` は払い出し先の Organization またはユーザー、`<repo>` は払い出すリポジトリ名です。

## 1. 払い出して clone する

```bash
gh repo create <owner>/<repo> --public --template heyshi-organization/forge-yourself-by-typescript
git clone https://github.com/<owner>/<repo>.git && cd <repo>
```

画面から作る場合は、このリポジトリの **Use this template** を使います([GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template))。

- **public がおすすめ**です。private では、このリポジトリの CI が使う CodeQL と Dependency Review に有料の GitHub Code Security が必要です([GitHub Docs](https://docs.github.com/en/code-security/getting-started/github-security-features))
- テンプレート(このリポジトリ)は public なので、読み取れる人は誰でも払い出せます
- 払い出し先の履歴は、テンプレートとは別の1コミットから始まります。テンプレートの後の変更は自動では反映されません(→ [4章](#4-テンプレートの後の変更を取り込む))

## 2. 払い出し先の設定をする

設定はリポジトリごとです。**最初の PR を作る前に**済ませます。[github-settings.md](github-settings.md) の「このリポジトリでは適用済み」などの記録は元のリポジトリのもので、払い出し先には当てはまりません。

### 2-1. Dependency graph(画面で有効にする)

**Settings → Advanced Security → Dependency graph** を有効にします。無効だと `Dependency Review` が失敗します。確認(200 なら有効):

```bash
gh api repos/<owner>/<repo>/dependency-graph/sbom --jq .sbom.name
```

### 2-2. Secret Scanning・Dependabot

[github-settings.md の 1](github-settings.md#1-設定済み2026-11-25-に-api-で設定し実測で確認) のコマンドを、払い出し先に対して実行し、`enabled` になったことを確認します。

### 2-3. Actions の設定

[github-settings.md の 2-2](github-settings.md#2-2-actions-の設定) のとおりに設定します。

### 2-4. `main` のブランチ保護

clone したディレクトリで実行します。適用後は、`main` への変更は PR 経由になります。

```bash
gh api -X POST repos/<owner>/<repo>/rulesets --input .github/rulesets/protect-main.json
gh api repos/<owner>/<repo>/rulesets --jq '.[] | {name, enforcement}'
```

### 2-5. Dependabot の調整

このプロジェクトは Node.js 24 前提です。`@types/node` のメジャー更新は取り込まないので、`.github/dependabot.yml` の npm の設定に `ignore` を足します。

```yaml
- package-ecosystem: npm
  directory: /
  # (既存の設定はそのまま)
  ignore:
    - dependency-name: '@types/node'
      update-types: ['version-update:semver-major']
```

`dependabot.yml` が指定するラベルが無いと、Dependabot の PR に警告コメントが付きます。必要なら作ります。

```bash
gh label create dependencies -R <owner>/<repo>
gh label create github-actions -R <owner>/<repo>
```

## 3. 学習を始める

```bash
npm ci
npm run exercise          # 進捗を見る
git switch -c feature/ex01
```

[課題01](exercises/01-typescript-types.md) から順に進め、PR を作って `main` に取り込みます。

> ⚠️ `npm run verify` には `starter:check`(`starter/src` が自動生成の雛形と一致するかの検査)が含まれます。**`starter/src` に実装を書くと、ここで失敗します。** 学習中は、必要な検査を個別に実行してください。CI でこの検査が動くのは、`reference/src` か生成スクリプトを変えたときだけです。
>
> ```bash
> npm run typecheck && npm run lint && npm run format:check && npm run test:coverage && npm run exercise:verify && npm run check:workflows && npm run check:secrets && npm run lab:verify && npm run audit
> ```
>
> `npm run starter:generate` は実行しないでください。自分の実装が消えます。

詰まったら、課題文のヒント → [解説(HTML・答えを含む)](explanations/) の順に使います。解説はブラウザで開きます。

```bash
open docs/explanations/index.html      # macOS
```

## 4. テンプレートの後の変更を取り込む

取り込みたいコミットを選んで、`cherry-pick` します。

```bash
git remote add template https://github.com/heyshi-organization/forge-yourself-by-typescript.git   # 初回だけ
git fetch template
git switch -c docs/sync-from-template main
git log --oneline template/main        # 取り込むコミットを確認する
git cherry-pick <コミット>
```

同じファイルを自分でも変えていると、競合することがあります。マージコミットではなく、中身を変えた個々のコミットを指定してください。
