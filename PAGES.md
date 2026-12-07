# Bunpo Notes — Pages 分支

mdbook 构建产物（含线上直接手改的页面）。线上：https://emilelu.github.io/BunpoNotes/

## 手改页面的现状（2026-12-07 更新）

线上有三页曾在 2026-06-16/17 直接改 HTML：`content/71-gentei.html`、`content/81-fukujoshi-2.html`、`content/84-85-setsuzokujoshi-te-fukugouhyougen.html`。

这些措辞**已经回填到 main 分支的 `src/`**（commit `1f23f60`），对应关系：

| 线上页 | 源文件 | 改动 |
| --- | --- | --- |
| `content/71-gentei.html` | `src/content/71-gentei.md:13-15` | 形容动词/动词注释改为「连用形」；`さえなければ` 去掉多余的 `<u>` 包裹 |
| `content/81-fukujoshi-2.html` | `src/content/81-fukujoshi-2.md:8,10,14` | 三处「连体」改为「连用」 |
| `content/84-85-…te-fukugouhyougen.html` | `src/content/84-85-…md:58,60` | 两处「换成连体形也可」改为「换成连用形也可」 |

因此重新 build **不会再丢内容**。剩下唯一的不确定是 mdbook 版本：本机没装 mdbook，无法确认旧产物具体由哪个版本生成，重建后搜索索引、主题文件、HTML 包装可能与本分支现有文件有非内容差异。若重建，建议：

1. `cargo install mdbook --locked` 或下载官方二进制；
2. 在 main 分支 `mdbook build`，用 `git diff --stat` 对比本分支，确认差异只出现在 `searchindex.*`、`book.js`、`css/` 之类；
3. 只替换 content 页与必要资源，保留本分支其余文件，避免主题回退。
