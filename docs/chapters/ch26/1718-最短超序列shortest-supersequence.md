---
title: "17.18 最短超序列（Shortest Supersequence）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.18 最短超序列（Shortest Supersequence） {#1718-最短超序列shortest-supersequence}

<div class="chap-meta section-meta"><span>约 2503 字</span><span>阅读约 6 分钟</span><span>表 5</span></div>

给定两个数组，一个较短（元素互不相同），一个较长。找出较长数组中包含较短数组所有元素的最短子数组。元素的顺序可以任意。

**示例**

输入：{1, 5, 9} | {7, 5, 9, 0, 2, 1, 3, 5, 7, 9, 1, 1, 5, 8, 8, 9, 7}

输出：[7, 10]（即上方加下划线的部分）

??? tip "提示（8 条）"
    === "提示 1"

        从暴力解法入手。

    === "提示 2"

        一种暴力解法是：取每一个起始位置，然后向前走，直到找到一个包含全部目标字符的子序列。

    === "提示 3"

        换一种方式来理解暴力解法：我们取每一个起始下标，在目标字符串中为其中每个元素找到它下一次出现的位置。这些“下一次出现”中的最大值，就标出了某个子序列的结尾，而这个子序列包含了目标字符串的全部字符。这个算法的运行时间（runtime）是多少？我们怎样才能让它更快？

    === "提示 4"

        回顾前面讲过的暴力解法。一个瓶颈在于反复查询某个特定字符下一次出现的位置。有没有办法把这一点优化掉？你应该能做到 O(1) 时间。

    === "提示 5"

        你能预处理出从每个下标开始、某个特定字符下一次出现的位置吗？试试用多维数组。

    === "提示 6"

        把预处理版本的解法想清楚之后，再想想怎样降低空间复杂度（space complexity）。你应该能把它降下来，做到 O(SB) 时间和 O(B) 空间（其中 B 是较大数组的大小，S 是较小数组的大小）。

    === "提示 7"

        换一种思路：设想你有一份列表，记录了每个元素出现的所有下标。你能找到包含全部元素的第一个可能的子序列吗？第二个呢？

    === "提示 8"

        考虑用堆。


