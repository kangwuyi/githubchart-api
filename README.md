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

name: Build Native GitHub Chart SVG

on:
schedule: # 每天 UTC 00:00（北京时间 08:00）自动更新 - cron: "0 0 \* \* \*"
workflow_dispatch:
push:
branches: - master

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
          SERVER_PID=$!

          # 等待 3 秒确保服务完全启动
          sleep 3

          # 抓取默认绿色主题图表（本地 4567 端口）
          curl -f -s "http://localhost:4567/kangwuyi" -o dist/githubchart-green.svg

          # 抓取自定义颜色主题图表（示例：#409ba5 蓝色系）
          curl -f -s "http://localhost:4567/409ba5/kangwuyi" -o dist/githubchart-blue.svg

          # 关闭后台服务
          kill $SERVER_PID

      # 4. 发布生成的静态 SVG 到 GitHub Pages
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          publish_branch: gh-pages
          force_orphan: true
