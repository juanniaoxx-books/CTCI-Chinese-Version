---
title: "16.19 池塘大小（Pond Sizes）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.19 池塘大小（Pond Sizes） {#1619-池塘大小pond-sizes}

<div class="chap-meta section-meta"><span>约 1110 字</span><span>阅读约 3 分钟</span></div>

有一个整数矩阵代表一块土地，其中某个位置的值表示该处的海拔高度。值为零表示水。池塘是指由垂直、水平或对角线方向相连的水域。池塘的大小就是相连的水格总数。写一个方法，计算矩阵中所有池塘的大小。

**示例**

输入：

```text
0 2 1 0
0 1 0 1
1 1 0 1
0 1 0 1
```

输出：2, 4, 1（顺序不限）

??? tip "提示（4 条）"
    === "提示 1"

        如果给你一个水格的横坐标和纵坐标，你怎样才能找出与它相连的所有水域？

    === "提示 2"

        试试用递归来统计水格的数量。

    === "提示 3"

        你怎样才能确保自己不会重复访问同一批格子？想一想图上的广度优先搜索或深度优先搜索是怎么工作的。

    === "提示 4"

        在 N×N 的矩阵上，你的算法应当是 O(N²) 的。如果你的算法不是，就要想一想：是你把运行时间算错了，还是你的算法本身不够优？


??? note "查看解答"
    === "解答"

        #### 解法

        我们首先能想到的就是遍历整个数组。找水很容易：只要值是 0，那就是水。

        给定一个水格，我们怎么计算附近有多少水呢？如果这个格子不与任何值为 0 的格子相邻，那么这个池塘的大小就是 1。如果相邻，我们就需要把相邻的格子加进来，再加上与这些格子相邻的所有水格。当然，我们要小心不要重复计算任何格子。这可以用改造过的**广度优先搜索（breadth-first search）**或**深度优先搜索（depth-first search）**来做。一旦访问了某个格子，就把它永久标记为已访问。

        对每个格子，我们需要检查八个相邻的格子。我们可以一行行地写代码，分别检查上、下、左、右以及四个对角格子。不过，用循环来做更简单。

        ```java
        ArrayList<Integer> computePondSizes(int[][] land) {
            ArrayList<Integer> pondSizes = new ArrayList<Integer>();
            for (int r = 0; r < land.length; r++) {
                for (int c = 0; c < land[r].length; c++) {
                    if (land[r][c] == 0) { // 可选。不写也会返回。
                        int size = computeSize(land, r, c);
                        pondSizes.add(size);
                    }
                }
            }
            return pondSizes;
        }

        int computeSize(int[][] land, int row, int col) {
            /* 越界或已访问。 */
            if (row < 0 || col < 0 || row >= land.length || col >= land[row].length ||
                    land[row][col] != 0) { // 已访问或不是水
                return 0;
            }
            int size = 1;
            land[row][col] = -1; // 标记为已访问
            for (int dr = -1; dr <= 1; dr++) {
                for (int dc = -1; dc <= 1; dc++) {
                    size += computeSize(land, row + dr, col + dc);
                }
            }
            return size;
        }
        ```

        这里，我们通过把格子的值设为 -1 来标记它已被访问。这样一来，只要一行代码（`land[row][col] != 0`）就能同时判断出该值是有效的干地还是已经被访问过。无论哪种情况，返回值都是 0。

        你可能还会注意到，这个 for 循环遍历了九个格子，而不是八个。它把当前格子也算进去了。我们可以在循环里加一行，在 `dr == 0` 且 `dc == 0` 时不递归。但这其实省不了什么。为了省掉一次递归调用，我们反而要在八个格子上白白执行这个 if 语句。而且那次递归调用本来也会立刻返回，因为该格子已经被标记为已访问了。

        如果你不喜欢修改输入的矩阵，可以另外创建一个表示已访问的矩阵。

        ```java
        ArrayList<Integer> computePondSizes(int[][] land) {
            boolean[][] visited = new boolean[land.length][land[0].length];
            ArrayList<Integer> pondSizes = new ArrayList<Integer>();
            for (int r = 0; r < land.length; r++) {
                for (int c = 0; c < land[r].length; c++) {
                    int size = computeSize(land, visited, r, c);
                    if (size > 0) {
                        pondSizes.add(size);
                    }
                }
            }
            return pondSizes;
        }

        int computeSize(int[][] land, boolean[][] visited, int row, int col) {
            /* 越界或已访问。 */
            if (row < 0 || col < 0 || row >= land.length || col >= land[row].length ||
                    visited[row][col] || land[row][col] != 0) {
                return 0;
            }
            int size = 1;
            visited[row][col] = true;
            for (int dr = -1; dr <= 1; dr++) {
                for (int dc = -1; dc <= 1; dc++) {
                    size += computeSize(land, visited, row + dr, col + dc);
                }
            }
            return size;
        }
        ```

        两种实现的时间复杂度都是 O(WH)，其中 W 是矩阵的宽度，H 是矩阵的高度。

        !!! note "注"
            很多人会说“O(N)”或“O(N²)”，好像 N 有什么天然固定的含义似的。其实没有。假设这是一个方阵，你可以把运行时间描述为 O(N)，也可以描述为 O(N²)。两种说法都对，取决于你说的 N 指什么。如果 N 是一条边的长度，运行时间就是 O(N²)；如果 N 是格子的数量，那就是 O(N)。说 N 的时候一定要清楚它指的是什么。事实上，只要 N 的含义有任何歧义，干脆就别用 N，这样反而更稳妥。

        有人会把运行时间错算成 O(N⁴)，理由是 computeSize 方法最长可能要花 O(N²) 的时间，而你可能调用它多达 O(N²) 次（而且显然还默认了这是一个 N×N 的矩阵）。这两句话基本上都成立，但你不能直接把两者乘起来。因为单次调用 computeSize 变得越贵，它被调用的次数就越少。

        举个例子，假设第一次调用 computeSize 就遍历了整个矩阵。那可能花了 O(N²) 的时间，但此后我们再也不会调用 computeSize 了。

        另一种算法是去想每个格子被这两种调用“碰”了多少次。每个格子会被 computePondSizes 函数碰一次。此外，一个格子还可能被它的每个相邻格子各碰一次。每个格子被碰的次数仍然是常数。因此，在 N×N 的矩阵上，总运行时间是 O(N²)；更一般地说是 O(WH)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1618-模式匹配pattern-matching/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.18 模式匹配（Pattern Matching）</strong></a>
<a class="section-pager__link section-pager__next" href="../1620-t9t9/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.20 T9（T9）</strong></a>
</nav>
