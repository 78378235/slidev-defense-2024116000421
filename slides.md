---
theme: default
title: 文本洞察 · TextInsight Studio 课程设计答辩
info: |
  学号：2024116000421
  姓名：王灿
  基于 Python 与 Streamlit 的文本分析 Web 应用设计与部署
class: text-left
transition: slide-left
---

# 文本洞察 · TextInsight Studio

## 基于 Python 与 Streamlit 的文本分析 Web 应用设计与部署

<div class="mt-10 text-lg">

学号：**2024116000421** ｜ 姓名：**王灿** ｜ 2026 年 12 月 29 日

GitHub 公开仓库：`https://github.com/78378235/textinsight-streamlit-app`

云端公开链接：`https://textinsight-app-app-gvccjlxyhcbdremymb63hj.streamlit.app/`

</div>

---

## 汇报提纲

1. **绪论**：研究背景与意义、国内外研究现状
2. **关键技术介绍**：Python、requests、BeautifulSoup、Streamlit、ECharts
3. **系统详细设计**：爬虫模块、数据清洗、可视化设计、Web 开发与部署
4. **系统测试与结果**：模块测试用例、集成测试、结果展示
5. **总结与展望**：项目小结、功能扩展建议、应用前景

---

## 1.1 研究背景与意义

- 新闻、评论、文献等**非结构化文本**快速积累，需转化为可度量指标
- 完整文本分析系统包含四个环节：
  1. 数据采集（网络爬虫）
  2. 数据清洗（HTML 去噪、分词、停用词）
  3. 可视化呈现（ECharts 交互图表）
  4. Web 部署与分享（GitHub + Streamlit Cloud）
- 课程目标：打通"数据处理 → Web 应用 → 云端交付"的工程闭环

---

## 1.2 国内外研究现状

| 方向 | 现状 | 本系统选择 |
| --- | --- | --- |
| 中文分词 | jieba 前缀词典 + HMM，轻量高效 | jieba 精确模式 |
| 关键词提取 | TextRank 无监督图排序（Mihalcea & Tarau, 2004） | 窗口共现 TextRank |
| 情感分析 | 词典规则 vs 深度学习模型 | 词典 + 程度副词/否定词规则 |
| 可视化 | Apache ECharts 交互图表生态成熟 | 本地打包 ECharts 5.5.1 |
| 部署 | Streamlit Cloud 仅支持 GitHub 仓库 | GitHub 公开仓库 + 自动部署 |

---

## 2.1 Python 语言优势

- 语法简洁，文本统计与分析代码紧凑易读
- 生态完善：`requests`、`bs4`、`jieba`、`pandas`、`wordcloud`
- 原生 Unicode 支持，中英文混合处理稳定
- 核心算法封装为纯函数，可用 `unittest` 独立测试
- 与 Streamlit 无缝衔接：Python 脚本即 Web 应用

---

## 2.2 Web 框架原理（一）：数据采集

**requests**：HTTP 客户端

- `requests.get(url, headers, timeout=12, allow_redirects=True)`
- `raise_for_status()` 拦截 HTTP 4xx/5xx
- 检测到 ISO-8859-1 默认编码时，用 `apparent_encoding` 推断真实编码

**BeautifulSoup**：HTML DOM 解析

- 删除 `script / style / nav / footer / aside / form` 等噪声节点
- 优先提取 `<article>`、`<main>` 语义正文容器
- `get_text("\n", strip=True)` + 空白归一化

---

## 2.2 Web 框架原理（二）：Web 服务与前端图表

**Streamlit**：声明式脚本重跑模型

- 每次控件交互，服务端自上而下重跑 `app.py`
- `@st.cache_data(ttl=600)` 缓存网页抓取，避免重复请求
- `st.tabs / st.metric / st.dataframe / st.download_button` 构建界面

**Apache ECharts**：JSON 配置驱动前端渲染

- Python 组装 `option` 字典 → `json.dumps(ensure_ascii=False)`
- `st.components.v1.html` 注入本地打包的 `assets/echarts.min.js`
- `echarts.init(el).setOption(option)`，不依赖外部 CDN

---

## 2.3 数据可视化方法

| 数据类型 | 可视化形式 | 技术 |
| --- | --- | --- |
| 基础统计 | 指标卡片 + 明细表 | `st.metric` / `st.dataframe` |
| 高频词 | 交互式横向条形图 | ECharts `bar` |
| 情感倾向 | 仪表盘 + 进度条 | ECharts `gauge` |
| 词汇印象 | 词云（可选） | wordcloud |
| 结果交付 | JSON / CSV 下载 | `st.download_button` |

设计原则：黑白灰为主色，信息优先，适配投影与打印。

---

## 3. 系统详细设计：模块架构

```
用户输入（手动 / 示例 / 文件 / URL）
        │
        ▼
crawler.py      requests + BeautifulSoup 抓取与 HTML 清洗
        │
        ▼
analysis.py     分词 → 停用词 → 统计 / 词频 / TextRank / 情感 / 可读性
        │
        ▼
app.py          Streamlit 界面 + ECharts 交互可视化 + 报告导出
        │
        ▼
GitHub 公开仓库 ──► Streamlit Community Cloud 自动部署
```

