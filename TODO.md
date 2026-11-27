# Site & Knowledge Visualization TODO

## 1. `eazow.com/labs` 架构整理

- [ ] 统一可视化目录为 `source/labs/`，在 `_config.yml` 的 `skip_render` 中配置 `"labs/**"`，避免每次新增实验都修改配置
- [ ] 新建 `/labs/` 知识可视化概览入口页（展示各互动实验卡片、简介与关联文章）
- [ ] 将现有 `source/packet-lab/` 纳入 `/labs/packet/`（保留 `/packet-lab/` 重定向或兼容跳转）
- [ ] 在顶部导航菜单新增 `Labs` 入口（并在 `/series/` 中与对应系列文章互相链接）
- [ ] 为各 Lab 页面增加统一的极简顶部返回栏（返回 `Eazow` 主站 / `/labs/` 概览 / 关联文章）

## 2. 互动实验室与学习工具清单

- [x] **PacketFlow Lab**：网络数据包流转与状态演化动画（当前位于 `source/packet-lab/index.html`）
- [ ] **Transformer Lab**：单步交互演示 `Tokenize -> Embedding + Positional Encoding -> Q/K/V -> Scaled Dot-Product Attention -> Softmax (Temperature) -> Next Token`，并与 `Series` 中 9 篇《Transformer 前置知识》联动
- [ ] **IELTS Vocab Game（`/labs/ielts/`）**：纯静态雅思词汇游戏化学习工具
  - 数据源：Hexo 构建脚本自动解析 `source/_posts/ielts/day-*.md` 生成词库 JSON，并支持内置高频雅思话题词包切换
  - 玩法模式：Band 6 → Band 8 高分替换闯关、搭配速配连连看（Collocation Sprint）、语境完形填空与听音拼写
  - 辅助能力：浏览器原生 Web Speech API（英音/美音朗读）、`localStorage` 错词本/简易间隔重复/每日连胜及进度 JSON 导入导出
- [ ] **后续扩展方向**：结合已有文章按需新增（如 B-Tree 查找/分裂演化、TCP 重组 / Suricata 检测流水线等）

## 3. 远期域名与工程拆分评估（可视化 ≥ 5 个或引入独立前端工程时再触发）

- [ ] **优先评估 `lab.eazow.com` 独立子域**：博客留在 `eazow.com` 保证老文章 URL 与 SEO 零断链，Labs 仓库可自由采用 Vite / React / Canvas / WebGL
- [ ] **备选 `eazow.com`（知识总览 Portal）+ `blog.eazow.com`**：若迁移主域博客，需配合 Cloudflare Redirect Rules / Vercel 等做好历史文章路径的 301 重定向（Giscus 按 `pathname` 映射，路径不变则评论可保留）
