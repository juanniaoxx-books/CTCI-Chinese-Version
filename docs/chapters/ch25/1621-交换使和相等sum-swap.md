---
title: "16.21 交换使和相等（Sum Swap）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.21 交换使和相等（Sum Swap） {#1621-交换使和相等sum-swap}

<div class="chap-meta section-meta"><span>约 1246 字</span><span>阅读约 3 分钟</span></div>

给定两个整数数组，找出一对值（每个数组各出一个值），使得交换它们之后两个数组的和相等。

**示例**

输入：{4, 1, 2, 1, 1, 2} 和 {3, 6, 3, 3}

输出：{1, 3}

??? tip "提示（9 条）"
    === "提示 1"

        在这里做点数学推导，或者拿几个例子试一试。这一对数需要长什么样？关于它们的值你能说些什么？

    === "提示 2"

        当你把一个值 a 从数组 A 移到数组 B 时，A 的和减少 a，B 的和增加 a。那交换两个值时会怎样？要交换两个值并且让和保持不变，需要满足什么条件？

    === "提示 3"

        如果你交换 a 和 b 两个值，A 的和就变成 sumA - a + b，B 的和就变成 sumB - b + a。这两个和必须相等。

    === "提示 4"

        你要找的是满足 `sumA - a + b = sumB - b + a` 的值 a 和 b。把式子算一算，看看这对 a 和 b 的取值意味着什么。

    === "提示 5"

        把式子算一算，我们要找的是一对满足 `a - b = (sumA - sumB) / 2` 的值。于是问题就归结为：找出一对差值为某个特定值的数。

    === "提示 6"

        暴力解法就是把所有数对都看一遍，找出差值符合要求的那一对。这大概就是一个外层循环遍历 A、内层循环遍历 B 的结构。对每个值算出差值，再和我们要找的差值比较。不过，这一步能不能说得更具体些？给定 A 中的一个值和目标差值，我们是否知道要在 B 中找的那个元素的准确值？

    === "提示 7"

        暴力解法真正做的事情，是在 B 中找一个等于 `a - target` 的值。你要怎样才能更快地找到这个元素？有哪些办法能帮我们快速判断某个元素是否存在于一个数组中？

    === "提示 8"

        这里可以用哈希表，也可以试试排序。两者都能帮我们更快地定位元素。

    === "提示 9"

        如果 A 的和是 11、B 的和是 8 呢？可能存在一对差值符合要求的数吗？检查一下你的解法是否能正确处理这种情况。


