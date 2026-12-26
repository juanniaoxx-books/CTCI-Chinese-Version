---
title: "17.9 第 k 个倍数（Kth Multiple）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.9 第 k 个倍数（Kth Multiple） {#179-第-k-个倍数kth-multiple}

<div class="chap-meta section-meta"><span>约 1993 字</span><span>阅读约 5 分钟</span><span>表 1</span></div>

设计一个算法，找出第 k 个质因子只有 3、5、7 的数。注意 3、5、7 不一定要是它的因子，但它不能含有其他质因子。例如，前几个这样的数（按顺序）是 1、3、5、7、9、15、21。

??? tip "提示（7 条）"
    === "提示 1"

        先弄清楚这道题在问什么。它问的是形如 `3^a * 5^b * 7^c` 的数中第 k 小的那个。

    === "提示 2"

        用暴力解法求 `3^a * 5^b * 7^c` 的第 k 小值，会是什么样子？

    === "提示 3"

        在找 `3^a * 5^b * 7^c` 的第 k 小值时，我们知道 a、b、c 都不会大于 k。你能生成所有这样的数吗？

    === "提示 4"

        看一看 `3^a * 5^b * 7^c` 的所有取值构成的列表。注意，列表中的每个值都将是 3 ×（某个先前值）、5 ×（某个先前值）或 7 ×（某个先前值）。

    === "提示 5"

        既然每个数都是列表中某个先前值的 3 倍、5 倍或 7 倍，我们完全可以枚举所有可能的值，挑出下一个还没出现过的。但这样做会产生大量重复工作。我们怎样才能避免？

    === "提示 6"

        与其为了找下一个值而把列表里所有值都检查一遍（把每个都乘 3、乘 5、乘 7），不如这样想：当你把值 x 插入列表时，可以“生成” 3x、5x 和 7x，留待以后使用。

    === "提示 7"

        当你把 x 加入前 k 个值构成的列表时，你可以把 3x、5x 和 7x 加入某个新列表。你怎样才能让这一步尽可能最优？维护多个存放值的队列，这样做合理吗？你每次都需要插入 3x、5x 和 7x 吗？还是说，有时候只需要插入 7x？你要避免同一个数被看到两次。


