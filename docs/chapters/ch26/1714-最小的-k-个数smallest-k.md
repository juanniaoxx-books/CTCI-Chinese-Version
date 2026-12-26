---
title: "17.14 最小的 K 个数（Smallest K）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.14 最小的 K 个数（Smallest K） {#1714-最小的-k-个数smallest-k}

<div class="chap-meta section-meta"><span>约 1692 字</span><span>阅读约 4 分钟</span></div>

设计一个算法，找出数组中最小的 K 个数。

??? tip "提示（8 条）"
    === "提示 1"

        这道题其实有若干种思路，先把它们都头脑风暴一遍。从朴素解法起步也没关系。

    === "提示 2"

        考虑用某种方式重新组织数据，或者使用额外的数据结构。

    === "提示 3"

        你能给这些数排序吗？

    === "提示 4"

        用一个堆或某种树，怎么样？

    === "提示 5"

        如果你随便挑一个元素，要花多长时间才能确定这个元素的排名（即有多少个元素比它大或比它小）？

    === "提示 6"

        如果你随便挑一个元素，平均而言，你选中的元素会落在第 50 百分位附近（一半元素比它大，一半元素比它小）。如果你反复这样做呢？

    === "提示 7"

        把上一条提示再想想，尤其是在快速排序的语境下。

    === "提示 8"

        如果在你选出一个元素之后，把元素交换来交换去（就像快速排序（quicksort）中那样），使得比它小的元素都排在它前面、比它大的元素都排在它后面，会怎样？如果反复这样做，你能找出最小的 100 万个数字吗？


