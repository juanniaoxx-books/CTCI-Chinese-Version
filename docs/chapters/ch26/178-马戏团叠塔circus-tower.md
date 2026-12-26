---
title: "17.8 马戏团叠塔（Circus Tower）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.8 马戏团叠塔（Circus Tower） {#178-马戏团叠塔circus-tower}

<div class="chap-meta section-meta"><span>约 998 字</span><span>阅读约 2 分钟</span></div>

马戏团正在设计一个叠罗汉的塔形节目，由人站在别人的肩膀上组成。出于实用和美观的考虑，每个人都必须比他或她下面的人更矮、更轻。给定马戏团中每个人的身高和体重，写一个方法算出这样的塔里最多能站多少人。

**示例**

输入（身高, 体重）：(65, 100) (70, 150) (56, 90) (75, 190) (60, 95) (68, 110)

输出：最长的塔长度为 6，从上到下依次为：

(56, 90) (60, 95) (65, 100) (68, 110) (70, 150) (75, 190)

??? tip "提示（5 条）"
    === "提示 1"

        这道题要我们找出能构造出的最长的“数对序列”，使得每一对的两侧都在不断增大。如果只需要其中一侧递增呢？

    === "提示 2"

        如果只需要其中一侧递增，你只要把那一侧的所有值排序即可。你的最长序列实际上就会是所有数对（重复的除外，因为最长序列必须严格递增）。这对原问题有什么启发？

    === "提示 3"

        如果你按身高给这些值排序，那么这就告诉你最终数对的顺序。最长序列必定符合这个相对顺序（但不一定包含所有数对）。接下来你只需要在保持各项相对顺序不变的前提下，按体重找出**最长递增子序列（longest increasing subsequence）**。这本质上和“给定一个整数数组，找出你能构造出的最长序列（不重新排列这些项）”是同一个问题。

    === "提示 4"

        试一试把所有可能性都穷举出来的递归做法。

    === "提示 5"

        换个角度来想这个问题：如果你已经知道以 A[0] 到 A[n-1] 每个元素结尾的最长序列，你能用它求出以元素 A[n-1] 结尾的最长序列吗？


