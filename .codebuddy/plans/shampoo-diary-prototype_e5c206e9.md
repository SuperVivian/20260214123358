---
name: shampoo-diary-prototype
overview: 设计洗头日记 App 的高保真原型与页面架构，使用 HTML + Tailwind CSS + FontAwesome 生成多页面原型与 iPhone15 外观展示入口。
design:
  architecture:
    framework: html
  styleKeywords:
    - 极简
    - 优雅
    - 轻柔渐变
    - 高保真设备模拟
    - 情绪化反馈
  fontSystem:
    fontFamily: PingFang SC
    heading:
      size: 24px
      weight: 600
    subheading:
      size: 18px
      weight: 500
    body:
      size: 14px
      weight: 400
  colorSystem:
    primary:
      - "#4C7CF3"
      - "#7AA6FF"
    background:
      - "#F7F8FB"
      - "#FFFFFF"
    text:
      - "#111827"
      - "#6B7280"
    functional:
      - "#b89fd0"
      - "#2b215e"
      - "#413a1f"
todos:
  - id: define-pages-ia
    content: 确定信息架构与页面清单，统一核心组件样式规范
    status: completed
  - id: build-index-shell
    content: 实现 index.html 与 iPhone15 设备壳及 iframe 展示布局
    status: completed
    dependencies:
      - define-pages-ia
  - id: create-core-pages
    content: 编写 home/add-record/calendar/stats 页面结构与样式
    status: completed
    dependencies:
      - build-index-shell
  - id: create-mood-profile
    content: 编写 mood/profile 页面与情绪反馈模块样式
    status: completed
    dependencies:
      - create-core-pages
  - id: polish-assets
    content: 补充图片、图标与自定义 CSS，统一视觉与可编辑性
    status: completed
    dependencies:
      - create-mood-profile
---

## User Requirements

- 面向上班族的“洗头日记”移动端原型，记录洗头日期，支持当天与补签
- 查看历史记录并进行习惯统计分析
- 体现正向情绪价值，可包含动画或情绪化反馈模块
- 产品调性极简、优雅，符合手机端使用习惯与现代化 UI 规范

## Product Overview

- 一个以洗头记录与习惯统计为核心的轻量化生活记录应用原型
- 通过记录、日历与统计视图形成闭环，并提供轻度情绪激励

## Core Features

- 洗头记录（当天/补签）
- 记录列表与日历查看
- 统计分析（频率、周期分布）
- 情绪反馈与正向鼓励展示
- 个人页与基础设置（后续可扩展同步）

## Tech Stack Selection

- 原型实现：HTML + Tailwind CSS
- 图标：FontAwesome
- 图片来源：Unsplash / Pexels

## Implementation Approach

- 采用多页面 HTML 原型，每个功能页面独立文件
- index.html 作为主入口，用 iframe 同时展示所有页面以便整体评审
- 统一 iPhone 15 外观框架与屏幕比例，保持高保真视觉一致性
- 使用 Tailwind 进行样式构建，必要时拆分自定义 CSS 文件以减少重复

## Implementation Notes

- 统一页面宽高与安全区间距，避免元素溢出
- 复用组件样式（按钮、卡片、统计图块、日历格子）减少 token
- 图片链接使用固定尺寸参数，降低加载与布局抖动
- 避免复杂交互脚本，保持 Figma 转换友好

## Architecture Design

- 页面层：主页、记录详情/新增、日历、统计、情绪反馈、个人设置
- 组件层：顶部栏、底部导航、卡片、标签、统计块、日历格子、情绪提示卡
- 入口层：index 汇总所有页面展示

## Directory Structure Summary

c:/Users/fww/CodeBuddy/20260214123358/
├── index.html # [NEW] 主入口，使用 iframe 展示全部页面
├── home.html # [NEW] 首页：今日状态、快速记录、近期记录
├── add-record.html # [NEW] 记录新增/补签页面
├── calendar.html # [NEW] 日历视图与记录分布
├── stats.html # [NEW] 统计分析视图
├── mood.html # [NEW] 情绪反馈与动画占位展示
├── profile.html # [NEW] 个人页与设置入口
└── styles/
└── app.css # [NEW] 必要的自定义样式（设备壳、阴影、通用微调）

## Design Style

- 极简、优雅、轻柔的视觉体系，强调干净留白与清晰层级
- iPhone 15 外观模拟，圆角屏幕、状态栏、底部手势区
- 适度微动效与情绪提示区块，营造洗头愉悦感

## Page Plan (6 Screens)

1. 首页：今日状态、快速记录按钮、近期记录卡片
2. 新增/补签：日期选择、心情/备注、保存确认
3. 日历：月视图与记录标记
4. 统计：频率趋势、周期分布、习惯提示
5. 情绪反馈：动画占位、鼓励语、轻量任务建议
6. 个人设置：头像、基础信息、同步入口占位