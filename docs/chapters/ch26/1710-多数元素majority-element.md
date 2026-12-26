---
title: "17.10 多数元素（Majority Element）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.10 多数元素（Majority Element） {#1710-多数元素majority-element}

<div class="chap-meta section-meta"><span>约 1876 字</span><span>阅读约 4 分钟</span><span>表 1</span></div>

**多数元素（majority element）**是指在数组中出现次数超过一半的元素。给定一个正整数数组，找出多数元素。如果没有多数元素，返回 -1。请在 O(N) 时间和 O(1) 空间内完成。

**示例**

输入：1 2 5 9 5 5 5 5 5

输出：5

??? tip "提示（5 条）"
    === "提示 1"

        从暴力解法入手。能不能直接检查每个值，看它是不是**众数元素（majority element）**？

    === "提示 2"

        考虑暴力解法。我们选一个元素，然后统计与之相同和不相同的元素个数，来验证它是不是众数元素。假设对第一个元素，最初的几次检查就发现了 7 个不相同的元素和 3 个相同的元素。还有必要继续检查这个元素吗？

    === "提示 3"

        多数元素一开始未必看起来像多数元素。举例来说，完全可能出现这种情况：多数元素出现在数组的第一个位置，然后接下来八个元素里都不再出现。不过在这种情形下，多数元素会在数组更靠后的位置出现（事实上会在后面出现很多次）。一旦某个元素已经显得“不太可能”成为多数元素，就没有必要继续检查这个特定的实例了。

    === "提示 4"

        还要注意，多数元素必定是某个子数组的多数元素，而任何子数组都不可能有多个多数元素。

    === "提示 5"

        试试这个做法：给定一个元素，从它开始检查，看它是不是某个以它为多数元素的子数组的起点。一旦它变得“不太可能”（出现次数不到一半），就从下一个元素（即该子数组之后的那个元素）开始重新检查。


