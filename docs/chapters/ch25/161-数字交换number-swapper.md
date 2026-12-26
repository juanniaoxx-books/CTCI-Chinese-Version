---
title: "16.1 数字交换（Number Swapper）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.1 数字交换（Number Swapper） {#161-数字交换number-swapper}

<div class="chap-meta section-meta"><span>约 647 字</span><span>阅读约 2 分钟</span><span>图 1</span><span>表 1</span></div>

写一个函数，原地交换一个数字（也就是说，不使用临时变量）。

!!! note "注"
    原文为 “swap a number”；按题意应是交换两个数字，此处照原文译出。

??? tip "提示（3 条）"
    === "提示 1"

        试着把 a 和 b 这两个数画到数轴上想象一下。

    === "提示 2"

        设 diff 为 a 与 b 之差。你能以某种方式利用 diff 吗？然后，你能把这个临时变量去掉吗？

    === "提示 3"

        你也可以试试用按位异或（XOR）。


??? note "查看解答"
    === "解答"

        #### 解法

        这是一道经典的面试题，而且相当直白。下面的推导中，我们用 a₀ 表示 a 的原始值，用 b₀ 表示 b 的原始值，用 diff 表示 a₀ - b₀ 的值。

        我们在数轴上把 a > b 的情形画出来。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch42/fig-p473.jpg" alt="图（原书 PDF 第 473 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 473 页）：数轴示意图，标出 0、b₀、a₀，以及 b₀ 到 a₀ 之间长度为 diff 的区间</figcaption>
        </figure>

        ```text
         0             b₀                      a₀
         |--------------|----------------------|
                        |---------diff---------|
        ```

        首先，我们暂时把 a 设为 diff，也就是上面这条数轴的右半段。接着，把 b 与 diff 相加（并把结果存进 b），得到的就是 a₀。现在我们有 b = a₀、a = diff。剩下要做的全部事情，就是把 a 设为 a₀ - diff，也就是 b - a。下面的代码实现了这一点。

        ```java
        // 示例：a = 9，b = 4
        a = a - b;  // a = 9 - 4 = 5
        b = a + b;  // b = 5 + 4 = 9
        a = b - a;  // a = 9 - 5
        ```

        我们也可以用位操作实现一个类似的解法。这个解法的好处在于，它能处理的数据类型比整数更多。

        ```java
        // 示例：a = 101（二进制），b = 110（二进制）
        a = a^b;  // a = 101^110 = 011
        b = a^b;  // b = 011^110 = 101
        a = a^b;  // a = 011^101 = 110
        ```

        这段代码靠异或（XOR）实现。理解它最简单的方式，是只盯着其中某一个位看：只要我们能正确地交换两个位，那么整个操作就是正确的。

        我们取两位 x 和 y，逐行分析。

        1. x = x ^ y

        这一行本质上是在检查 x 和 y 的取值是否不同。当且仅当 x != y 时，结果才为 1。

        2. y = x ^ y

        即：y = {原始值相同则为 0，不同则为 1} ^ {y 的原始值}

        注意，一个位与 1 异或，总是会把它翻转；而与 0 异或则永远不会改变它。

        因此，若 x != y，我们执行 y = 1 ^ {y 的原始值}，此时 y 会被翻转，从而取到 x 的原始值。

        反之，若 x == y，我们执行 y = 0 ^ {y 的原始值}，y 的值保持不变。

        无论哪种情况，y 都会等于 x 的原始值。

        3. x = x ^ y

        即：x = {原始值相同则为 0，不同则为 1} ^ {x 的原始值}

        此时 y 已经等于 x 的原始值。这一行与上一行本质上是同一件事，只是作用的变量不同。

        若两个值不同，我们执行 x = 1 ^ {x 的原始值}，x 会被翻转。

        若两个值相同，我们执行 x = 0 ^ {x 的原始值}，x 保持不变。

        这个操作会作用到每一位上。既然它能正确地交换每一位，它当然也能正确地交换整个数。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../"><span>上一页 <span aria-hidden="true">←</span></span><strong>第 25 章 题目与解答：中等难度</strong></a>
<a class="section-pager__link section-pager__next" href="../162-单词频率word-frequencies/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.2 单词频率（Word Frequencies）</strong></a>
</nav>
