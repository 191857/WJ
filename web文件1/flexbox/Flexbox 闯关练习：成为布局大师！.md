练习题

---

### Flexbox 闯关练习：成为布局大师！

大家好！欢迎来到 Flexbox 布局挑战。请准备好你的代码编辑器，我们将通过一系列的关卡，从一名布局新手，成长为 Flexbox 大师！

#### 准备工作：你的练习场

首先，请将下面的 HTML 和基础 CSS 复制到你的文件中。我们所有的练习都将基于这个结构。

**HTML (`index.html`):**
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Flexbox 闯关练习</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Flexbox 闯关练习</h1>
  
  <div class="container">
    <div class="item item-1">1</div>
    <div class="item item-2">2</div>
    <div class="item item-3">3</div>
    <div class="item item-4">4</div>
    <div class="item item-5">5</div>
  </div>
</body>
</html>
```

**CSS (`style.css`):**
```css
/* 基础样式 (大部分时间我们不需要修改这里) */
body {
    font-family: sans-serif;
    padding: 20px;
}
.item {
    background-color: #4a90e2;
    color: white;
    padding: 20px;
    margin: 5px;
    font-size: 24px;
    text-align: center;
    border-radius: 5px;
}
  
  /* 
   * ========================================
   *  我们的魔法将在这里发生！
   *  所有练习都是修改下面的 .container 规则
   * ========================================
   */
.container {
    background-color: #f2f2f2;
    border: 2px solid #ccc;
    padding: 10px;
    margin-top: 20px;
    /* 在这里添加或修改 Flex 样式 */
    
    
  
  }
```
**初始状态**：你会看到5个蓝色的方块垂直排列。现在，让我们开始施展 Flex 的魔法吧！

---

### 第一关：容器的核心魔法

**目标：** 掌握最关键的 Flex 容器属性。在这一关，你只需要修改 `.container` 的样式。

*   **1-1：激活 Flex**
    *   **任务：** 让所有方块在**一行内横向排列**。
    *   **提示：** 只需要一个属性就能激活 Flex 布局。
    *   **答案线索：** `display: ???;`

*   **1-2：改变主轴方向**
    *   **任务：** 让所有方块恢复到**垂直排列**，但这次是使用 Flexbox 的方式。
    *   **提示：** 想想哪个属性可以控制项目的排列方向。
    *   **答案线索：** `flex-direction: ???;`

*   **1-3：主轴对齐**
    *   **任务A：** 让所有方块在容器内**水平居中**。
    *   **任务B：** 让所有方块**两端对齐**，方块之间的间距相等。
    *   **任务C：** 让所有方块都**靠右排列**。
    *   **提示：** 控制主轴（Main Axis）对齐方式的属性是什么？
    *   **答案线索：** `justify-content: ???;` (尝试 `center`, `space-between`, `flex-end` 等值)

*   **1-4：交叉轴对齐**
    *   **任务：** 首先给 `.container` 添加 `large` 类 (`<div class="container large">`)，让它变高。然后，让所有方块在容器内**垂直居中**。
    *   **提示：** 控制交叉轴（Cross Axis）对齐方式的属性是什么？
    *   **答案线索：** `align-items: ???;`

---

### 第二关：魔法组合与换行

**目标：** 学习如何组合使用属性，并处理多行项目。

*   **2-1：完美的居中**
    *   **任务：** 将一个方块（可以暂时只保留 item-1）在 `large` 容器内实现**绝对的水平垂直居中**。
    *   **提示：** 这是 `justify-content` 和 `align-items` 的经典组合。

*   **2-2：处理溢出与换行**
    *   **任务A：** 给每个 `.item` 添加 `wide` 类，让它们变得很宽。你会发现它们被压缩了。现在，请设置容器，使得**装不下的方块能自动换行**。
    *   **任务B (进阶)：** 换行后，你会发现两行之间有很大的空隙。请设置容器，让两行**在垂直方向上居中对齐**。
    *   **提示：** A需要 `flex-wrap` 属性。B需要 `align-content` 属性，注意它和 `align-items` 的区别！

---

### 第三关：项目的个性化

**目标：** 学习如何控制单个 Flex 项目。现在你需要给指定的 `.item` 添加样式了。

*   **3-1：成长与占据**
    *   **任务：** 在默认的横向布局下，让**第3个方块**自动占据所有剩余的空间。
    *   **提示：** `flex-grow` 属性可以让项目“成长”。
    *   **CSS选择器：** `.item-3 { ??? }`

*   **3-2：特立独行**
    *   **任务：** 在 `large` 容器且 `align-items: flex-start`（顶部对齐）的情况下，让**第4个方块**自己“沉”到容器的**底部**。
    *   **提示：** `align-self` 可以覆盖容器的 `align-items` 设置。

*   **3-3：改变顺序**
    *   **任务：** 不修改 HTML，只用 CSS，让方块的显示顺序变为 **1 -> 3 -> 5 -> 2 -> 4**。
    *   **提示：** `order` 属性可以像“插队”一样改变元素的视觉顺序，默认值是0。

---

### 第四关：实战应用

**目标：** 运用所学知识，搭建真实的网页组件。你需要新建 HTML 和 CSS 文件来完成。

*   **4-1：经典导航栏**
    *   **任务：** 创建一个顶部导航栏。它有一个 Logo 在最左边，一组导航链接在最右边。
    *   **HTML结构建议：**
        ```html
        <nav class="main-nav">
          <div class="logo">MyLogo</div>
          <ul>
            <li><a href="#">首页</a></li>
            <li><a href="#">产品</a></li>
            <li><a href="#">联系我们</a></li>
          </ul>
        </nav>
        ```
    *   **提示：** 对 `<ul>` 也使用 Flexbox 布局。如何让 `<ul>` 自动推到最右边？可以尝试给它设置 `margin-left: auto;`，这是 Flexbox 中的一个超级技巧！

*   **4-2：等高卡片布局**
    *   **任务：** 创建一个三列的卡片布局。无论每张卡片里的内容多少，三张卡片的高度必须始终保持一致。
    *   **HTML结构建议：**
        ```html
        <div class="cards-container">
          <div class="card">...内容较少...</div>
          <div class="card">...内容非常非常多...</div>
          <div class="card">...内容中等...</div>
        </div>
        ```
    *   **提示：** Flexbox 默认的 `align-items: stretch;` 就能帮你轻松实现等高布局！

### 终极挑战：圣杯布局

**目标：** 只使用 Flexbox，搭建一个经典的“圣杯布局”（有头部、脚部、内容区和左右侧边栏）。

*   **要求：**
    1.  一个 `header` 和一个 `footer`，各自占满整个宽度。
    2.  中间是一个 `main` 区域，它内部包含 `content` (内容区)、`nav` (左侧栏) 和 `aside` (右侧栏)。
    3.  无论哪一列内容最长，`content`、`nav`、`aside` 这三列必须等高。
*   **提示：** 这需要嵌套使用 Flexbox。外层容器（比如 `<body>`）使用 `flex-direction: column` 来布局 header/main/footer。中间的 `main` 容器再使用默认的 `flex-direction: row` 来布局三列。

---

祝你闯关顺利！完成这些练习后，你对 Flexbox 的理解和应用能力将会有质的飞跃。