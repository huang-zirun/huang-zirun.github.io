---
layout: page
permalink: /projects/
title: Experience
title_zh: 实践经历
description:
nav: true
nav_order: 1
---

<!-- _pages/projects.md -->
<!--
  使用说明：
  1. 实习经历 (Internships)：
     - 单位 Logo 外置在 <abbr> 胶囊左侧（<img class="abbr-external-logo" src="...">），且完全可选：
       * 如果需要显示 Logo：在 <abbr> 前面加上 <img class="abbr-external-logo" src="..." /> 即可（如 ByteDance）；
       * 如果不需要显示 Logo：直接不写 <img> 标签即可，胶囊依然严格左对齐、尺寸与下方项目/比赛完全一致。
  2. 项目经历 (Projects) 6 层结构：
     - 左侧徽章 (<abbr>)：主要编程语言（如 Python / Go / C++）
     - 第 1 行 (title)：项目名称
     - 第 2 行 (author)：作者
     - 第 3 行 (periodical)：维护起止时间
     - 第 4 行 (project-tech-stack)：技术栈独立小方框标签（<span class="tech-tag">...</span>）
     - 第 5 行 (periodical)：摘要式宏观描述（背景、设计思想、方法实现）
     - 第 6 行 (links，可选)：GitHub 仓库 / Website 按钮（不需要时直接省略 <div class="links">）
  3. 中英双语支持：
     - <span class="lang-en">...</span> 放英文（默认显示），<span class="lang-zh">...</span> 放中文（点击顶栏 ZH/EN 按钮切换）。
-->

