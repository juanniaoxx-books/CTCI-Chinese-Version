---
title: "16.5 阶乘末尾零（Factorial Zeros）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.5 阶乘末尾零（Factorial Zeros） {#165-阶乘末尾零factorial-zeros}

<div class="chap-meta section-meta"><span>约 585 字</span><span>阅读约 1 分钟</span></div>

写一个算法，计算 n 的阶乘中末尾零的个数。

??? tip "提示（5 条）"
    === "提示 1"

        n! 的结果里怎么会出现 0？它意味着什么？

    === "提示 2"

        n! 中每一个 0 都对应着 n 能被 10 的一个因子整除。这意味着什么？

    === "提示 3"

        n! 中每有一个 10 的因子，就意味着 n! 能同时被 5 和 2 整除。

    === "提示 4"

        你能数出因子 5 和因子 2 的个数吗？两个都需要数吗？

    === "提示 5"

        你考虑过 25 实际上贡献了两个因子 5 吗？


??? note "查看解答"
    === "解答"

        #### 解法

        一个简单的做法是：先把阶乘算出来，然后不断除以 10，数出末尾零的个数。但这样做的问题在于，很快就会超出 `int` 的取值范围。要避开这个问题，我们可以从数学的角度来看这道题。

        考虑一个像 19! 这样的阶乘：

        ```text
        19! = 1*2*3*4*5*6*7*8*9*10*11*12*13*14*15*16*17*18*19
        ```

        末尾的零是由 10 的倍数产生的，而 10 的**倍数（multiple）**又是由“5 的倍数”与“2 的倍数”成对相乘得到的。

        举例来说，在 19! 里，贡献末尾零的是下面这些项：

        ```text
        19! = 2 * ... * 5 * ... * 10 * ... * 15 * 16 * ...
        ```

        因此，要数零的个数，我们只需要数出 5 的倍数与 2 的倍数配成了多少对。不过，2 的倍数总是比 5 的倍数多，所以只数 5 的倍数就足够了。

        这里有一个“陷阱”：15 贡献了一个 5 的倍数（因此贡献一个末尾零），而 25 贡献两个（因为 25 = 5 * 5）。

        这段代码有两种不同的写法。

        第一种写法是遍历从 2 到 n 的所有数，统计 5 能整除每个数多少次。

        ```java
        /* 如果这个数是 5 的幂，返回它是 5 的几次幂。例如：5 -> 1，
         * 25 -> 2，等等。（原书此处印作 “a 5 of five”，应为 “a power of five”。） */
        int factorsOf5(int i) {
            int count = 0;
            while (i % 5 == 0) {
                count++;
                i /= 5;
            }
            return count;
        }

        int countFactZeros(int num) {
            int count = 0;
            for (int i = 2; i <= num; i++) {
                count += factorsOf5(i);
            }
            return count;
        }
        ```

        这样写并不差，但我们可以直接数 5 的因子，把效率再提高一点。采用这种思路，我们先数 1 到 n 之间有多少个 5 的倍数（也就是 n/5 个），再数有多少个 25 的倍数（n/25 个），然后是 125 的倍数，依此类推。

        要数 n 里有多少个 m 的倍数，只要用 n 除以 m 即可。

        ```java
        int countFactZeros(int num) {
            int count = 0;
            if (num < 0) {
                return -1;
            }
            for (int i = 5; num / i > 0; i *= 5) {
                count += num / i;
            }
            return count;
        }
        ```

        这道题有点像脑筋急转弯，但它是可以靠逻辑推导出来的（如上所示）。只要想清楚究竟什么才会贡献一个零，你就能得出解法。你应当一开始就把规则讲得非常清楚，这样才能把它正确地实现出来。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../164-井字棋获胜tic-tac-win/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.4 井字棋获胜（Tic Tac Win）</strong></a>
<a class="section-pager__link section-pager__next" href="../166-最小差值smallest-difference/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.6 最小差值（Smallest Difference）</strong></a>
</nav>
