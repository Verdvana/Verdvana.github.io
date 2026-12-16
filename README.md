# Verdvana.github.io

[网站首页](https://verdvana.cn/) · [文章归档](https://verdvana.cn/archive/) · [在线工具](https://verdvana.cn/labs/) · [RSS 订阅](https://verdvana.cn/feed.xml)

这是 verdvana.cn 的源码仓库。网站使用 Jekyll 构建，通过 GitHub Pages 发布，包含数字集成电路设计、RTL、FPGA 和 EDA 工具相关的技术文章，以及在浏览器中运行的交互式实验和实用工具。

## 本地预览

安装 Git、Ruby 和 Bundler 后，在终端执行以下命令。仓库的 [Gemfile.lock](Gemfile.lock) 记录了依赖版本和 Bundler 版本。

```sh
git clone https://github.com/Verdvana/Verdvana.github.io.git
cd Verdvana.github.io
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

打开 [http://localhost:4000](http://localhost:4000) 预览。首次构建需要联网获取远程主题。修改 `_config.yml` 后，请重启预览服务。

## 内容维护

| 任务 | 相关文件 |
| --- | --- |
| 更新首页 | [index.html](index.html) |
| 发布文章 | 在 [_posts/](_posts/) 中创建 `YYYY-MM-DD-title.md`，填写文章标题、日期、标签和布局 |
| 添加工具 | 在 [labs/](labs/) 中添加页面，在 [_data/labs.yml](_data/labs.yml) 中登记同名 `slug`、简介和缩略图 |
| 修改页面布局和公共组件 | [_layouts/](_layouts/) 和 [_includes/](_includes/) |
| 更新样式、脚本和图片 | [assets/](assets/) 和 [static/](static/) |
| 调整站点配置 | [_config.yml](_config.yml) |

## 发布前检查

在仓库根目录运行以下命令。两个 Python 3 脚本会检查文章文件名、日期、页面元数据和重复链接，最后一步将静态站点生成到 `_site/`。

```sh
python3 scripts/check_posts.py
python3 scripts/check_frontmatter.py
bundle exec jekyll build
```

在 macOS 上，如果文章检查只报告 `_posts/.DS_Store`，这是 Finder 生成的本地文件，Git 已忽略它。

提交前请检查变更清单。此仓库公开可读，Jekyll 的 `exclude` 只控制网站构建，无法隐藏已提交的文件。

## 许可

仓库中的 MIT 许可文本及原始版权声明见 [LICENSE](LICENSE)。使用第三方素材或组件时，请核对各自的授权条款。
