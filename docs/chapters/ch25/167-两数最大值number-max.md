---
title: "16.7 两数最大值（Number Max）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.7 两数最大值（Number Max） {#167-两数最大值number-max}

<div class="chap-meta section-meta"><span>约 549 字</span><span>阅读约 1 分钟</span></div>

写一个方法，找出两个数中的最大值。不得使用 if-else 或任何其他比较运算符。

??? tip "提示（4 条）"
    === "提示 1"

        令 k 在 a > b 时为 1，否则为 0。如果 k 已经给你了，你能返回最大值吗（不使用比较或 if-else 逻辑）？

    === "提示 2"

        如果 a > b 时 k 为 1、否则为 0，那你就可以返回 `a*k + b*(not k)`。但 k 该怎么造出来？

    === "提示 3"

        当 a > b 时，a - b > 0。你能取到 a - b 的符号位吗？

    === "提示 4"

        你考虑过如何处理 a - b 中的整数溢出（integer overflow）吗？


??? note "查看解答"
    === "解答"

        #### 解法

        实现 `max` 函数的一种常见做法，是看 a - b 的**符号（sign）**。在这道题里，我们不能对这个符号使用比较运算符，但可以用乘法。

        令 `k` 等于 a - b 的符号：若 a - b >= 0，则 `k` 为 1；否则 `k` = 0。令 `q` 为 `k` 的反面。

        于是代码可以这样写：

        ```java
        /* 把 1 翻成 0，把 0 翻成 1 */
        int flip(int bit) {
            return 1^bit;
        }

        /* 若 a 为正数则返回 1，若 a 为负数则返回 0 */
        int sign(int a) {
            return flip((a >> 31) & 0x1);
        }

        int getMaxNaive(int a, int b) {
            int k = sign(a - b);
            int q = flip(k);
            return a * k + b * q;
        }
        ```

        这段代码几乎就能用了。可惜，当 a - b 发生**溢出（overflow）**时，它就会失效。举个例子，假设 `a` 是 `INT_MAX - 2`，`b` 是 -15。这时 a - b 会大于 `INT_MAX`，发生溢出，结果是一个负数。

        我们可以沿用同样的思路，给出一个能解决这个问题的方案。我们的目标是：仍然保持“a > b 时 `k` 为 1”这个条件。为此，需要更复杂的逻辑。

        a - b 什么时候会溢出？只有当 `a` 为正、`b` 为负，或者反过来时，才会溢出。要专门检测溢出条件可能很难，但我们可以检测出 `a` 与 `b` 符号不同。注意，如果 `a` 与 `b` 符号不同，那么我们希望 `k` 等于 `sign(a)`。

        逻辑大致是这样：

        ```text
        if a 与 b 符号不同:
            // 若 a > 0，则 b < 0，此时 k = 1。
            // 若 a < 0，则 b > 0，此时 k = 0。
            // 所以无论哪种情况，k = sign(a)
            let k = sign(a)
        else
            let k = sign(a - b) // 不可能溢出
        ```

        下面的代码实现了这一点，用乘法代替了 if 语句。

        ```java
        int getMax(int a, int b) {
            int c = a - b;

            int sa = sign(a); // 若 a >= 0，则为 1，否则为 0
            int sb = sign(b); // 若 b >= 0，则为 1，否则为 0
            int sc = sign(c); // 取决于 a - b 是否溢出

            /* 目标：定义一个值 k，当 a > b 时为 1，当 a < b 时为 0。
             * （若 a = b，k 取什么值都无所谓）*/

            // 若 a 与 b 符号不同，则 k = sign(a)
            int use_sign_of_a = sa ^ sb;

            // 若 a 与 b 符号相同，则 k = sign(a - b)
            int use_sign_of_c = flip(sa ^ sb);

            int k = use_sign_of_a * sa + use_sign_of_c * sc;
            int q = flip(k); // k 的反面

            return a * k + b * q;
        }
        ```

        注意，为了清楚起见，我们把代码拆成了许多方法和变量。这当然不是最紧凑、最高效的写法，但确实让我们做的事情干净得多。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../166-最小差值smallest-difference/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.6 最小差值（Smallest Difference）</strong></a>
<a class="section-pager__link section-pager__next" href="../168-英文整数english-int/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.8 英文整数（English Int）</strong></a>
</nav>
