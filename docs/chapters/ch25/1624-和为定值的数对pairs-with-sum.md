---
title: "16.24 和为定值的数对（Pairs with Sum）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.24 和为定值的数对（Pairs with Sum） {#1624-和为定值的数对pairs-with-sum}

<div class="chap-meta section-meta"><span>约 838 字</span><span>阅读约 2 分钟</span></div>

设计一个算法，找出数组中所有相加等于指定值的整数对。

??? tip "提示（4 条）"
    === "提示 1"

        从暴力解法入手。运行时间是多少？这道题理论上最好的运行时间是多少？

    === "提示 2"

        我们能借助哈希表把它做得更快吗？

    === "提示 3"

        如果数组已经排好序呢？

    === "提示 4"

        如果先把数组排序，我们就可以针对某个数的补数反复做二分查找（binary search）。反过来，如果数组一开始就是排好序交给我们的呢？此时你能用 O(N) 时间和 O(1) 空间解决这个问题吗？


??? note "查看解答"
    === "解答"

        #### 解法

        先从一个定义说起。如果要找一对数使它们的和为 z，那么 x 的**补数（complement）**就是 z - x（也就是加上 x 之后恰好能得到 z 的那个数）。例如，如果要找一对和为 12 的数，那么 -5 的补数就是 17。

        ##### 暴力解法

        暴力解法的做法是遍历所有数对，只要某一对的和等于目标值，就把它打印出来。

        ```java
        ArrayList<Pair> printPairSums(int[] array, int sum) {
            ArrayList<Pair> result = new ArrayList<Pair>();
            for (int i = 0; i < array.length; i++) {
                for (int j = i + 1; j < array.length; j++) {
                    if (array[i] + array[j] == sum) {
                        result.add(new Pair(array[i], array[j]));
                    }
                }
            }
            return result;
        }
        ```

        如果数组中有重复元素（例如 {5, 6, 5}），这个算法可能把同一个和打印两次。这一点你应该和面试官讨论。

        ##### 优化解法

        我们可以用哈希表来优化：哈希表中存的值，表示某个键还有多少个“尚未配对”的实例。我们遍历数组。对每个元素 x，先看 x 的补数在它之前出现了多少个尚未配对的实例。如果计数至少为 1，就说明确实存在一个尚未配对的 x 的补数。于是我们把这一对加入结果，并把 x 的补数的计数减一，表示这个元素已经配对了。如果计数为 0，就把哈希表中 x 的值加一，表示 x 尚未配对。

        ```java
        ArrayList<Pair> printPairSums(int[] array, int sum) {
            ArrayList<Pair> result = new ArrayList<Pair>();
            HashMap<Integer, Integer> unpairedCount = new HashMap<Integer, Integer>();
            for (int x : array) {
                int complement = sum - x;
                if (unpairedCount.getOrDefault(complement, 0) > 0) {
                    result.add(new Pair(x, complement));
                    adjustCounterBy(unpairedCount, complement, -1); // 减少补数的计数
                } else {
                    adjustCounterBy(unpairedCount, x, 1); // 增加计数
                }
            }
            return result;
        }

        void adjustCounterBy(HashMap<Integer, Integer> counter, int key, int delta) {
            counter.put(key, counter.getOrDefault(key, 0) + delta);
        }
        ```

        这个解法会打印出重复的数对，但不会重复使用数组中的同一个元素实例。它需要 O(N) 的时间和 O(N) 的空间。

        ##### 另一种解法

        另一种做法是先对数组排序，然后一趟扫描就把所有数对找出来。考虑下面这个数组：

        ```text
        {-2, -1, 0, 3, 5, 6, 7, 9, 13, 14}
        ```

        让 first 指向数组头部，last 指向数组末尾。要找出 first 的补数，我们只需要把 last 不断往前移，直到找到它。如果 first + last < sum，那么 first 就没有补数了，于是我们可以把 first 往后移。当 first 超过 last 时，我们就停下来。

        为什么这样做一定能找出 first 的所有补数？因为数组已经排好序，而我们是在逐步尝试更小的数。当 first 与 last 之和小于目标和时，我们就知道再试更小的数（作为 last）也不会帮我们找到补数。

        为什么这样做也一定能找出 last 的所有补数？因为所有数对都必然由一个 first 和一个 last 组成。我们已经找出了 first 的所有补数，因此也就找出了 last 的所有补数。

        ```java
        void printPairSums(int[] array, int sum) {
            Arrays.sort(array);
            int first = 0;
            int last = array.length - 1;
            while (first < last) {
                int s = array[first] + array[last];
                if (s == sum) {
                    System.out.println(array[first] + " " + array[last]);
                    first++;
                    last--;
                } else {
                    if (s < sum) first++;
                    else last--;
                }
            }
        }
        ```

        这个算法要花 O(N log N) 的时间排序，再花 O(N) 的时间找出所有数对。注意，由于数组本来多半是未排序的，从大 O 的角度看，对每个元素做一次二分查找来找它的补数，速度是一样的。那样就得到一个两步算法，其中每一步都是 O(N log N)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1623-由-rand5-生成-rand7rand7-from-rand5/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.23 由 Rand5 生成 Rand7（Rand7 from Rand5）</strong></a>
<a class="section-pager__link section-pager__next" href="../1625-lru-缓存lru-cache/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.25 LRU 缓存（LRU Cache）</strong></a>
</nav>
