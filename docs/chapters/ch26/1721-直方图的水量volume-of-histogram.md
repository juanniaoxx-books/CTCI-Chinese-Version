---
title: "17.21 直方图的水量（Volume of Histogram）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.21 直方图的水量（Volume of Histogram） {#1721-直方图的水量volume-of-histogram}

<div class="chap-meta section-meta"><span>约 2323 字</span><span>阅读约 5 分钟</span><span>图 5</span><span>表 1</span></div>

想象一个直方图（柱状图）。设计一个算法，计算如果有人从顶部倒水，它能容纳多少体积的水。你可以假设每根直方图柱子宽度为 1。

**示例**（黑色柱子是直方图，灰色是水。）

输入：{0, 0, 4, 0, 0, 6, 0, 0, 3, 0, 5, 0, 1, 0, 0, 0}

<figure class="book-figure">
  <img class="zoomable" src="../../../images/ch26/fig-p200.jpg" alt="图（原书 PDF 第 200 页）" loading="lazy" decoding="async">
  <figcaption>图（原书 PDF 第 200 页）：17.21 直方图示意图，黑色柱为各位置高度、灰色为柱间蓄水，柱下标注 0 0 4 0 0 6 0 0 3 0 5 0 1 0 0 0</figcaption>
</figure>

*图：17.21 的直方图。黑色柱子为直方图本身，灰色部分为柱间能蓄住的水。*

输出：26

??? tip "提示（9 条）"
    === "提示 1"

        **直方图（histogram）**中最高的那根柱子起什么作用？

    === "提示 2"

        想象最高的那根柱子，然后是它左边次高的柱子和右边次高的柱子。水会填满它们之间的区域。你能算出这块面积吗？剩下的部分你打算怎么办？

    === "提示 3"

        你可以只通过遍历直方图、把中间那些柱子减掉，就算出全局最高柱与左边最高柱之间的面积。右边也可以同样处理。图剩下的部分你打算怎么处理？

    === "提示 4"

        你可以把这一步不断重复来处理图剩下的部分：找出最高的柱子和次高的柱子，把它们之间的柱子减掉。

    === "提示 5"

        你能怎样把“找出每一侧下一个最高的柱子”这个过程做得更快？

    === "提示 6"

        你能做预处理（precomputation），算出每一侧下一个最高的柱子吗？

    === "提示 7"

        作为另一种解法，从每根柱子自身的角度来考虑。每根柱子上方都会有水。那么每根柱子上方究竟有多少水呢？

    === "提示 8"

        每根柱子上方的水量，等于它左边最高柱子和右边最高柱子二者中较矮的那个的高度。也就是说，water_on_top[i] = min(tallest_bar(0->i), tallest_bar(i, n))。

    === "提示 9"

        你应该能在 O(N) 时间和 O(N) 空间内解决这个问题。


