# 渲染与体积控制指南

本文档包含配图渲染的完整脚本和体积控制逻辑。主文档（SKILL.md）只保留路径选择和关键参数，具体代码在此。

---

## 渲染路径A：Playwright（推荐）

适合需要 2x 渲染倍率的高清输出。

```python
from playwright.async_api import async_playwright
import asyncio

async def render(html_path, output_path):
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page(
            viewport={"width": 1080, "height": 1440},
            device_scale_factor=2
        )
        await page.goto(f"file://{html_path}")
        await page.screenshot(path=output_path, full_page=False)
        await browser.close()
```

关键参数：viewport 1080×1440, deviceScaleFactor 2, 输出 2160×2880px。

---

## 渲染路径B：wkhtmltoimage

更轻量，无需 npm 安装，部分环境预装。原生输出 1080×1440px。

```bash
wkhtmltoimage --width 1080 --height 1440 --quality 95 --enable-local-file-access input.html output.png
```

---

## 路径选择

环境有 Playwright → 用A（输出更清晰）；没有但有 wkhtmltoimage → 用B（零安装成本）。两者 CSS 兼容性都足够，风格A/B的所有组件在两种渲染器下均正常。

---

## 图片体积控制

最终交付的每张 PNG 必须控制在 **500KB-1MB** 之间。

| 情况 | 处理 |
|------|------|
| 超过 1MB（常见于 wkhtmltoimage） | 执行下方压缩脚本 |
| 低于 500KB（常见于 Playwright 2x 简单页面） | 通常无需干预——Playwright 输出的 2160×2880 PNG 天然在 200-400KB 范围，属合理体积。500KB 下限主要拦截空白页/半截图 |
| 500KB-1MB | 直接交付 |

### 压缩脚本

```python
from PIL import Image
import os

def compress_to_target(input_path, output_path, min_kb=500, max_kb=1000):
    """将 PNG 压缩到目标体积范围，优先保持 PNG 格式，必要时转 JPEG"""
    img = Image.open(input_path).convert('RGBA')
    
    # 尝试1：优化 PNG
    img.save(output_path, 'PNG', optimize=True)
    size_kb = os.path.getsize(output_path) / 1024
    if min_kb <= size_kb <= max_kb:
        return f'{size_kb:.0f}KB (optimized PNG)'
    
    # 尝试2：量化色板 PNG（配图多为纯色+文字，256色足够）
    if size_kb > max_kb:
        img_q = img.quantize(colors=256, method=2, dither=0).convert('RGBA')
        img_q.save(output_path, 'PNG', optimize=True)
        size_kb = os.path.getsize(output_path) / 1024
        if size_kb <= max_kb:
            return f'{size_kb:.0f}KB (quantized PNG)'
    
    # 尝试3：JPEG 递降质量，逼近目标范围
    rgb = img.convert('RGB')
    for q in [95, 90, 85, 80]:
        rgb.save(output_path.replace('.png', '.jpg'), 'JPEG', quality=q)
        jpg_path = output_path.replace('.png', '.jpg')
        size_kb = os.path.getsize(jpg_path) / 1024
        if size_kb <= max_kb:
            return f'{size_kb:.0f}KB (JPEG q={q})'
    
    return f'{size_kb:.0f}KB (best effort)'
```

---

## 降级路径

- **降级A（有浏览器但无代码执行）：** 告知用户在浏览器中打开 HTML 文件，使用开发者工具设置设备模拟（1080×1440, 2x），手动截图
- **降级B（纯文本环境）：** 以代码块形式输出 HTML 代码，提示用户保存为 .html 文件后手动处理
