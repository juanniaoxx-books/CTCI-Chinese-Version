---
title: "17.6 数 2 的个数（Count of 2s）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.6 数 2 的个数（Count of 2s） {#176-数-2-的个数count-of-2s}

<div class="chap-meta section-meta"><span>约 811 字</span><span>阅读约 2 分钟</span></div>

写一个方法，统计 0 到 n（含 n）之间所有数字里出现 2 的次数。

**示例**

输入：25

输出：9（2、12、20、21、22、23、24 和 25。注意 22 里有两个 2。）

??? tip "提示（3 条）"
    === "提示 1"

        从暴力解法入手。

    === "提示 2"

        与其去数每个数里有多少个 2，不如一位一位地想：先数第一位上的 2（对每个数都数），再数第二位上的 2（对每个数都数），再数第三位上的 2（对每个数都数），依此类推。

    === "提示 3"

        有没有更快的办法，能算出某个数位上、某个数值范围内一共有多少个 2？注意，任何一位上大约 1/10 的数字应该是 2——但也只是“大约”。你怎样把它做得更精确？


??? note "查看解答"
    === "解答"

        #### 解法

        我们解决这道题的第一种做法可以——而且大概也应该——是暴力解法。记住，面试官想看到的是你如何切入一个问题。先给出一个暴力解法，是很好的开场。

        ```java
        /* 统计 0 到 n 之间数字 '2' 的个数 */
        int numberOf2sInRange(int n) {
            int count = 0;
            for (int i = 2; i <= n; i++) { // 不妨从 2 开始
                count += numberOf2s(i);
            }
            return count;
        }

        /* 统计单个数字中 '2' 的个数 */
        int numberOf2s(int n) {
            int count = 0;
            while (n > 0) {
                if (n % 10 == 2) {
                    count++;
                }
                n = n / 10;
            }
            return count;
        }
        ```

        唯一有点意思的地方在于：把 `numberOf2s` 单独抽成一个方法，大概会更干净。这能体现你对代码整洁的敏感。

        ##### 改进解法

        与其按数字区间来看这个问题，我们可以一位一位地看。想象一串数字：

        ```text
          0   1   2   3   4   5   6   7   8   9
         10  11  12  13  14  15  16  17  18  19
         20  21  22  23  24  25  26  27  28  29
        ...
        110 111 112 113 114 115 116 117 118 119
        ```

        我们知道，大约有十分之一的情况，最后一位会是 2，因为在任意连续的十个数字里它会出现一次。事实上，任何一位是 2 的情况，都大约占十分之一。

        我们说“大约”，是因为存在（非常常见的）边界条件。举例来说，在 1 到 100 之间，十位是 2 的情况恰好占 1/10。但在 1 到 37 之间，十位是 2 的情况远多于 1/10。

        分别考察三种情况，我们就能算出确切的比值：该位数字 < 2、该位数字 = 2，以及该位数字 > 2。

        ##### 情况：该位数字 < 2

        考虑值 x = 61523、d = 3，注意 x[d] = 1（也就是说，x 的第 d 位是 1）。在第 3 位上出现 2 的区间有 2000 - 2999、12000 - 12999、22000 - 22999、32000 - 32999、42000 - 42999 和 52000 - 52999。我们还没有走到 62000 - 62999 这个区间，所以第 3 位上一共有 6000 个 2。这个数量，与我们直接统计 1 到 60000 之间第 3 位上所有 2 的数量是一样的。

        换句话说，我们可以先向下取整到最近的 10^(d+1)，再除以 10，从而算出第 d 位上 2 的个数。

        ```text
        if x[d] < 2: count2sInRangeAtDigit(x, d) =
            let y = round down to nearest 10^(d+1)
            return y / 10
        ```

        ##### 情况：该位数字 > 2

        现在来看 x 的第 d 位大于 2 的情况（x[d] > 2）。套用几乎完全相同的逻辑就能看出：0 - 63525 这个区间里第 3 位上 2 的个数，与 0 - 70000 区间里的一样多。所以这次我们向上取整，而不是向下取整。

        ```text
        if x[d] > 2: count2sInRangeAtDigit(x, d) =
            let y = round up to nearest 10^(d+1)
            return y / 10
        ```

        ##### 情况：该位数字 = 2

        最后一种情况可能最棘手，但它可以从前面的逻辑推出来。考虑 x = 62523、d = 3。我们知道前面那些出现 2 的区间依然成立（也就是 2000 - 2999、12000 - 12999、……、52000 - 52999）。那么在最后那个不完整的区间 62000 - 62523 里，第 3 位上出现了多少个 2？这应该相当简单，就是 524 个（62000、62001、……、62523）。

        ```text
        if x[d] = 2: count2sInRangeAtDigit(x, d) =
            let y = round down to nearest 10^(d+1)
            let z = right side of x (i.e., x % 10^d)
            return y / 10 + z + 1
        ```

        现在，你只需要遍历这个数字的每一位。写这段代码相当直接。

        ```java
        int count2sInRangeAtDigit(int number, int d) {
            int powerOf10 = (int) Math.pow(10, d);
            int nextPowerOf10 = powerOf10 * 10;
            int right = number % powerOf10;

            int roundDown = number - number % nextPowerOf10;
            int roundUp = roundDown + nextPowerOf10;

            int digit = (number / powerOf10) % 10;
            if (digit < 2) { // 如果该位上的数字是……
                return roundDown / 10;
            } else if (digit == 2) {
                return roundDown / 10 + right + 1;
            } else {
                return roundUp / 10;
            }
        }

        int count2sInRange(int number) {
            int count = 0;
            int len = String.valueOf(number).length();
            for (int digit = 0; digit < len; digit++) {
                count += count2sInRangeAtDigit(number, digit);
            }
            return count;
        }
        ```

        这道题需要非常仔细的测试。一定要列出一组测试用例，并逐个走一遍。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../175-字母与数字letters-and-numbers/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.5 字母与数字（Letters and Numbers）</strong></a>
<a class="section-pager__link section-pager__next" href="../177-婴儿名字baby-names/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.7 婴儿名字（Baby Names）</strong></a>
</nav>
