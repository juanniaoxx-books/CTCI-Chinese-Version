---
title: "17.16 按摩师（The Masseuse）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.16 按摩师（The Masseuse） {#1716-按摩师the-masseuse}

<div class="chap-meta section-meta"><span>约 2218 字</span><span>阅读约 5 分钟</span><span>图 3</span><span>表 2</span></div>

一位很受欢迎的按摩师接连收到一串预约请求，正在琢磨接哪些。两个预约之间她需要 15 分钟的休息，因此她不能接任何相邻的请求。给定一串首尾相接的预约请求（都是 15 分钟的倍数，互不重叠，且都不能挪动），找出她能接下的最优方案（总预约时长最大）。返回分钟数。

**示例**

输入：{30, 15, 60, 75, 45, 15, 15, 45}

输出：180 分钟（{30, 60, 45, 45}）。

??? tip "提示（11 条）"
    === "提示 1"

        这道题有递归解法和迭代解法，但从递归解法入手大概更容易。

    === "提示 2"

        递归解法：每个预约你都有两个选择（接受这个预约，或者拒绝这个预约）。作为暴力解法，你可以递归遍历所有可能性。不过要注意，如果你接受了第 i 个预约，递归算法就应该跳过第 i + 1 个预约。

    === "提示 3"

        递归解法：你可以用**记忆化（memoization）**优化这个思路。这个思路的运行时间是多少？

    === "提示 4"

        递归解法：你的记忆化解法的运行时间应该是 O(N)，空间 O(N)。

    === "提示 5"

        迭代解法：把递归解法拿来再研究一下。你能用迭代的方式实现类似的策略吗？

    === "提示 6"

        迭代解法：大概从数组末尾往前倒推最容易。

    === "提示 7"

        迭代解法：注意，你绝不会连续跳过三个预约。为什么要跳呢？你总可以接受中间那个预约。

    === "提示 8"

        迭代解法：如果你选了第 i 次预约，就绝不会再选第 i + 1 次预约，但你一定会选第 i + 2 次或第 i + 3 次预约。

    === "提示 9"

        迭代解法：举一个例子，然后倒推。你可以很容易地求出子数组 `{r_n}`、`{r_{n-1}, r_n}`、`{r_{n-2}, ..., r_n}` 的最优解。你怎样利用这些结果，快速求出 `{r_{n-3}, ..., r_n}` 的最优解？

    === "提示 10"

        迭代解法：如果你选了某次预约，就不能再选紧接其后的那次预约，但它之后的任何预约都可以选。因此，`optimal(r_i, ..., r_n) = max(r_i + optimal(r_{i+2}, ..., r_n), optimal(r_{i+1}, ..., r_n))`。你可以倒着推，用迭代的方式解出它。

    === "提示 11"

        迭代解法：如果你仔细想清楚自己究竟需要哪些数据，应该能在 O(n) 时间和 O(1) 额外空间内解出这道题。