??? note "查看解答"
    === "概述"

        把这道题里所有的“花架子”都去掉之后，可以看出它实际上是下面这个问题。

        *我们有一个由数对组成的列表。请找出最长的序列，使得其中每一项的第一个数和第二个数都按非递减顺序排列。*

        我们最先想到的做法之一，是按某个属性对元素排序。这确实有用，但还不足以解决问题。

        按身高排序之后，我们就有了元素必须遵循的相对顺序。但我们仍然需要找出体重的最长递增子序列。

    === "解法一：递归"

        一种思路是把所有可能性都试一遍。按身高排序之后，我们遍历数组。对每个元素，我们分成两种选择：把这个元素加入子序列（如果合法），或者不加。

        ```java
        ArrayList<HtWt> longestIncreasingSeq(ArrayList<HtWt> items) {
            Collections.sort(items);
            return bestSeqAtIndex(items, new ArrayList<HtWt>(), 0);
        }

        ArrayList<HtWt> bestSeqAtIndex(ArrayList<HtWt> array, ArrayList<HtWt> sequence,
                                       int index) {
            if (index >= array.size()) return sequence;
            HtWt value = array.get(index);

            ArrayList<HtWt> bestWith = null;
            if (canAppend(sequence, value)) {
                ArrayList<HtWt> sequenceWith = (ArrayList<HtWt>) sequence.clone();
                sequenceWith.add(value);
                bestWith = bestSeqAtIndex(array, sequenceWith, index + 1);
            }

            ArrayList<HtWt> bestWithout = bestSeqAtIndex(array, sequence, index + 1);

            if (bestWith == null || bestWithout.size() > bestWith.size()) {
                return bestWithout;
            } else {
                return bestWith;
            }
        }

        boolean canAppend(ArrayList<HtWt> solution, HtWt value) {
            if (solution == null) return false;
            if (solution.size() == 0) return true;

            HtWt last = solution.get(solution.size() - 1);
            return last.isBefore(value);
        }

        ArrayList<HtWt> max(ArrayList<HtWt> seq1, ArrayList<HtWt> seq2) {
            if (seq1 == null) {
                return seq2;
            } else if (seq2 == null) {
                return seq1;
            }
            return seq1.size() > seq2.size() ? seq1 : seq2;
        }

        public class HtWt implements Comparable<HtWt> {
            private int height;
            private int weight;
            public HtWt(int h, int w) { height = h; weight = w; }

            public int compareTo(HtWt second) {
                if (this.height != second.height) {
                    return ((Integer)this.height).compareTo(second.height);
                } else {
                    return ((Integer)this.weight).compareTo(second.weight);
                }
            }

            /* 若 “this” 应排在 “other” 之前，则返回 true。注意，this.isBefore(other) 与
             * other.isBefore(this) 有可能同时为 false。这与 compareTo 方法不同：按
             * compareTo，若 a < b，则 b > a。*/
            public boolean isBefore(HtWt other) {
                if (height < other.height && weight < other.weight) {
                    return true;
                } else {
                    return false;
                }
            }
        }
        ```

        这个算法需要 O(2ⁿ) 时间。我们可以用记忆化（memoization）来优化它（也就是把最好的那些序列缓存起来）。

        不过，还有一个更简洁的做法。

    === "解法二：迭代"

        假设我们已经知道分别以 A[0] 到 A[3] 每个元素结尾的最长子序列。能不能用它求出以 A[4] 结尾的最长子序列呢？

        ```text
        数组：13, 14, 10, 11, 12
        最长（以 A[0] 结尾）：13
        最长（以 A[1] 结尾）：13, 14
        最长（以 A[2] 结尾）：10
        最长（以 A[3] 结尾）：10, 11
        最长（以 A[4] 结尾）：10, 11, 12
        ```

        当然可以。只要把 A[4] 追加到“它能追加进去的最长子序列”后面即可。

        现在实现起来就相当直接了。

        ```java
        ArrayList<HtWt> longestIncreasingSeq(ArrayList<HtWt> array) {
            Collections.sort(array);

            ArrayList<ArrayList<HtWt>> solutions = new ArrayList<ArrayList<HtWt>>();
            ArrayList<HtWt> bestSequence = null;

            /* 找出以每个元素结尾的最长子序列。同时一路记录全局最长的子序列。*/
            for (int i = 0; i < array.size(); i++) {
                ArrayList<HtWt> longestAtIndex = bestSeqAtIndex(array, solutions, i);
                solutions.add(i, longestAtIndex);
                bestSequence = max(bestSequence, longestAtIndex);
            }

            return bestSequence;
        }

        /* 找出以该元素结尾的最长子序列。*/
        ArrayList<HtWt> bestSeqAtIndex(ArrayList<HtWt> array,
                ArrayList<ArrayList<HtWt>> solutions, int index) {
            HtWt value = array.get(index);

            ArrayList<HtWt> bestSequence = new ArrayList<HtWt>();

            /* 找出可以把当前元素追加到其后的最长子序列。*/
            for (int i = 0; i < index; i++) {
                ArrayList<HtWt> solution = solutions.get(i);
                if (canAppend(solution, value)) {
                    bestSequence = max(solution, bestSequence);
                }
            }

            /* 追加元素。*/
            ArrayList<HtWt> best = (ArrayList<HtWt>) bestSequence.clone();
            best.add(value);

            return best;
        }
        ```

        这个算法的运行时间是 O(n²)。确实存在 O(n log(n)) 的算法，但它要复杂得多，你在面试中几乎不可能自己推导出来——即使有些帮助也很难。不过，如果你有兴趣研究这个解法，上网快速搜一下就能找到不少讲解。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../177-婴儿名字baby-names/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.7 婴儿名字（Baby Names）</strong></a>
<a class="section-pager__link section-pager__next" href="../179-第-k-个倍数kth-multiple/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.9 第 k 个倍数（Kth Multiple）</strong></a>
</nav>
