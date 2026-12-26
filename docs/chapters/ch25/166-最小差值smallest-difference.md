---
title: "16.6 最小差值（Smallest Difference）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.6 最小差值（Smallest Difference） {#166-最小差值smallest-difference}

<div class="chap-meta section-meta"><span>约 593 字</span><span>阅读约 1 分钟</span></div>

给定两个整数数组，计算差值最小（非负）的一对值（每个数组各取一个值）。返回这个差值。

**示例**

输入：{1, 3, 15, 11, 2}、{23, 127, 235, 19, 8}

输出：3。也就是数对 (11, 8)。

??? tip "提示（3 条）"
    === "提示 1"

        如果把数组排好序呢？

    === "提示 2"

        想一想你会怎样合并两个有序数组。

    === "提示 3"

        设想你已经把两个数组排好序，并在它们上面各走一遍。如果第一个数组的指针指向 3，第二个数组的指针指向 9，那么移动第二个指针会对这一对值的差值产生什么影响？


??? note "查看解答"
    === "解答"

        #### 解法

        我们先从暴力解法开始。

        **暴力解法**

        最朴素的暴力做法就是遍历所有数对，算出差值，再把它与当前的最小差值作比较。

        ```java
        int findSmallestDifference(int[] array1, int[] array2) {
            if (array1.length == 0 || array2.length == 0) return -1;

            int min = Integer.MAX_VALUE;
            for (int i = 0; i < array1.length; i++) {
                for (int j = 0; j < array2.length; j++) {
                    if (Math.abs(array1[i] - array2[j]) < min) {
                        min = Math.abs(array1[i] - array2[j]);
                    }
                }
            }
            return min;
        }
        ```

        从这里还可以做一个小小的优化：一旦找到差值为零的数对就立刻返回，因为零已经是最小的可能差值了。不过，取决于具体的输入，这样做实际上可能更慢。

        只有当存在差值为零的数对、而且它出现在数对列表靠前的位置时，这样才会更快。但为了加上这个优化，我们每次都要多执行一行代码。这里存在**权衡（trade-off）**：对某些输入更快，对另一些输入反而更慢。考虑到它会让代码更难读，最好还是别加。

        不管加不加这个“优化”，算法的运行时间都是 O(AB)。

        **最优解法**

        更优的做法是先对数组排序。数组有序之后，我们只要遍历一遍，就能找出最小差值。

        考虑下面两个数组：

        ```text
        A: {1, 2, 11, 15}
        B: {4, 12, 19, 23, 127, 235}
        ```

        试试下面这个做法：

        1. 假设指针 `a` 指向 A 的开头，指针 `b` 指向 B 的开头。此时 `a` 与 `b` 的差值是 3，把它记为 `min`。
        2. 怎样才能（有可能）让这个差值更小？`b` 指向的值比 `a` 大，所以移动 `b` 只会让差值更大。因此我们要移动 `a`。
        3. 现在 `a` 指向 2，`b`（仍然）指向 4。差值是 2，所以应该更新 `min`。`a` 更小，移动 `a`。
        4. 现在 `a` 指向 11，`b` 指向 4。移动 `b`。
        5. 现在 `a` 指向 11，`b` 指向 12。把 `min` 更新为 1。移动 `b`。

        依此类推。

        ```java
        int findSmallestDifference(int[] array1, int[] array2) {
            Arrays.sort(array1);
            Arrays.sort(array2);
            int a = 0;
            int b = 0;
            int difference = Integer.MAX_VALUE;
            while (a < array1.length && b < array2.length) {
                if (Math.abs(array1[a] - array2[b]) < difference) {
                    difference = Math.abs(array1[a] - array2[b]);
                }

                /* 移动较小的那个值。*/
                if (array1[a] < array2[b]) {
                    a++;
                } else {
                    b++;
                }
            }
            return difference;
        }
        ```

        这个算法排序要花 O(A log A + B log B) 的时间，找最小差值要花 O(A + B) 的时间。因此，整体的运行时间是 O(A log A + B log B)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../165-阶乘末尾零factorial-zeros/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.5 阶乘末尾零（Factorial Zeros）</strong></a>
<a class="section-pager__link section-pager__next" href="../167-两数最大值number-max/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.7 两数最大值（Number Max）</strong></a>
</nav>