??? note "查看解答"
    === "概述"

        这道题有若干种做法。我们会依次讲三种：排序、最大堆和选择秩。

        其中有些算法需要修改数组。这一点你应该和面试官讨论。不过要注意，即使不能修改原数组，你也总可以先把数组克隆一份，改克隆出来的那份。这不会影响任何算法总体的**大 O** 时间。

    === "解法一：排序"

        我们可以把元素按升序排序，然后取前一百万个。

        ```java
        int[] smallestK(int[] array, int k) {
            if (k <= 0 || k > array.length) {
                throw new IllegalArgumentException();
            }

            /* 对数组排序。 */
            Arrays.sort(array);

            /* 复制前 k 个元素。 */
            int[] smallest = new int[k];
            for (int i = 0; i < k; i++) {
                smallest[i] = array[i];
            }
            return smallest;
        }
        ```

        时间复杂度是 O(n log(n))。

    === "解法二：最大堆"

        我们可以用**最大堆（max heap）**来解决这道题。先为前一百万个数字建一个最大堆（最大的元素在堆顶）。

        然后遍历整个列表。对每个元素，如果它比根节点小，就把它插入堆中，并删掉最大的元素（也就是根节点）。

        遍历结束时，堆里装的就是最小的一百万个数字。这个算法是 O(n log(m))，其中 m 是我们要找的值的个数。

        ```java
        int[] smallestK(int[] array, int k) {
            if (k <= 0 || k > array.length) {
                throw new IllegalArgumentException();
            }

            PriorityQueue<Integer> heap = getKMaxHeap(array, k);
            return heapToIntArray(heap);
        }

        /* 创建装最小 k 个元素的最大堆。 */
        PriorityQueue<Integer> getKMaxHeap(int[] array, int k) {
            PriorityQueue<Integer> heap =
                    new PriorityQueue<Integer>(k, new MaxHeapComparator());
            for (int a : array) {
                if (heap.size() < k) { // 如果还有空间
                    heap.add(a);
                } else if (a < heap.peek()) { // 如果已满且堆顶较小
                    heap.poll(); // 移除最大的
                    heap.add(a); // 插入新元素
                }
            }
            return heap;
        }

        /* 把堆转换成 int 数组。 */
        int[] heapToIntArray(PriorityQueue<Integer> heap) {
            int[] array = new int[heap.size()];
            while (!heap.isEmpty()) {
                array[heap.size() - 1] = heap.poll();
            }
            return array;
        }

        class MaxHeapComparator implements Comparator<Integer> {
            public int compare(Integer x, Integer y) {
                return y - x;
            }
        }
        ```

        Java 用 `PriorityQueue` 类来提供类似堆的功能。默认情况下它是个**最小堆（min heap）**，最小的元素在堆顶。要想让最大的元素在堆顶，传入一个不同的**比较器（comparator）**即可。

    === "解法三：选择秩算法（若元素唯一）"

        **选择秩（Selection Rank）**是计算机科学里一个著名的算法，可以在线性时间内找出数组中第 i 小（或第 i 大）的元素。

        如果元素互不相同，你可以在期望 O(n) 时间内找到第 i 小的元素。基本算法是这样运作的：

        1. 在数组中随机挑一个元素作为“**基准元素（pivot）**”。以基准元素为中心对元素进行**划分（partition）**，同时记录划分后左侧的元素个数。
        2. 如果左侧恰好有 i 个元素，那就直接返回左侧最大的元素。
        3. 如果左侧多于 i 个元素，就只对数组的左半部分重复这个算法。
        4. 如果左侧少于 i 个元素，就对右半部分重复这个算法，但要找的是秩为 i - leftSize 的元素。

        一旦找到了第 i 小的元素，你就知道所有比它小的元素都在它左边（因为数组已经按此划分过了）。这时只要返回前 i 个元素即可。

        下面的代码实现了这个算法。

        ```java
        int[] smallestK(int[] array, int k) {
            if (k <= 0 || k > array.length) {
                throw new IllegalArgumentException();
            }

            int threshold = rank(array, k - 1);
            int[] smallest = new int[k];
            int count = 0;
            for (int a : array) {
                if (a <= threshold) {
                    smallest[count] = a;
                    count++;
                }
            }
            return smallest;
        }

        /* 获取秩为 rank 的元素。 */
        int rank(int[] array, int rank) {
            return rank(array, 0, array.length - 1, rank);
        }

        /* 获取 left 与 right 下标之间秩为 rank 的元素。 */
        int rank(int[] array, int left, int right, int rank) {
            int pivot = array[randomIntInRange(left, right)];
            int leftEnd = partition(array, left, right, pivot);
            int leftSize = leftEnd - left + 1;
            if (rank == leftSize - 1) {
                return max(array, left, leftEnd);
            } else if (rank < leftSize) {
                return rank(array, left, leftEnd, rank);
            } else {
                return rank(array, leftEnd + 1, right, rank - leftSize);
            }
        }

        /* 以基准元素为中心划分数组，使所有 <= pivot 的元素都排在所有 > pivot
         * 的元素之前。 */
        int partition(int[] array, int left, int right, int pivot) {
            while (left <= right) {
                if (array[left] > pivot) {
                    /* 左侧比基准元素大。把它换到右侧，我们知道它该待在那边。 */
                    swap(array, left, right);
                    right--;
                } else if (array[right] <= pivot) {
                    /* 右侧比基准元素小。把它换到左侧，我们知道它该待在那边。 */
                    swap(array, left, right);
                    left++;
                } else {
                    /* 左右两侧都已在正确的位置上。把两侧已就位的区域各扩展一格。 */
                    left++;
                    right--;
                }
            }
            return left - 1;
        }

        /* 获取区间内的随机整数，包含两端。 */
        int randomIntInRange(int min, int max) {
            Random rand = new Random();
            return rand.nextInt(max + 1 - min) + min;
        }

        /* 交换下标 i 和 j 处的值。 */
        void swap(int[] array, int i, int j) {
            int t = array[i];
            array[i] = array[j];
            array[j] = t;
        }

        /* 获取 left 与 right 下标之间最大的元素。 */
        int max(int[] array, int left, int right) {
            int max = Integer.MIN_VALUE;
            for (int i = left; i <= right; i++) {
                max = Math.max(array[i], max);
            }
            return max;
        }
        ```

        如果元素不是互不相同的，我们可以对这个算法稍作调整来适应这种情况。

    === "解法四：选择秩算法（若元素不唯一）"

        需要做的主要改动在划分子函数上。以基准元素为中心划分数组时，我们现在把它分成三块：小于基准元素的、等于基准元素的、大于基准元素的。

        这也需要对 `rank` 做小幅调整。我们现在把左侧和中间两块的大小跟 rank 作比较。

        ```java
        class PartitionResult {
            int leftSize, middleSize;
            public PartitionResult(int left, int middle) {
                this.leftSize = left;
                this.middleSize = middle;
            }
        }

        int[] smallestK(int[] array, int k) {
            if (k <= 0 || k > array.length) {
                throw new IllegalArgumentException();
            }

            /* 获取秩为 k - 1 的元素。 */
            int threshold = rank(array, k - 1);

            /* 复制比阈值元素小的元素。 */
            int[] smallest = new int[k];
            int count = 0;
            for (int a : array) {
                if (a < threshold) {
                    smallest[count] = a;
                    count++;
                }
            }

            /* 如果还有剩余空位，那一定是留给等于阈值元素的。把它们复制进来。 */
            while (count < k) {
                smallest[count] = threshold;
                count++;
            }

            return smallest;
        }

        /* 找出数组中秩为 k 的值。 */
        int rank(int[] array, int k) {
            if (k >= array.length) {
                throw new IllegalArgumentException();
            }
            return rank(array, k, 0, array.length - 1);
        }

        /* 在 start 与 end 之间的子数组中找出秩为 k 的值。 */
        int rank(int[] array, int k, int start, int end) {
            /* 以任意一个基准元素为中心划分数组。 */
            int pivot = array[randomIntInRange(start, end)];
            PartitionResult partition = partition(array, start, end, pivot);
            int leftSize = partition.leftSize;
            int middleSize = partition.middleSize;

            /* 在数组的某一部分中查找。 */
            if (k < leftSize) { // 秩 k 在左半部分
                return rank(array, k, start, start + leftSize - 1);
            } else if (k < leftSize + middleSize) { // 秩 k 在中间
                return pivot; // 中间全是等于基准元素的值
            } else { // 秩 k 在右半部分
                return rank(array, k - leftSize - middleSize, start + leftSize + middleSize,
                        end);
            }
        }

        /* 划分结果为：< 基准元素、等于基准元素、> 基准元素。 */
        PartitionResult partition(int[] array, int start, int end, int pivot) {
            int left = start; /* 停在左侧的（右）边界。 */
            int right = end; /* 停在右侧的（左）边界。 */
            int middle = start; /* 停在中间的（右）边界。 */
            while (middle <= right) {
                if (array[middle] < pivot) {
                    /* 中间的元素比基准元素小。左侧的元素要么比基准元素小，要么与它
                     * 相等。无论哪种情况，交换它们都行，然后中间和左侧各前进一格。 */
                    swap(array, middle, left);
                    middle++;
                    left++;
                } else if (array[middle] > pivot) {
                    /* 中间的元素比基准元素大。右侧可能是任何值。交换它们，这样我们
                     * 就知道新的右侧元素比基准元素大。右侧后退一格。 */
                    swap(array, middle, right);
                    right--;
                } else if (array[middle] == pivot) {
                /* 中间段与基准元素相等，后移一位。 */
                middle++;
            }

            /* 返回左段和中间段的大小。 */
            return new PartitionResult(left - start, right - left + 1);
        }
        ```

        注意 `smallestK` 也做了相应的改动。我们不能简单地把所有小于或等于阈值的元素都拷贝进数组。因为存在重复元素，小于或等于阈值的元素可能远多于 k 个。（我们也不能简单地说“好，那就只拷贝 k 个元素过去”。我们可能在不经意间早早用“相等”的元素把数组填满，结果给更小的元素留不出足够的空间。）

        这个问题的解决办法相当简单：先只拷贝较小的元素，最后再用相等的元素把数组填满。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1713-重新加空格re-space/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.13 重新加空格（Re-Space）</strong></a>
<a class="section-pager__link section-pager__next" href="../1715-最长单词longest-word/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.15 最长单词（Longest Word）</strong></a>
</nav>
