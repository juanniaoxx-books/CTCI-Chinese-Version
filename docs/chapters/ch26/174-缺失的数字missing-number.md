---
title: "17.4 缺失的数字（Missing Number）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.4 缺失的数字（Missing Number） {#174-缺失的数字missing-number}

<div class="chap-meta section-meta"><span>约 1412 字</span><span>阅读约 3 分钟</span><span>图 3</span><span>表 2</span></div>

数组 A 包含从 0 到 n 的所有整数，只少了一个数。在这个问题里，我们无法用一次操作取出 A 中的某个完整整数。A 的元素以二进制表示，我们唯一能用来访问它们的操作是“取出 A[i] 的第 j 位”，该操作耗时常数时间。写代码找出缺失的那个整数。你能做到 O(n) 时间吗？

??? tip "提示（3 条）"
    === "提示 1"

        要确定缺失的数的最低位需要多长时间？

    === "提示 2"

        要找出缺失的数的最低位，注意你事先就知道应该有多少个 0、多少个 1。例如，如果在最低位上你看到三个 0 和三个 1，那么缺失的数的这一位必定是 1。想一想：在任何由 0 和 1 组成的序列里，都会是 0，然后 1，然后 0，然后 1，依此类推。

    === "提示 3"

        一旦你确定最低有效位是 0（或 1），就可以排除所有最低有效位不为 0 的数。这道题与前面的部分有什么不同？


