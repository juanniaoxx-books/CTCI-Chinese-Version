---
title: "16.11 跳板（Diving Board）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.11 跳板（Diving Board） {#1611-跳板diving-board}

<div class="chap-meta section-meta"><span>约 1253 字</span><span>阅读约 3 分钟</span></div>

你要把一堆木板首尾相接地拼成一块跳板。木板有两种，一种长度为 `shorter`，另一种长度为 `longer`。你必须恰好使用 K 块木板。写一个方法，生成跳板所有可能的长度。

??? tip "提示（6 条）"
    === "提示 1"

        考虑如何搭出一块跳水板（diving board）。你都要做哪些选择？

    === "提示 2"

        考虑一种递归解法。

    === "提示 3"

        一旦有了递归算法，就想想它的运行时间。你能让它更快吗？怎么做到？

    === "提示 4"

        考虑用记忆化（memoization）来优化运行时间。仔细想想你究竟缓存的是什么。运行时间是多少？运行时间与表的最大规模密切相关。

    === "提示 5"

        还有一种更巧妙（也非常快）的解法。你其实可以在不用递归的情况下做到线性时间。怎么做？

    === "提示 6"

        这样想：你要挑 K 块木板，而木板有两种不同的类型。凡是“第一种取 10 块、第二种取 4 块”的选法，总和都相同。那你是不是只要把所有可能的选法遍历一遍就可以了？


??? note "查看解答"
    === "解答"

        #### 解法

        一种切入方式是：思考我们在搭建跳水板的过程中所做的选择。这会引导我们得到一个递归算法。

        ##### 递归解法

        对于递归解法，我们可以想象自己正在搭一块跳水板。我们做 K 次决策，每次决定下一块放哪种木板。放完 K 块木板后，我们就得到了一块完整的跳水板，可以把这个长度加进列表（前提是我们之前没见过这个长度）。

        我们可以顺着这个逻辑写出递归代码。注意，我们不需要记录木板的顺序。我们只需要知道当前长度和剩余的木板数量。

        ```java
        HashSet<Integer> allLengths(int k, int shorter, int longer) {
            HashSet<Integer> lengths = new HashSet<Integer>();
            getAllLengths(k, 0, shorter, longer, lengths);
            return lengths;
        }

        void getAllLengths(int k, int total, int shorter, int longer,
                                HashSet<Integer> lengths) {
            if (k == 0) {
                lengths.add(total);
                return;
            }
            getAllLengths(k - 1, total + shorter, shorter, longer, lengths);
            getAllLengths(k - 1, total + longer, shorter, longer, lengths);
        }
        ```

        我们把每个长度都加进了一个**哈希集合（hash set）**，这会自动阻止重复加入。这个算法需要 O(2^K) 的时间，因为每次递归调用都有两个分支，而递归深度为 K。

        ##### 记忆化解法

        正如许多递归算法（尤其是运行时间呈指数级的那些）一样，我们可以通过记忆化（动态规划的一种形式）来优化它。

        注意，有些递归调用本质上是等价的。举例来说，先选 1 号木板再选 2 号木板，等价于先选 2 号木板再选 1 号木板。

        因此，如果我们之前已经见过这个 (total, plank count) 数对，就终结这条递归路径。我们可以用一个键为 (total, plank count) 的 HashSet 来做这件事。

        > 很多候选人会在这里犯错。他们不是只在见过 (total, plank count) 时才停下，而是一旦见过 total 就停下。这是不对的。看到两块长度为 1 的木板，和看到一块长度为 2 的木板并不是一回事，因为剩余的木板数量不同。在记忆化问题里，一定要非常小心你选的键。

        这个做法的代码和前一个做法非常相似。

        ```java
        HashSet<Integer> allLengths(int k, int shorter, int longer) {
            HashSet<Integer> lengths = new HashSet<Integer>();
            HashSet<String> visited = new HashSet<String>();
            getAllLengths(k, 0, shorter, longer, lengths, visited);
            return lengths;
        }

        void getAllLengths(int k, int total, int shorter, int longer,
                                HashSet<Integer> lengths, HashSet<String> visited) {
            if (k == 0) {
                lengths.add(total);
                return;
            }
            String key = k + " " + total;
            if (visited.contains(key)) {
                return;
            }
            getAllLengths(k - 1, total + shorter, shorter, longer, lengths, visited);
            getAllLengths(k - 1, total + longer, shorter, longer, lengths, visited);
            visited.add(key);
        }
        ```

        为了简单起见，我们把键设成 total 和当前木板数量的字符串表示。有人可能会说，用一个数据结构来表示这个数对更好。这样做有好处，也有坏处。值得和你的面试官讨论这个权衡。

        这个算法的运行时间有点难算。

        一种理解运行时间的方式是：我们本质上是在填一张 SUMS × PLANK COUNTS 的表。可能的最大总和是 K * LONGER，可能的最大木板数量是 K。因此，运行时间不会比 O(K² * LONGER) 更差。

        当然，其中很多总和实际上永远达不到。我们一共能得到多少个不同的总和呢？注意，任何一条使用各类木板数量相同的路径，都会得到相同的总和。由于每种木板最多用 K 块，我们能造出的不同总和只有 K 个。因此，这张表实际上是 K×K 的，运行时间是 O(K²)。

        ##### 最优解法

        如果你重读上一段，可能会注意到一件有意思的事。我们能得到的不同总和只有 K 个。而找出所有可能的总和，不正是这道题的全部意义所在吗？

        我们其实不必遍历木板的所有排列方式。我们只需要遍历 K 块木板的所有不同集合（是集合，不是顺序！）。如果只有两种可选类型，那么挑选 K 块木板只有 K 种方式：{0 块 A 型，K 块 B 型}、{1 块 A 型，K-1 块 B 型}、{2 块 A 型，K-2 块 B 型}……用一个简单的 for 循环就能做到。对每个“序列”，我们只要算出总和。

        ```java
        HashSet<Integer> allLengths(int k, int shorter, int longer) {
            HashSet<Integer> lengths = new HashSet<Integer>();
            for (int nShorter = 0; nShorter <= k; nShorter++) {
                int nLonger = k - nShorter;
                int length = nShorter * shorter + nLonger * longer;
                lengths.add(length);
            }
            return lengths;
        }
        ```

        这里我们用 HashSet 是为了和前面的解法保持一致。其实这并非必需，因为我们不应该得到任何重复值。我们也可以改用 ArrayList。不过如果这么做，就要额外处理两种木板长度相同的边界情况。这种情况下，我们只需返回一个大小为 1 的 ArrayList。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1610-在世人数living-people/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.10 在世人数（Living People）</strong></a>
<a class="section-pager__link section-pager__next" href="../1612-xml-编码xml-encoding/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.12 XML 编码（XML Encoding）</strong></a>
</nav>