---

## 3.1 网络爬虫模块 & 3.2 数据清洗处理

**爬虫模块 `crawler.py`**

- `urlparse` 校验 http/https；超时 12s；最大 50000 字符
- 仅抓取公开网页，遵循 robots.txt 与网站条款

**文本清洗与分析 `analysis.py`**

- jieba 精确模式 + 英文正则 + 内置中英文停用词 + 自定义停用词
- 基础统计：字符数、句数、标点密度、平均句长、TTR、阅读时长
- TextRank：窗口 5 的共现图，阻尼系数 0.85，迭代 20 轮
- 情感分析：情感词典 + 程度副词 + 否定词，`tanh` 归一化至 [-1, 1]

---

## 3.3 数据可视化设计与实现

- **概览统计**：8 个指标卡片 + 完整结构指标表 + 文本预览
- **词频与关键词**：ECharts 横向条形图 + 词频明细 + TextRank 关键词表 + 条件词云
- **情感分析**：ECharts 仪表盘 + 进度刻度 + 正/负向词统计与命中明细
- **可读性与报告**：易读性等级与建议 + JSON 报告 / CSV 词频表下载

<div class="mt-4 text-sm opacity-70">

注：词云仅在服务器检测到中文字体时启用，避免中文乱码；ECharts 库随仓库发布，保证云端图表稳定。

</div>

---

## 3.4 Web 应用开发与部署

1. 本地调试：`pip install -r requirements.txt` → `streamlit run app.py`
2. 单元测试：`python -m unittest discover -s tests -v`（7/7 通过）
3. 提交代码：9 个文件推送至 GitHub 公开仓库 `main` 分支
4. 云端部署：share.streamlit.io 登录 → GitHub 授权 → New app → From existing repo
   - Repository：`78378235/textinsight-streamlit-app`
   - Branch：`main`；Main file path：`app.py`
5. 自动更新：后续 `git push` 触发云端自动重建（已验证）

---

## 4.1 模块测试用例

| 编号 | 测试内容 | 结果 |
| --- | --- | --- |
| TC-01 | jieba 分词与停用词过滤 | 通过 |
| TC-02 | 基础统计（句子数、中文字符数、英文词数） | 通过 |
| TC-03 | 词频 Top-N 排序 | 通过 |
| TC-04 | TextRank 关键词权重排序 | 通过 |
| TC-05 | 正向/负向情感判定 | 通过 |
| TC-06 | HTML 噪声标签清洗 | 通过 |
| TC-07 | 非法 URL 协议校验 | 通过 |

---

## 4.2 系统集成测试

8 项端到端集成测试全部通过：

- 示例文本加载、四标签页切换、参数实时联动
- UTF-8 文件上传与解码、网页抓取入口异常处理
- JSON / CSV 报告导出无中文乱码
- GitHub 新提交触发 Streamlit Cloud 自动重新部署
- 匿名访问公开链接渲染完整、无控制台报错

---

## 4.3 结果展示：云端运行界面

<img src="/08_cloud_overview.png" style="max-height:470px;width:auto;margin:0 auto;display:block" />

---

## 4.3 结果展示：ECharts 高频词可视化

<img src="/12_echarts_wordfreq.png" style="max-height:470px;width:auto;margin:0 auto;display:block" />

---

## 4.3 结果展示：情感分析仪表盘

<img src="/13_echarts_sentiment.png" style="max-height:470px;width:auto;margin:0 auto;display:block" />

---

## 4.3 结果展示：GitHub 公开仓库

<img src="/05_github_public_repo.png" style="max-height:470px;width:auto;margin:0 auto;display:block" />

---

## 4.3 结果展示：Streamlit Cloud 部署配置

<img src="/06_streamlit_deploy_form.png" style="max-height:470px;width:auto;margin:0 auto;display:block" />

---

## 5.1 项目小结

- 完成集**网络爬虫、数据清洗、文本分析、ECharts 可视化、报告导出**于一体的 Web 应用
- 模块化架构清晰，核心算法纯函数化，7 项单元测试 + 8 项集成测试通过
- `requirements.txt` 完整声明依赖，GitHub 仓库公开可查
- Streamlit Cloud 成功部署并生成可公开访问的在线链接

---

## 5.2 功能扩展建议 & 5.3 应用前景展望

**功能扩展**

- 多源数据采集（RSS、CSV 批量评论）与 robots.txt 自动检测
- 引入 TF-IDF / LDA 主题模型与轻量中文情感分类模型
- 打包开源中文字体生成词云；增加共现关系网络图
- 接入数据库保存历史任务，支持多用户对比分析

**应用前景**

- 教学科研：文献词频统计与研究热点提取
- 企业产品：评论反馈汇总与情感趋势监测
- 舆情媒体：公开资讯主题跟踪与简报生成

---

# 感谢聆听，欢迎提问

<div class="mt-8 text-lg">

**公开应用链接**：<https://textinsight-app-app-gvccjlxyhcbdremymb63hj.streamlit.app/>

**公开仓库**：<https://github.com/78378235/textinsight-streamlit-app>

学号：2024116000421 ｜ 姓名：王灿

</div>
