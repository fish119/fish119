title: Markdown转换工具选型
tags:
    - AI

categories:
    - 小技巧

date: 2026-11-29 12:35:00

---

为了提高AI效率，节省Token，安装试用了3款Markdown转换工具，记录如下：

<!-- more -->

## 工具概述及定位

| 工具                        | 定位                     | 实现           | 最强项                                                            | 明显短板                                                                 |
| --------------------------- | ------------------------ | -------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **pdf-inspector**     | PDF 专用解析器           | Rust，本机运行 | 阅读顺序、表格、标题、速度                                        | 只能处理 PDF；不做 OCR，只标出“哪几页是扫描页”                         |
| **@firecrawl/anydoc** | Office 多格式转换        | Rust，本机运行 | docx/pptx/xlsx/odt/rtf/epub/csv 转干净的 GFM，毫秒级              | 扫描型 PDF 本地读不了，OCR 要走 `--ocr hosted`（Firecrawl 云、要 key） |
| **markitdown**        | 通用格式转换入口（微软） | Python         | 支持格式最多：PDF/Office/HTML/EPUB/ZIP/YouTube/音频，并有插件体系 | PDF 是它最弱一环，无 OCR，依赖较重                                       |

### 关键依据

在 [OpenDataLoader 的 200 份真实 PDF 基准](https://firecrawl.github.io/pdf-inspector/)上：pdf-inspector 综合 **0.875**（表格 0.814、标题 0.788），MarkItDown **0.589**（表格 0.273、标题 0），完整跑完 0.47s 对 16.2s，差距是数量和量级上的差距，不只是“稍好一点”。这基本决定了 **PDF 任务不要用 markitdown**。

### 结论

- PDF 为主（报告、论文、财报、合同）→ **pdf-inspector**
- Word/PPT/Excel 批量转 → **anydoc**（它也是三者里唯一有 Node、Python、WASM 三套绑定、同一份输出稳定的）
- 网页、EPUB、压缩包、YouTube、音频等杂项，或想要“一条命令全包” → **markitdown**
- 需要扫描件 OCR 的场合：三者都不算本地方案，用 anydoc 的 hosted OCR 或另配 PaddleOCR/Tesseract

## pdf-inspector

[github地址](https://github.com/firecrawl/pdf-inspector)

```bash
npm install -g @firecrawl/pdf-inspector
pdf-inspector "F:\PDF\test.pdf" > "F:\PDF\test.md"
```

## firecrawl/anydoc

[github地址](https://github.com/firecrawl/anydoc)

```bash
npx @firecrawl/anydoc report.docx 
# 写入文件npx
@firecrawl/anydoc slides.pptx -o slides.md 
# 从 stdin 读取（CSV 需要 --format，因为它没有签名）
npx @firecrawl/anydoc - --format csv < data.csv 
# 扫描版 PDF？发送至 Firecrawl Parse 进行 OCRnpx 
@firecrawl/anydoc scan.pdf --ocr hosted
```

若要永久使用 `anydoc` 命令，可全局安装：`npm install -g @firecrawl/anydoc`。CLI 成功时退出码为 **0**，转换失败为 **1**，用法错误为 **2**，PDF 需要 OCR 时为 **3**。所有诊断信息输出到 stderr；Markdown 输出到 stdout。

## markitdown

[github地址](https://github.com/microsoft/markitdown)

```bash
uv tool install "markitdown[all]"
## 或按需安装：uv tool install "markitdown[pdf, docx, pptx]"
markitdown --version
```

官方提供的可选依赖项如下：

- `[all]` Installs all optional dependencies
- `[pptx]` Installs dependencies for PowerPoint files
- `[docx]` Installs dependencies for Word files
- `[xlsx]` Installs dependencies for Excel files
- `[xls]` Installs dependencies for older Excel files
- `[pdf]` Installs dependencies for PDF files
- `[outlook]` Installs dependencies for Outlook messages
- `[az-doc-intel]` Installs dependencies for Azure Document Intelligence
- `[az-content-understanding]` Installs dependencies for Azure Content Understanding
- `[audio-transcription]` Installs dependencies for audio transcription of wav and mp3 files
- `[youtube-transcription]` Installs dependencies for fetching YouTube video transcription

---

## 结论

- PDF 为主（报告、论文、财报、合同）→ **pdf-inspector**
- Word/PPT/Excel 批量转 → **anydoc**（它也是三者里唯一有 Node、Python、WASM 三套绑定、同一份输出稳定的）
- 网页、EPUB、压缩包、YouTube、音频等杂项，或想要“一条命令全包” → **markitdown**