??? note "查看解答"
    === "概述"

        这是一道难题，所以我们先构造一个好的例子来帮助我们解题。

        *图（原书 PDF 第 607 页）：讲解用的直方图示例，柱子高度依次为 0,0,4,0,0,6,0,0,3,0,8,0,2,0,5,2,0,3,0,0*

        我们应该研究这个例子，看看能从中得到什么启发。究竟是什么决定了那些灰色区域的大小？

    === "解法一"

        我们来看最高的那根柱子，它的高度是 8。这根柱子起什么作用？它因为最高而扮演了重要的角色，但其实即使这根柱子的高度换成 100 也无所谓——那并不会影响水的体积。

        最高的柱子在其左右两侧形成了挡水的屏障。但水的体积实际上是由左右两侧次高的柱子决定的。

        - **最高柱子左侧紧邻的水**：左侧次高的柱子高度为 6。我们可以用水把两者之间的区域填满，但必须减去最高柱与次高柱之间每根柱子的高度。于是紧邻左侧的体积为：(6-0) + (6-0) + (6-3) + (6-0) = 21。
        - **最高柱子右侧紧邻的水**：右侧次高的柱子高度为 5。现在我们就可以计算体积了：(5-0) + (5-2) + (5-0) = 13。

        这仅仅告诉了我们一部分体积。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p608.jpg" alt="图（原书 PDF 第 608 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 608 页）：同样的直方图，标出需要继续递归处理的左右两个子图</figcaption>
        </figure>

        剩下的怎么办？

        我们实际上有两个**子图（subgraph）**，一个在左边，一个在右边。要计算那里的体积，我们重复一个非常相似的过程。

        1. 找到最大值。（其实这个值是现成的：左子图中最高的柱子是它的右边界（6），右子图中最高的柱子是它的左边界（5）。）
        2. 在每个子图中找到第二高的柱子。左子图中是 4，右子图中是 3。
        3. 计算最高柱与次高柱之间的体积。
        4. 对图的边缘递归。

        下面的代码实现了这个算法。

        ```java
        int computeHistogramVolume(int[] histogram) {
            int start = 0;
            int end = histogram.length - 1;

            int max = findIndexOfMax(histogram, start, end);
            int leftVolume = subgraphVolume(histogram, start, max, true);
            int rightVolume = subgraphVolume(histogram, max, end, false);

            return leftVolume + rightVolume;
        }

        /* 计算直方图某个子图的体积。最大值位于 start 或 end 处
         * （取决于 isLeft）。先找第二高的柱子，再计算最高柱与
         * 次高柱之间的体积，然后计算子图的体积。 */
        int subgraphVolume(int[] histogram, int start, int end, boolean isLeft) {
            if (start >= end) return 0;
            int sum = 0;
            if (isLeft) {
                int max = findIndexOfMax(histogram, start, end - 1);
                sum += borderedVolume(histogram, max, end);
                sum += subgraphVolume(histogram, start, max, isLeft);
            } else {
                int max = findIndexOfMax(histogram, start + 1, end);
                sum += borderedVolume(histogram, start, max);
                sum += subgraphVolume(histogram, max, end, isLeft);
            }

            return sum;
        }
        /* 找到 start 与 end 之间最高的柱子。 */
        int findIndexOfMax(int[] histogram, int start, int end) {
            int indexOfMax = start;
            for (int i = start + 1; i <= end; i++) {
                if (histogram[i] > histogram[indexOfMax]) {
                    indexOfMax = i;
                }
            }
            return indexOfMax;
        }

        /* 计算 start 与 end 之间的体积。假定最高的柱子位于 start，
         * 次高的柱子位于 end。 */
        int borderedVolume(int[] histogram, int start, int end) {
            if (start >= end) return 0;

            int min = Math.min(histogram[start], histogram[end]);
            int sum = 0;
            for (int i = start + 1; i < end; i++) {
                sum += min - histogram[i];
            }
            return sum;
        }
        ```

        这个算法在最坏情况下需要 O(N²) 时间，其中 N 是直方图中柱子的数量。这是因为我们必须反复扫描直方图来找出最大高度。

    === "解法二（优化）"

        要优化前面的算法，我们先想想前一个算法低效的根本原因。根源在于没完没了地调用 `findIndexOfMax`。这说明它应该成为我们优化的重点。

        有一点值得注意：我们传给 `findIndexOfMax` 的并不是任意的区间。它实际上总是在求从某个点到某一端（右端或左端）的最大值。那么，有没有更快的办法，能知道从给定点到左右两端各自的最大高度是多少呢？

        有的。我们可以在 O(N) 时间内预先算出这些信息。对直方图做两次扫描（一次从右往左，一次从左往右），就能建立一张表，告诉我们从任意索引 i 出发，右侧最大值所在的索引和左侧最大值所在的索引。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p609.jpg" alt="图（原书 PDF 第 609 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 609 页）：高度依次为 3,1,4,0,0,6,0,3,0,2 的直方图，下方附左右最大值索引表</figcaption>
        </figure>

        | 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | 高度 | 3 | 1 | 4 | 0 | 0 | 6 | 0 | 3 | 0 | 2 |
        | 左侧最大值索引 | 0 | 0 | 2 | 2 | 2 | 5 | 5 | 5 | 5 | 5 |
        | 右侧最大值索引 | 5 | 5 | 5 | 5 | 5 | 5 | 7 | 7 | 9 | 9 |

        其余部分的算法推进方式基本相同。

        我们选择用一个 HistogramData 对象来存放这些额外信息，不过我们也可以用一个二维数组。

        ```java
        int computeHistogramVolume(int[] histogram) {
            int start = 0;
            int end = histogram.length - 1;

            HistogramData[] data = createHistogramData(histogram);

            int max = data[0].getRightMaxIndex(); // 取得全局最大值
            int leftVolume = subgraphVolume(data, start, max, true);
            int rightVolume = subgraphVolume(data, max, end, false);

            return leftVolume + rightVolume;
        }

        HistogramData[] createHistogramData(int[] histo) {
            HistogramData[] histogram = new HistogramData[histo.length];
            for (int i = 0; i < histo.length; i++) {
                histogram[i] = new HistogramData(histo[i]);
            }

            /* 设置左侧最大值的下标。*/
            int maxIndex = 0;
            for (int i = 0; i < histo.length; i++) {
                if (histo[maxIndex] < histo[i]) {
                    maxIndex = i;
                }
                histogram[i].setLeftMaxIndex(maxIndex);
            }

            /* 设置右侧最大值的下标。*/
            maxIndex = histogram.length - 1;
            for (int i = histogram.length - 1; i >= 0; i--) {
                if (histo[maxIndex] < histo[i]) {
                    maxIndex = i;
                }
                histogram[i].setRightMaxIndex(maxIndex);
            }

            return histogram;
        }

        /* 计算直方图某个子图的体积。最高的柱子位于 start 或 end 一端（取决于
         * isLeft）。先找出第二高的柱子，计算最高柱与第二高柱之间的体积，
         * 再递归计算子图的体积。*/
        int subgraphVolume(HistogramData[] histogram, int start, int end,
                           boolean isLeft) {
            if (start >= end) return 0;
            int sum = 0;
            if (isLeft) {
                int max = histogram[end - 1].getLeftMaxIndex();
                sum += borderedVolume(histogram, max, end);
                sum += subgraphVolume(histogram, start, max, isLeft);
            } else {
                int max = histogram[start + 1].getRightMaxIndex();
                sum += borderedVolume(histogram, start, max);
                sum += subgraphVolume(histogram, max, end, isLeft);
            }

            return sum;
        }

        /* 计算 start 与 end 之间的体积。假定最高的柱子在 start 处、
         * 第二高的柱子在 end 处。*/
        int borderedVolume(HistogramData[] data, int start, int end) {
            if (start >= end) return 0;

            int min = Math.min(data[start].getHeight(), data[end].getHeight());
            int sum = 0;
            for (int i = start + 1; i < end; i++) {
                sum += min - data[i].getHeight();
            }
            return sum;
        }

        public class HistogramData {
            private int height;
            private int leftMaxIndex = -1;
            private int rightMaxIndex = -1;

            public HistogramData(int v) { height = v; }
            public int getHeight() { return height; }
            public int getLeftMaxIndex() { return leftMaxIndex; }
            public void setLeftMaxIndex(int idx) { leftMaxIndex = idx; };
            public int getRightMaxIndex() { return rightMaxIndex; }
            public void setRightMaxIndex(int idx) { rightMaxIndex = idx; };
        }
        ```

        这个算法需要 O(N) 时间。因为我们必须查看每一根柱子，所以不可能比这更快了。

    === "解法三（优化并简化）"

        虽然我们无法在大 O 意义上让这个解法更快，却可以让它简单得多、简单得多。带着我们刚刚学到的关于潜在算法的这些认识，再来看一个例子。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p611.jpg" alt="图（原书 PDF 第 611 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 611 页）：直方图柱状示意图，各柱高度依次为 0 0 4 0 0 6 0 0 3 0 8 0 2 0 5 2 0 3 0 0，灰色阴影表示积水的体积</figcaption>
        </figure>

        正如我们已经看到的，某个区域能蓄多少水，取决于它左边和右边最高的柱子（具体来说，取决于“左边最高的柱子”和“右边最高的柱子”中较矮的那一根）。例如，水会填满高度为 6 的柱子和高度为 8 的柱子之间的区域，一直填到高度 6。因此，决定**水位（water level）**高低的是第二高的那根柱子。总水量就是每根直方图柱子上方水量的总和。我们能不能高效地算出每根柱子上方有多少水呢？

        能。在解法二中，我们已经能够预先算出每个下标左侧和右侧最高柱子的高度。这两个值中的较小者，就指示了该柱子处的“水位”。水位与这根柱子高度之差，就是这根柱子上方的水量。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p612.jpg" alt="图（原书 PDF 第 612 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 612 页）：同一组柱子上方叠加了 HEIGHT、LEFT MAX、RIGHT MAX、MIN、DELTA 五行数值</figcaption>
        </figure>

        ```text
        HEIGHT:    0 0 4 0 0 6 0 0 3 0 8 0 2 0 5 2 0 3 0 0
        LEFT MAX:  0 0 4 4 4 6 6 6 6 6 8 8 8 8 8 8 8 8 8 8
        RIGHT MAX: 8 8 8 8 8 8 8 8 8 8 8 5 5 5 5 3 3 3 0 0
        MIN:       0 0 4 4 4 6 6 6 6 6 8 5 5 5 5 3 3 3 0 0
        DELTA:     0 0 0 4 4 0 6 6 3 6 0 5 3 5 0 1 3 0 0 0
        ```

        现在，我们的算法只需要几个简单的步骤：

        1. 从左到右扫描，记录你见过的最大高度，并设置左侧最大值。
        2. 从右到左扫描，记录你见过的最大高度，并设置右侧最大值。
        3. 扫过整个直方图，对每个下标计算左侧最大值与右侧最大值中的较小者。
        4. 扫过整个直方图，计算每个较小者与柱子之间的差值。把这些差值累加。

        在实际实现中，我们不必保留那么多数据。第 2、3、4 步可以合并成同一趟扫描。先用一趟扫描算出左侧最大值，然后反向再扫一遍，边走边记录右侧最大值。在每个元素处，计算左侧最大值与右侧最大值中的较小者，再计算这个“最大值中的较小者”与柱子高度之间的差值。把这个差值累加到总和中。

        ```java
        /* 遍历每根柱子，计算其上方水的体积。
         * 某根柱子上方的水量 =
         *    height - min(左侧最高的柱子, 右侧最高的柱子)
         *    [以上表达式取正值时]
         * 第一趟扫描计算左侧最大值，然后再扫一遍，计算右侧最大值、
         * 柱子高度的较小者以及差值。*/
        int computeHistogramVolume(int[] histo) {
            /* 取得左侧最大值 */
            int[] leftMaxes = new int[histo.length];
            int leftMax = histo[0];
            for (int i = 0; i < histo.length; i++) {
                leftMax = Math.max(leftMax, histo[i]);
                leftMaxes[i] = leftMax;
            }

            int sum = 0;

            /* 取得右侧最大值 */
            int rightMax = histo[histo.length - 1];
            for (int i = histo.length - 1; i >= 0; i--) {
                rightMax = Math.max(rightMax, histo[i]);
                int secondTallest = Math.min(rightMax, leftMaxes[i]);

                /* 如果左右两侧都有更高的柱子，那么这根柱子上方就有水。
                 * 计算水量并累加到 sum。*/
                if (secondTallest > histo[i]) {
                    sum += secondTallest - histo[i];
                }
            }

            return sum;
        }
        ```

        是的，这真的就是全部代码！它仍然是 O(N) 时间，但读起来、写起来都简单多了。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1720-持续中位数continuous-median/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.20 持续中位数（Continuous Median）</strong></a>
<a class="section-pager__link section-pager__next" href="../1722-单词转换word-transformer/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.22 单词转换（Word Transformer）</strong></a>
</nav>
