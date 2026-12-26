---
title: "16.16 子数组排序（Sub Sort）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.16 子数组排序（Sub Sort） {#1616-子数组排序sub-sort}

<div class="chap-meta section-meta"><span>约 1014 字</span><span>阅读约 2 分钟</span></div>

给定一个整数数组，写一个方法找出下标 m 和 n，使得只要把从 m 到 n 的元素排序，整个数组就有序了。要最小化 n - m（也就是说，找出最短的这样一段序列）。

**示例**

输入：1, 2, 4, 7, 10, 11, 7, 12, 6, 7, 16, 18, 19

输出：(3, 9)

??? tip "提示（6 条）"
    === "提示 1"

        如果能知道开头和结尾最长的有序序列，会不会有帮助？

    === "提示 2"

        我们可以把数组看成三个子数组：LEFT、MIDDLE、RIGHT。LEFT 和 RIGHT 都是有序的。MIDDLE 中的元素顺序任意。我们需要不断扩大 MIDDLE，直到对这部分元素排好序之后整个数组也就有序了。

    === "提示 3"

        考虑三个子数组（subarray）：LEFT、MIDDLE、RIGHT。只聚焦这一个问题：你能否对 MIDDLE 排序，使得整个数组变得有序？你会怎样检查这一点？

    === "提示 4"

        要想能对 MIDDLE 排序并使整个数组变得有序，你需要满足 MAX(LEFT) <= MIN(MIDDLE and RIGHT) 以及 MAX(LEFT and MIDDLE) <= MIN(RIGHT)。

    === "提示 5"

        你能不断扩展 MIDDLE，直到满足前面那个条件吗？

    === "提示 6"

        你应该能在 O(N) 时间内解决这个问题。


??? note "查看解答"
    === "解答"

        #### 解法

        开始之前，我们先确认一下答案长什么样。如果答案只是两个下标，那就意味着数组中间某一段会被排序，而数组的开头和结尾本来就是有序的。

        现在，我们通过一个例子来入手这道题。

        ```text
        1, 2, 4, 7, 10, 11, 8, 12, 5, 6, 16, 18, 19
        ```

        我们最初的想法可能是：找出开头最长的递增子序列，以及结尾最长的递增子序列。

        ```text
        left:   1, 2, 4, 7, 10, 11
        middle: 8, 12
        right:  5, 6, 16, 18, 19
        ```

        这些子序列很容易生成。我们只要从左端和右端出发，向内推进；一旦遇到顺序不对的元素，就找到了我们那条递增/递减子序列的终点。

        不过，要解决我们的问题，我们得能把数组中间部分排序，并且只做这一件事就让数组里所有元素都有序。具体来说，必须满足下面的条件：

        ```text
        /* 左侧所有元素都小于中间的所有元素 */
        min(middle) > end(left)

        /* 中间所有元素都小于右侧的所有元素 */
        max(middle) < start(right)
        ```

        或者换种说法，对所有元素都要满足：

        `left < middle < right`

        事实上，这个条件永远不可能满足。按定义，中间这一段就是那些顺序错乱的元素。也就是说，`left.end > middle.start` 和 `middle.end > right.start` 总是成立。因此，你无法通过排序中间部分让整个数组有序。

        但我们能做的是：不断缩小左右两边的子序列，直到前面那些条件得到满足。我们需要左边部分比中间和右边的所有元素都小，右边部分比左边和中间的所有元素都大。

        令 min 等于 min（中间和右侧），max 等于 max（中间和左侧）。注意，由于右侧和左侧本身已经有序，我们实际上只需要检查它们的起点或终点。

        在左侧，我们从子序列的末尾（值 11，位于下标 5）开始向左移动。min 的值等于 5。一旦找到某个元素 i 满足 `array[i] < min`，我们就知道可以把中间部分排序，让数组的这一段变得有序。

        接着，我们对右侧做类似的事。max 的值等于 12。于是我们从右侧子序列的起点（值 6）开始向右移动。我们把 12 依次与 6、7、16 比较。当走到 16 时，我们知道不可能有比 12 小的元素排在它后面（因为这是一条递增子序列）。因此，现在只要把中间部分排序，整个数组就有序了。

        下面的代码实现了这个算法。

        ```java
        void findUnsortedSequence(int[] array) {
            // 寻找左侧子序列
            int end_left = findEndOfLeftSubsequence(array);
            if (end_left >= array.length - 1) return; // 已经有序

            // 寻找右侧子序列
            int start_right = findStartOfRightSubsequence(array);

            // 求最小值和最大值
            int max_index = end_left; // 左侧的最大值
            int min_index = start_right; // 右侧的最小值
            for (int i = end_left + 1; i < start_right; i++) {
                if (array[i] < array[min_index]) min_index = i;
                if (array[i] > array[max_index]) max_index = i;
            }

            // 向左滑动，直到小于 array[min_index]
            int left_index = shrinkLeft(array, min_index, end_left);

            // 向右滑动，直到大于 array[max_index]
            int right_index = shrinkRight(array, max_index, start_right);

            System.out.println(left_index + " " + right_index);
        }

        int findEndOfLeftSubsequence(int[] array) {
            for (int i = 1; i < array.length; i++) {
                if (array[i] < array[i - 1]) return i - 1;
            }
            return array.length - 1;
        }

        int findStartOfRightSubsequence(int[] array) {
            for (int i = array.length - 2; i >= 0; i--) {
                if (array[i] > array[i + 1]) return i + 1;
            }
            return 0;
        }

        int shrinkLeft(int[] array, int min_index, int start) {
            int comp = array[min_index];
            for (int i = start - 1; i >= 0; i--) {
                if (array[i] <= comp) return i + 1;
            }
            return 0;
        }

        int shrinkRight(int[] array, int max_index, int start) {
            int comp = array[max_index];
            for (int i = start; i < array.length; i++) {
                if (array[i] >= comp) return i - 1;
            }
            return array.length - 1;
        }
        ```

        注意这个解法里对其他方法的使用。虽然我们完全可以把所有逻辑都塞进一个方法里，但那会让代码难理解、难维护、难测试得多。在面试写代码时，你应该优先考虑这些方面。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1615-猜色游戏master-mind/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.15 猜色游戏（Master Mind）</strong></a>
<a class="section-pager__link section-pager__next" href="../1617-连续子序列contiguous-sequence/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.17 连续子序列（Contiguous Sequence）</strong></a>
</nav>