??? note "查看解答"
    === "概述"

        我们先从一个例子入手，把它画出来，以便对这个问题有更直观的感受。每个数字表示该次预约的分钟数。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p585.jpg" alt="图（原书 PDF 第 585 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 585 页）：一排并排的方框，分别标出六次预约的时长 r0 = 75、r1 = 105、r2 = 120、r3 = 75、r4 = 90、r5 = 135</figcaption>
        </figure>

        | r0 | r1 | r2 | r3 | r4 | r5 |
        | --- | --- | --- | --- | --- | --- |
        | 75 | 105 | 120 | 75 | 90 | 135 |

        另一种做法是，把所有数值（包括休息时间）都除以 15 分钟，得到数组 `{5, 7, 8, 5, 6, 9}`。两者是等价的，只不过现在需要的是 1 分钟的休息。

        这个问题的最优预约集合总共 330 分钟，由 `{r0 = 75, r2 = 120, r5 = 135}` 构成。注意，我们是故意选了这个例子，它的最优预约序列并不是严格交替挑出来的。

        我们还应该意识到，先挑最长的那次预约（也就是“贪心”策略）并不一定最优。例如，对于 `{45, 60, 45, 15}` 这样的序列，最优集合里并不包含 60。

    === "解法一：递归"

        首先想到的可能就是递归解法。沿着预约列表往下走，我们本质上是在做一连串选择：这次预约用还是不用？如果用了预约 i，就必须跳过预约 i + 1，因为不能接紧挨着的两次预约。预约 i + 2 是可以考虑的（但不一定是最佳选择）。

        ```java
        int maxMinutes(int[] massages) {
            return maxMinutes(massages, 0);
        }

        int maxMinutes(int[] massages, int index) {
            if (index >= massages.length) { // 越界
                return 0;
            }

            /* 接受这次预约时的最优值。 */
            int bestWith = massages[index] + maxMinutes(massages, index + 2);

            /* 不接受这次预约时的最优值。 */
            int bestWithout = maxMinutes(massages, index + 1);

            /* 返回从 index 开始的这个子数组的最优值。 */
            return Math.max(bestWith, bestWithout);
        }
        ```

        这个解法的运行时间是 O(2^n)，因为每个元素上我们都要做两个选择，而这样的元素有 n 个（n 是预约的次数）。

        由于递归调用栈的存在，空间复杂度是 O(n)。

        我们也可以用长度为 5 的数组上的**递归调用树（recursive call tree）**来描绘它。每个节点里的数字表示某次 `maxMinutes` 调用中的索引值。比如可以看到，`maxMinutes(massages, 0)` 会调用 `maxMinutes(massages, 1)` 和 `maxMinutes(massages, 2)`。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p586.jpg" alt="图（原书 PDF 第 586 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 586 页）：递归调用树，根节点为 0，各层依次展开为 1、2；2、3、3、4；3、4、4、4；4</figcaption>
        </figure>

        ```text
        0
        ├── 1
        │   ├── 2
        │   │   ├── 3
        │   │   │   └── 4
        │   │   └── 4
        │   └── 3
        │       └── 4
        └── 2
            ├── 3
            │   └── 4
            └── 4
        ```

        和许多递归问题一样，我们应该评估一下能否对重复的子问题做记忆化。答案是：可以。

    === "解法二：递归 + 记忆化"

        我们会反复用相同的输入调用 `maxMinutes`。例如，在决定要不要接预约 0 时，我们会在索引 2 上调用它；在决定要不要接预约 1 时，又会在索引 2 上调用它。这样的结果就应该被记忆化。

        我们的记忆表不过是从索引到最大分钟数的映射，所以一个简单的数组就够了。

        ```java
        int maxMinutes(int[] massages) {
            int[] memo = new int[massages.length];
            return maxMinutes(massages, 0, memo);
        }

        int maxMinutes(int[] massages, int index, int[] memo) {
            if (index >= massages.length) {
                return 0;
            }

            if (memo[index] == 0) {
                int bestWith = massages[index] + maxMinutes(massages, index + 2, memo);
                int bestWithout = maxMinutes(massages, index + 1, memo);
                memo[index] = Math.max(bestWith, bestWithout);
            }

            return memo[index];
        }
        ```

        为了确定运行时间，我们像之前那样画出同一棵递归调用树，但把那些会立刻返回的调用涂灰。那些根本不会发生的调用则被整个删掉。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p587.jpg" alt="图（原书 PDF 第 587 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 587 页）：记忆化后的递归调用树，左侧一条白色的主干分支，右侧的兄弟节点涂灰（立即返回）</figcaption>
        </figure>

        如果画一棵更大的树，会看到类似的模式。整棵树看起来非常线性，只有一条向左下方延伸的分支。这给我们 O(n) 的运行时间和 O(n) 的空间。空间开销来自递归调用栈，以及记忆表。

    === "解法三：迭代"

        还能做得更好吗？时间复杂度肯定是没法再降了，因为每个预约都必须看一遍。不过，我们也许能改善空间复杂度。这就意味着不能用递归来解。

        我们再来看第一个例子。

        *图（原书 PDF 第 587 页）：一排并排的方框，标出示例数组的八次预约时长 r0 = 30 到 r7 = 45*

        | r0 | r1 | r2 | r3 | r4 | r5 | r6 | r7 |
        | --- | --- | --- | --- | --- | --- | --- | --- |
        | 30 | 15 | 60 | 75 | 45 | 15 | 15 | 45 |

        正如题目里说过的，我们不能接受相邻的预约。

        不过，我们还能观察到另一件事：我们永远不该跳过连续三次预约。也就是说，如果我们想接 r0 和 r3，可以跳过 r1 和 r2；但我们绝不会同时跳过 r1、r2 和 r3。那样做是次优的，因为我们总能把中间那个元素加进来，让集合变得更好。

        这意味着，如果我们接了 r0，那么可以肯定：r1 一定跳过，而 r2 或 r3 中一定有一个会被接。这大大减少了需要评估的选项，也为迭代解法打开了大门。

        让我们回想一下“递归 + 记忆化”的解法，试着把逻辑反过来；也就是说，试着用迭代的方式来做。

        一个有用的做法是从数组末尾开始，朝数组开头推进。每到一个位置，我们求出对应子数组的解。

        - best(7)：`{r7 = 45}` 的最优选择是什么？接 r7 可以拿到 45 分钟，所以 best(7) = 45。
        - best(6)：`{r6 = 15, ...}` 的最优选择是什么？还是 45 分钟，所以 best(6) = 45。
        - best(5)：`{r5 = 15, ...}` 的最优选择是什么？我们可以：

          - 接 r5 = 15，再与 best(7) = 45 合并；或者：
          - 取 best(6) = 45。

          第一种给出 60 分钟，best(5) = 60。
        - best(4)：`{r4 = 45, ...}` 的最优选择是什么？我们可以：

          - 接 r4 = 45，再与 best(6) = 45 合并；或者：
          - 取 best(5) = 60。

          第一种给出 90 分钟，best(4) = 90。
        - best(3)：`{r3 = 75, ...}` 的最优选择是什么？我们可以：

          - 接 r3 = 75，再与 best(5) = 60 合并；或者：
          - 取 best(4) = 90。

          第一种给出 135 分钟，best(3) = 135。
        - best(2)：`{r2 = 60, ...}` 的最优选择是什么？我们可以：

          - 接 r2 = 60，再与 best(4) = 90 合并；或者：
          - 取 best(3) = 135。

          第一种给出 150 分钟，best(2) = 150。
        - best(1)：`{r1 = 15, ...}` 的最优选择是什么？我们可以：

          - 接 r1 = 15，再与 best(3) = 135 合并；或者：
          - 取 best(2) = 150。

          两种方式都给出 150 分钟，best(1) = 150。
        - best(0)：`{r0 = 30, ...}` 的最优选择是什么？我们可以：

          - 接 r0 = 30，再与 best(2) = 150 合并；或者：
          - 取 best(1) = 150。

          第一种给出 180 分钟，best(0) = 180。

        因此，我们返回 180 分钟。

        下面的代码实现了这个算法。

        ```java
        int maxMinutes(int[] massages) {
            /* 在数组里多分配两个位置，这样第 7、8 行就不必做边界检查。 */
            int[] memo = new int[massages.length + 2];
            memo[massages.length] = 0;
            memo[massages.length + 1] = 0;
            for (int i = massages.length - 1; i >= 0; i--) {
                int bestWith = massages[i] + memo[i + 2];
                int bestWithout = memo[i + 1];
                memo[i] = Math.max(bestWith, bestWithout);
            }
            return memo[0];
        }
        ```

        这个解法的运行时间是 O(n)，空间复杂度同样是 O(n)。

        从某些角度看，写成迭代形式确实不错，但我们其实并没有真正“赢”得什么。递归解法的时空复杂度是一样的。

    === "解法四：时间与空间都最优的迭代解法"

        回顾上一个解法可以发现，记忆表里的值只会被短时间用到。一旦我们越过某个索引好几个元素，就再也不会用到那个索引了。

        事实上，在任意索引 i 处，我们只需要知道 i + 1 和 i + 2 的最优值。因此，我们可以去掉记忆表，只用两个整数。

        ```java
        int maxMinutes(int[] massages) {
            int oneAway = 0;
            int twoAway = 0;
            for (int i = massages.length - 1; i >= 0; i--) {
                int bestWith = massages[i] + twoAway;
                int bestWithout = oneAway;
                int current = Math.max(bestWith, bestWithout);
                twoAway = oneAway;
                oneAway = current;
            }
            return oneAway;
        }
        ```

        这就得到了可能达到的最优时间和空间：O(n) 时间、O(1) 空间。

        我们为什么要倒着走？在很多问题里，倒着遍历数组都是一种常用技巧。

        不过，只要愿意，我们也可以顺着走。这种写法对一些人更容易想，对另一些人则更难。在这个例子里，我们不再问“以 `a[i]` 开头的最优集合是什么？”，而是问“以 `a[i]` 结尾的最优集合是什么？”

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1715-最长单词longest-word/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.15 最长单词（Longest Word）</strong></a>
<a class="section-pager__link section-pager__next" href="../1717-多字符串查找multi-search/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.17 多字符串查找（Multi Search）</strong></a>
</nav>
