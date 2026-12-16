# keleBlog

[English](README.md) · **简体中文**

[**在线阅读 →**](https://kele0808.github.io/keleBlog/) · [项目](https://kele0808.github.io/keleBlog/projects/) · [RSS 订阅](https://kele0808.github.io/keleBlog/index.xml)

这里记录我在做智能体项目和研究分布式系统时遇到的问题。我习惯把源码、实验和设计取舍放在一起写，方便日后回看当时为什么这样做。

## 从一个问题读起

| 问题 | 推荐阅读 |
| --- | --- |
| 长期运行的智能体如何处理过时的记忆？ | [Agent Memory 年度研究路线图](https://kele0808.github.io/keleBlog/posts/agent-memory-research-roadmap-2027/) |
| 构建智能体运行时，需要补齐哪些能力？ | [Agent Infra 学习路线](https://kele0808.github.io/keleBlog/posts/agent-infra-roadmap/) |
| 读 Kafka 源码应该从哪里入手？ | [从生产者到 Broker](https://kele0808.github.io/keleBlog/posts/kafka-source-code-plan/) |
| 回归、决策树和聚类之间有什么联系？ | [机器学习系列笔记](https://kele0808.github.io/keleBlog/posts/ml-notes-foundations/) |

## 本地预览

使用与 [GitHub Pages 构建流程](.github/workflows/deploy.yml)相同的 **Hugo Extended 0.148.0**。仓库已包含 [PaperMod 主题](themes/PaperMod/)。

```bash
git clone https://github.com/kele0808/keleBlog.git
cd keleBlog
hugo server -D
```

打开 Hugo 输出的地址。`-D` 让预览包含草稿。运行 `hugo --gc --minify` 可以在 `public/` 下生成发布版本。

## 内容和样式

- [文章](content/posts/)和[系列](content/series/)存放 Markdown 源文件。
- [页面模板](layouts/)和[样式资源](assets/)用于定制主题。
- [hugo.toml](hugo.toml) 配置站点地址、导航和发布选项。推送到 `main` 会触发 Pages 部署。