<div class="publications">

  <h2 class="bibliography">
    <span class="lang-en">Internships</span>
    <span class="lang-zh">实习经历</span>
  </h2>
  <ol class="bibliography">
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <img
            class="abbr-external-logo"
            src="{{ '/assets/img/logos/volcengine.svg' | relative_url }}"
            width="22"
            height="22"
            alt="Volcano Engine"
          />
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #E0EFFD;
              --venue-text-light: #2F6AA2;
              --venue-border-light: #C0DDF6;
              --venue-bg-dark: #243849;
              --venue-text-dark: #C8DFF2;
              --venue-border-dark: #3E607A;
            "
          >
            <div>Volcano</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <img src="{{ '/assets/img/logos/volcengine.svg' | relative_url }}" class="inline-org-logo" alt="Volcano Engine" />
            <span class="lang-en">Backend Development Intern, Volcano Engine</span>
            <span class="lang-zh">后端开发实习生 · 火山引擎</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>ByteDance Inc. (Volcano Engine)</em>, Oct 2026 – Dec 2026</span>
            <span class="lang-zh"><em>字节跳动 · 火山引擎</em>，2026.10 – 2026.12</span>
          </div>
          <div class="project-tech-stack">
            <span class="tech-tag">Go</span>
            <span class="tech-tag">PostgreSQL</span>
            <span class="tech-tag">Python</span>
            <span class="tech-tag">Agent Runtime (VeADK / ACP / Codex / MCP)</span>
            <span class="tech-tag">LLM Wiki</span>
            <span class="tech-tag">OCR / PDF</span>
          </div>
          <div class="exp-projects-group">
            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">1. Eval-Driven Agent Auto-Repair &amp; Toolchain Optimization</span>
                <span class="lang-zh">1. 评测驱动的 Agent 自动修复与工具链优化</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Running the daily 5-suite benchmark (252 cases) for production business agents on the shared Staging environment suffered from nightly deployment interrupts and judge model rate limits (~60% completion), while full regression took 4–6 hours and required manual log debugging and code patching.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>业务 Agent 每天要跑 5 套核心评测集（252 题）。之前直接跑在日常测试环境里，晚上发版经常打断长连接，加上裁判模型限流，完成率一度只有 60% 左右（约 150 题）；而且跑一次全量回归要 4–6 小时，出问题只能靠研发手动翻日志、改代码。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Moved daily benchmarks to an isolated candidate instance and dedicated database with file-lock/lease queuing, whitelisted credential sync, deadline auto-termination with a 30-minute retry cutoff, and private Ark judge model integration. Built the Go + PostgreSQL auto-repair workflow and admin console (1M-context 3-run log diff across 10 common causes, offline sandbox patching and reproduction tests prioritizing Go code/scripts over Skills and Prompts, approval cards with feedback regeneration before opening a Draft MR, and two-stage fast replay on failed/related high-scoring cases plus 41 core cases). Guided by regression traces, added cross-repo MCP search with explicit data-source boundaries, batch permission lookup with per-user 180s caching, redacted error-recovery hints across 7 shared Skills, and conditional prompt loading cutting ~17k default per-turn characters.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>把每日评测迁到独立测试实例和单独数据库，用文件锁和占用记录让定时评测与自动修复排队跑、互不干扰，补齐白名单测试账号、到点自动收尾与截止前 30 分钟停开重跑，并接入方舟私有评估模型。用 Go + PostgreSQL 做了自动修复流程和管理后台（1M 上下文对比三轮日志归类 10 类常见原因，离线沙箱按 Go 代码/脚本 &gt; Skill &gt; 提示词顺序生成补丁和复现单测，审批卡片确认或写意见重写后再提 Draft MR，独立实例分两轮快速验证）；顺着评测日志给 MCP 检索补上跨仓搜索和数据来源范围标记，做了批量权限查询与按用户分开的 180 秒本地缓存、报错脱敏纠偏提示，并把提示词改成按场景加载，普通问答每轮少传约 1.7 万字。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Reduced post-fix regression from <b>4–6 hours to ~30 minutes</b> and stabilized daily runs to consecutive <b>252/252 completions without platform errors</b> (<b>100%</b> outcome scores on 3 of 5 suites, <b>99.25%</b> on GoldenSet, <b>97.1%–100%</b> process scores). Cut 41-case average latency by <b>7.1%</b> (median <b>-16.0%</b>), lifted DeepSeek automated judge pass rate by <b>+21.1 pp</b> with <b>no sensitive leaks</b> across 152 error records, and recovered <b>76.3% (29/38)</b> failed cases without degrading baseline cases.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>修复后的回归验证从 <b>4–6 小时缩到约 30 分钟</b>；每日评测连续多日稳定跑完 <b>252/252 题，没有出现平台异常</b>（5 套评测集里 <b>3 套拿到 100% 结果分</b>，GoldenSet 达到 <b>99.25%</b>，过程分保持在 <b>97.1%–100%</b>）；41 题核心集平均耗时降 <b>7.1%</b>（中位降 <b>16.0%</b>），同一批对比题在 DeepSeek 自动判卷下的通过率提升 <b>21.1 个百分点</b>，抽检 152 条工具报错记录<b>均未泄露敏感信息</b>；38 道错题定向回归修回 <b>76.3%（29/38）</b>，核心基准题没有掉分。</span>
                </div>
              </div>
            </div>

            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">2. Volcano Engine Multi-Source Knowledge Base Construction &amp; Automated Updates</span>
                <span class="lang-zh">2. 火山引擎业务知识库建设与自动更新</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Product rules, operational workflows, and code logic across Volcano Engine's B2B domains (C360, opportunity/quote, contract/bidding, partner management) were scattered across 100+ backend repositories and massive documents. Controlled benchmarks showed the initial R&amp;D-only KB had a <b>0/14</b> citation rate and <b>+46.3%</b> higher latency because all 62 high-frequency operational manuals were missing, while frequent rule updates outpaced manual maintenance.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>火山引擎 C360、商机报价、合同投标、伙伴管理等业务的规则和代码逻辑分散在 100 多个后端仓库和大量文档里。第一版知识库只收了研发文档，对照评测时引用率只有 <b>0/14</b>、平均耗时反增 <b>46.3%</b>，62 份高频运营手册全都没收进去；加上业务规则改得勤，靠人手动维护根本跟不上。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Following a "code defines facts, docs define business meaning" approach, built an automated LLM-Wiki compilation pipeline (raw snapshot ingestion, Agent compilation into structured Wiki pages with bidirectional links, central index, source URLs, revisions, and SHA-256 fingerprints, plus quality and broken-link checks) covering <b>103 backend repositories</b> and core docs (<b>2,300+ managed pages</b>) wired into dynamic routing and data/log/config tools. Compiled <b>128 business manuals</b> and <b>15 cross-system technical docs</b> across 11 batches (all passing quality checks), built a scheduled version-diffing pipeline that automatically recompiles and opens MRs 12 hours after source docs stabilize, launched a <b>171-case</b> Volcano benchmark with isolated eval credentials, and audited <b>85,477 files</b> to redact <b>6 classes</b> of plaintext credentials across 60 files.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>按「代码定事实、文档定业务含义」的思路搭起自动知识整理流水线（拉取代码和文档快照，用 Agent 整理成带双向链接、全局目录、原文链接、版本号和 SHA-256 指纹的 Wiki 知识页，并自动检查质量和失效链接），一共覆盖 <b>103 个后端仓库</b>和核心文档（累计维护 <b>2,300 多篇</b>页面），封装成独立查询 Skill 接入动态路由及业务数据、日志和配置查询工具；顺着评测缺口分 11 批补齐 <b>128 篇</b>高频运营手册和 <b>15 篇</b>跨系统技术文档，做了原文档超过 12 小时未修改即自动重整理并提 MR 的定时更新任务；独立上线 <b>171 道</b>火山业务基准题并配好独立评测权限，同时扫描全仓 <b>85,477 个文件</b>批量清理 <b>6 类</b>明文凭证。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Merged <b>11 automated refresh MRs (syncing 36 updated docs)</b> to keep knowledge current amid frequent rule changes; closing operational gaps lifted sampled Volcano QA pass rates by <b>~4&times;</b> and established a daily baseline; post-cleanup checks confirmed no remaining plaintext credentials, enabling self-service cross-system rule lookup and troubleshooting for PM, Operations, and TO.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>定时更新任务已自动合入 <b>11 轮更新 MR（同步 36 篇变更文档）</b>，解决了规则频繁变动下知识过时的问题；补齐运营文档后，火山抽样问答通过率提升约 <b>4 倍</b>，建立起日常评测基线；复查确认仓库里不再有明文凭证残留，产品、运营和 TO 可以直接自助查跨系统规则、排查数据异常。</span>
                </div>
              </div>
            </div>

            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">3. Intelligent Contract Redaction Agent for Bidding Scenarios</span>
                <span class="lang-zh">3. 投标合同智能脱敏 Agent</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Bidding workflows require submitting historical contracts as proof of delivery while redacting sensitive accounts, contacts, unit/line-item prices, quantities, and designated clauses (<b>4 categories, 51 rules</b>: 17 must-keep items, 32 must-redact items, dual-version total-amount rules, and trailing page-deletion rules). Operations handles 1–2 batches of <b>100–200 contracts</b> per month, yet naive LLM bounding-box approaches struggle with blurry scans, headerless cross-page tables, total vs. subtotal confusion, seal occlusion, and residual selectable text layers.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>投标时经常要拿历史合同证明项目经验，需要保留主体、服务内容、技术规格和签署页，同时把账号、联系方式、单价和明细金额、采购数量以及指定条款用黑框遮掉（一共 <b>4 大类、51 条规则</b>：17 项必留、32 项必遮、含金额/不含金额双版本规则，以及末尾删页规则）。业务每月集中处理 1–2 批、每批 <b>100–200 份</b>合同，人工逐页打码又慢又没法并行；直接让大模型画框则容易在扫描件、跨页续表、总价明细区分、签章保护和 PDF 底层文字残留上出事故。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Evaluated three routes in parallel (multi-pass multimodal detection, structured ID compilation, and original-image understanding + OCR calibration), shipping the fastest-converging third route—code and OCR extract per-page text, table bounds, and continued-table headers; models classify clauses, decide page deletions, and separate contract totals from line-item prices (dual versions); code calibrates character-level boxes around protected seals/headers and strips underlying text and pixels. Deployed a <b>VeADK outer Agent + Skill + fixed Python kernel</b> on TCE async queues to bypass the <b>30-minute</b> online timeout, integrated with downstream bidding queues/callbacks (manual, batch-import, and disclosure-approval triggers with dual-version ZIP packaging), and built a three-panel visual diff evaluator (original, human reference, system output) to track missed/over-redactions, box drift, page deletions, and text leakage.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>并行对比三条路线（纯多模态反复检测、结构化 ID 映射、原图理解 + OCR 校准），选定收敛最快的第三条上线——代码与 OCR 提取每页文字、表格边界和续表表头，模型结合原图做条款分类、删页判断和金额识别（严格区分合同总价与行小计/单价，输出含金额与不含金额双版本），代码再按字符位置、表格边界和签章保护区精确微调黑框并彻底擦除底层文字与像素。采用 <b>VeADK 外层 Agent + Skill + 固定 Python 内核</b>部署到 TCE 异步任务队列，绕开普通在线服务 <b>30 分钟超时限制</b>，对接业务侧异步队列与回调（支持手动、批量导入和披露审批三种入口，每份文件单独跑并打包双版本 ZIP），同时搭建「原件—人工版—系统版」三图并排对比评测工具辅助按规则逐类排查修复。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Shipped template-free automated redaction across native, scanned, and hybrid PDFs with dual-version outputs, balancing strict sensitive-data compliance with bidding proof value; presented as a flagship team-level Agent case study at an internal engineering showcase (<b>360+ attendees</b>) and advanced Phase-2 batch integration with the bidding platform.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>不用提前规定合同模板，电子版、扫描件和混合 PDF 都能直接跑通自动脱敏并上线，批量输出含金额与不含金额两个版本，既遮住了敏感信息，又保留了合同拿去投标的证明价值；项目作为团队级 Agent 标杆案例在内部技术专场（<b>360+ 人参会</b>）做了实践分享，并推进和投标系统的二期批量对接。</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <img
            class="abbr-external-logo"
            src="{{ '/assets/img/logos/feishu.svg' | relative_url }}"
            width="22"
            height="22"
            alt="Feishu"
          />
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #DEF7F0;
              --venue-text-light: #2C7766;
              --venue-border-light: #B7EBDD;
              --venue-bg-dark: #243D37;
              --venue-text-dark: #C2E4DC;
              --venue-border-dark: #3D675D;
            "
          >
            <div>Feishu</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <img src="{{ '/assets/img/logos/feishu.svg' | relative_url }}" class="inline-org-logo" alt="Feishu" />
            <span class="lang-en">Backend Development Intern, Feishu (Lark)</span>
            <span class="lang-zh">后端开发实习生 · 飞书</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>ByteDance Inc. (Feishu / Lark)</em>, Jun 2026 – Oct 2026</span>
            <span class="lang-zh"><em>字节跳动 · 飞书</em>，2026.06 – 2026.10</span>
          </div>
          <div class="project-tech-stack">
            <span class="tech-tag">Go</span>
            <span class="tech-tag">PostgreSQL</span>
            <span class="tech-tag">Multica</span>
            <span class="tech-tag">Agent Runtime (ACP / Codex / MCP)</span>
          </div>
          <div class="exp-projects-group">
            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">1. Requirement Delivery Harness (Built on Open-Source Multica)</span>
                <span class="lang-zh">1. 研发需求交付 Harness 系统（基于开源 Multica 二开）</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Local single-agent coding kept context trapped in personal sessions, while open-source Multica only offered a web task board without stage approval gates or Feishu notifications—leaving R&amp;D and requesters unaware when background agents finished or stalled.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>研发单机用 Coding Agent 写代码时上下文留在个人会话里、换会话易丢状态；而开源多 Agent 平台 Multica 仅有网页看板，缺少研发阶段审批门禁和飞书通知能力，Agent 在后台跑完或卡在关键节点时，研发和需求提出人无法及时感知介入。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Contributed to the Go + PostgreSQL workflow backend (<em>parent requirement issue → stage containers → in-stage DAG execution nodes</em>) with versioned artifacts; owned the <b>Feishu notification pipeline and Human-in-the-loop approval integration</b> (<b>49 commits</b>), implementing Squad assignment group notifications, creator DM binding, requester CC mirroring, and unified review cards for stage gate approval and rework.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>参与「需求主单 → 阶段容器（澄清/方案/编码/测试/修复/结项） → 阶段内 DAG 执行节点」后端工作流开发（Go + PostgreSQL）；主要负责<b>飞书通知链路与 Human-in-the-loop（人工审批介入）环节</b>（<b>49 次提交</b>），完成工作流状态监听、Agent 小队接单群通知、创建人私聊绑定、需求提出人同步抄送及阶段产物摘要评审卡片统一渲染。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Closed the notification and human-approval loop between asynchronous background agents and daily Feishu workflows, letting engineers and requesters track progress, resolve blockers, and approve stage gates directly in chat cards without polling the web console.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>补齐后台异步 Agent 工作流与研发日常办公之间的通知与人工确认闭环，研发与需求提出人无需盯网页后台或来回复制上下文，在飞书群和私聊卡片内即可实时跟进节点进度、处理阻塞并完成阶段评审确认。</span>
                </div>
              </div>
            </div>

            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">2. Team Assistant Development &amp; Offline Evaluation System Optimization</span>
                <span class="lang-zh">2. 团队助理研发与离线评测体系优化</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Deployed a Team Assistant (Go + ACP Gateway + Codex Runtime) in Feishu and Oncall groups for R&amp;D, PM, Operations, and TO to answer product rules, diagnose data permissions, and inspect logs; initial accuracy was only <b>51.6%</b>, and passing a 500+ line monolithic prompt with full tool schemas on every turn caused high latency, token usage, and timeouts.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>面向研发、产品、运营与 TO 在飞书群及 Oncall 群的规则查询、权限诊断与日志排障场景部署团队助理以承接一线答疑；但初期缺乏离线评测手段，回答准确率仅 <b>51.6%</b>，且 500 多行主提示词与工具说明每次全量拼接，导致回复慢、Token 消耗高且经常超时。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span><b>Built the Agent offline evaluation system from scratch</b> across <b>5 core benchmark suites (254 cases)</b> evaluating both answers and MCP/tool trajectories; authored Skills for thread mining, weekly badcase backflow, and rubric linting, calibrated evaluators (human agreement <b>88.4% → 96.8%</b>), and developed daily evaluation scheduling and per-case attribution backend services. Guided by evaluation insights, streamlined tool-call chains, split the 500+ line main prompt into a 30-line entry + 10 domain modules, offloaded 7 low-frequency rules to two-tier on-demand Skills (Skill entry <b>38k → 14k chars</b>, main prompt <b>-23.1%</b>), and front-aligned <b>63k chars</b> of static rules for KV Cache reuse.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span><b>从零搭建 Agent 离线评测体系</b>（覆盖 <b>5 个核心评测集共 254 题</b>，同时评估结果与工具调用过程），编写会话挖掘、每周 Badcase 增量回流与标注体检 Skill，校准判卷评估器（人机一致率 <b>88.4% → 96.8%</b>）并开发每日评测调度与逐题归因后端服务；结合评测定位的瓶颈收敛工具调用链路，将 500 多行主提示词拆为「30 行主入口 + 10 个业务模块」，把 7 类低频规则和工具参数下沉至两层按需读取 Skill（Skill 入口 <b>3.8 万字 → 1.4 万字</b>，主提示词缩短 <b>23.1%</b>），前置对齐 <b>6.3 万字</b>静态前缀复用 KV 缓存。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Raised benchmark accuracy from <b>51.6% to 97.6%</b> and KV Cache hit rate to <b>80.5%</b>, cut uncached input tokens by <b>37.0%–41.7%</b>, reduced average latency by <b>10.7%</b> (~50s), and cut timeouts by <b>50%+</b>; enabled the assistant to handle <b>71%</b> of daily Oncall tickets with a <b>95%</b> resolution rate, resolving routine inquiries directly with PM, Operations, and TO.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>核心评测集准确率从 <b>51.6% 提升至 97.6%</b>，KV 缓存命中率达 <b>80.5%</b>，未命中缓存输入 Token 减少 <b>37.0%–41.7%</b>，单题平均耗时缩短 <b>10.7%</b>（约 50 秒）、超时率下降 <b>50%+</b>；支撑团队助理承接日常 <b>71%</b> 的 Oncall 工单且有效解决率达 <b>95%</b>，使常见规则咨询与初步排障在产品、运营和 TO 侧直接解决。</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <img
            class="abbr-external-logo"
            src="{{ '/assets/img/logos/ruc.svg' | relative_url }}"
            width="22"
            height="22"
            alt="RUC"
          />
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #FEE4E1;
              --venue-text-light: #9F3236;
              --venue-border-light: #F9C2BE;
              --venue-bg-dark: #4A2628;
              --venue-text-dark: #F4C4C2;
              --venue-border-dark: #7D3C40;
            "
          >
            <div>RUC</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <img src="{{ '/assets/img/logos/ruc.svg' | relative_url }}" class="inline-org-logo" alt="RUC" />
            <span class="lang-en">Research Intern, MiaoShou Research Group</span>
            <span class="lang-zh">科研实习生 · 中国人民大学妙手课题组</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Renmin University of China</em>, Dec 2025 – Present</span>
            <span class="lang-zh"><em>中国人民大学 · 妙手课题组</em>，2025.12 – 至今</span>
          </div>
          <div class="project-tech-stack">
            <span class="tech-tag">Python</span>
            <span class="tech-tag">PyTorch</span>
            <span class="tech-tag">LoRA / Post-Training</span>
            <span class="tech-tag">DeBERTa</span>
            <span class="tech-tag">RAG</span>
            <span class="tech-tag">Agent Workflow</span>
          </div>
          <div class="exp-projects-group">
            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">1. MiaoShou Framework: Execution-Grounded Empirical Paper Generation Agent</span>
                <span class="lang-zh">1. 妙手（MiaoShou）：基于真实统计计算的经管实证论文生成 Agent</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Existing LLM writing systems generate economics and management empirical papers from parametric memory or surface text retrieval, producing regression coefficients and test conclusions without actual statistical computation, while suffering from context overflow, numerical inconsistency, and fabricated citations in 10k+ word drafts.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>用大模型写经管实证论文时，现有系统大多只靠模型记忆或文本检索拼内容，写出来的回归系数、显著性水平和检验结论根本没拿真实数据算过；一到上万字长文，又容易出现上下文超限、前后数字打架和编造参考文献的问题。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Refactored prototype scripts into a <em>Planner outline planning + statistical code execution + Agent chapter drafting &amp; verification</em> pipeline. Connected <b>6 real economics and social science datasets</b> (CSMAR, CGSS, PSID, etc.) and <b>16+ econometric method plugins</b> (panel regression FE/RE, ARIMA, VAR, GARCH, PSM, RDD, etc.) to execute Python statistical code and diagnostic tests (Hausman, ADF), storing tables, figures, and formulas in a unified Asset Pool; paired with dynamic outline planning, TF-IDF reference binding, rolling memory drafting, placeholder asset injection, and numerical fact-checking.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>把早期零散脚本重构成「Planner 大纲规划 + 统计脚本执行 + Agent 分章写作与核查」完整流水线；对接 CSMAR、CGSS、PSID 等 <b>6 个真实经管与社科数据集</b>，调用封装好的 <b>16+ 种计量经济学方法插件</b>（面板回归 FE/RE、ARIMA、VAR、GARCH、PSM、RDD 等）跑 Python 统计检验（Hausman 检验、ADF 单位根检验等）并把回归表、统计图和公式存进统一资产池（Asset Pool），结合动态大纲规划、TF-IDF 真实文献绑定、滚动摘要写作、占位符插图和数值逐项核对生成完整论文初稿。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Automated the end-to-end flow from a single research intent to an empirical paper draft with real regression tables and verified citations in <b>~5 minutes</b>; submitted a manuscript as <b>Second Author (advisor as First Author)</b> to <b><em>SCIENCE CHINA Information Sciences</em> (SCIS, Under Review)</b> and won <b>Second Prize at the 2026 Global AI Innovation, Governance, and Safety Competition</b>.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>跑通了「输入一句研究想法 → <b>约 5 分钟内</b>跑完实证检验、输出带真实回归图表和规范引文的完整论文初稿」的自动流程；相关成果以<b>第二作者（导师一作）</b>投稿至 <b>SCI 期刊 <em>SCIENCE CHINA Information Sciences</em>（SCIS，在审）</b>，并获 <b>2026 全球人工智能创新·治理·安全大赛二等奖</b>。</span>
                </div>
              </div>
            </div>

            <div class="exp-subproject">
              <div class="exp-subproject-title">
                <span class="lang-en">2. Base Model Post-Training &amp; Fact Consistency for Quantitative Academic Text (Targeting ACL 2027)</span>
                <span class="lang-zh">2. 定量学术文本的基座后训练与事实一致性研究（在研，拟投 ACL 2027）</span>
              </div>
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Instruction-tuned (Instruct/RLHF) LLMs exhibit rigid syntactic templates in academic writing, whereas unaligned Base Models better match human scholarly distributions; however, direct iterative paraphrasing or filtering by semantic similarity (BERTScore) frequently corrupts regression signs, significance stars, scope qualifiers (e.g., <code>non-SOEs</code> → <code>SOEs</code>), or cross-binds multiple statistics within a sentence.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>经过指令微调（Instruct / RLHF）的模型写学术文章会带明显的固定句式，而没做对齐的基座模型（Base Model）语言分布更贴近人类学者；但如果直接拿基座模型改写，或只按语义相似度（BERTScore）筛候选句，写定量实证论文时很容易改错回归正负号、显著性星号、范围限定词（如 <code>non-SOEs</code> → <code>SOEs</code>），或者把同句几个统计数字张冠李戴。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Curated <b>3,521 zero-overlap syntactic restructuring pairs</b> across <b>4 disciplines</b> (economics, CS, clinical biomedicine, statistical engineering) to fine-tune <code>Qwen3-4B-Base</code> via high-rank LoRA (<code>rank=128</code>) with single-epoch early stopping; constructed <b>12,580 contrastive samples</b> (multi-number cross-binding, subject-object reversal, polarity flips, qualifier deletions) to fine-tune an academic <code>DeBERTa-v3-Large</code> fact-consistency verifier, and jointly trained a multi-domain discriminator head plus ModernBERT/BERT probes on <b>9,330 samples</b> to eliminate domain shortcut bias.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>清洗构建经管、计算机、临床生物医学和统计工程 <b>4 个学科共 3,521 对</b>互不重叠论文的句式改写样本，对 <code>Qwen3-4B-Base</code> 做高秩 LoRA（<code>rank=128</code>）单轮早停微调；构造 <b>12,580 条</b>含同句多数字错配、主宾对调、方向写反和删改限定词的对比样本分层微调学术版 <code>DeBERTa-v3-Large</code> 核查模型；同时融合 <b>9,330 条</b>学术与新闻样本联合训练多领域判别头和盲测判别模型，消除把严谨学术术语误判成 AI 生成痕迹的偏差（人类真实经管论文误报率从 <b>95.8% 降到 8.3%</b>）。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Raised the <code>DeBERTa</code> verifier's validation <b>AUROC from 0.913 to 0.998</b> and acceptance rate on human heavy syntactic inversions from <b>49.2% to 98.3%</b> with <b>100% detection</b> of multi-number cross-binding; across a <b>465-paragraph</b> benchmark, achieved <b>100% numerical fidelity</b>, reduced sentence fallback rates from <b>22.7%–26.1% to 0.89%–1.76%</b>, and reached <b>80.0%–93.3%</b> joint pass rates across heterogeneous benchmarks.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>微调后的 <code>DeBERTa</code> 核查模型在独立验证集上 <b>AUROC 从 0.913 提到 0.998</b>，人类学者大幅改写句子的通过率从 <b>49.2% 提到 98.3%</b>，同句多数字错配<b>全部检出（100%）</b>；在 <b>465 段</b>跨学科定量测试集上做到<b>统计数据全部无误</b>，单句打回重生成的比例从 <b>22.7%–26.1% 降到 0.89%–1.76%</b>，多架构学术判别测试综合通过率达到 <b>80.0%–93.3%</b>（拟投 <b>ACL 2027</b>）。</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </li>
  </ol>

  <h2 class="bibliography">
    <span class="lang-en">Projects</span>
    <span class="lang-zh">项目经历</span>
  </h2>
  <ol class="bibliography">
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #DEF7F0;
              --venue-text-light: #2C7766;
              --venue-border-light: #B7EBDD;
              --venue-bg-dark: #243D37;
              --venue-text-dark: #C2E4DC;
              --venue-border-dark: #3D675D;
            "
          >
            <div>Python</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">DearAlpha: Quantitative Alpha Factor Mining Framework for WorldQuant Brain</span>
            <span class="lang-zh">DearAlpha：面向 WorldQuant Brain 的量化 Alpha 因子挖掘框架</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Apr 2026 – Sep 2026</em></span>
            <span class="lang-zh"><em>2026.04 – 2026.09</em></span>
          </div>
          <div class="project-tech-stack">
            <span class="tech-tag">Python</span>
            <span class="tech-tag">WorldQuant Brain API</span>
            <span class="tech-tag">Optuna TPE</span>
            <span class="tech-tag">Multi-LLM</span>
          </div>
          <div class="exp-projects-group">
            <div class="exp-subproject">
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Brute-force template enumeration on WorldQuant Brain quickly hits API rate limits on large search spaces and cannot discover new structures, whereas asking an LLM to write full alphas directly often leads to syntax errors or overfitted expressions lacking economic logic.</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>在 WorldQuant Brain 挖量化因子时，传统的模板穷举一旦搜索空间变大，很容易撞上平台回测限流，也挖不出新结构；直接让大模型写完整因子又常因为语法报错或缺乏经济学逻辑导致过拟合，需要一套把「大模型出思路」和「代码批量搜索调参」结合起来的自动化工具。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>Built 6 mining modes around an "AI generates raw signals, code enumerates and verifies, humans make final decisions" workflow: (1) integrated multi-backend LLMs (OpenRouter / Anthropic / Ollama) rotating across 10 economic themes (momentum, value, volatility, etc.) to propose template-free raw factor expressions; (2) implemented a 3-stage progressive pipeline (<em>1st-order time-series ops → 2nd-order cross-sectional grouping → 3rd-order trade-event filtering</em>) keeping Top-N expressions per field, designed two-pass layered pruning (<em>shortlisting Top-K fields with representative windows → full window grid</em>), and used Optuna TPE Bayesian sampling to tune window and decay parameters; (3) added checkpoint resumption (<code>progress.json</code>) and pre-submission checks (Sharpe, Fitness, Turnover, Prod Correlation) for rate-limited batch submission.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>按「AI 生成裸信号、代码枚举验证、人做最终判断」做了 6 种挖掘模式：（1）接入多后端 LLM（OpenRouter / Anthropic / Ollama），按动量、价值、波动率等 10 类经济学主题轮询生成不受固定模板限制的原始因子表达式；（2）把经典挖掘流程做成「一阶时序算子 → 二阶截面分组 → 三阶交易事件过滤」三级流水线，每阶按 Sharpe 和 Fitness 阈值过滤，同字段只留 Top-N 进入下一阶；针对大字段集设计「先用少量代表性窗口粗筛 Top-K 字段 → 再跑完整窗口网格」的两阶段剪枝，并用 Optuna TPE 贝叶斯采样自动精调窗口长度和 Decay 等连续参数；（3）加上基于 <code>progress.json</code> 的断点续跑，提交前自动检查 Sharpe、Fitness、Turnover 和线上相关性（Prod Correlation），按限速批量提交。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Two-pass pruning <b>cut redundant backtest simulations by ~50%</b> compared with full Cartesian enumeration, automating the local loop from LLM hypothesis generation and batch parameter tuning to quality-gated submission.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>两阶段剪枝比全量穷举<b>少了约 50% 的无效回测请求</b>，把大模型提思路、批量回测调参、断点续跑到质检提交跑成一套本地自动化流程，省去了手工改脚本、盯回测和逐条筛指标的重复活。</span>
                </div>
              </div>
            </div>
          </div>
          <div class="links" style="margin-top: 0.55rem;">
            <a href="https://github.com/huang-zirun/DearAlpha" class="btn btn-sm z-depth-0" role="button"><i class="fa-brands fa-github"></i> GitHub</a>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #FFEED4;
              --venue-text-light: #9E540A;
              --venue-border-light: #FBD7A2;
              --venue-bg-dark: #4A321D;
              --venue-text-dark: #F3D3A3;
              --venue-border-dark: #7B5430;
            "
          >
            <div>Python</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">DevFlow Engine: AI-Driven Requirement-to-Delivery Workflow Engine</span>
            <span class="lang-zh">DevFlow Engine：AI 驱动的研发需求交付流程引擎</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Apr 2026 – May 2026</em></span>
            <span class="lang-zh"><em>2026.04 – 2026.05</em></span>
          </div>
          <div class="project-tech-stack">
            <span class="tech-tag">Python</span>
            <span class="tech-tag">LangGraph</span>
            <span class="tech-tag">Python AST</span>
            <span class="tech-tag">Tree-sitter</span>
            <span class="tech-tag">lark-cli WebSocket</span>
          </div>
          <div class="exp-projects-group">
            <div class="exp-subproject">
              <div class="star-list">
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-context">Context</span>Unconstrained single-agent coding often modifies files blindly without understanding repository structure, while natural-language requirements in Feishu groups usually require manual PRD writing, technical design, and coding across disconnected tools. Built a "fixed pipeline controls flow, specialized agents execute, humans approve key checkpoints" delivery engine (<b>2026 Feishu AI Campus Challenge AI Rising Star &amp; Final Interview Fast-Track</b>).</span>
                  <span class="lang-zh"><span class="star-badge star-context">背景</span>用纯自主 Coding Agent 开发复杂需求时，模型不了解代码库结构容易乱改文件、一步错步步错；而飞书群里提的自然语言需求平时要靠人手写 PRD、拆技术方案再去改代码，链路很割裂。为此开发了「固定流水线控流程、专门 Agent 干活、关键节点由人拍板」的需求交付引擎（获 <b>2026 飞书 AI 校园挑战赛 AI 新星证书及直通终面奖励</b>）。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-action">Actions</span>(1) Used LangGraph to split delivery into 6 dedicated Agent stages (<em>intake → solution design → code generation → test generation &amp; execution → code review → delivery packaging</em>); connected <code>lark-cli</code> WebSocket to listen to Feishu group messages, auto-create PRD docs and interactive cards, and enforce 2 human approval checkpoints (after solution design and after code review, supporting Approve/Reject and checkpoint recovery); (2) extracted symbol definitions, references, and call chains via Python <code>ast</code> and <code>tree-sitter</code> (Python / JS / TS) before coding so agents understand existing code structure within workspace-bounded file tools, and added a read-only code review stage that automatically feeds blocking issues back to the coding node for one self-repair pass.</span>
                  <span class="lang-zh"><span class="star-badge star-action">动作</span>（1）基于 LangGraph 把研发流程拆成「需求分析 → 方案设计 → 代码生成 → 测试生成与执行 → 代码评审 → 交付打包」6 个独立 Agent 阶段；通过 <code>lark-cli</code> WebSocket 长连接监听飞书群消息，自动生成 PRD 文档和交互卡片，并在「方案设计后」和「代码评审后」设了 2 处飞书人工审批卡点（支持 Approve / Reject 和断点恢复）；（2）写代码前先用 Python <code>ast</code> 和 <code>tree-sitter</code>（支持 Python / JS / TS）提取代码库的符号定义、引用关系和调用链，让方案与代码 Agent 先看懂现有结构再动手，并把文件读写范围锁在工作区目录内；代码评审阶段只读不改，发现阻塞性 Bug 就自动把意见退回代码生成节点再修一轮。</span>
                </div>
                <div class="star-row">
                  <span class="lang-en"><span class="star-badge star-result">Results</span>Enabled an end-to-end loop where sending a single requirement message in a Feishu group drives requirement clarification, solution approval, coding, unit testing, self-review repair, and merge-ready delivery packaging, preventing blind file edits and keeping code changes controllable.</span>
                  <span class="lang-zh"><span class="star-badge star-result">结果</span>跑通了「在飞书群发一条需求消息 → 需求澄清、方案审批、写代码跑单测、代码自审修复到产出可直接合并的交付包」的完整流程；靠 AST 索引和两处人工审批卡点，解决了单 Agent 乱改代码和过程不可控的问题。</span>
                </div>
              </div>
            </div>
          </div>
          <div class="links" style="margin-top: 0.55rem;">
            <a href="https://github.com/huang-zirun/lark-agent" class="btn btn-sm z-depth-0" role="button"><i class="fa-brands fa-github"></i> GitHub</a>
          </div>
        </div>
      </div>
    </li>
  </ol>

  <h2 class="bibliography">
    <span class="lang-en">Competitions</span>
    <span class="lang-zh">竞赛获奖</span>
  </h2>
  <ol class="bibliography">
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #DEF7F0;
              --venue-text-light: #2C7766;
              --venue-border-light: #B7EBDD;
              --venue-bg-dark: #243D37;
              --venue-text-dark: #C2E4DC;
              --venue-border-dark: #3D675D;
            "
          >
            <div>RUC AI</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">2026 Global AI Innovation, Governance, and Safety Competition (Project: Maestro AI)</span>
            <span class="lang-zh">2026 全球人工智能创新·治理·安全大赛（参赛作品：妙手 Maestro AI）</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em> (Team Member)</span>
            <span class="lang-zh"><em>黄宇场</em>（团队成员）</span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Gaoling School of Artificial Intelligence, Renmin University of China</em>, Nov 2026</span>
            <span class="lang-zh"><em>中国人民大学高瓴人工智能学院主办</em>，2026.11</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>Second Prize</b> in the AI Agent Application Track (<b>10 track finalists</b> / <b>30 finalists</b> out of 118 teams worldwide)</span>
            <span class="lang-zh">荣获 <b>二等奖</b>（AI 智能体应用赛道，全球 118 支参赛队伍中 <b>30 支晋级决赛</b>）</span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #ECE5FC;
              --venue-text-light: #5B41A2;
              --venue-border-light: #D7CAF6;
              --venue-bg-dark: #332A4D;
              --venue-text-dark: #DCD3F4;
              --venue-border-dark: #554679;
            "
          >
            <div>AI for Good</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">The 2nd Alibaba "AI for Good" Innovation Challenge (Project: Sonara)</span>
            <span class="lang-zh">阿里巴巴第二届“小有可为” AI 向善创新挑战赛（参赛作品：Sonara 声生万物）</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em> (Team Member)</span>
            <span class="lang-zh"><em>黄宇场</em>（团队成员）</span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Alibaba Group &amp; Alibaba Philanthropy</em>, Sep 2026</span>
            <span class="lang-zh"><em>阿里巴巴 ATH 事业群、阿里巴巴公益、阿里云百炼联合发起</em>，2026.09</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>Open Source Contribution Award</b> in the Rural Education Track (<b>10 teams nationwide</b> out of 1,111 registered teams)</span>
            <span class="lang-zh">荣获 <b>开源贡献奖</b>（乡村教育赛道，全国 1,111 支参赛团队中评出 <b>10 项</b>）</span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #E0EFFD;
              --venue-text-light: #2F6AA2;
              --venue-border-light: #C0DDF6;
              --venue-bg-dark: #243849;
              --venue-text-dark: #C8DFF2;
              --venue-border-dark: #3E607A;
            "
          >
            <div>Feishu AI</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">2026 Feishu AI Campus Challenge</span>
            <span class="lang-zh">2026 飞书 AI 校园挑战赛</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>ByteDance (Feishu / Lark)</em>, May 2026</span>
            <span class="lang-zh"><em>字节跳动 · 飞书（字节跳动校园招聘）主办</em>，2026.05</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>AI Rising Star Certificate</b> &amp; <b>Final Interview Fast-Track</b></span>
            <span class="lang-zh">荣获 <b>AI 新星证书</b> 及 <b>直通终面奖励</b></span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #FEE4E1;
              --venue-text-light: #9F3236;
              --venue-border-light: #F9C2BE;
              --venue-bg-dark: #4A2628;
              --venue-text-dark: #F4C4C2;
              --venue-border-dark: #7D3C40;
            "
          >
            <div>CMC 2025</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">The 17th Chinese Mathematics Competition (CMC)</span>
            <span class="lang-zh">第十七届全国大学生数学竞赛</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em></span>
            <span class="lang-zh"><em>黄宇场</em></span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>Chinese Mathematical Society (CMS)</em>, Nov 2025</span>
            <span class="lang-zh"><em>中国数学会（CMS）主办</em>，2025.11</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>First Prize in Guangdong Province (Top 5%)</b></span>
            <span class="lang-zh">荣获 <b>广东省一等奖（Top 5%）</b></span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #FFEED4;
              --venue-text-light: #9E540A;
              --venue-border-light: #FBD7A2;
              --venue-bg-dark: #4A321D;
              --venue-text-dark: #F3D3A3;
              --venue-border-dark: #7B5430;
            "
          >
            <div>CUMCM 2023</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM)</span>
            <span class="lang-zh">全国大学生数学建模竞赛</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em> (Team Member)</span>
            <span class="lang-zh"><em>黄宇场</em>（团队成员）</span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>China Society for Industrial and Applied Mathematics (CSIAM)</em>, Sep 2023</span>
            <span class="lang-zh"><em>中国工业与应用数学学会（CSIAM）主办</em>，2023.09</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>Second Prize in Guangdong Province</b></span>
            <span class="lang-zh">荣获 <b>广东省分赛二等奖</b></span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #DEF7F0;
              --venue-text-light: #2C7766;
              --venue-border-light: #B7EBDD;
              --venue-bg-dark: #243D37;
              --venue-text-dark: #C2E4DC;
              --venue-border-dark: #3D675D;
            "
          >
            <div>GE 2023</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">GE Lean &amp; Green Challenge</span>
            <span class="lang-zh">GE 精益绿色挑战赛</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em> (Team Member)</span>
            <span class="lang-zh"><em>黄宇场</em>（团队成员）</span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>General Electric (GE)</em>, Jul 2023</span>
            <span class="lang-zh"><em>通用电气（GE）主办</em>，2023.07</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>National Champion</b></span>
            <span class="lang-zh">荣获 <b>全国冠军</b></span>
          </div>
        </div>
      </div>
    </li>

    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <abbr
            class="badge rounded w-100"
            style="
              --venue-bg-light: #E5E8FA;
              --venue-text-light: #4550A1;
              --venue-border-light: #C9CEF2;
              --venue-bg-dark: #292E4C;
              --venue-text-dark: #D0D4F0;
              --venue-border-dark: #454D7A;
            "
          >
            <div>CUMCM 2022</div>
          </abbr>
        </div>
        <div class="col-sm-8">
          <div class="title">
            <span class="lang-en">Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM)</span>
            <span class="lang-zh">全国大学生数学建模竞赛</span>
          </div>
          <div class="author">
            <span class="lang-en"><em>Huang Yuchang</em> (Team Member)</span>
            <span class="lang-zh"><em>黄宇场</em>（团队成员）</span>
          </div>
          <div class="periodical">
            <span class="lang-en"><em>China Society for Industrial and Applied Mathematics (CSIAM)</em>, Sep 2022</span>
            <span class="lang-zh"><em>中国工业与应用数学学会（CSIAM）主办</em>，2022.09</span>
          </div>
          <div class="periodical">
            <span class="lang-en">Awarded <b>Second Prize in Guangdong Province</b></span>
            <span class="lang-zh">荣获 <b>广东省分赛二等奖</b></span>
          </div>
        </div>
      </div>
    </li>
  </ol>

</div>