??? note "查看解答"
    === "解答"

        #### 解法

        我们应该先弄清楚自己到底在找什么。

        我们有两个数组，以及它们的和。虽然题目很可能不会直接把和给我们，但眼下可以假装已经知道了。毕竟求和是 O(N) 的操作，我们本来也不可能比 O(N) 更快。因此，求和不会影响运行时间。

        当我们把一个（正）值 a 从数组 A 移到数组 B 时，A 的和减少 a，B 的和增加 a。

        我们要找的是两个值 a 和 b，使得：

        ```text
        sumA - a + b = sumB - b + a
        ```

        做点简单的推导：

        ```text
        2a - 2b = sumA - sumB
        a - b = (sumA - sumB) / 2
        ```

        因此，我们要找的是差值恰好为 (sumA - sumB) / 2 的两个值。注意，这个目标值必须是整数（毕竟你不可能交换两个整数却得到一个非整数的差值），由此可以得出结论：两个和之差必须是偶数，才可能存在有效的一对。

        ##### 暴力解法

        暴力算法很简单。我们遍历两个数组，检查所有的值对。

        可以按“朴素”的方式做（比较新的和），也可以直接去找差值等于目标值的一对。

        朴素做法：

        ```java
        int[] findSwapValues(int[] array1, int[] array2) {
            int sum1 = sum(array1);
            int sum2 = sum(array2);

            for (int one : array1) {
                for (int two : array2) {
                    int newSum1 = sum1 - one + two;
                    int newSum2 = sum2 - two + one;
                    if (newSum1 == newSum2) {
                        int[] values = {one, two};
                        return values;
                    }
                }
            }

            return null;
        }
        ```

        按目标值做的做法：

        ```java
        int[] findSwapValues(int[] array1, int[] array2) {
            Integer target = getTarget(array1, array2);
            if (target == null) return null;

            for (int one : array1) {
                for (int two : array2) {
                    if (one - two == target) {
                        int[] values = {one, two};
                        return values;
                    }
                }
            }

            return null;
        }

        Integer getTarget(int[] array1, int[] array2) {
            int sum1 = sum(array1);
            int sum2 = sum(array2);

            if ((sum1 - sum2) % 2 != 0) return null;
            return (sum1 - sum2) / 2;
        }
        ```

        我们把 getTarget 的返回值设成了 Integer（装箱数据类型）。这样就能区分出“出错”的情况。

        这个算法的时间复杂度是 O(AB)。

        ##### 最优解法

        这道题归结为找出一对具有特定差值的值。想明白这一点之后，我们再回头看看暴力解法到底在做什么。

        在暴力解法里，我们遍历 A，然后对每个元素，去 B 中找一个能给出“正确”差值的元素。如果 A 中的值是 5，目标是 3，那么我们要找的一定是 2。只有这个值才能达成目标。也就是说，与其写 `one - two == target`，我们其实可以写成 `two == one - target`。怎样才能更快地在 B 中找到等于 one - target 的元素呢？

        用哈希表可以非常快地做到。我们只要把 B 的所有元素都丢进一个哈希表，然后遍历 A，去 B 中找对应的元素即可。

        ```java
        int[] findSwapValues(int[] array1, int[] array2) {
            Integer target = getTarget(array1, array2);
            if (target == null) return null;
            return findDifference(array1, array2, target);
        }

        /* 找出具有特定差值的两个值。 */
        int[] findDifference(int[] array1, int[] array2, int target) {
            HashSet<Integer> contents2 = getContents(array2);
            for (int one : array1) {
                int two = one - target;
                if (contents2.contains(two)) {
                    int[] values = {one, two};
                    return values;
                }
            }
            return null;
        }

        /* 把数组的内容放进哈希集合。 */
        HashSet<Integer> getContents(int[] array) {
            HashSet<Integer> set = new HashSet<Integer>();
            for (int a : array) {
                set.add(a);
            }
            return set;
        }
        ```

        这个解法的运行时间是 O(A+B)。这是**可设想的最佳运行时间（Best Conceivable Runtime, BCR）**，因为我们至少要把两个数组中的每个元素都碰一遍。

        ##### 另一种解法

        如果数组是有序的，我们可以在两个数组上迭代地寻找合适的一对。这样占用的空间更少。

        ```java
        int[] findSwapValues(int[] array1, int[] array2) {
            Integer target = getTarget(array1, array2);
            if (target == null) return null;
            return findDifference(array1, array2, target);
        }

        int[] findDifference(int[] array1, int[] array2, int target) {
            int a = 0;
            int b = 0;

            while (a < array1.length && b < array2.length) {
                int difference = array1[a] - array2[b];
                /* 把差值与目标比较。如果差值太小，就把 a 移到更大的值上，
                 * 让差值变大；如果太大，就把 b 移到更大的值上，让差值变小；
                 * 如果刚刚好，返回这一对。 */
                if (difference == target) {
                    int[] values = {array1[a], array2[b]};
                    return values;
                } else if (difference < target) {
                    a++;
                } else {
                    b++;
                }
            }

            return null;
        }
        ```

        这个算法的时间复杂度是 O(A + B)，但要求数组是有序的。如果数组无序，我们仍然可以用这个算法，只是得先排序。整体的运行时间会是 O(A log A + B log B)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1620-t9t9/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.20 T9（T9）</strong></a>
<a class="section-pager__link section-pager__next" href="../1622-兰顿蚂蚁langtons-ant/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.22 兰顿蚂蚁（Langton&#x27;s Ant）</strong></a>
</nav>
