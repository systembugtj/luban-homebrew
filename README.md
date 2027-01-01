# Linglong Homebrew Tap

本仓库为 Homebrew 第三方 tap，用于托管 Linglong 相关命令行工具与应用的 formula。

## 前置要求

- [Homebrew](https://brew.sh)（macOS 或 Linux）

## 使用方式

### 方式一：直接安装（推荐）

不先 tap，直接安装指定 formula，Homebrew 会自动添加本 tap：

```bash
brew install <YOUR_GITHUB_USER>/luban-homebrew/<formula>
```

例如（将 `YOUR_GITHUB_USER` 换成你的 GitHub 用户名）：

```bash
brew install YOUR_GITHUB_USER/luban-homebrew/my-app
```

### 方式二：先 tap 再安装

```bash
# 添加 tap（仓库名 luban-homebrew）
brew tap YOUR_GITHUB_USER/luban-homebrew

# 安装 formula
brew install <formula>
# 或明确指定 tap 下的 formula，避免与 homebrew-core 同名冲突
brew install YOUR_GITHUB_USER/luban-homebrew/<formula>
```

### 在 Brewfile 中使用

```ruby
tap "YOUR_GITHUB_USER/luban-homebrew"
brew "<formula>"
```

## 当前提供的 Formula

当前提供的 Formula 如下：

| Formula | 说明 |
|---------|------|
| **gopdf** | [gopdfjs/gopdf-cli](https://github.com/gopdfjs/gopdf-cli) — local PDF CLI (compress, analyze, OCR, MCP). Until `@gopdfjs/pdf-cli` is published to npm, install from `main` with `brew install --HEAD systembugtj/luban-homebrew/gopdf`. |
| **gopdf** | [gopdfjs/gopdf-cli](https://github.com/gopdfjs/gopdf-cli) — local PDF CLI (compress, analyze, OCR, MCP). npm 发布前：`brew install --HEAD systembugtj/luban-homebrew/gopdf` |

## 发布到 GitHub

1. 在 GitHub 上创建仓库，名称 **`luban-homebrew`**（tap：`brew tap user/luban-homebrew`）。
2. 将本仓库与远程关联并推送：

   ```bash
   git remote add origin https://github.com/YOUR_GITHUB_USER/luban-homebrew.git
   git push -u origin main
   ```

3. 使用 GitHub CLI 一键创建并推送（需已安装 `brew install gh`）：

   ```bash
   gh repo create YOUR_GITHUB_USER/luban-homebrew --push --public --source .
   ```

## 添加新的 Formula

- 将 formula 的 Ruby 文件放在 **`Formula/`** 目录下，扩展名为 `.rb`。
- 可参考 **`Formula/example-app.rb.example`**：复制为 `你的应用名.rb`，替换 `url`、`version`、`sha256` 和 `bin.install` 中的二进制名。计算 sha256：`curl -L <url> | shasum -a 256`。
- 命名避免与 [homebrew-core](https://github.com/Homebrew/homebrew-core) 冲突时，可使用带前缀的名字（例如 `linglong-xxx`）。
- 本地测试：

  ```bash
  brew install --build-from-source ./Formula/<formula>.rb
  # 或 tap 后
  brew install YOUR_GITHUB_USER/luban-homebrew/<formula>
  ```

## Pull request 流程

- 新 CLI、命令行工具和库使用 Formula；macOS 图形应用使用 Cask。
- 从最新的 `main` 创建 `feature/<name>` 分支，向 `main` 提 PR。CI 对 Formula/Cask 执行 Homebrew 严格审计，安装并测试 Formula，并扫描 GitHub Actions 安全风险。
- `main` 只接受 PR；合并前等待必需检查通过并完成审阅。
- 禁止直接推送 `main`。仓库管理员须在 GitHub Rulesets 为 `main` 启用“要求 PR”，并将 `Homebrew formula checks`、`GitHub Actions security scan` 设为必需检查。

更多说明见 [Homebrew — How to Create and Maintain a Tap](https://docs.brew.sh/How-to-Create-and-Maintain-a-Tap)。
