# 视觉资产工作流

本文件用于生成、去背、嵌入和检查视觉资产。

## 生图提示词模板

人物抠图建议使用这种结构：

```text
Use case: illustration-story
Asset type: transparent cutout character for HTML social media card
Primary request: Create a premium editorial cutout illustration of [角色] representing [观点/能力].
Scene/backdrop: perfectly flat solid #[KEY_COLOR] chroma-key background for background removal.
Subject: [人物身份、年龄段、服装、气质、姿态、道具、隐喻、动作].
Style/medium: high-end editorial business illustration, clean semi-3D paper cutout look, polished vector-like shapes, crisp silhouette.
Composition/framing: centered isolated character, generous padding, no rectangular frame, no environment.
Lighting/mood: [情绪].
Color palette: [色彩].
Style reference: [风格方向].
Text: no text.
Constraints: background must be one uniform #[KEY_COLOR] with no gradients, no floor plane, no contact shadow, no readable words, no logos, no watermark, no extra people. Do not use #[KEY_COLOR] anywhere in the subject.
```

默认使用绿色 `#00ff00`。如果主体需要绿色元素，改用洋红色 `#ff00ff`。

### 品牌风格注入

如果启用了品牌风格层（见 `brand-style-layer.md`），以下三个字段接受品牌注入：

**Lighting/mood** — 从品牌情绪关键词映射：

```text
# 无品牌（默认）
Lighting/mood: professional studio lighting, clean and confident.

# Stripe 品牌
Lighting/mood: precise, controlled studio lighting with cool ambient glow, corporate-calm atmosphere.

# Airbnb 品牌
Lighting/mood: warm golden-hour natural light, soft approachable shadows.

# Ferrari 品牌
Lighting/mood: dramatic chiaroscuro rim lighting, cinematic high contrast, deep shadows.
```

**Color palette** — 从品牌色调方向映射。使用色调描述，不直接写色值：

```text
# 无品牌（默认）
Color palette: professional neutral tones.

# Stripe 品牌
Color palette: cool indigo and navy tones, white accents, subtle purple atmospheric hints.

# Airbnb 品牌
Color palette: warm coral and cream tones, clean whites, inviting earth accents.

# Ferrari 品牌
Color palette: near-black atmosphere with scarlet red accent moments, warm metallic highlights.

# Discord 品牌
Color palette: deep indigo with electric blue-purple tones, vibrant neon accents on dark.
```

**Style reference** — 从品牌风格方向映射。描述构图方式、线条质感、道具材质、空间关系：

```text
# 无品牌（默认）
Style reference: clean editorial composition, balanced proportions.

# Stripe 品牌
Style reference: clean geometric composition, atmospheric gradient-like backdrop softness, precise edges, minimal scene clutter.

# Airbnb 品牌
Style reference: photographic warmth, generous spatial composition, rounded soft-edged props, human-scale framing.

# Ferrari 品牌
Style reference: cinematic editorial framing, sculptural lighting on subject, premium material textures, minimal background, dramatic depth.

# Linear 品牌
Style reference: ultra-minimal composition, precise geometric lines, mathematical balance, near-empty negative space.
```

### 品牌注入边界

- 只注入情绪、色调方向和风格方向。不要写品牌名、品牌 UI 元素、品牌 logo。
- 不要在 prompt 中写 "Stripe style button" 或 "Airbnb card design"。品牌 UI 由 HTML 层负责。
- 人物的服装、道具、职业身份由内容决定，不由品牌决定。品牌影响的是这些元素的色调和质感，不是内容本身。

### chroma-key 颜色选择

默认使用 `#00ff00`。在以下情况改用 `#ff00ff`：

- 主体需要绿色元素（如植物、绿色服装）
- 品牌主色为绿色系：mongodb（`#00ed64`）、supabase（`#3ecf8e`）、wise（`#9fe870`）、nvidia（`#76b900`）、voltagent（`#00d992`）、mintlify（绿强调）、posthog（绿底）

## 抠图流程

1. 先生成纯色 chroma-key 背景的原图。
2. 把原图复制进项目，例如：
   - `assets/generated-people/raw/`
   - `assets/generated-people/cutout/`
3. 使用系统 `imagegen` 的去背脚本：

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/imagegen/scripts/remove_chroma_key.py" \
  --input assets/generated-people/raw/input.png \
  --out assets/generated-people/cutout/output.png \
  --auto-key border \
  --soft-matte \
  --transparent-threshold 24 \
  --opaque-threshold 210 \
  --despill
```

如果边缘有明显绿边或洋红边，重试一次并加：

```bash
--edge-contract 1
```

## HTML 融合模式

人物抠图应作为版式元素使用：

```html
<div class="stage">
  <img class="cutout" src="assets/generated-people/cutout/person.png" alt="">
</div>
```

```css
.stage {
  position: relative;
  display: grid;
  place-items: center;
}
.stage::before {
  content: "";
  position: absolute;
  width: 640px;
  height: 640px;
  border-radius: 50%;
  border: 1.5px solid rgba(0,0,0,.08);
  background: radial-gradient(circle, var(--brand-soft, rgba(245,245,245,.6)) 0, rgba(255,255,255,0) 67%);
}
.stage::after {
  content: "";
  position: absolute;
  bottom: 64px;
  width: 560px;
  height: 42px;
  border-radius: 50%;
  background: rgba(0,0,0,.08);
  filter: blur(6px);
}
.cutout {
  position: relative;
  z-index: 2;
  max-width: 760px;
  max-height: 660px;
  object-fit: contain;
  filter: drop-shadow(0 24px 32px rgba(0,0,0,.14));
}
```

光晕的 `var(--brand-soft)` 在启用品牌风格时自动使用品牌柔和底色，未启用时回退到默认浅灰。

除非用户明确要"照片卡片感"，否则不要把人物图放进明显的矩形边框。

## 信息层模式

证据块要短而有力：

```html
<div class="evidence">
  <div class="metric">
    <div class="big">+15</div>
    <div class="small">percentage points</div>
  </div>
  <div class="copy">
    <div class="title">Digital literacy 上升最快</div>
    <div class="desc">从第 20 位升至第 6 位。</div>
  </div>
</div>
```

移动端社交图卡不适合塞长段解释。画面负责承接口播，不需要复述口播。

## QA 清单

交付前生成 contact sheet 并检查：

- 人物策略是否匹配叙事。
- 如果是不同人物，性别、年龄、服装、职业气质是否有明显差异。
- 抠图边缘是否干净。
- 人物是否通过光晕、阴影、层叠关系融入版式。
- 所有精确文字和数据是否由 HTML 生成。
- 报告类内容是否有来源锚点。
- 单点页是否足够少字、适合手机扫读。
- 压缩后文字是否仍清晰。
- 如启用品牌风格：整套图的配色、圆角、英文字体是否与品牌一致。
- 如启用品牌风格：生图人物的色调和氛围是否与 HTML 卡片的品牌配色协调。
