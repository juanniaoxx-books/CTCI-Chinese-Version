---
title: "17.20 持续中位数（Continuous Median）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.20 持续中位数（Continuous Median） {#1720-持续中位数continuous-median}

<div class="chap-meta section-meta"><span>约 533 字</span><span>阅读约 1 分钟</span></div>

数字被随机生成并传给一个方法。写一个程序，在新值不断产生的同时找出并维护**中位数（median）**。

??? tip "提示（4 条）"
    === "提示 1"

        回想一下，**中位数（median）**指的是这样一个数：一半的数比它大，另一半的数比它小。

    === "提示 2"

        注意，你必须保存已经见过的所有元素。前 100 个元素中最小的那个也可能成为中位数。你不能把特别小或特别大的元素直接扔掉。

    === "提示 3"

        换一种方式来思考这道题：你能否同时维护元素中较小的一半和较大的一半？

    === "提示 4"

        如果用堆（heap）呢？或者用两个堆？


??? note "查看解答"
    === "解答"

        #### 解法

        一种解法是使用两个**优先堆（priority heap）**：一个最大堆存放小于中位数的值，一个最小堆存放大于中位数的值。这样就把元素大致分成了两半，中间的两个元素分别位于两个堆的堆顶。于是找中位数就变得非常简单。

        不过，我们说的“大致分成两半”是什么意思？“大致”指的是：如果值的个数是奇数，那么其中一个堆会多出一个元素。注意下面两条成立：

        - 如果 `maxHeap.size() > minHeap.size()`，那么 `maxHeap.top()` 就是中位数。
        - 如果 `maxHeap.size() == minHeap.size()`，那么 `maxHeap.top()` 与 `minHeap.top()` 的平均值就是中位数。

        按照我们重新平衡两个堆的方式，可以保证总是 `maxHeap` 多出一个元素。

        算法如下。当新值到来时，如果它小于或等于中位数，就放进 `maxHeap`；否则放进 `minHeap`。两个堆的大小可以相等，也可以让 `maxHeap` 多一个元素。这个约束很容易通过把一个元素从一个堆移到另一个堆来恢复。中位数可以在常数时间内取得，只需查看堆顶元素即可。更新需要 O(log(n)) 时间。

        ```java
        Comparator<Integer> maxHeapComparator, minHeapComparator;
        PriorityQueue<Integer> maxHeap, minHeap;

        void addNewNumber(int randomNumber) {
            /* 注意：addNewNumber 维护这样的条件：
             * maxHeap.size() >= minHeap.size() */
            if (maxHeap.size() == minHeap.size()) {
                if ((minHeap.peek() != null) &&
                    randomNumber > minHeap.peek()) {
                    maxHeap.offer(minHeap.poll());
                    minHeap.offer(randomNumber);
                } else {
                    maxHeap.offer(randomNumber);
                }
            } else {
                if(randomNumber < maxHeap.peek()) {
                    minHeap.offer(maxHeap.poll());
                    maxHeap.offer(randomNumber);
                }
                else {
                    minHeap.offer(randomNumber);
                }
            }
        }

        double getMedian() {
            /* maxHeap 的大小总是至少和 minHeap 一样。所以如果 maxHeap 为空，
             * minHeap 也一定为空。 */
            if (maxHeap.isEmpty()) {
                return 0;
            }
            if (maxHeap.size() == minHeap.size()) {
                return ((double)minHeap.peek()+(double)maxHeap.peek()) / 2;
            } else {
                /* 如果 maxHeap 与 minHeap 的大小不同，那么 maxHeap 必然多一个
                 * 元素。返回 maxHeap 的堆顶元素。*/
                return maxHeap.peek();
            }
        }
        ```

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1719-缺失的两个数missing-two/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.19 缺失的两个数（Missing Two）</strong></a>
<a class="section-pager__link section-pager__next" href="../1721-直方图的水量volume-of-histogram/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.21 直方图的水量（Volume of Histogram）</strong></a>
</nav>