??? note "查看解答"
    === "概述"

        先从一个例子入手：

        3 1 7 1 3 7 3 7 1 7 7

        这里有一点值得注意：如果多数元素（在这个例子里是 7）在开头出现得比较少，那它在结尾就必须出现得多得多。这是一个很好的观察。

        这道面试题明确要求我们用 O(N) 时间和 O(1) 空间完成。不过，有时候放宽其中一项要求、先把算法写出来，是很有用的。我们试着放宽时间要求，但坚持 O(1) 空间。

    === "解法一（慢）"

        一个简单的做法就是遍历数组，对每个元素都检查一次它是不是多数元素。这需要 O(N²) 时间和 O(1) 空间。

        ```java
        int findMajorityElement(int[] array) {
            for (int x : array) {
                if (validate(array, x)) {
                    return x;
                }
            }
            return -1;
        }

        boolean validate(int[] array, int majority) {
            int count = 0;
            for (int n : array) {
                if (n == majority) {
                    count++;
                }
            }
            return count > array.length / 2;
        }
        ```

        这不符合题目的时间要求，但它可以作为一个起点。我们可以想想怎么优化它。

    === "解法二（最优）"

        我们想一想，这个算法在某个具体例子上到底做了什么。有什么是可以省掉的？

        | 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
        | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
        | 值 | 3 | 1 | 7 | 1 | 1 | 7 | 7 | 3 | 7 | 7 | 7 |

        在第一次验证遍历中，我们选中 3，并验证它是不是多数元素。往下走过几个元素之后，我们仍然只数到一个 3，以及若干个非 3 元素。我们还需要继续检查 3 吗？

        !!! note "注"
            原书此处的示例数组写作 `3 1 7 1 3 7 3 7 1 7 7`，与紧随其后的表格（`3 1 7 1 1 7 7 3 7 7 7`）并不一致；后文的验证过程对应的是表格中的数组。译文按原书原样保留，分析以表格为准。

        一方面，需要。如果数组后面还有一堆 3，3 是可以翻盘的，可以成为多数元素。

        另一方面，其实也不需要。如果 3 真能翻盘，那我们后面在某一轮验证中自然会再次遇到那些 3。我们可以就此终止这次 validate(3)。

        这套逻辑对第一个元素成立，那对下一个元素呢？我们会立刻终止 validate(1)、validate(7)，以此类推。既然这套逻辑对第一个元素没问题，那如果我们把所有后续元素都当作某个新子数组的第一个元素呢？这就意味着 validate(array[1]) 从索引 1 开始，validate(array[2]) 从索引 2 开始，以此类推。

        那会是什么样子？

        ```text
        validate(3)
            看到 3 -> countYes = 1, countNo = 0
            看到 1 -> countYes = 1, countNo = 1
            终止。3 目前不是多数元素。
        validate(1)
            看到 1 -> countYes = 0, countNo = 0
            看到 7 -> countYes = 1, countNo = 1
            终止。1 目前不是多数元素。
        validate(7)
            看到 7 -> countYes = 1, countNo = 0
            看到 1 -> countYes = 1, countNo = 1
            终止。7 目前不是多数元素。
        validate(1)
            看到 1 -> countYes = 1, countNo = 0
            看到 1 -> countYes = 2, countNo = 0
            看到 7 -> countYes = 2, countNo = 1
            看到 7 -> countYes = 2, countNo = 1
            终止。1 目前不是多数元素。
        validate(1)
            看到 1 -> countYes = 1, countNo = 0
            看到 7 -> countYes = 1, countNo = 1
            终止。1 目前不是多数元素。
        validate(7)
            看到 7 -> countYes = 1, countNo = 0
            看到 7 -> countYes = 2, countNo = 0
            看到 3 -> countYes = 2, countNo = 1
            看到 7 -> countYes = 3, countNo = 1
            看到 7 -> countYes = 4, countNo = 1
            看到 7 -> countYes = 5, countNo = 1
        ```

        !!! note "注"
            上面这段验证记录里有两处计数笔误：第二段 `validate(1)` 的第一次计数印作 `countYes = 0`（应为 1）；第四段 `validate(1)` 的最后一行印作 `countNo = 1`（应为 2）。译文照原书保留。

        到这一步，我们能确定 7 就是多数元素吗？不一定。我们已经排除了这个 7 之前的所有内容，也排除了它之后的所有内容。但也有可能根本不存在多数元素。一次从头开始的 validate(7) 快速验证，就能确认 7 是否真的是多数元素。这次验证将花 O(N) 时间，而这也正是我们的**最佳可想象运行时间（Best Conceivable Runtime）**。因此，这次最终验证不会影响总运行时间。

        这已经不错了，但我们看看能不能再快一点。我们应该注意到，有些元素被反复“检查”了。能避免这种重复吗？看第一次 validate(3)。它在子数组 [3, 1] 之后就失败了，因为 3 不是多数元素。但正因为只要有元素不是多数元素，validate 就会立即失败，所以这也意味着那个子数组里也不可能有别的元素是多数元素。按照我们前面的逻辑，我们不需要再调用 validate(1)。我们知道 1 出现的次数没有超过一半。如果它真是多数元素，它后面还会冒出来的。

        我们再来试一次，看看效果如何。

        ```text
        validate(3)
            看到 3 -> countYes = 1, countNo = 0
            看到 1 -> countYes = 1, countNo = 1
            终止。3 目前不是多数元素。
        跳过 1
        validate(7)
            看到 7 -> countYes = 1, countNo = 0
            看到 1 -> countYes = 1, countNo = 1
            终止。7 目前不是多数元素。
        跳过 1
        validate(1)
            看到 1 -> countYes = 1, countNo = 0
            看到 7 -> countYes = 1, countNo = 1
            终止。1 目前不是多数元素。
        跳过 7
        validate(7)
            看到 7 -> countYes = 1, countNo = 0
            看到 3 -> countYes = 1, countNo = 1
            终止。7 目前不是多数元素。
        跳过 3
        validate(7)
            看到 7 -> countYes = 1, countNo = 0
            看到 7 -> countYes = 2, countNo = 0
            看到 7 -> countYes = 3, countNo = 0
        ```

        很好！我们得到了正确的答案。但我们只是运气好吗？

        我们应该停下来想一想，这个算法到底在做什么。

        1. 我们从 [3] 开始，不断扩展子数组，直到 3 不再是多数元素。我们在 [3, 1] 处失败。失败的那一刻，这个子数组里不可能有多数元素。
        2. 然后我们来到 [7]，一直扩展到 [7, 1]。我们再次终止，那个子数组里不可能有任何元素是多数元素。
        3. 我们移到 [1]，扩展到 [1, 7]。我们终止。那里不可能有多数元素。
        4. 我们来到 [7]，扩展到 [7, 3]。我们终止。那里不可能有多数元素。
        5. 我们来到 [7]，一直扩展到数组末尾：[7, 7, 7]。我们找到了多数元素（现在必须去验证它）。

        每次我们终止 validate 步骤时，该子数组都没有多数元素。这意味着非 7 的个数至少和 7 的个数一样多。虽然我们实质上是在把这段子数组从原数组中“拿掉”，但多数元素仍然会在数组剩下的部分里出现——并且仍然保持多数地位。因此，在某个时刻，我们一定能找到多数元素。

        我们的算法现在可以跑两遍：一遍找出可能的多数元素，另一遍验证它。我们不再用两个变量来计数（countYes 和 countNo），而是只用一个 count 变量，做加法和减法。

        ```java
        int findMajorityElement(int[] array) {
            int candidate = getCandidate(array);
            return validate(array, candidate) ? candidate : -1;
        }

        int getCandidate(int[] array) {
            int majority = 0;
            int count = 0;
            for (int n : array) {
                if (count == 0) { // 之前那一组里没有多数元素
                    majority = n;
                }
                if (n == majority) {
                    count++;
                } else {
                    count--;
                }
            }
            return majority;
        }

        boolean validate(int[] array, int majority) {
            int count = 0;
            for (int n : array) {
                if (n == majority) {
                    count++;
                }
            }
            return count > array.length / 2;
        }
        ```

        这个算法运行时间为 O(N)，空间为 O(1)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../179-第-k-个倍数kth-multiple/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.9 第 k 个倍数（Kth Multiple）</strong></a>
<a class="section-pager__link section-pager__next" href="../1711-单词距离word-distance/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.11 单词距离（Word Distance）</strong></a>
</nav>