??? note "查看解答"
    === "解答"

        #### 解法

        你可能见过一道听起来非常相似的题：给定一个从 0 到 n 的数字列表，其中恰好删掉了一个数，找出缺失的那个数。这道题只要把列表中的数加起来，再与 0 到 n 的真实总和 n(n+1)/2 比较即可。差值就是缺失的数。

        我们也可以根据每个数的二进制表示算出它的值，再求和，从而解决这道题。

        这个解法的运行时间是 n * length(n)，其中 length 表示 n 的位数。注意 length(n) = log₂(n)。所以运行时间实际上是 O(n log(n))。还不够好！

        那么还能怎么入手呢？

        其实可以用类似的思路，只是更直接地利用各个位的值。

        设想一个由二进制数组成的列表（`-----` 表示被移除的那个值）：

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p544.jpg" alt="图（原书 PDF 第 544 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 544 页）：0 到 13 的二进制列表（按四位分组排列），其中 00011 的位置以 ----- 表示被移除的那个数</figcaption>
        </figure>

        ```text
        00000   00100   01000   01100
        00001   00101   01001   01101
        00010   00110   01010
        -----   00111   01011
        ```

        删掉上面那个数以后，**最低有效位（least significant bit）**上 1 和 0 的数量就失衡了，我们把这个最低有效位叫作 LSB₁。在由 0 到 n 组成的列表里，我们本该看到 0 的个数与 1 的个数相同（n 为奇数时），或者 0 比 1 多一个（n 为偶数时）。也就是说：

        ```text
        if n % 2 == 1 then count(0s) = count(1s)
        if n % 2 == 0 then count(0s) = 1 + count(1s)
        ```

        注意，这意味着 count(0s) 总是大于或等于 count(1s)。

        当我们从列表中移除值 v 时，只要看看列表里其余所有值的最低位，就能立刻知道 v 是偶数还是奇数。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p545.jpg" alt="图（原书 PDF 第 545 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 545 页）：按 n 的奇偶与 v 的奇偶分四种情况，列出移除的是 0 还是 1 之后 0 与 1 的计数关系</figcaption>
        </figure>

        | | n % 2 == 0<br>count(0s) = 1 + count(1s) | n % 2 == 1<br>count(0s) = count(1s) |
        |:---|:---|:---|
        | v % 2 == 0<br>LSB₁(v) = 0 | 移除的是 0。<br>count(0s) = count(1s) | 移除的是 0。<br>count(0s) < count(1s) |
        | v % 2 == 1<br>LSB₁(v) = 1 | 移除的是 1。<br>count(0s) > count(1s) | 移除的是 1。<br>count(0s) > count(1s) |

        所以，如果 count(0s) <= count(1s)，那么 v 是偶数；如果 count(0s) > count(1s)，那么 v 是奇数。

        现在我们可以把所有偶数去掉、只盯着奇数，或者把所有奇数去掉、只盯着偶数。

        好，可是怎么确定 v 的下一位呢？如果 v 还在我们这个（现在已经变小的）列表里，那么我们应该看到下面的情形（其中 count₂ 表示**次低有效位（second least significant bit）**上 0 或 1 的个数）：

        ```text
        count₂(0s) = count₂(1s)    OR    count₂(0s) = 1 + count₂(1s)
        ```

        和前面的例子一样，我们可以推断出 v 的次低有效位（LSB₂）的值。

        *图（原书 PDF 第 545 页）：按 count₂(0s) 的两种可能，列出移除 0 或 1 之后 count₂(0s) 与 count₂(1s) 的大小关系*

        | | count₂(0s) = 1 + count₂(1s) | count₂(0s) = count₂(1s) |
        |:---|:---|:---|
        | LSB₂(v) == 0 | 移除的是 0。<br>count₂(0s) = count₂(1s) | 移除的是 0。<br>count₂(0s) < count₂(1s) |
        | LSB₂(v) == 1 | 移除的是 1。<br>count₂(0s) > count₂(1s) | 移除的是 1。<br>count₂(0s) > count₂(1s) |

        于是我们又得到同样的结论：

        - 如果 count₂(0s) <= count₂(1s)，那么 LSB₂(v) = 0。
        - 如果 count₂(0s) > count₂(1s)，那么 LSB₂(v) = 1。

        我们可以对每一位重复这个过程。每一轮迭代中，我们数一数第 i 位上有多少个 0、多少个 1，以此判断 LSBᵢ(v) 是 0 还是 1。然后，把所有 LSBᵢ(x) != LSBᵢ(v) 的数丢掉。也就是说，如果 v 是偶数，就把奇数都丢掉，依此类推。

        这个过程结束时，v 的所有位就都算出来了。在每一次接续的迭代中，我们依次检查 n、n / 2、n / 4…… 个位。这样总的运行时间是 O(N)。

        如果这样更有助于理解，我们也可以把这个过程更直观地走一遍。第一轮迭代，我们从所有数开始：

        *图（原书 PDF 第 545 页）：第一轮迭代的起点，14 个二进制数原样排列*

        ```text
        00000   00100   01000   01100
        00001   00101   01001   01101
        00010   00110   01010
        -----   00111   01011
        ```

        因为 count₁(0s) > count₁(1s)，所以我们知道 LSB₁(v) = 1。现在，把所有满足 LSB₁(x) != LSB₁(v) 的数 x 都丢掉。

        *图（原书 PDF 第 545 页）：第一轮丢弃后的结果，凡 LSB₁(x) = 0 的数都已丢弃（× 表示已丢弃，下同）*

        ```text
        00000×  00100×  01000×  01100×
        00001   00101   01001   01101
        00010×  00110×  01010×
        -----   00111   01011
        ```

        现在 count₂(0s) > count₂(1s)，所以 LSB₂(v) = 1。把所有满足 LSB₂(x) != LSB₂(v) 的数 x 都丢掉。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p546.jpg" alt="图（原书 PDF 第 546 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 546 页）：第二轮丢弃后的结果，偶数与次低有效位为 0 的数都已丢弃，只剩 00111 与 01011</figcaption>
        </figure>

        ```text
        00000×  00100×  01000×  01100×
        00001×  00101×  01001×  01101×
        00010×  00110×  01010×
        -----   00111   01011
        ```

        这一次，count₃(0s) <= count₃(1s)，于是我们知道 LSB₃(v) = 0。现在把所有满足 LSB₃(x) != LSB₃(v) 的数 x 都丢掉。

        *图（原书 PDF 第 546 页）：第三轮丢弃后的结果，只剩 01011 一个数*

        ```text
        00000×  00100×  01000×  01100×
        00001×  00101×  01001×  01101×
        00010×  00110×  01010×
        -----   00111×  01011
        ```

        最后只剩下一个数。此时 count₄(0s) <= count₄(1s)，所以 LSB₄(v) = 0。

        当我们把所有满足 LSB₄(x) != 0 的数都丢掉后，列表就空了。一旦列表为空，就有 countᵢ(0s) <= countᵢ(1s)，于是 LSBᵢ(v) = 0。换句话说，一旦列表为空，v 剩下的位就都可以填 0 了。

        对上面的例子，这个过程会算出 v = 00011。

        下面的代码实现了这个算法。我们是在遍历过程中按位的值对数组做**划分（partition）**，从而实现“丢弃”这一步的。

        ```java
        int findMissing(ArrayList<BitInteger> array) {
            /* 从最低有效位开始，逐位向上处理 */
            return findMissing(array, 0);
        }

        int findMissing(ArrayList<BitInteger> input, int column) {
            if (column >= BitInteger.INTEGER_SIZE) { // 处理完毕！
                return 0;
            }
            ArrayList<BitInteger> oneBits = new ArrayList<BitInteger>(input.size()/2);
            ArrayList<BitInteger> zeroBits = new ArrayList<BitInteger>(input.size()/2);

            for (BitInteger t : input) {
                if (t.fetch(column) == 0) {
                    zeroBits.add(t);
                } else {
                    oneBits.add(t);
                }
            }
            if (zeroBits.size() <= oneBits.size()) {
                int v = findMissing(zeroBits, column + 1);
                return (v << 1) | 0;
            } else {
                int v = findMissing(oneBits, column + 1);
                return (v << 1) | 1;
            }
        }
        ```

        在第 24 行和第 27 行，我们递归地算出 v 其余的位。然后根据 countᵢ(0s) <= countᵢ(1s) 是否成立，把 0 或 1 填进去。

        !!! note "译注"
            原书此处说“第 24 行和第 27 行”，但按上面的代码清单，两处递归调用实际位于第 21 行和第 24 行（对应的 `return` 在第 22 行和第 25 行）。此处保留原书行号。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../173-随机集合random-set/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.3 随机集合（Random Set）</strong></a>
<a class="section-pager__link section-pager__next" href="../175-字母与数字letters-and-numbers/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.5 字母与数字（Letters and Numbers）</strong></a>
</nav>
