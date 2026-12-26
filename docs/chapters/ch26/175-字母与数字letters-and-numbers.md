---
title: "17.5 字母与数字（Letters and Numbers）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.5 字母与数字（Letters and Numbers） {#175-字母与数字letters-and-numbers}

<div class="chap-meta section-meta"><span>约 1353 字</span><span>阅读约 3 分钟</span><span>图 1</span></div>

给定一个由字母和数字组成的数组，找出字母与数字个数相等的最长**子数组（subarray）**。

??? tip "提示（5 条）"
    === "提示 1"

        具体是哪个字母、哪个数字其实无所谓。你可以把题目简化成：手上只有一个由 A 和 B 组成的数组。于是你要找的，就是 A 和 B 数量相等的最长**子数组（subarray）**。

    === "提示 2"

        从暴力解法入手。

    === "提示 3"

        如果你就从开头开始，一边走一边数目前见过的 A 的个数和 B 的个数，会怎样？（试着做一张表，把数组、以及到目前为止的 A 和 B 的个数都列出来。）

    === "提示 4"

        当上面这些表中 A 的数量与 B 的数量取值相等时，整个子数组（从下标 0 开始）中 A 和 B 的数量就相等。你可以怎样利用这张表，找出那些不从下标 0 开始的符合条件的子数组？

    === "提示 5"

        假设在这张表里，下标 i 处有 count(A, 0->i) = 3，count(B, 0->i) = 7。这意味着 B 比 A 多 4 个。如果你在后面找到另一个位置 j，使得差值（count(B, 0->j) - count(A, 0->j)）与它相同，那就说明存在一个 A 和 B 数量相等的子数组。


