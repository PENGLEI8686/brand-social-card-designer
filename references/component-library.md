# 通用配图组件库

本组件库继承两套视觉风格的 HTML 卡片体系，但去掉 Skill/产品包装语义。组件服务内容，不是为了装饰而存在。

## 组件选择原则

- 先判断内容类型，再选组件。
- 每张图只用 1-2 个主组件。
- 同类内容用同类组件，系列感来自重复。
- 如果一张图需要 3 个以上组件，优先拆页或删减。

## 1. 主题卡片

适合：封面、主题介绍、系列开头、结尾总结。

```html
<div class="theme-card">
  <div class="theme-kicker">研究报告</div>
  <div class="theme-title">AI时代真正值钱的5种人</div>
  <div class="theme-desc">基于一份最新报告的能力提炼</div>
</div>
```

## 2. 规则 / 分类表

适合：分类规则、框架维度、能力清单、判断标准。

```html
<div class="rule-table">
  <div class="rule-row">
    <span class="rule-label">会判断结果的人</span>
    <span class="rule-status">Digital literacy</span>
  </div>
  <div class="rule-divider"></div>
  <div class="rule-row">
    <span class="rule-label">会定义问题的人</span>
    <span class="rule-status">Problem-solving</span>
  </div>
</div>
```

## 3. 时间 / 节点卡

适合：时间线、阶段节点、周期安排、行动节奏。

```html
<div class="time-card">
  <div class="time-left">
    <div class="time-freq">每周</div>
    <div class="time-number">1h</div>
  </div>
  <div class="time-right">
    <div class="time-title">复盘重复工作</div>
    <div class="time-desc">把可自动化的任务交给 AI</div>
  </div>
</div>
```

## 4. 证据 / 报告卡

适合：报告摘录、数据来源、研究发现、真实输出样例。

```html
<div class="evidence-card">
  <div class="evidence-header">Exhibit 1</div>
  <div class="evidence-divider"></div>
  <div class="evidence-label">关键发现</div>
  <div class="evidence-content">
    Digital literacy 从第 20 位升至第 6 位。
  </div>
</div>
```

## 5. 场景对话

适合：问答、误区纠正、用户场景、观点反转。

```html
<div class="dialog-group">
  <div class="bubble bubble-user">“销量下滑，帮我出方案”</div>
  <div class="dialog-response">→ 先判断：是产品问题，还是渠道问题？</div>
</div>
```

## 6. 引用强调条

适合：关键观点、金句、痛点、反常识表达。

```html
<div class="quote-bar">
  AI能解题，但不知道哪道题值得解。
</div>
```

## 7. 方法步骤

适合：行动建议、操作路径、方法流程。

```html
<div class="step-list">
  <div class="step-item">
    <div class="step-number">1</div>
    <div class="step-text">先定义问题</div>
  </div>
  <div class="step-item">
    <div class="step-number">2</div>
    <div class="step-text">再调用工具</div>
  </div>
</div>
```

## 8. 对比区

适合：旧方式 vs 新方式、误区 vs 正解、普通人 vs 高手。

```html
<div class="compare-block">
  <div class="compare-row">
    <span class="compare-dot compare-dot-gray"></span>
    <span class="compare-text">普通用法：直接让 AI 给答案</span>
  </div>
  <div class="compare-row compare-highlight">
    <span class="compare-dot compare-dot-accent"></span>
    <span class="compare-text">高手用法：先定义问题，再验证结论</span>
  </div>
</div>
```

## 9. 底部收束句

适合：页面底部点睛、翻页驱动、观点收束。

```html
<div class="bottom-quote">
  工具会变，<br>
  <span class="accent">判断力才是长期资产</span>
</div>
```

## 10. 指标结果条

适合：评分、排名、增长、状态判断。

```html
<div class="result-bar">
  <div class="rb-score">44<span>%</span></div>
  <div class="rb-grade">排名第 1</div>
  <div class="rb-source">
    <div class="rb-name">Problem-solving</div>
    <div class="rb-tags">HR professionals top 5</div>
  </div>
</div>
```

## 11. 状态标签组

适合：多维度速览、能力标签、通过/未通过状态。

```html
<div class="chips">
  <div class="chip pass"><span class="lbl">判断</span>✓</div>
  <div class="chip warn"><span class="lbl">定义</span>!</div>
  <div class="chip fail"><span class="lbl">验证</span>✗</div>
</div>
```

## 12. 高亮证据框

适合：原文引用、案例证据、关键判断。

```html
<div class="highlight-card highlight-blue">
  <div class="hl-label">报告原文</div>
  <div class="hl-quote">Future skills will shift...</div>
  <div class="hl-comment">重点不是执行任务，而是分析和解释 AI 输出。</div>
</div>
```

## 13. 变化对比框

适合：前后变化、排名变化、分数变化、能力跃迁。

```html
<div class="transform-box">
  <div class="tf-before">
    <div class="tf-label">2025</div>
    <div class="tf-value tf-low">#20</div>
  </div>
  <div class="tf-middle">
    <div class="tf-arrow">→</div>
    <div class="tf-delta">+15</div>
  </div>
  <div class="tf-after">
    <div class="tf-label">2026</div>
    <div class="tf-value tf-high">#6</div>
  </div>
</div>
```

## 14. 编号路径

适合：路径、路线图、学习流程、操作顺序。

```html
<div class="timeline">
  <div class="tl-step">
    <div class="tl-num">1</div>
    <div class="tl-body">
      <div class="tl-title">识别重复工作</div>
      <div class="tl-desc">找出每周最耗时的固定任务</div>
    </div>
  </div>
</div>
```

## 15. 成果预览

适合：展示模板、报告、清单、产出物预览。

```html
<div class="mini-preview">
  <div class="mp-header">方法论卡片</div>
  <div class="mp-section">
    <div class="mp-label">核心框架</div>
    <div class="mp-title">判断 → 定义 → 重组 → 验证 → 进化</div>
  </div>
</div>
```

## 推荐组合

| 页面类型 | 推荐组件 |
|---|---|
| 封面页 | 主题卡片 / 引用强调条 |
| 框架汇总 | 规则/分类表 / 编号路径 |
| 数据证据 | 指标结果条 / 变化对比框 / 证据卡 |
| 痛点观点 | 引用强调条 / 对比区 |
| 方法步骤 | 方法步骤 / 编号路径 |
| 案例拆解 | 高亮证据框 / 场景对话 |
| 收尾页 | 主题卡片 / 底部收束句 |
