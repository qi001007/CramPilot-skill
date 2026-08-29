# CramPilot

<p align="center">
  <img src="docs/images/banner.svg" alt="CramPilot：把课程资料变成考前速通" width="100%">
</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="#为什么有用"><img alt="考前速通" src="https://img.shields.io/badge/定位-考前速通-2563eb"></a>
  <a href="#安全配置-mineru"><img alt="MinerU" src="https://img.shields.io/badge/MinerU-资料转换-059669"></a>
  <a href="#安装"><img alt="Codex skill" src="https://img.shields.io/badge/Codex-skill-8b5cf6"></a>
  <img alt="输出语言" src="https://img.shields.io/badge/输出-中文优先-f59e0b">
</p>

**把课程 PPT、Word、PDF 变成围绕作业题的考前速通。**

CramPilot 是一个 Codex skill。它先把课程资料用 MinerU 转成结构化 Markdown，再按章节进行考前冲刺。它不生成泛泛的复习提纲，而是抓住作业题、老师强调的内容和可画图的物理模型，把公式逐项讲透。

适合这些场景：

- 期末、半期考、资格考试前时间很紧；
- 课程资料是 PPT、Word、PDF，内容分散；
- 老师说“考试难度就是作业题难度”；
- 需要看懂公式的每个符号，而不是只会套公式；
- 需要把作业题从原题到解法完整过一遍。

## 为什么有用

- **项目式工作流：** 把原始资料、转换后的 Markdown、图片和笔记放在同一个课程项目里。
- **MinerU 转换：** 把 PDF / Word / PPT 转成可搜索 Markdown，尽量保留公式、图片和章节结构。
- **考试导向输出：** 先总结高概率考点，再讲概念定义、定理作用和必须背的公式。
- **作业题级别训练：** 先列原题，再分步讲解，最后总结可复用的题型套路。
- **可视化讲解：** 直接展示资料里的图，必要时生成强度分布、射线图、波形图或状态图。

## 预览

<p align="center">
  <img src="docs/images/core-map.png" alt="CramPilot 生成章节速通主线和物理图像" width="49%">
  <img src="docs/images/formula-decode.png" alt="CramPilot 逐项解释透镜傅里叶变换公式" width="49%">
</p>

<p align="center">
  <sub>从转换后的课程资料中生成章节地图和公式讲解。</sub>
</p>

## 工作流程

```mermaid
flowchart LR
    A[PPT / Word / PDF] --> B[MinerU Markdown]
    B --> C{选择章节}
    C --> D[定位作业题和强调内容]
    D --> E[解释公式和物理模型]
    E --> F[作业题分步讲解]
    F --> G[考试重点和题型总结]
```

## 安装

克隆仓库，把 skill 文件夹复制到 Codex skills 目录：

```powershell
git clone https://github.com/qi001007/CramPilot-skill.git
Copy-Item -Recurse .\crampilot "$HOME\.codex\skills\"
```

macOS / Linux：

```bash
git clone https://github.com/qi001007/CramPilot-skill.git
cp -R crampilot ~/.codex/skills/
```

重启 Codex 后，可以直接说：

```text
用 $cram-pilot 准备我的课程资料。
```

## 安全配置 MinerU

CramPilot 需要一个已配置好的 MinerU 集成来转换资料。请在你使用的环境或客户端设置里配置所需凭据。

安全规则：

- 不要把 API Key 放进提示词、源文件、Markdown 输出、截图或提交记录。
- 不要把凭据加到 `.env`、`notes.md` 或课程资料文件夹里。
- 如果 MinerU 不可用，CramPilot 会先停下并提示你完成配置。

## 建议用法

1. 把课程 PPT、Word、PDF 放进同一个课程文件夹。
2. 在 Codex 中打开这个文件夹作为工作项目。
3. 调用 `$cram-pilot`。
4. 等待资料转换报告。
5. 指定要速通的章节，例如：

```text
现在速通第3章。
```

## 仓库定位

- **仓库：** [qi001007/CramPilot-skill](https://github.com/qi001007/CramPilot-skill)
- **中文描述：** 考前速通 AI 工具：把 PPT、PDF、Word 课程资料转成 Markdown，按章节讲解重点、公式和作业题。
- **英文描述：** An AI skill that turns course PPTs, PDFs, and Word docs into focused, homework-level exam sprints.
- **Topics：** `codex-skill`, `ai-agent`, `exam-preparation`, `study-tools`, `mineru`, `pdf-to-markdown`, `document-conversion`, `students`, `exam-cram`, `lecture-notes`, `homework-help`, `chinese`
