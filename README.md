# [Github Chart API](https://ghchart.rshah.org)

Make this:

![2016rshah's Github chart](https://ghchart.rshah.org/2016rshah)

with this:

    <img src="https://ghchart.rshah.org/2016rshah" alt="2016rshah's Github chart" />

Of course you can replace `2016rshah` with your own github username.

# Why

Being able to look back through the year and see how productive you've been is a great feeling, and that little green calendar is honestly one of my favorite data visualizations. But there's no reason it should be constrained to only living on the github website, you should be able to put it anywhere you want!

For example, I personally think it would really spiff up a [personal website](https://www.rshah.org/).

# Color Schemes

We also support custom color schemes! You can provide any base color and we will make shades for the chart. Just visit `https://ghchart.rshah.org/<HEX-COLOR>/2016rshah` and replace `<HEX-COLOR>` with your hex color code, not including the leading hashtag. For example if you want a blue-themed chart that is based around the hex color `#409ba5`, you can visit the following route:

    <img src="https://ghchart.rshah.org/409ba5/2016rshah" alt="2016rshah's Blue Github Chart" />

![2016rshah's Blue Github Chart](https://ghchart.rshah.org/409ba5/2016rshah)

# Contributing

If you see anything that can be improved send in an issue/PR.

To get the code up and running, make sure ruby, etc. is properly installed, then run `bundle install`, then run `ruby app.rb` and visit `localhost:4567` in your browser.

To deploy, make sure heroku cli is installed, login, add the heroku remote, and run `git push heroku master`.

# See also

The [github repo](https://github.com/2016rshah/githubchart-api)

The [actual site](https://ghchart.rshah.org)

This [ruby gem](https://github.com/akerl/githubchart)

# 补充说明

将此仓库设置为 github action

# 使用 GitHub Actions 部署原生 `githubchart-api` 静态图表指南

通过 **GitHub Actions + GitHub Pages**，可以直接在工作流中临时启动仓库原生的 Ruby (Sinatra) 服务（`app.rb`），抓取其渲染的原版 SVG 贡献图并发布为静态文件。该方案无需维护外部服务器，彻底消除冷启动延迟，同时保留原版（含月份、星期标签及自定义主题色）的视觉效果。

---

## 第一步：开启仓库读写权限

1. 进入仓库页面（例如 `kangwuyi/githubchart-api`）。
2. 点击顶部菜单栏的 **Settings** -> 左侧栏的 **Actions** -> **General**。
3. 向下滚动至 **Workflow permissions**，勾选 **Read and write permissions**，然后点击 **Save**。

---

## 第二步：创建 GitHub Actions 工作流

在仓库中新建文件 `.github/workflows/build-chart.yml`，粘贴以下完整配置（已适配 `master` 分支、Ruby 3.1 最新补丁版及 Node 24 运行环境）：

```yaml
name: Build Native GitHub Chart SVG

on:
  schedule:
    # 每天 UTC 00:00（北京时间/香港时间 08:00）自动更新
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - master

permissions:
  contents: write

jobs:
  build-svg:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      # 1. 检出当前仓库代码（使用 v5 适配 Node 24 运行环境）
      - name: Checkout Repository
        uses: actions/checkout@v5

      # 2. 显式指定 Ruby 3.1 最新补丁版（覆盖仓库内旧版 .ruby-version 的 3.1.2）
      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.1"
          bundler-cache: true

      # 3. 后台启动 app.rb 服务并抓取原版渲染后的 SVG
      - name: Run App and Export SVGs
        run: |
          mkdir -p dist
          # 在后台启动 Sinatra 服务，监听 4567 端口
          bundle exec ruby app.rb -p 4567 &
          SERVER_PID=\$!

          # 等待 3 秒确保服务完全启动
          sleep 3

          # 抓取默认绿色主题图表（本地 4567 端口）
          curl -f -s "http://localhost:4567/kangwuyi" -o dist/githubchart-green.svg

          # 抓取自定义颜色主题图表（示例：#409ba5 蓝色系）
          curl -f -s "http://localhost:4567/409ba5/kangwuyi" -o dist/githubchart-blue.svg

          # 关闭后台服务
          kill \$SERVER_PID

      # 4. 发布生成的静态 SVG 到 GitHub Pages
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: \${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          publish_branch: gh-pages
          force_orphan: true
```

> **提示**：如需为其他账号生成图表，将上述 `curl` 命令中的 `kangwuyi` 替换为目标 GitHub 用户名即可；如需其他配色，可将 `409ba5` 替换为任意不带 `#` 号的十六进制色值。

---

## 第三步：触发运行并开启 GitHub Pages

1. 提交 `.github/workflows/build-chart.yml` 后，进入仓库顶部的 **Actions** 标签页。
2. 等待 **Build Native GitHub Chart SVG** 工作流运行完成（显示绿色对勾），此时仓库会自动生成 `gh-pages` 分支。
3. 进入仓库的 **Settings** -> 左侧栏的 **Pages**。
4. 在 **Build and deployment** 下方：
   - **Source** 选择 `Deploy from a branch`。
   - **Branch** 选择 `gh-pages` 和 `/ (root)`，点击 **Save**。

---

## 第四步：引用生成的静态图表

部署生效后（约 1 分钟），即可通过以下链接在博客、个人主页或 README 中直接引用：

- **原版绿色主题**：`https://github.io`
- **自定义蓝色主题**：`https://github.io`
