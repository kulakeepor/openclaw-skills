# Frontend Design Skill

高质量的前端设计指南，避免"AI 味"的平庸设计，创造独特、令人愉悦的界面。

---

## 🎯 核心原则

**拒绝平庸的"AI 美学"**：
- ❌ 默认 Inter/Roboto 字体
- ❌ 紫色渐变 + 白色背景
- ❌ 预测性布局和千篇一律的组件
- ❌ 缺乏情境特色的"饼干模具"式设计

**追求独特性**：
- ✅ 创造性地解读需求
- ✅ 意想不到但符合情境的选择
- ✅ 在不同项目间变化风格（字体、主题、配色）
- ✅ 避免重复使用相同的设计模式（不要每次都用 Space Grotesk）

---

## 🔤 Typography（字体）

### 避免使用
- Inter, Roboto, Open Sans, Lato, Arial, 系统默认字体

### 推荐选择
按美学风格分类：

**Code 美学**
- JetBrains Mono
- Fira Code
- Space Grotesk（注意：不要过度使用！）

**编辑风格**
- Playfair Display
- Crimson Pro

**技术风格**
- IBM Plex 家族
- Source Sans 3

**独特风格**
- Bricolage Grotesque
- Newsreader

### 搭配原则
- **高对比 = 有趣**：Display + Monospace, Serif + Geometric Sans
- **使用极端值**：100/200 vs 800/900 字重（不要 400 vs 600）
- **尺寸跳跃**：3x 以上差异（不要 1.5x）
- **果断选择**：选一个独特字体，大胆使用
- **来源**：从 Google Fonts 加载

---

## 🎨 Color & Theme（配色与主题）

### 核心原则
- **一致性**：使用 CSS 变量（CSS Custom Properties）
- **大胆配色**：主导色 + 鲜明强调色 > 温吞的平均分布
- **避免陈词滥调**：尤其是紫色渐变 + 白色背景

### 灵感来源
- IDE 主题（GitHub Dark, Nord, Dracula, Monokai）
- 文化美学（赛博朋克、日式和风、包豪斯、蒸汽波）
- 自然色彩（日落、海洋、森林、沙漠）

### 实践建议
```css
:root {
  /* 定义清晰的主色、辅助色、强调色 */
  --color-primary: #...;
  --color-accent: #...;
  --color-bg: #...;
}
```

---

## 🎬 Motion（动画）

### 优先级
1. **HTML/CSS**：优先使用纯 CSS 动画
2. **React**：使用 Motion 库（Framer Motion）

### 策略
- **聚焦高影响力时刻**：一个精心编排的页面加载动画（带 animation-delay 的错落显示）
  > 比分散的微交互更能带来愉悦感
- **避免过度**：不要到处都是动画
- **有意义**：每个动画都应该有目的（引导注意、提供反馈、创造节奏）

### 技巧
```css
/* 错落显示效果 */
.fade-in {
  animation: fadeIn 0.6s ease-out forwards;
  opacity: 0;
}

.fade-in:nth-child(1) { animation-delay: 0.1s; }
.fade-in:nth-child(2) { animation-delay: 0.2s; }
.fade-in:nth-child(3) { animation-delay: 0.3s; }
```

---

## 🌄 Backgrounds（背景）

### 拒绝
- ❌ 纯色背景
- ❌ 白底黑字的默认方案

### 创造
- ✅ **氛围感**：使用多层 CSS 渐变
- ✅ **深度感**：几何图案、网格、点阵
- ✅ **情境匹配**：背景效果与整体美学一致

### 示例
```css
/* 大气渐变背景 */
background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);

/* 几何图案 */
background-image:
  radial-gradient(circle at 20% 50%, rgba(255,255,255,0.05) 0%, transparent 50%),
  linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px),
  linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px);
background-size: 100% 100%, 40px 40px, 40px 40px;
```

---

## 🎭 主题示例

当你需要特定风格时，可以使用这些主题：

### RPG 风格
- 奇幻配色：丰富、戏剧性的色调
- 装饰性边框和框架元素
- 羊皮纸纹理、皮革装订风格
- 史诗冒险氛围，戏剧性光照
- 中世纪风格衬线字体 + 装饰性标题

### 赛博朋克
- 霓虹配色：粉红、青色、紫色
- 未来主义字体：Orbitron, Rajdhani
- 扫描线、故障效果
- 深色背景 + 高对比度霓虹

### 极简日式
- 低饱和度自然色
- 留白（Ma 間）
- 垂直排版元素
- 和文字体：Noto Sans JP, Zen Kaku Gothic

---

## 🚀 使用指南

### 何时使用
- 创建新的网页/组件
- 设计 Landing Page
- 构建 React/Vue 组件
- 任何涉及前端视觉设计的任务

### 如何使用
1. **加载此 Skill**：读取 `SKILL.md`
2. **评估情境**：理解项目类型、目标用户、品牌调性
3. **选择方向**：根据情境选择字体、配色、动画策略
4. **实施设计**：应用上述原则编写代码
5. **避免重复**：不要在不同项目中使用相同的设计组合

### 重要提醒
- **每个项目都应该独特**：避免"默认选择"（如每次都用 Space Grotesk）
- **情境优先**：设计应该服务于项目目的，而不是套用模板
- **大胆实验**：在合理范围内尝试意想不到的组合

---

## 📚 参考资料

- [Anthropic: Improving frontend design through Skills](https://claude.com/blog/improving-frontend-design-through-skills)
- [Google Fonts](https://fonts.google.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [CSS Tricks](https://css-tricks.com/)

---

**最后记住**：好的设计是深思熟虑的结果，不是默认配置的产物。
