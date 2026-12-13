# Python 课程实验与作业汇总页

GitHub Pages 站点源码，线上地址：<https://hanna2126.github.io/>

页面为单文件 `index.html`（内联 CSS，无外部依赖、无构建步骤），列出 Python 程序设计课程的 5 个实验与 5 份作业，并链接到各自的仓库、实验报告与技术博客。

## 内容结构

| 区块 | 内容 |
|---|---|
| 首屏 | 标题、学期信息与四项统计（10 项实验与作业 / 5 个实验仓库 / 4 份实验报告 / 100% 公开） |
| 课程实验 01—05 | Vibe Coding lab1、Streamlit 销售看板、容器实验、文档审查 Agent、新闻爬虫 |
| 课程作业 06—10 | 字符田字格、科赫雪花、蒙特卡罗图形、「十五五」热词、模块入口与 `__main__` |
| 页脚 | 运行方式与仓库说明 |

## 修改方式

所有条目直接写在 `index.html` 里：找到对应 `<article class="item">`，改标题、描述、标签与链接即可。样式集中在文件顶部的 `<style>` 块。

```bash
git add index.html
git commit -m "update: 更新实验列表"
git push
```

推送后约 1 分钟，GitHub Pages 自动重新构建。
