---
title: "17.3 随机集合（Random Set）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.3 随机集合（Random Set） {#173-随机集合random-set}

<div class="chap-meta section-meta"><span>约 475 字</span><span>阅读约 1 分钟</span></div>

写一个方法，从大小为 n 的数组中随机生成一个由 m 个整数组成的集合。每个元素被选中的概率必须相等。

??? tip "提示（2 条）"
    === "提示 1"

        如果你还没做过，先解第 186 页的 17.2。

    === "提示 2"

        用递归试试。假设你已经有一个算法，能从 n - 1 个元素中取出大小为 m 的子集。你能否设计一个算法，从 n 个元素中取出大小为 m 的子集？


??? note "查看解答"
    === "解答"

        #### 解法

        与前面那道类似的题（第 531 页的 17.2 题）一样，我们可以用“基本情况与构建法”递归地来看这道题。

        假设已经有一个算法，能从大小为 n - 1 的数组中随机取出 m 个元素。怎样用它从大小为 n 的数组中随机取出 m 个元素呢？

        我们可以先从数组的前 n - 1 个元素中随机取出一个大小为 m 的**子集（subset）**。然后只需决定要不要把 array[n] 放进这个子集（若放进去，就要从子集里随机踢出一个元素）。一个简单的做法是：在 0 到 n 之间随机取一个数 k。如果 k < m，就把 array[n] 放进 subset[k]。这样既能“公平地”（也就是按比例的概率）把 array[n] 插入子集，又能“公平地”从子集中移除一个随机元素。

        这个递归算法的伪代码如下：

        ```java
        int[] pickMRecursively(int[] original, int m, int i) {
            if (i + 1 == m) { // 基本情况
                /* 返回 original 的前 m 个元素 */
            } else if (i + 1 > m) {
                int[] subset = pickMRecursively(original, m, i - 1);
                int k = 0 到 i 之间（含两端）的随机值
                if (k < m) {
                    subset[k] = original[i];
                }
                return subset;
            }
            return null;
        }
        ```

        写成迭代版本还要更干净。在这种做法里，我们先把 subset 初始化成 original 的前 m 个元素。然后从第 m 个元素开始遍历数组，只要 k < m，就把 array[i] 插到子集中（随机的）位置 k 上。

        ```java
        int[] pickMIteratively(int[] original, int m) {
            int[] subset = new int[m];

            /* 用 original 数组的前一部分填充 subset 数组 */
            for (int i = 0; i < m; i++) {
                subset[i] = original[i];
            }

            /* 遍历 original 数组的剩余部分。 */
            for (int i = m; i < original.length; i++) {
                int k = rand(0, i); // 0 到 i 之间（含两端）的随机数
                if (k < m) {
                    subset[k] = original[i];
                }
            }

            return subset;
        }
        ```

        毫不意外，这两个解法都与打乱数组的算法非常相似。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../172-洗牌shuffle/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.2 洗牌（Shuffle）</strong></a>
<a class="section-pager__link section-pager__next" href="../174-缺失的数字missing-number/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.4 缺失的数字（Missing Number）</strong></a>
</nav>
