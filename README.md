# 简表 PDF（DocGrid Local）— 免装 Python · 100% 离线 PDF 表格转 Excel & Dify RAG 提取工具

![简表 PDF 封面](./assets/cover.png)

> **Windows 10/11 解压双击即用 · 无需安装 Python · 首次运行也不联网 · 仅绑定本机 `127.0.0.1`**  
> 专为禁止将未披露财报、研报、合同、对账单上传至任何云端的 **财务 / 审计 / 投研 / AI 知识库（Dify / FastGPT / RagFlow）** 用户打造。  
> **国内高速直下产品页（无需梯子）**：[https://docgrid.regpulsehq.com](https://docgrid.regpulsehq.com)  
> **作者爱发电官方主页（Pro 版获取与版本更新）**：[https://ifdian.net/a/hachileviathan](https://ifdian.net/a/hachileviathan)

---

## 立即下载免费离线试用版（v1.1.1 Win64 独立便携版）

- 🚀 **国内高速直链下载（无需 GitHub 加速）**：[前往 `docgrid.regpulsehq.com` 一键下载免费试用版（32.36 MB）](https://docgrid.regpulsehq.com/download/trial?src=github_readme)
- 📦 **GitHub Releases 下载**：[前往 Releases 下载 `docgrid-local-trial-v1.1.1-win64.zip`（32.36 MB）](https://github.com/KouchaOguri/docgrid-local-free-trial/releases/latest)

1. 下载并解压到任意本地文件夹；
2. 双击 **`启动免费试用版.bat`**（无需安装 Python，首次也无需联网）；
3. 浏览器自动打开 `http://127.0.0.1:8765`，直接拖入你手头的原生 PDF 实测提取效果！

*校验码（SHA-256）*：`d96295f861e0731693132324ac53a24b4ad6930d50c93fcc18af7b559aecea97`（亦见 Release 附带的 `SHA256SUMS.txt`）。

---

## v1.1.1 真实公开 A 股季报实测升级（宁德时代 / 平安银行）

- **自动修复 Word/WPS 导出财报错位幽灵列**：真实巨潮资讯网《宁德时代 2025 年三季度报告》第 1 页原始提取为 `15×14` 稀疏错位网格且指标名跨行断裂，v1.1.1 自动归一为干净 **`10×5`** 财务表（29/29 数值 100% 保留，`归属于上市公司股东的净利润（千元）` 等长指标名完整合行）；全报告 12 页 20 张有框表 **415/415 数值全部保真**。
- **自动修复中文单元格断词换行与括号负数**：真实《平安银行 2025 年三季度报告》有框主表 23 张 **667/667 数值全部保真**，`扣除非经常性损益后归属于本行股东的净利润` 零断词换行，`(-5,400.00)` / `(9.2%)` / `（6,240.25）` 均写为 Excel 真实负数/负百分比。

---

## 为什么做这个工具？（实测解决的 4 个高频痛点）

| 常见痛点 | 简表 PDF（DocGrid Local v1.1.1）的处理方式 |
|---|---|
| 公司合规严禁把财报/合同传到在线网站或大模型 API | **100% 物理断网运行**：内置离线 `cl100k_base` 词表缓存，严格仅监听 `127.0.0.1`，通过禁网隔离验收。 |
| 国内年报/研报大量使用**中文标准三线表**（无竖线），普通工具漏检或切碎 | **有框网格表 + 中文标准三线表双引擎识别**：自动保持表头与列对齐。 |
| 导出的 CSV 在 Windows Excel 里中文乱码，括号负数 `（6,240.25）` 变文本 | CSV 默认内置 **UTF-8-BOM** 双击不乱码；Pro 版 `tables_all.xlsx` 自动识别全角/半角括号负数、人民币/美元/欧元与百分比为**真实 Excel 数值**。 |
| Dify / FastGPT 直接传 PDF 经常切碎表格、中文多空格、丢页码 | 智能 CJK 段落拼接 + `<!-- page: N -->` 页码锚点 + 严格 `<= 512 tokens` 的确定性分块，保留精确页码与表格 ID 溯源。 |

### 中文标准三线表实测输出示例（`REAL_PDF_AUDIT.json`）

```markdown
| 业务分部 | 本期收入(万元) | 上期收入(万元) | 毛利率 |
| --- | --- | --- | --- |
| 企业云服务 | 8,420.00 | 6,910.50 | 68.40% |
| 行业数据中台 | 3,150.25 | 2,890.00 | 54.15% |
| 专业实施服务 | 910.25 | 699.50 | 31.20% |
```

*诚实说明*：上述精度与基准数据来自 20 份标准财务/多栏合成基准（有框表格 `335/335` 单元格 100% 精确、`0/218` 数值错误、`0` 分块越界）及 5 份中文字体财报/三线表/跨页表/混合扫描件压力测试。不同券商或企业的真实 PDF 排版差异极大，**强烈建议先下载免费试用版用你自己的文件实测**。

---

## 诚实边界（不支持项）

- **仅支持原生数字 PDF**（鼠标能直接选中文字的 PDF），**不包含图片扫描件 OCR 识别**。
- 遇到纯图片扫描页或加密 PDF，程序会在审计清单 `manifest.json / manifest.csv` 中诚实标注 `needs_ocr` / `encrypted_pdf` 并跳过，绝不胡编内容。
- 部分银行财报附注采用**不连续分段底线表**（非完整横线），目前仍在持续迭代，强烈建议先用免费试用版拿手头真实文档实测。
- 仅支持 **Windows 10 / 11（64 位）**。

---

## 免费试用版 vs Pro 批量版（`¥69` 一次性买断）

| 功能项 | 免费试用版（GitHub Releases） | Pro 批量版（`¥69` 一次性买断，无续费） |
|---|---|---|
| 免装 Python · 100% 离线运行 | ✅ | ✅ |
| 有框网格表 + 中文标准三线表提取 | ✅ | ✅ |
| 干净 Markdown + UTF-8-BOM CSV | ✅ | ✅ |
| 单次文件上限 / 页数上限 | 1 份 / 20 页 | **200 份整个文件夹递归批量 / 200 页** |
| 汇总 Excel 工作簿（`tables_all.xlsx`，真实数值/百分比格式） | ❌ | ✅ |
| Dify / FastGPT 直接导入分块（`dify_ready/*_chunks.md`） | ❌ | ✅ |
| 命令行批量模式（`DocGridPro.exe extract`） | ❌ | ✅ |

### 获取 Pro 批量版（`¥69` 一次性买断，无续费）
- 👉 **[前往爱发电官方主页获取 Pro v1.1.1 独立离线版（¥69 买断，支持微信 / 支付宝）](https://ifdian.net/a/hachileviathan)**（国内高速介绍与预约页：[https://docgrid.regpulsehq.com](https://docgrid.regpulsehq.com)）
  - **无自动续费**：爱发电按月赞助为单次预付，选择 1 个月（`¥69`）即一次性买断，无需续费；
  - **交付方式**：目前爱发电创作者认证审核中（预计 1–2 个工作日，审核期间公开主页暂显示「未认证创作者」）；过审后将立即升级为付款自动解锁国内高速直链，亦可先在 [docgrid.regpulsehq.com](https://docgrid.regpulsehq.com) 留下邮箱预约开通通知或发邮件至 `hachileviathan@gmail.com` 获取 `docgrid-local-pro-v1.1.1-win64.zip`（32.35 MB，SHA-256 `a5f4458ec1be87fd4c77a3c5761dc9053f4bad105c82d21f253e28bf922f4faa`）；
  - 永久离线使用，免费同步 `v1.x` 后续更新。
- 如需反馈真实 PDF 排版问题或咨询企业批量授权：
  - 提交 [GitHub Issue](https://github.com/KouchaOguri/docgrid-local-free-trial/issues/new)，或
  - 发邮件至 `hachileviathan@gmail.com`（主题注明 `简表 PDF Pro`）。

> 亦提供云端 API / MCP 版本（按页计费 `$1 / 1,000 页`，适合 n8n / LangChain / AI Agent 自动化流水线）：[Apify Store — PDF to Markdown, Tables & RAG Chunks Extractor](https://apify.com/hachimi/pdf-to-markdown-rag-extractor)
