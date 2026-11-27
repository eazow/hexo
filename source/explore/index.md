---
title: Explore
date: 2026-11-27 10:30:00
comments: false
toc:
  enable: false
---

<div class="explore-page">
  <header class="explore-hero">
    <h1 class="explore-heading">Explore</h1>
    <p class="explore-lead">交互实验、专题系列与学习工具 —— 把抽象原理拆开来看，把知识串成体系。</p>
    <div class="explore-tabs" role="tablist" aria-label="内容筛选">
      <button type="button" class="explore-tab is-active" data-filter="all" role="tab" aria-selected="true">全部</button>
      <button type="button" class="explore-tab" data-filter="labs" role="tab" aria-selected="false">交互实验 <span class="explore-tab-count">3</span></button>
      <button type="button" class="explore-tab" data-filter="series" role="tab" aria-selected="false">专题系列 <span class="explore-tab-count">5</span></button>
    </div>
  </header>
  <section class="explore-section" data-section="labs">
    <div class="explore-section-head">
      <h2>交互实验</h2>
      <span class="explore-section-desc">可视化动画与互动学习小工具</span>
    </div>
    <article class="explore-feature-card">
      <div class="explore-feature-body">
        <span class="explore-status is-live"><i class="explore-status-dot" aria-hidden="true"></i>在线可交互</span>
        <h3>PacketFlow Lab</h3>
        <p class="explore-feature-desc">可视化演示网络数据包跨多跳网关转发的全过程：对比二层透传与三层路由，实时观察 MAC / IP / TTL 帧头演化。</p>
        <div class="explore-chips">
          <span>L2 / L3 路由</span>
          <span>帧头实时检查</span>
          <span>单步状态演化</span>
        </div>
        <div class="explore-feature-actions">
          <a class="explore-btn-primary" href="/packet-lab/">进入实验室<svg viewBox="0 0 16 16" width="15" height="15" fill="none" aria-hidden="true"><path d="M3.5 8h9m-3.5-3.5L12.5 8 9 11.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg></a>
          <a class="explore-btn-ghost" href="#series-suricata">配套 Suricata 源码解读</a>
        </div>
      </div>
      <div class="explore-feature-visual" aria-hidden="true">
        <svg viewBox="0 0 320 184" width="100%" height="100%" fill="none">
          <defs>
            <pattern id="explore-grid" width="20" height="20" patternUnits="userSpaceOnUse">
              <path d="M 20 0 L 0 0 0 20" stroke="#E2E8F0" stroke-width="0.7" opacity="0.65"/>
            </pattern>
            <linearGradient id="explore-wire" x1="48" y1="92" x2="272" y2="92" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#38BDF8"/>
              <stop offset="50%" stop-color="#0EA5E9"/>
              <stop offset="100%" stop-color="#0284C7"/>
            </linearGradient>
          </defs>
          <rect x="0.5" y="0.5" width="319" height="183" rx="14" fill="#FFFFFF" stroke="#E2E8F0"/>
          <rect x="1" y="1" width="318" height="182" rx="13" fill="url(#explore-grid)"/>
          <line x1="56" y1="92" x2="264" y2="92" stroke="#DBEAFE" stroke-width="4" stroke-linecap="round"/>
          <line x1="56" y1="92" x2="264" y2="92" stroke="url(#explore-wire)" stroke-width="2" stroke-dasharray="5 4" stroke-linecap="round"/>
          <rect x="76" y="54" width="60" height="20" rx="10" fill="#F0F9FF" stroke="#BAE6FD"/>
          <text x="106" y="67.5" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="9.5" font-weight="600" fill="#0369A1">L2 MAC</text>
          <rect x="184" y="54" width="60" height="20" rx="10" fill="#EFF6FF" stroke="#BFDBFE"/>
          <text x="214" y="67.5" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="9.5" font-weight="600" fill="#0284C7">L3 IP</text>
          <g>
            <rect x="24" y="70" width="44" height="44" rx="11" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1.4"/>
            <rect x="35" y="81" width="22" height="14" rx="2.5" stroke="#334155" stroke-width="1.6"/>
            <path d="M32 99h28" stroke="#334155" stroke-width="1.6" stroke-linecap="round"/>
            <text x="46" y="132" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="10" font-weight="600" fill="#475569">Host A</text>
          </g>
          <g>
            <rect x="136" y="68" width="48" height="48" rx="12" fill="#EFF6FF" stroke="#38BDF8" stroke-width="1.6"/>
            <circle cx="160" cy="92" r="10" stroke="#0284C7" stroke-width="1.6"/>
            <path d="M153 92h14m-7-7v14" stroke="#0284C7" stroke-width="1.5" stroke-linecap="round"/>
            <text x="160" y="132" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="10" font-weight="600" fill="#0284C7">Router L3</text>
          </g>
          <g>
            <rect x="252" y="70" width="44" height="44" rx="11" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1.4"/>
            <rect x="263" y="81" width="22" height="14" rx="2.5" stroke="#334155" stroke-width="1.6"/>
            <path d="M260 99h28" stroke="#334155" stroke-width="1.6" stroke-linecap="round"/>
            <text x="274" y="132" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="10" font-weight="600" fill="#475569">Host B</text>
          </g>
          <g class="explore-packet-dot">
            <circle cx="56" cy="92" r="8" fill="#38BDF8" opacity="0.28"/>
            <circle cx="56" cy="92" r="4.5" fill="#0284C7" stroke="#FFFFFF" stroke-width="1.6"/>
          </g>
          <text x="160" y="164" text-anchor="middle" font-family="ui-monospace, Menlo, monospace" font-size="9.5" fill="#64748B">TTL -1 · SRC/DST MAC Rewrite</text>
        </svg>
      </div>
    </article>
    <div class="explore-upcoming-grid">
      <article class="explore-upcoming-card">
        <div class="explore-upcoming-top">
          <span class="explore-upcoming-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none"><circle cx="6" cy="7" r="2.2" stroke="currentColor" stroke-width="1.8"/><circle cx="6" cy="17" r="2.2" stroke="currentColor" stroke-width="1.8"/><circle cx="18" cy="12" r="2.5" stroke="currentColor" stroke-width="1.8"/><path d="M8.1 7.8L15.6 11.1M8.1 16.2L15.6 12.9" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"/></svg>
          </span>
          <span class="explore-status is-planned">规划中</span>
        </div>
        <h3>Transformer Lab</h3>
        <p>输入短句单步演示 Tokenize、Embedding、Q/K/V 投影、Attention 权重热力图与 Softmax 温度演化。</p>
        <a class="explore-inline-link" href="#series-transformer">先读 9 篇前置知识 →</a>
      </article>
      <article class="explore-upcoming-card">
        <div class="explore-upcoming-top">
          <span class="explore-upcoming-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none"><rect x="3.5" y="6.5" width="17" height="11" rx="3.5" stroke="currentColor" stroke-width="1.8"/><path d="M8 10v4m-2-2h4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/><circle cx="15.5" cy="10.8" r="1" fill="currentColor"/><circle cx="17.5" cy="13.2" r="1" fill="currentColor"/></svg>
          </span>
          <span class="explore-status is-planned">规划中</span>
        </div>
        <h3>IELTS Vocab Game</h3>
        <p>直接同步博客每日雅思词库：Band 6 → Band 8 高分替换闯关、搭配速配连连看与英/美音听写。</p>
        <a class="explore-inline-link" href="/tags/IELTS/">查看雅思词汇 →</a>
      </article>
    </div>
  </section>
  <section class="explore-section" data-section="series">
    <div class="explore-section-head">
      <h2>专题系列</h2>
      <span class="explore-section-desc">成体系沉淀的技术源码、原理前置与语言人文阅读</span>
    </div>
    <div class="explore-series-stack">
      <details class="explore-series-card" id="series-suricata" open>
        <summary class="explore-series-head">
          <div class="explore-series-title-group">
            <h3>Suricata 源码解读</h3>
            <p>跟着一个数据包的生命周期，读懂开源网络威胁检测引擎 Suricata 的实现。</p>
          </div>
          <div class="explore-series-meta">
            <span class="explore-count-pill">12 篇</span>
            <span class="explore-chevron" aria-hidden="true">
              <svg viewBox="0 0 16 16" width="16" height="16" fill="none"><path d="M4 6l4 4 4-4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </span>
          </div>
        </summary>
        <div class="explore-series-body">
          <div class="explore-series-bar">
            <a class="explore-series-start" href="/suricata/00-packet-journey/">从第 0 篇开始阅读 →</a>
            <a class="explore-series-link-lab" href="/packet-lab/">打开 PacketFlow Lab</a>
          </div>
          <ol class="explore-chapter-list">
            <li><a href="/suricata/00-packet-journey/"><span class="ch-num">00</span><span class="ch-title">一个数据包如何穿过 Suricata</span></a></li>
            <li><a href="/suricata/01-startup-and-architecture/"><span class="ch-num">01</span><span class="ch-title">启动一个 Suricata 进程，到底要经过多少步？</span></a></li>
            <li><a href="/suricata/02-thread-model-and-tmmodule/"><span class="ch-num">02</span><span class="ch-title">一条流水线是怎么跑起来的：线程模型与 TmModule</span></a></li>
            <li><a href="/suricata/03-capture-and-packet/"><span class="ch-num">03</span><span class="ch-title">包是怎么进来的：捕获模块与 Packet 结构体</span></a></li>
            <li><a href="/suricata/04-decode-layer/"><span class="ch-num">04</span><span class="ch-title">把字节剥成协议：解码层</span></a></li>
            <li><a href="/suricata/05-flow/"><span class="ch-num">05</span><span class="ch-title">引擎开始记住事情：Flow</span></a></li>
            <li><a href="/suricata/06-stream-engine/"><span class="ch-num">06</span><span class="ch-title">TCP 重组为什么这么难：Stream 引擎</span></a></li>
            <li><a href="/suricata/07-app-layer-framework/"><span class="ch-num">07</span><span class="ch-title">从端口到协议：应用层解析框架</span></a></li>
            <li><a href="/suricata/08-rule-parsing/"><span class="ch-num">08</span><span class="ch-title">规则还没开始匹配：检测引擎如何把文本变成结构</span></a></li>
            <li><a href="/suricata/09-mpm-and-rule-grouping/"><span class="ch-num">09</span><span class="ch-title">几万条规则一起跑：多模式匹配与规则分组</span></a></li>
            <li><a href="/suricata/10-from-rule-match-to-json/"><span class="ch-num">10</span><span class="ch-title">命中之后发生什么：从规则匹配到一行 JSON</span></a></li>
            <li><a href="/suricata/extra-c-language-knowledge/"><span class="ch-num">番外</span><span class="ch-title">读懂 Suricata 需要哪些 C 语言知识</span></a></li>
          </ol>
        </div>
      </details>
      <details class="explore-series-card" id="series-transformer" open>
        <summary class="explore-series-head">
          <div class="explore-series-title-group">
            <h3>Transformer 前置知识</h3>
            <p>从向量、矩阵到神经网络，把读懂 Transformer 需要的基础一样样补齐。</p>
          </div>
          <div class="explore-series-meta">
            <span class="explore-count-pill">9 篇</span>
            <span class="explore-chevron" aria-hidden="true">
              <svg viewBox="0 0 16 16" width="16" height="16" fill="none"><path d="M4 6l4 4 4-4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </span>
          </div>
        </summary>
        <div class="explore-series-body">
          <div class="explore-series-bar">
            <a class="explore-series-start" href="/transformer/01-vectors-and-dot-product/">从第 01 篇开始阅读 →</a>
          </div>
          <ol class="explore-chapter-list">
            <li><a href="/transformer/01-vectors-and-dot-product/"><span class="ch-num">01</span><span class="ch-title">向量与点积</span></a></li>
            <li><a href="/transformer/02-matrix-multiplication/"><span class="ch-num">02</span><span class="ch-title">矩阵乘法</span></a></li>
            <li><a href="/transformer/03-derivative-and-gradient-descent/"><span class="ch-num">03</span><span class="ch-title">导数与梯度下降</span></a></li>
            <li><a href="/transformer/03b-chain-rule-and-backprop/"><span class="ch-num">03B</span><span class="ch-title">链式法则与反向传播</span></a></li>
            <li><a href="/transformer/04-exp-log-softmax/"><span class="ch-num">04</span><span class="ch-title">指数、对数与 softmax</span></a></li>
            <li><a href="/transformer/05-probability-and-cross-entropy/"><span class="ch-num">05</span><span class="ch-title">概率与交叉熵</span></a></li>
            <li><a href="/transformer/06-neural-network/"><span class="ch-num">06</span><span class="ch-title">神经网络：线性层与激活函数</span></a></li>
            <li><a href="/transformer/07-tokenization-and-embedding/"><span class="ch-num">07</span><span class="ch-title">分词与词嵌入</span></a></li>
            <li><a href="/transformer/08-positional-encoding/"><span class="ch-num">08</span><span class="ch-title">位置编码</span></a></li>
          </ol>
        </div>
      </details>
    </div>
    <div class="explore-mini-grid">
      <a class="explore-mini-card" href="/nce/4/01-finding-fossil-man/">
        <div class="explore-mini-top">
          <span class="explore-mini-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none"><path d="M5 5.5A2.5 2.5 0 0 1 7.5 3H19v16.5H7.5A2.5 2.5 0 0 0 5 22V5.5Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/><path d="M5 19.5A2.5 2.5 0 0 1 7.5 17H19" stroke="currentColor" stroke-width="1.8"/></svg>
          </span>
          <span class="explore-count-pill">14 篇</span>
        </div>
        <h3>新概念英语第四册</h3>
        <p>逐课精读，拆解重难点句子与地道表达。</p>
        <span class="explore-mini-cta">从第一课开始 →</span>
      </a>
      <a class="explore-mini-card" href="/tags/IELTS/">
        <div class="explore-mini-top">
          <span class="explore-mini-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none"><rect x="4" y="5" width="16" height="14" rx="2.5" stroke="currentColor" stroke-width="1.8"/><path d="M8 9.5h8M8 13.5h5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
          </span>
          <span class="explore-count-pill">持续更新</span>
        </div>
        <h3>雅思词汇</h3>
        <p>写作和口语能直接用的高频词，配常用搭配、例句与高分替换。</p>
        <span class="explore-mini-cta">查看全部 →</span>
      </a>
      <a class="explore-mini-card" href="/categories/Poetry/">
        <div class="explore-mini-top">
          <span class="explore-mini-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none"><path d="M19.5 4.5c-4.5.5-8.5 3-11 7.5-1.2 2.2-1.8 4.8-2 7.5 2.7-.2 5.3-.8 7.5-2 4.5-2.5 7-6.5 7.5-11l-2-2Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/><path d="M5 19l7-7" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
          </span>
          <span class="explore-count-pill">4 篇</span>
        </div>
        <h3>诗词</h3>
        <p>古诗词与古文讲解，品意境与字句，不断添加中。</p>
        <span class="explore-mini-cta">查看全部 →</span>
      </a>
    </div>
  </section>
</div>
<script>
(function () {
  var root = document.querySelector('.explore-page');
  if (!root) return;
  var tabs = root.querySelectorAll('.explore-tab');
  var sections = root.querySelectorAll('.explore-section');

  var setFilter = function (filter) {
    tabs.forEach(function (tab) {
      var active = tab.getAttribute('data-filter') === filter;
      tab.classList.toggle('is-active', active);
      tab.setAttribute('aria-selected', active ? 'true' : 'false');
    });
    sections.forEach(function (sec) {
      var match = filter === 'all' || sec.getAttribute('data-section') === filter;
      sec.classList.toggle('is-hidden', !match);
    });
  };

  tabs.forEach(function (tab) {
    tab.addEventListener('click', function () {
      setFilter(tab.getAttribute('data-filter'));
    });
  });

  root.querySelectorAll('a[href^="#series-"]').forEach(function (link) {
    link.addEventListener('click', function () {
      setFilter('all');
      var id = link.getAttribute('href').slice(1);
      var target = document.getElementById(id);
      if (target && target.tagName === 'DETAILS') {
        target.open = true;
      }
    });
  });
})();
</script>
