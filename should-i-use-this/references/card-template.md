# 说明卡版式模板

用 `show_widget`（HTML 模式）渲染。把下面占位符（`{{...}}`）替换成拆解出的内容。版式固定，只换内容。

## 设计规则

- 编辑排版风格：小标题（kicker）+ 大标题 + 一句话定语，然后分区。
- 少字：每条一行，能用左右两栏对照就别写段落。
- 颜色只用语义色：适合=success 绿，不适合=danger 红，门槛=warning 黄，正文用 CSS 变量。
- 用 Tabler 图标（`<i class="ti ti-xxx">`），不用 emoji、不用手绘。
- 分区之间用 1px 细线分隔，拉开留白。
- 底部放黑话块（次要背景色）+ 一个 sendPrompt 追问按钮。

## HTML 模板

```html
<div style="padding: 0.5rem 0;">
<h2 class="sr-only">{{项目名}} 精简说明卡：少字、一行一条、可扫读。</h2>

<style>
.c-kick{font-size:11px;letter-spacing:0.1em;color:var(--color-text-tertiary);text-transform:uppercase;margin:0 0 6px;}
.c-h1{font-size:25px;font-weight:500;line-height:1.15;margin:0 0 8px;}
.c-lede{font-size:16px;line-height:1.5;color:var(--color-text-secondary);margin:0;}
.c-lab{font-size:12px;font-weight:500;color:var(--color-text-tertiary);letter-spacing:0.03em;margin:0 0 8px;}
.c-row{font-size:15px;line-height:1.45;margin:0 0 7px;display:flex;gap:8px;align-items:baseline;}
.c-row i{font-size:15px;flex-shrink:0;line-height:1.4;}
.c-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;}
.c-mono{font-family:var(--font-mono);font-size:13px;background:var(--color-background-secondary);padding:1px 5px;border-radius:4px;}
@media(max-width:520px){.c-grid{grid-template-columns:1fr;}}
</style>

<p class="c-kick">产品说明书 · 拆解</p>
<p class="c-h1">{{项目名}}</p>
<p class="c-lede">{{一句话定位}}</p>

<div style="height:1px;background:var(--color-border-tertiary);margin:22px 0;"></div>

<div class="c-grid">
  <div>
    <p class="c-lab">适合你，如果你…</p>
    <p class="c-row"><i class="ti ti-check" style="color:var(--color-text-success);" aria-hidden="true"></i>{{适合1}}</p>
    <p class="c-row"><i class="ti ti-check" style="color:var(--color-text-success);" aria-hidden="true"></i>{{适合2}}</p>
    <p class="c-row"><i class="ti ti-check" style="color:var(--color-text-success);" aria-hidden="true"></i>{{适合3}}</p>
  </div>
  <div>
    <p class="c-lab">别用，如果你…</p>
    <p class="c-row"><i class="ti ti-x" style="color:var(--color-text-danger);" aria-hidden="true"></i>{{不适合1}}</p>
    <p class="c-row"><i class="ti ti-x" style="color:var(--color-text-danger);" aria-hidden="true"></i>{{不适合2}}</p>
    <p class="c-row"><i class="ti ti-x" style="color:var(--color-text-danger);" aria-hidden="true"></i>{{不适合3}}</p>
  </div>
</div>

<div style="height:1px;background:var(--color-border-tertiary);margin:22px 0;"></div>

<div class="c-grid">
  <div>
    <p class="c-lab">产出</p>
    <p class="c-row"><i class="ti ti-file-text" aria-hidden="true"></i>{{产出1}}</p>
    <p class="c-row"><i class="ti ti-file-text" aria-hidden="true"></i>{{产出2}}</p>
    <p class="c-row"><i class="ti ti-file-text" aria-hidden="true"></i>{{产出3}}</p>
  </div>
  <div>
    <p class="c-lab" style="color:var(--color-text-warning);">先知道这些坑</p>
    <p class="c-row"><i class="ti ti-alert-triangle" style="color:var(--color-text-warning);" aria-hidden="true"></i>{{门槛1}}</p>
    <p class="c-row"><i class="ti ti-alert-triangle" style="color:var(--color-text-warning);" aria-hidden="true"></i>{{门槛2}}</p>
    <p class="c-row"><i class="ti ti-alert-triangle" style="color:var(--color-text-warning);" aria-hidden="true"></i>{{门槛3}}</p>
  </div>
</div>

<div style="height:1px;background:var(--color-border-tertiary);margin:22px 0;"></div>

<p class="c-lab">上手三步</p>
<p class="c-row"><span style="color:var(--color-text-tertiary);">1</span>{{步骤1，可含 <span class="c-mono">命令</span>}}</p>
<p class="c-row"><span style="color:var(--color-text-tertiary);">2</span>{{步骤2}}</p>
<p class="c-row"><span style="color:var(--color-text-tertiary);">3</span>{{步骤3}}</p>

<div style="margin-top:18px;background:var(--color-background-secondary);border-radius:var(--border-radius-md);padding:10px 14px;font-size:13px;line-height:1.6;color:var(--color-text-secondary);">
<b style="font-weight:500;color:var(--color-text-primary);">黑话</b>　{{名词1}}＝{{释义1}} · {{名词2}}＝{{释义2}} · {{名词3}}＝{{释义3}}
</div>

<div style="text-align:right;margin-top:14px;">
  <button onclick="sendPrompt('用这个精简排版风格，拆解另一个 agent')" style="font-size:13px;">换个 agent 拆 ↗</button>
</div>

</div>
```

## 自适应

- 项目没有"产出/门槛"对照时，可把那一组换成单栏"门槛/风险"全宽块（warning 色）。
- 上手不止三步时编号往下加；步骤里给能照抄的真实命令。
- 适合/不适合每栏 2-3 条即可，超过就是贪多。
