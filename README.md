# keleBlog

**English** · [简体中文](README.zh-CN.md)

[**Read the blog →**](https://kele0808.github.io/keleBlog/) · [Projects](https://kele0808.github.io/keleBlog/projects/) · [RSS](https://kele0808.github.io/keleBlog/index.xml)

I write about the questions that come up while I build AI agents and study distributed systems. Most posts are in Chinese. The notes pair source code with experiments and explain which design choices I would make again.

## Pick a starting point

| Question | Reading |
| --- | --- |
| How should a long-running agent handle facts that change? | [Adaptive memory research plan](https://kele0808.github.io/keleBlog/posts/agent-memory-research-roadmap-2027/) |
| What should I study to build an agent runtime? | [Agent infrastructure roadmap](https://kele0808.github.io/keleBlog/posts/agent-infra-roadmap/) |
| Where should I start reading Kafka’s source? | [From producer to broker](https://kele0808.github.io/keleBlog/posts/kafka-source-code-plan/) |
| How do regression, trees and clustering fit together? | [Machine learning notes](https://kele0808.github.io/keleBlog/posts/ml-notes-foundations/) |

## Preview the site

Use **Hugo Extended 0.148.0**, the version used by [GitHub Pages CI](.github/workflows/deploy.yml). The [PaperMod theme](themes/PaperMod/) is included in the repository.

```bash
git clone https://github.com/kele0808/keleBlog.git
cd keleBlog
hugo server -D
```

Open the URL printed by Hugo. The `-D` flag includes drafts in the preview. Run `hugo --gc --minify` to build the published version in `public/`.

## Where things live

- [Posts](content/posts/) and [series](content/series/) hold the Markdown sources.
- [Layouts](layouts/) and [assets](assets/) customize the theme.
- [hugo.toml](hugo.toml) sets the site URL, navigation and publishing options. Pushes to `main` trigger the Pages deployment.
