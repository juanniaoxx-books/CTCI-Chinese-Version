---
title: "17.2 洗牌（Shuffle）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.2 洗牌（Shuffle） {#172-洗牌shuffle}

<div class="chap-meta section-meta"><span>约 482 字</span><span>阅读约 1 分钟</span></div>

写一个方法洗一副牌。它必须是完美的洗牌——换句话说，这副牌的 52! 种**排列（permutation）**中的每一种都必须等概率出现。假设给你的是一个完美的**随机数生成器（random number generator）**。

??? tip "提示（3 条）"
    === "提示 1"

        试着用递归的思路解这道题。

    === "提示 2"

        假设你有一个 `shuffle` 方法，它能处理最多 n - 1 张牌。你能否用这个方法来写一个新的 `shuffle` 方法，让它能处理最多 n 张牌？

    === "提示 3"

        你可以用递归来构造这个算法：把第 n 个元素与它前面的任意一个元素交换。如果写成迭代形式，会是什么样子？


??? note "查看解答"
    === "解答"

        #### 解法

        这是一道非常著名的面试题，也是一个非常著名的算法。如果你不是那少数几个早就知道这个算法的幸运儿，那就接着往下读。

        设想我们有一个 n 个元素的数组，假设它长这样：

        ```text
        [1] [2] [3] [4] [5]
        ```

        用“**基本情况与构建法（Base Case and Build）**”来想，我们可以这样问：假设已经有一个能对 n - 1 个元素奏效的 shuffle(...) 方法，能不能用它来打乱 n 个元素？

        当然可以。事实上这相当容易。我们先打乱前 n - 1 个元素，然后拿第 n 个元素，把它与数组中随机一个元素交换。就这么简单！

        写成递归，这个算法是这样的：

        ```java
        /* 返回 lower 与 higher 之间（含两端）的随机数 */
        int rand(int lower, int higher) {
            return lower + (int)(Math.random() * (higher - lower + 1));
        }

        int[] shuffleArrayRecursively(int[] cards, int i) {
            if (i == 0) return cards;

            shuffleArrayRecursively(cards, i - 1); // 打乱前面的部分
            int k = rand(0, i); // 随机选取要交换的下标

            /* 交换第 k 个和第 i 个元素 */
            int temp = cards[k];
            cards[k] = cards[i];
            cards[i] = temp;

            /* 返回打乱后的数组 */
            return cards;
        }
        ```

        这个算法写成迭代版本会是什么样？想一想。它所做的无非是遍历数组，对每个元素 i，把 array[i] 与 0 到 i（含两端）之间的某个随机元素交换。

        写成迭代版本其实非常干净利落：

        ```java
        void shuffleArrayIteratively(int[] cards) {
            for (int i = 0; i < cards.length; i++) {
                int k = rand(0, i);
                int temp = cards[k];
                cards[k] = cards[i];
                cards[i] = temp;
            }
        }
        ```

        我们通常见到的这个算法，都是迭代写法。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../171-不用加号做加法add-without-plus/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.1 不用加号做加法（Add Without Plus）</strong></a>
<a class="section-pager__link section-pager__next" href="../173-随机集合random-set/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.3 随机集合（Random Set）</strong></a>
</nav>