??? note "查看解答"
    === "解答"

        #### 解法

        先弄清楚这道题到底在问什么。它要求的是第 k 小的、形如 3ᵃ * 5ᵇ * 7ᶜ 的数。我们先从暴力解法入手。

        ##### 暴力解法

        我们知道，第 k 个数最大也不过是 3ᵏ * 5ᵏ * 7ᵏ。所以，“笨”办法就是把 a、b、c 在 0 到 k 之间的所有 3ᵃ * 5ᵇ * 7ᶜ 都算出来。把它们全都丢进一个列表，排序，然后取第 k 小的值。

        ```java
        int getKthMagicNumber(int k) {
            ArrayList<Integer> possibilities = allPossibleKFactors(k);
            Collections.sort(possibilities);
            return possibilities.get(k);
        }

        ArrayList<Integer> allPossibleKFactors(int k) {
            ArrayList<Integer> values = new ArrayList<Integer>();
            for (int a = 0; a <= k; a++) { // 循环 3 的幂
                int powA = (int) Math.pow(3, a);
                for (int b = 0; b <= k; b++) { // 循环 5 的幂
                    int powB = (int) Math.pow(5, b);
                    for (int c = 0; c <= k; c++) { // 循环 7 的幂
                        int powC = (int) Math.pow(7, c);
                        int value = powA * powB * powC;

                        /* 检查溢出。*/
                        if (value < 0 || powA == Integer.MAX_VALUE ||
                                powB == Integer.MAX_VALUE ||
                                powC == Integer.MAX_VALUE) {
                            value = Integer.MAX_VALUE;
                        }
                        values.add(value);
                    }
                }
            }
            return values;
        }
        ```

        这个方法的运行时间是多少？我们有嵌套的 for 循环，每一层都运行 k 次。allPossibleKFactors 的运行时间是 O(k³)。然后，我们对 k³ 个结果排序，耗时 O(k³ log(k³))（等价于 O(k³ log k)）。于是总运行时间是 O(k³ log k)。

        你还可以对它做不少优化（处理整数溢出的方式也有更好的写法），但说实话，这个算法相当慢。我们应该把精力放在重做这个算法上。

        ##### 改进算法

        先来看看我们的结果会是什么样子。

        | 数值 | 分解 | 指数形式 |
        | --- | --- | --- |
        | 1 | - | 3⁰ * 5⁰ * 7⁰ |
        | 3 | 3 | 3¹ * 5⁰ * 7⁰ |
        | 5 | 5 | 3⁰ * 5¹ * 7⁰ |
        | 7 | 7 | 3⁰ * 5⁰ * 7¹ |
        | 9 | 3*3 | 3² * 5⁰ * 7⁰ |
        | 15 | 3*5 | 3¹ * 5¹ * 7⁰ |
        | 21 | 3*7 | 3¹ * 5⁰ * 7¹ |
        | 25 | 5*5 | 3⁰ * 5² * 7⁰ |
        | 27 | 3*9 | 3³ * 5⁰ * 7⁰ |
        | 35 | 5*7 | 3⁰ * 5¹ * 7¹ |
        | 45 | 5*9 | 3² * 5¹ * 7⁰ |
        | 49 | 7*7 | 3⁰ * 5⁰ * 7² |
        | 63 | 3*21 | 3² * 5⁰ * 7¹ |

        问题是：列表里的下一个值是什么？下一个值必定是下面三者之一：

        - 3 * （列表里前面的某个数）

        - 5 * （列表里前面的某个数）

        - 7 * （列表里前面的某个数）

        如果这一点没有立刻让你恍然大悟，可以这样想：不管下一个值（记作 nv）是多少，把它除以 3。那个数之前出现过吗？只要 nv 中含有因子 3，答案就是肯定的。除以 5 和除以 7 也是同样的道理。

        于是我们知道，Aₖ 可以表示成（3、5 或 7）*（{A₁, ..., Aₖ₋₁} 中的某个值）。我们也知道，按定义 Aₖ 就是列表中的下一个数。因此，Aₖ 就是把列表里每个值分别乘以 3、5 或 7 所能得到的、最小的那个“新”数（也就是一个已经在 {A₁, ..., Aₖ₋₁} 中的数）。

        !!! note "注"
            原书此处写作 “a number that it's already in {A₁, ..., Aₖ₋₁}”，与紧随其后的“尚未加入列表的最小数”相矛盾，按上下文应为 “a number that isn't already in {…}”；译文照原文译出，特此说明。

        怎么找 Aₖ 呢？其实我们可以把列表中每个数都乘以 3、5 和 7，然后找出其中还没有被加入列表的最小元素。这个解法是 O(k²)。不差，但我认为还能做得更好。

        与其让 Aₖ 去从列表中“拉”出一个前驱元素（把前面的数都乘以 3、5 和 7），不如把列表中的每个已有的值看成在向后“推”出三个后续的值。也就是说，每个数 Aᵢ 最终都会以下面几种形式出现在列表的后面：

        - 3 * Aᵢ

        - 5 * Aᵢ

        - 7 * Aᵢ

        利用这个想法，我们可以提前做规划。每当我们把一个数 Aᵢ 加入列表，就把 3Aᵢ、5Aᵢ 和 7Aᵢ 保存在某种临时列表里。为了生成 Aᵢ₊₁，我们在这个临时列表里查找最小的值。

        我们的代码是这样的：

        ```java
        int removeMin(Queue<Integer> q) {
            int min = q.peek();
            for (Integer v : q) {
                if (min > v) {
                    min = v;
                }
            }
            while (q.contains(min)) {
                q.remove(min);
            }
            return min;
        }

        void addProducts(Queue<Integer> q, int v) {
            q.add(v * 3);
            q.add(v * 5);
            q.add(v * 7);
        }

        int getKthMagicNumber(int k) {
            if (k < 0) return 0;

            int val = 1;
            Queue<Integer> q = new LinkedList<Integer>();
            addProducts(q, 1);
            for (int i = 0; i < k; i++) {
                val = removeMin(q);
                addProducts(q, val);
            }
            return val;
        }
        ```

        这个算法肯定比我们第一个算法好得多，但它仍然不够完美。

        ##### 最优算法

        为了生成新元素 Aᵢ，我们要在一个链表中查找，其中每个元素都是下面三种之一：

        - 3 * 前一个元素

        - 5 * 前一个元素

        - 7 * 前一个元素

        哪里有我们可以优化掉的多余工作呢？

        假设我们的列表长这样：

        ```text
        q₆ = {7A₁, 5A₂, 7A₂, 7A₃, 3A₄, 5A₄, 7A₄, 5A₅, 7A₅}
        ```

        当我们在这个列表里找最小值时，我们会先检查 7A₁ < min，之后又检查 7A₅ < min。这看起来有点傻，不是吗？既然我们知道 A₁ < A₅，那就只需要检查 7A₁ 就够了。

        如果我们从一开始就按常数因子把这个列表拆开，那么只需要检查 3、5、7 各自倍数中的第一个元素，后面的元素都会更大。

        也就是说，上面那个列表会变成：

        ```text
        Q36 = {3A₆}
        Q56 = {5A₂, 5A₄, 5A₅}
        Q76 = {7A₁, 7A₂, 7A₃, 7A₄, 7A₅}
        ```

        要取最小值，我们只需要看每个队列的队首：

        ```text
        y = min(Q3.head(), Q5.head(), Q7.head())
        ```

        算出 y 之后，我们需要把 3y 插入 Q3、5y 插入 Q5、7y 插入 Q7。不过，只有当这些元素还没有出现在别的列表里时，我们才需要插入它们。

        举个例子，3y 为什么可能已经在某个暂存队列里了呢？如果 y 是从 Q7 里取出来的，那么说明 y = 7x，其中 x 是更小的某个数。如果 7x 是最小值，那说明我们一定已经见过 3x。而我们见到 3x 时做了什么？我们把 7 * 3x 插入了 Q7。注意，7 * 3x = 3 * 7x = 3y。

        换个说法：如果我们从 Q7 取出一个元素，它会形如 7 * 后缀（suffix），并且我们知道 3 * 后缀 和 5 * 后缀 都已经处理过了。在处理 3 * 后缀 时，我们把 7 * 3 * 后缀 插入了某个 Q7；而在处理 5 * 后缀 时，我们知道已经把 7 * 5 * 后缀 插入了 Q7。唯一还没见过的值是 7 * 7 * 后缀，所以我们只需把 7 * 7 * 后缀 插入 Q7。

        让我们用一个例子把这个过程走一遍，把它彻底讲清楚。

        ```text
        初始化：
             Q3 = 3
             Q5 = 5
             Q7 = 7
        取出最小值 = 3。把 3*3 插入 Q3，5*3 插入 Q5，7*3 插入 Q7。
             Q3 = 3*3
             Q5 = 5, 5*3
             Q7 = 7, 7*3
        取出最小值 = 5。3*5 是重复的，因为我们已经做过 5*3。把 5*5 插入 Q5，7*5 插入 Q7。
             Q3 = 3*3
             Q5 = 5*3, 5*5
             Q7 = 7, 7*3, 7*5
        取出最小值 = 7。3*7 和 5*7 都是重复的，因为我们已经做过 7*3 和 7*5。把 7*7 插入 Q7。
             Q3 = 3*3
             Q5 = 5*3, 5*5
             Q7 = 7*3, 7*5, 7*7
        取出最小值 = 3*3 = 9。把 3*3*3 插入 Q3，3*3*5 插入 Q5，3*3*7 插入 Q7。
             Q3 = 3*3*3
             Q5 = 5*3, 5*5, 5*3*3
             Q7 = 7*3, 7*5, 7*7, 7*3*3
        取出最小值 = 5*3 = 15。3*(5*3) 是重复的，因为我们已经做过 5*(3*3)。把 5*5*3 插入 Q5，7*5*3 插入 Q7。
             Q3 = 3*3*3
             Q5 = 5*5, 5*3*3, 5*5*3
             Q7 = 7*3, 7*5, 7*7, 7*3*3, 7*5*3
        取出最小值 = 7*3 = 21。3*(7*3) 和 5*(7*3) 都是重复的，因为我们已经做过 7*(3*3) 和 7*(5*3)。把 7*7*3 插入 Q7。
             Q3 = 3*3*3
             Q5 = 5*5, 5*3*3, 5*5*3
             Q7 = 7*5, 7*7, 7*3*3, 7*5*3, 7*7*3
        ```

        这道题的伪代码如下：

        1. 初始化数组以及队列 Q3、Q5 和 Q7。

        2. 把 1 插入数组。

        3. 分别把 1*3、1*5 和 1*7 插入 Q3、Q5 和 Q7。

        4. 令 x 为 Q3、Q5 和 Q7 中的最小元素。把 x 追加到 magic 中。

        5. 如果 x 是从下面这些队列中找到的：

            - Q3 -> 把 x*3、x*5 和 x*7 分别追加到 Q3、Q5 和 Q7。从 Q3 中移除 x。

            - Q5 -> 把 x*5 和 x*7 追加到 Q5 和 Q7。从 Q5 中移除 x。

            - Q7 -> 只把 x*7 追加到 Q7。从 Q7 中移除 x。

        6. 重复步骤 4 到 6，直到找到 k 个数。

        下面的代码实现了这个算法。

        ```java
        int getKthMagicNumber(int k) {
            if (k < 0) {
                return 0;
            }
            int val = 0;
            Queue<Integer> queue3 = new LinkedList<Integer>();
            Queue<Integer> queue5 = new LinkedList<Integer>();
            Queue<Integer> queue7 = new LinkedList<Integer>();
            queue3.add(1);

            /* 包含第 0 次到第 k 次迭代 */
            for (int i = 0; i <= k; i++) {
                int v3 = queue3.size() > 0 ? queue3.peek() : Integer.MAX_VALUE;
                int v5 = queue5.size() > 0 ? queue5.peek() : Integer.MAX_VALUE;
                int v7 = queue7.size() > 0 ? queue7.peek() : Integer.MAX_VALUE;
                val = Math.min(v3, Math.min(v5, v7));
                if (val == v3) { // 分别入队到队列 3、5、7
                    queue3.remove();
                    queue3.add(3 * val);
                    queue5.add(5 * val);
                } else if (val == v5) { // 分别入队到队列 5、7
                    queue5.remove();
                    queue5.add(5 * val);
                } else if (val == v7) { // 入队到 Q7
                    queue7.remove();
                }
                queue7.add(7 * val); // 总是入队到 Q7
            }
            return val;
        }
        ```

        遇到这道题时，尽最大努力去解它——尽管它真的很难。你可以从暴力解法起步（有挑战性，但没那么绕），然后再开始尝试优化它。或者，试着在数字里找规律。

        你卡住的时候，面试官多半会帮你一把。无论做什么，都不要放弃！把想法说出来，把疑问说出来，把你的思考过程讲清楚。面试官很可能会主动介入来引导你。

        记住，这道题不要求你做到完美。你的表现是与其他候选人比较着评估的。这种刁钻的题目，谁都会卡壳。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../178-马戏团叠塔circus-tower/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.8 马戏团叠塔（Circus Tower）</strong></a>
<a class="section-pager__link section-pager__next" href="../1710-多数元素majority-element/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.10 多数元素（Majority Element）</strong></a>
</nav>