??? note "查看解答"
    === "解答"

        #### 解法

        和往常一样，先用暴力解法起步是个好主意。试着把它当成一道手工题来想：如果由你亲手来做，你会怎么做？

        我们用题目里的例子把整个过程走一遍。我们把较短的数组称为 `smallArray`，把较长的数组称为 `bigArray`。

        ##### 暴力解法

        最慢、也最“省事”的做法是：遍历 `bigArray`，并对它反复做一次次小范围的扫描。

        对 `bigArray` 的每个下标，向前扫描，找出 `smallArray` 中每个元素下一次出现的位置。这些“下一次出现”位置中最大的那个，就告诉我们从该下标开始的最短子数组到哪里为止。（我们把这个概念称为**闭合位置（closure）**。也就是说，闭合位置是那个“闭合”掉从该下标开始的完整子数组的元素。例如在示例中，下标 3 的值为 0，它的闭合位置是下标 9。）

        只要把数组中每个下标的闭合位置都求出来，我们就能找出全局最短的子数组。

        ```java
        Range shortestSupersequence(int[] bigArray, int[] smallArray) {
            int bestStart = -1;
            int bestEnd = -1;
            for (int i = 0; i < bigArray.length; i++) {
                int end = findClosure(bigArray, smallArray, i);
                if (end == -1) break;
                if (bestStart == -1 || end - i < bestEnd - bestStart) {
                    bestStart = i;
                    bestEnd = end;
                }
            }
            return new Range(bestStart, bestEnd);
        }

        /* 给定一个下标，求它的闭合位置（即终止一个包含 smallArray 全部元素的完整
         * 子数组的那个元素）。它就是 smallArray 中每个元素下一次出现位置的最大值。 */
        int findClosure(int[] bigArray, int[] smallArray, int index) {
            int max = -1;
            for (int i = 0; i < smallArray.length; i++) {
                int next = findNextInstance(bigArray, smallArray[i], index);
                if (next == -1) {
                    return -1;
                }
                max = Math.max(next, max);
            }
            return max;
        }

        /* 从 index 开始，查找 element 下一次出现的位置。 */
        int findNextInstance(int[] array, int element, int index) {
            for (int i = index; i < array.length; i++) {
                if (array[i] == element) {
                    return i;
                }
            }
            return -1;
        }

        public class Range {
            private int start;
            private int end;
            public Range(int s, int e) {
                start = s;
                end = e;
            }

            public int length() { return end - start + 1; }
            public int getStart() { return start; }
            public int getEnd() { return end; }

            public boolean shorterThan(Range other) {
                return length() < other.length();
            }
        }
        ```

        这个算法最坏可能要花 O(SB²) 的时间，其中 B 是 `bigString` 的长度，S 是 `smallString` 的长度。这是因为在 B 个字符的每一个位置上，我们都可能做 O(SB) 的工作：共 S 次扫描剩余的字符串，而剩余的字符串最长可能有 B 个字符。

        ##### 优化

        我们来想想怎么优化它。它慢的核心原因是重复的查找。给定一个下标，有没有更快的办法找出某个特定字符下一次出现的位置？

        我们用一个例子来想。对于下面这个数组，能不能快速找出从每个位置出发的下一个 5？

        7, 5, 9, 0, 2, 1, 3, 5, 7, 9, 1, 1, 5, 8, 8, 9, 7

        可以。正因为我们要反复做这件事，所以可以只做一次（从后往前的）扫描，就把这些信息预先算好。从后往前遍历数组，同时记录 5 最近一次（最后）出现的位置。

        | value | 7 | 5 | 9 | 0 | 2 | 1 | 3 | 5 | 7 | 9 | 1 | 1 | 5 | 8 | 8 | 9 | 7 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
        | next 5 | 1 | 1 | 7 | 7 | 7 | 7 | 7 | 7 | 12 | 12 | 12 | 12 | 12 | x | x | x | x |

        对 {1, 5, 9} 中的每个值各做一次，总共只要 3 次反向扫描。

        有些人喜欢把这件事合并成一次反向扫描，同时处理这三个值。那感觉更快——其实并不。合并成一次扫描意味着每次迭代都要做三次比较。在数组上走 N 步、每步做三次比较，并不比走 3N 步、每步做一次比较更好。既然如此，不如分成几次扫描，让代码保持干净。

        | value | 7 | 5 | 9 | 0 | 2 | 1 | 3 | 5 | 7 | 9 | 1 | 1 | 5 | 8 | 8 | 9 | 7 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
        | next 1 | 5 | 5 | 5 | 5 | 5 | 5 | 10 | 10 | 10 | 10 | 10 | 11 | x | x | x | x | x |
        | next 5 | 1 | 1 | 7 | 7 | 7 | 7 | 7 | 7 | 12 | 12 | 12 | 12 | 12 | x | x | x | x |
        | next 9 | 2 | 2 | 2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 15 | 15 | 15 | 15 | 15 | 15 | x |

        现在 `findNextInstance` 函数只要查这张表就能找到下一次出现的位置，不必再做搜索。

        不过，其实还能再简单一点。利用上面这张表，我们可以很快算出每个下标的闭合位置——它就是该列的最大值。如果某一列里出现了 x，那么这个下标就没有闭合位置，因为这说明该字符在那之后不再出现。

        下标与闭合位置之间的差，就是从该下标开始的最短子数组。

        | value | 7 | 5 | 9 | 0 | 2 | 1 | 3 | 5 | 7 | 9 | 1 | 1 | 5 | 8 | 8 | 9 | 7 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
        | next 1 | 5 | 5 | 5 | 5 | 5 | 5 | 10 | 10 | 10 | 10 | 10 | 11 | x | x | x | x | x |
        | next 5 | 1 | 1 | 7 | 7 | 7 | 7 | 7 | 7 | 12 | 12 | 12 | 12 | 12 | x | x | x | x |
        | next 9 | 2 | 2 | 2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 15 | 15 | 15 | 15 | 15 | 15 | x |
        | closure | 5 | 5 | 7 | 9 | 9 | 9 | 10 | 10 | 12 | 12 | 15 | 15 | x | x | x | x | x |
        | diff. | 5 | 4 | 5 | 6 | 5 | 4 | 4 | 3 | 4 | 3 | 5 | 4 | x | x | x | x | x |

        现在，我们要做的只是在表里找出最小的那个差值。

        ```java
        Range shortestSupersequence(int[] big, int[] small) {
            int[][] nextElements = getNextElementsMulti(big, small);
            int[] closures = getClosures(nextElements);
            return getShortestClosure(closures);
        }

        /* 建立“下一次出现位置”表。 */
        int[][] getNextElementsMulti(int[] big, int[] small) {
            int[][] nextElements = new int[small.length][big.length];
            for (int i = 0; i < small.length; i++) {
                nextElements[i] = getNextElement(big, small[i]);
            }
            return nextElements;
        }

        /* 反向扫描，得到从每个下标出发、value 下一次出现的位置列表。 */
        int[] getNextElement(int[] bigArray, int value) {
            int next = -1;
            int[] nexts = new int[bigArray.length];
            for (int i = bigArray.length - 1; i >= 0; i--) {
                if (bigArray[i] == value) {
                    next = i;
                }
                nexts[i] = next;
            }
            return nexts;
        }

        /* 求每个下标的闭合位置。 */
        int[] getClosures(int[][] nextElements) {
            int[] maxNextElement = new int[nextElements[0].length];
            for (int i = 0; i < nextElements[0].length; i++) {
                maxNextElement[i] = getClosureForIndex(nextElements, i);
            }
            return maxNextElement;
        }

        /* 给定一个下标和“下一次出现位置”表，求该下标的闭合位置
         * （也就是这一列的最小值）。 */
        int getClosureForIndex(int[][] nextElements, int index) {
            int max = -1;
            for (int i = 0; i < nextElements.length; i++) {
                if (nextElements[i][index] == -1) {
                    return -1;
                }
                max = Math.max(max, nextElements[i][index]);
            }
            return max;
        }

        /* 取最短的闭合区间。 */
        Range getShortestClosure(int[] closures) {
            int bestStart = -1;
            int bestEnd = -1;
            for (int i = 0; i < closures.length; i++) {
                if (closures[i] == -1) {
                    break;
                }
                int current = closures[i] - i;
                if (bestStart == -1 || current < bestEnd - bestStart) {
                    bestStart = i;
                    bestEnd = closures[i];
                }
            }
            return new Range(bestStart, bestEnd);
        }
        ```

        这个算法最坏要花 O(SB) 的时间，其中 B 是 `bigString` 的长度，S 是 `smallString` 的长度。这是因为我们要做 S 次扫描来构建“下一次出现位置”表，而每次扫描花 O(B) 的时间。

        它使用 O(SB) 的空间。

        ##### 进一步优化

        我们的解法已经相当优了，但还能再减少空间占用。还记得我们建的那张表吗：

        | value | 7 | 5 | 9 | 0 | 2 | 1 | 3 | 5 | 7 | 9 | 1 | 1 | 5 | 8 | 8 | 9 | 7 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
        | next 1 | 5 | 5 | 5 | 5 | 5 | 5 | 10 | 10 | 10 | 10 | 10 | 11 | x | x | x | x | x |
        | next 5 | 1 | 1 | 7 | 7 | 7 | 7 | 7 | 7 | 12 | 12 | 12 | 12 | 12 | x | x | x | x |
        | next 9 | 2 | 2 | 2 | 9 | 9 | 9 | 9 | 9 | 9 | 9 | 15 | 15 | 15 | 15 | 15 | 15 | x |
        | closure | 5 | 5 | 7 | 9 | 9 | 9 | 10 | 10 | 12 | 12 | 15 | 15 | x | x | x | x | x |

        实际上，我们需要的只是 closure 那一行，它是其他所有行取最小值的结果。我们并不需要自始至终把所有其他“下一次出现”的信息都存下来。

        相反，我们在做每一次扫描的同时，用这些最小值更新 closure 那一行。算法其余部分基本不变。

        !!! note "注"
            原书在这里（以及下面打印的代码注释里）都把闭合位置说成“最小值”。按表中的数据和代码的实际逻辑，闭合位置是一列中的**最大值**：代码里用的也是 `Math.max`。此处照原书译出，未改动正文。

        ```java
        Range shortestSupersequence(int[] big, int[] small) {
            int[] closures = getClosures(big, small);
            return getShortestClosure(closures);
        }

        /* 求每个下标的闭合位置。 */
        int[] getClosures(int[] big, int[] small) {
            int[] closure = new int[big.length];
            for (int i = 0; i < small.length; i++) {
                sweepForClosure(big, closure, small[i]);
            }
            return closure;
        }

        /* 反向扫描，并用 value 下一次出现的位置更新 closures 列表——
         * 前提是该位置比当前的闭合位置更靠后。 */
        void sweepForClosure(int[] big, int[] closures, int value) {
            int next = -1;
            for (int i = big.length - 1; i >= 0; i--) {
                if (big[i] == value) {
                    next = i;
                }
                if ((next == -1 || closures[i] < next) &&
                        (closures[i] != -1)) {
                    closures[i] = next;
                }
            }
        }

        /* 取最短的闭合区间。 */
        Range getShortestClosure(int[] closures) {
            Range shortest = new Range(0, closures[0]);
            for (int i = 1; i < closures.length; i++) {
                if (closures[i] == -1) {
                    break;
                }
                Range range = new Range(i, closures[i]);
                if (!shortest.shorterThan(range)) {
                    shortest = range;
                }
            }
            return shortest;
        }
        ```

        这个版本仍然只花 O(SB) 时间，但额外只需要 O(B) 的内存。

        ##### 另一种更优的解法

        还有一种完全不同的思路。假设我们手上有 `smallArray` 中每个元素出现位置的列表。

        | value | 7 | 5 | 9 | 9 | 2 | 1 | 3 | 5 | 7 | 9 | 1 | 1 | 5 | 8 | 8 | 9 | 7 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |

        ```text
        1 -> {5, 10, 11}
        5 -> {1, 7, 12}
        9 -> {2, 3, 9, 15}
        ```

        第一个合法的子序列（也就是同时包含 1、5、9 的区间）是什么？看看每个列表的头元素就知道了。头元素中的最小值是区间的起点，最大值是区间的终点。在这个例子里，第一个区间是 [1, 5]。它暂时是我们的“最佳”子序列。

        !!! note "注"
            这张表把下标 3 的值印成了 9，所以下面 9 的位置写成了 `{2, 3, 9, 15}`。题目示例中的原数组在下标 3 处是 0，9 只出现在 2、9、15 三处。此处按页面图像照译，后文的推演与印出的表保持一致。

        怎么找下一个？下一个区间不会再包含下标 1，所以我们把 1 从列表里去掉。

        ```text
        1 -> {5, 10, 11}
        5 -> {7, 12}
        9 -> {2, 3, 9, 15}
        ```

        下一个子序列是 [2, 7]。它比刚才的最佳结果更差，可以丢掉。

        那么，下一个子序列是什么？把刚才的最小值（2）去掉就知道了。

        ```text
        1 -> {5, 10, 11}
        5 -> {7, 12}
        9 -> {3, 9, 15}
        ```

        下一个子序列是 [3, 7]，它既不比当前的最佳更好，也不更差。

        就这样一路走下去，不断重复这个过程。最终我们会遍历所有从某个起点出发的“最小”子序列。

        1. 当前子序列是 [头元素的最小值，头元素的最大值]。把它与最佳子序列比较，必要时更新。
        2. 去掉最小的那个头元素。
        3. 重复。

        这样得到的时间复杂度是 O(SB)。这是因为对 B 个元素中的每一个，我们都要与另外 S 个列表的头元素比较来找出最小值。

        这已经不错了，但看看能不能让求最小值这一步更快。

        这些反复求最小值的调用，实际上是在做：取一堆元素，找出并移除最小值，再加入一个新元素，然后再求一次最小值。

        用**最小堆（min-heap）**可以让它更快。先把每个列表的头元素放进一个最小堆。取出最小值。找到这个最小值来自哪个列表，再把该列表新的头元素加回堆中。重复。

        要知道最小元素来自哪个列表，我们需要一个 `HeapNode` 类，同时保存 `locationWithinList`（下标）和 `listId`。这样，当我们取出最小值时，就能跳回正确的列表，把它的新头元素加进堆里。

        ```java
        Range shortestSupersequence(int[] array, int[] elements) {
            ArrayList<Queue<Integer>> locations = getLocationsForElements(array, elements);
            if (locations == null) return null;
            return getShortestClosure(locations);
        }

        /* 得到一组队列（链表），里面存着 smallArray 中每个元素在 bigArray 中出现的下标。 */
        ArrayList<Queue<Integer>> getLocationsForElements(int[] big, int[] small) {
            /* 初始化从元素值到位置列表的哈希表。 */
            HashMap<Integer, Queue<Integer>> itemLocations =
                new HashMap<Integer, Queue<Integer>>();
            for (int s : small) {
                Queue<Integer> queue = new LinkedList<Integer>();
                itemLocations.put(s, queue);
            }

            /* 遍历 bigArray，把各元素的位置加入哈希表。 */
            for (int i = 0; i < big.length; i++) {
                Queue<Integer> queue = itemLocations.get(big[i]);
                if (queue != null) {
                    queue.add(i);
                }
            }

            ArrayList<Queue<Integer>> allLocations = new ArrayList<Queue<Integer>>();
            allLocations.addAll(itemLocations.values());
            return allLocations;
        }

        Range getShortestClosure(ArrayList<Queue<Integer>> lists) {
            PriorityQueue<HeapNode> minHeap = new PriorityQueue<HeapNode>();
            int max = Integer.MIN_VALUE;

            /* 把每个列表的最小元素插入堆中。 */
            for (int i = 0; i < lists.size(); i++) {
                int head = lists.get(i).remove();
                minHeap.add(new HeapNode(head, i));
                max = Math.max(max, head);
            }

            int min = minHeap.peek().locationWithinList;
            int bestRangeMin = min;
            int bestRangeMax = max;

            while (true) {
                /* 取出最小的节点。 */
                HeapNode n = minHeap.poll();
                Queue<Integer> list = lists.get(n.listId);

                /* 把当前区间与最佳区间比较。 */
                min = n.locationWithinList;
                if (max - min < bestRangeMax - bestRangeMin) {
                    bestRangeMax = max;
                    bestRangeMin = min;
                }

                /* 如果列表里已经没有元素，就不会再有后续子序列了，
                 * 可以跳出循环。 */
                if (list.size() == 0) {
                    break;
                }

                /* 把该列表新的头元素加入堆中。 */
                n.locationWithinList = list.remove();
                minHeap.add(n);
                max = Math.max(max, n.locationWithinList);
            }

            return new Range(bestRangeMin, bestRangeMax);
        }
        ```

        我们在 `getShortestClosure` 中要遍历 B 个元素，而 for 循环每走一趟都要花 O(log S) 的时间（也就是往堆里插入/删除元素的时间）。因此这个算法在最坏情况下需要 O(B log S) 的时间。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1717-多字符串查找multi-search/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.17 多字符串查找（Multi Search）</strong></a>
<a class="section-pager__link section-pager__next" href="../1719-缺失的两个数missing-two/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.19 缺失的两个数（Missing Two）</strong></a>
</nav>