??? note "查看解答"
    === "解答"

        #### 解法

        在引言里，我们谈过造一个足够好、足够通用的示例有多重要。这完全正确。不过，弄清什么才是真正要紧的，同样重要。

        在这道题里，我们要的只是字母和数字个数相等。所有字母都被一视同仁，所有数字也被一视同仁。因此，我们可以用一个只含一种字母和一种数字的例子——或者干脆用 A 和 B、0 和 1，乃至 Thing1 和 Thing2。

        既然如此，我们从一个例子开始：

        ```text
        [A, B, A, A, A, B, B, B, A, B, A, A, B, B, A, A, A, A, A, A]
        ```

        我们要找的是满足 count(A, subarray) = count(B, subarray) 的最小子数组。

        !!! note "译注"
            原书这里写的是“smallest”（最小），但本题要求找最长子数组，本节下文也一直按“最长”处理；此处照原文译出。

        ##### 暴力解法

        先从最显而易见的解法开始。遍历所有子数组，数一数 A 和 B（或者说字母和数字）各有几个，找出其中个数相等且最长的那个。

        我们可以对它做一点小优化：从最长的子数组开始检查，一旦找到一个满足“个数相等”条件的，就直接返回。

        ```java
        /* 返回 0 和 1 个数相等的最长子数组。从最长的子数组开始逐个
         * 检查，一旦找到相等的就返回。
         */
        char[] findLongestSubarray(char[] array) {
            for (int len = array.length; len > 1; len--) {
                for (int i = 0; i <= array.length - len; i++) {
                    if (hasEqualLettersNumbers(array, i, i + len - 1)) {
                        return extractSubarray(array, i, i + len - 1);
                    }
                }
            }
            return null;
        }

        /* 检查子数组中字母和数字的个数是否相等。 */
        boolean hasEqualLettersNumbers(char[] array, int start, int end) {
            int counter = 0;
            for (int i = start; i <= end; i++) {
                if (Character.isLetter(array[i])) {
                    counter++;
                } else if (Character.isDigit(array[i])) {
                    counter--;
                }
            }
            return counter == 0;
        }

        /* 返回 array 中从 start 到 end（含两端）的子数组。 */
        char[] extractSubarray(char[] array, int start, int end) {
            char[] subarray = new char[end - start + 1];
            for (int i = start; i <= end; i++) {
                subarray[i - start] = array[i];
            }
            return subarray;
        }
        ```

        尽管我们做了那一处优化，这个算法仍然是 O(N²)，其中 N 是数组的长度。

        ##### 最优解

        我们要做的是找出一个子数组，其中字母的个数等于数字的个数。如果我们就从数组开头出发，一边走一边数字母和数字的个数，会怎样？

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p548.jpg" alt="图（原书 PDF 第 548 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 548 页）：从下标 0 开始逐元素累加，数组中第 i 个位置上方记着字母（a）与数字（1）各自的累计个数</figcaption>
        </figure>

        ```text
             a  a  a  a  1  1  a  1  1  a  a  1  a  a  1  a  a  a  a  a
        #a   1  2  3  4  4  4  5  5  5  6  7  7  8  9  9 10 11 12 13 14
        #1   0  0  0  0  1  2  2  3  4  4  4  5  5  5  6  6  6  6  6  6
        ```

        当然，只要某一位置上字母的个数等于数字的个数，我们就可以说从下标 0 到该下标的这一段是一个“相等”的子数组。

        但这样只能告诉我们从下标 0 开始的相等子数组。怎样才能找出所有相等的子数组呢？

        我们来画一画。假设我们在形如 a1aaa1 的数组后面插入一个相等的子数组（比如 a11a1a），计数会受到什么影响？

        *图（原书 PDF 第 548 页）：在 a1aaa1 之后插入 a11a1a，插入前后字母与数字的累计个数*

        ```text
               a  1  a  a  a  1 | a  1  1  a  1  a
        #a     1  1  2  3  4  4 | 5  5  5  6  6  7
        #1     0  1  1  1  1  2 | 2  3  4  4  5  5
        ```

        仔细看看插入子数组之前 (4, 2) 和末尾 (7, 5) 这两组数。你可能会注意到，虽然数值并不相同，但差值是一样的：4 - 2 = 7 - 5。这很合理。既然新增的字母和数字个数相同，差值就应该保持不变。

        > 可以看到，当差值相同时，这个子数组从最初那个匹配下标的后一位开始，一直延伸到最后一个匹配下标。这就解释了下面代码中的第 10 行。

        我们把前面的数组更新一下，加上差值。

        *图（原书 PDF 第 548 页）：在上一张表的基础上再加一行差值（字母累计数减去数字累计数）*

        ```text
             a  a  a  a  1  1  a  1  1  a  a  1  a  a  1  a  a  a  a  a
        #a   1  2  3  4  4  4  5  5  5  6  7  7  8  9  9 10 11 12 13 14
        #1   0  0  0  0  1  2  2  3  4  4  4  5  5  5  6  6  6  6  6  6
        −    1  2  3  4  3  2  3  2  1  2  3  2  3  4  3  4  5  6  7  8
        ```

        每当我们遇到相同的差值，就知道找到了一个相等的子数组。要找到最大的子数组，只需找出同一个差值出现得最远的那两个下标。为此，我们用一张**哈希表（hash table）**记录某个差值第一次出现的位置。此后每次再遇到相同的差值，就检查这个子数组（从该差值首次出现的下标到当前下标）是否比当前的最大值更大。如果是，就更新最大值。

        ```java
        char[] findLongestSubarray(char[] array) {
            /* 计算数字个数与字母个数之间的差值。 */
            int[] deltas = computeDeltaArray(array);

            /* 在 deltas 中找出值相同且跨度最大的一对。 */
            int[] match = findLongestMatch(deltas);

            /* 返回该子数组。注意它从该差值最初出现位置的后一位开始。 */
            return extract(array, match[0] + 1, match[1]);
        }
        /* 计算从数组开头到每个下标之间，字母数量与数字数量的差值。 */
        int[] computeDeltaArray(char[] array) {
            int[] deltas = new int[array.length];
            int delta = 0;
            for (int i = 0; i < array.length; i++) {
                if (Character.isLetter(array[i])) {
                    delta++;
                } else if (Character.isDigit(array[i])) {
                    delta--;
                }
                deltas[i] = delta;
            }
            return deltas;
        }

        /* 在 deltas 数组中找出下标之差最大的一对相同取值。 */
        int[] findLongestMatch(int[] deltas) {
            HashMap<Integer, Integer> map = new HashMap<Integer, Integer>();
            map.put(0, -1);
            int[] max = new int[2];
            for (int i = 0; i < deltas.length; i++) {
                if (!map.containsKey(deltas[i])) {
                    map.put(deltas[i], i);
                } else {
                    int match = map.get(deltas[i]);
                    int distance = i - match;
                    int longest = max[1] - max[0];
                    if (distance > longest) {
                        max[1] = i;
                        max[0] = match;
                    }
                }
            }
            return max;
        }

        char[] extract(char[] array, int start, int end) { /* 同前 */ }
        ```

        本解法的时间复杂度为 O(N)，其中 N 是数组的大小。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../174-缺失的数字missing-number/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.4 缺失的数字（Missing Number）</strong></a>
<a class="section-pager__link section-pager__next" href="../176-数-2-的个数count-of-2s/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.6 数 2 的个数（Count of 2s）</strong></a>
</nav>
