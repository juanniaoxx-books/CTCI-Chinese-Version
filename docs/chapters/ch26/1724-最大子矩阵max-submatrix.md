---
title: "17.24 最大子矩阵（Max Submatrix）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.24 最大子矩阵（Max Submatrix） {#1724-最大子矩阵max-submatrix}

<div class="chap-meta section-meta"><span>约 1407 字</span><span>阅读约 3 分钟</span><span>图 2</span></div>

给定一个由正整数和负整数组成的 N×N 矩阵，写代码找出和最大的子矩阵。

??? tip "提示（9 条）"
    === "提示 1"

        从**暴力解法（brute force）**入手。

    === "提示 2"

        暴力解法要求我们不断地计算每个矩阵的和。能优化吗？

    === "提示 3"

        你能做某种预计算，让**子矩阵（submatrix）**求和变成 O(1) 吗？

    === "提示 4"

        如果你预计算了从左上角一直到每个单元格的子矩阵和呢？算这个要花多长时间？如果算出来了，你能不能以 O(1) 时间求出任意子矩阵的和？

    === "提示 5"

        如果你能预计算出从左上角到每个单元格的和，就可以用它以 O(1) 时间求出任意子矩阵的和。想象某个子矩阵。完整的预计算和会包含这个子矩阵、紧挨在它上方的一块条状区域（C）、它左侧的一块条状区域（B），以及左上方的一块矩形区域（A）。你怎样才能只算出 D 的和？ *图（原书 PDF 第 695 页）：子矩阵求和示意图，A、B、C、D 四个区域与 x1、x2、y1、y2 四条边界线*

    === "提示 6"

        只有 D 的和等于 `sum(A&B&C&D) - sum(A&B) - sum(A&C) + sum(A)`。

    === "提示 7"

        借助预处理，你应该能把运行时间做到 O(N⁴)。你能做得更快吗？

    === "提示 8"

        假设这只是一个一维数组。我们要怎样算出和最大的子数组？这道题的解法参见 16.17。

    === "提示 9"

        假设我只要求你找出从第 r1 行开始、到第 r2 行结束的最大子矩阵，你要怎样才能最有效地做到？（参见上一条提示。）如果我现在要你找出从 r1 到 (r2+2) 的最大子数组，你能高效地完成吗？


??? note "查看解答"
    === "解答"

        #### 解法

        这道题有很多种切入方式。我们先从暴力解法开始，然后再基于它做优化。

        ##### 暴力解法：O(N⁶)

        和许多“求最大”类问题一样，这道题有一个直截了当的暴力解法：遍历所有可能的子矩阵，计算它们的和，找出其中最大的。

        要遍历所有可能的子矩阵（不重复），我们只需要遍历所有有序的行对，再遍历所有有序的列对。

        这个解法是 O(N⁶)，因为我们要遍历 O(N⁴) 个子矩阵，而计算每个子矩阵的面积需要 O(N²) 的时间。

        ```java
        SubMatrix getMaxMatrix(int[][] matrix) {
            int rowCount = matrix.length;
            int columnCount = matrix[0].length;
            SubMatrix best = null;
            for (int row1 = 0; row1 < rowCount; row1++) {
                for (int row2 = row1; row2 < rowCount; row2++) {
                    for (int col1 = 0; col1 < columnCount; col1++) {
                        for (int col2 = col1; col2 < columnCount; col2++) {
                            int sum = sum(matrix, row1, col1, row2, col2);
                            if (best == null || best.getSum() < sum) {
                                best = new SubMatrix(row1, col1, row2, col2, sum);
                            }
                        }
                    }
                }
            }
            return best;
        }
        int sum(int[][] matrix, int row1, int col1, int row2, int col2) {
            int sum = 0;
            for (int r = row1; r <= row2; r++) {
                for (int c = col1; c <= col2; c++) {
                    sum += matrix[r][c];
                }
            }
            return sum;
        }
        public class SubMatrix {
            private int row1, row2, col1, col2, sum;
            public SubMatrix(int r1, int c1, int r2, int c2, int sm) {
                row1 = r1;
                col1 = c1;
                row2 = r2;
                col2 = c2;
                sum = sm;
            }

            public int getSum() {
                return sum;
            }
        }
        ```

        把求和的代码单独抽成一个函数是很好的习惯，因为这段代码相对独立。

        ##### 动态规划解法：O(N⁴)

        注意，前面那个解法之所以慢了 O(N²) 倍，仅仅是因为计算矩阵的和太慢。我们能把计算面积的时间降下来吗？可以！事实上，我们可以把 `computeSum` 的时间降到 O(1)。

        考虑下面这个矩形：

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p623.jpg" alt="图（原书 PDF 第 623 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 623 页）：从原点到 (x2, y2) 的大矩形被 x1、y1 切成 A、B、C、D 四块，D 为右下角那块</figcaption>
        </figure>

        ```text
                              x1              x2
                ┌───────────────┬───────────────┬────────────┐
                │               │               │            │
           y1   │       A       │       C       │            │
                ├───────────────┼───────────────┤            │
           y2   │       B       │       D       │            │
                └───────────────┴───────────────┴────────────┘
        ```

        *图：被 x1、x2、y1、y2 切分出的四个子矩形 A、B、C、D。*

        假设我们已经知道下面这些值：

        ```text
        ValD = area(point(0, 0) -> point(x2, y2))
        ValC = area(point(0, 0) -> point(x2, y1))
        ValB = area(point(0, 0) -> point(x1, y2))
        ValA = area(point(0, 0) -> point(x1, y1))
        ```

        每一个 Val* 都从原点出发，结束于某个子矩形的右下角。

        有了这些值，我们就可以知道：

        ```text
        area(D) = ValD - area(A union C) - area(A union B) + area(A)
        ```

        或者，换个写法：

        ```text
        area(D) = ValD - ValB - ValC + ValA
        ```

        对矩阵中的所有点，我们都可以用类似的逻辑高效地算出这些值：

        ```text
        Val(x, y) = Val(x-1, y) + Val(y-1, x) - Val(x-1, y-1) + M[x][y]
        ```

        !!! note "注"
            原书此处写作 `Val(y-1, x)`，按上下文递推式应为 `Val(x, y-1)`；译文照原样保留。

        我们可以先把所有这些值预计算出来，然后就能高效地找出最大子矩阵。

        下面的代码实现了这个算法。

        ```java
        SubMatrix getMaxMatrix(int[][] matrix) {
            SubMatrix best = null;
            int rowCount = matrix.length;
            int columnCount = matrix[0].length;
            int[][] sumThrough = precomputeSums(matrix);

            for (int row1 = 0; row1 < rowCount; row1++) {
                for (int row2 = row1; row2 < rowCount; row2++) {
                    for (int col1 = 0; col1 < columnCount; col1++) {
                        for (int col2 = col1; col2 < columnCount; col2++) {
                            int sum = sum(sumThrough, row1, col1, row2, col2);
                            if (best == null || best.getSum() < sum) {
                                best = new SubMatrix(row1, col1, row2, col2, sum);
                            }
                        }
                    }
                }
            }
            return best;
        }
        int[][] precomputeSums(int[][] matrix) {
            int[][] sumThrough = new int[matrix.length][matrix[0].length];
            for (int r = 0; r < matrix.length; r++) {
                for (int c = 0; c < matrix[0].length; c++) {
                    int left = c > 0 ? sumThrough[r][c - 1] : 0;
                    int top = r > 0 ? sumThrough[r - 1][c] : 0;
                    int overlap = r > 0 && c > 0 ? sumThrough[r-1][c-1] : 0;
                    sumThrough[r][c] = left + top - overlap + matrix[r][c];
                }
            }
            return sumThrough;
        }
        int sum(int[][] sumThrough, int r1, int c1, int r2, int c2) {
            int topAndLeft = r1 > 0 && c1 > 0 ? sumThrough[r1-1][c1-1] : 0;
            int left = c1 > 0 ? sumThrough[r2][c1 - 1] : 0;
            int top = r1 > 0 ? sumThrough[r1 - 1][c2] : 0;
            int full = sumThrough[r2][c2];
            return full - left - top + topAndLeft;
        }
        ```

        这个算法需要 O(N⁴) 时间，因为它要遍历每一对行和每一对列。

        ##### 优化解法：O(N³)

        信不信由你，还存在更优的解法。如果有 R 行、C 列，我们可以在 O(R²C) 时间内解决。

        回想一下**最大子数组（maximum subarray）**问题的解法：“给定一个整数数组，找出和最大的子数组。”我们可以在 O(N) 时间内求出最大子数组。这里我们要借用这个解法。

        每个子矩阵都可以表示成一段连续的行加上一段连续的列。如果我们枚举每一段连续的行，那么对每一段行，我们只需要再找出能给出最大和的那组列。也就是说：

        ```text
        maxSum = 0
        foreach rowStart in rows
            foreach rowEnd in rows
                /* 固定 rowStart 与 rowEnd 作为矩阵的上、下边界时，可能有很多子矩阵。
                 * 请找出能给出最大和的 colStart 与 colEnd 边界。 */
                maxSum = max(runningMaxSum, maxSum)
        return maxSum
        ```

        现在的问题是：怎样高效地找出“最好的” colStart 和 colEnd？

        想象这样一个子矩阵：

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p625.jpg" alt="图（原书 PDF 第 625 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 625 页）：4×5 的样例矩阵，rowStart 标在第一行上方，rowEnd 标在最后一行下方</figcaption>
        </figure>

        ```text
                            rowStart
                ┌────┬────┬────┬────┬────┐
                │  9 │ -8 │  1 │  3 │ -2 │
                ├────┼────┼────┼────┼────┤
                │ -3 │  7 │  6 │ -2 │  4 │
                ├────┼────┼────┼────┼────┤
                │  6 │ -4 │ -4 │  8 │ -7 │
                ├────┼────┼────┼────┼────┤
                │ 12 │ -5 │  3 │  9 │ -5 │
                └────┴────┴────┴────┴────┘
                            rowEnd
        ```

        *图：一道样例子矩阵，rowStart 为第一行，rowEnd 为最后一行。*

        给定 rowStart 和 rowEnd，我们想找出能给出最大可能和的 colStart 和 colEnd。为此，我们可以把各列分别求和，然后套用本题开头解释过的 `maximumSubArray` 函数。

        对前面这个例子，最大子数组是第一列到第四列。这意味着最大子矩阵是从 (rowStart, 第一列) 到 (rowEnd, 第四列)。

        现在我们的伪代码大致如下。

        ```text
        maxSum = 0
        foreach rowStart in rows
            foreach rowEnd in rows
                foreach col in columns
                    partialSum[col] = sum of matrix[rowStart, col] through matrix[rowEnd, col]
                runningMaxSum = maxSubArray(partialSum)
                maxSum = max(runningMaxSum, maxSum)
        return maxSum
        ```

        第 5 行和第 6 行的求和需要 R*C 时间（因为它要从 rowStart 迭代到 rowEnd），所以我们得到的运行时间是 O(R³C)。还没完。

        在第 5 行和第 6 行里，我们基本上是在从头累加 a[0]...a[i]，而外层 for 循环的上一次迭代其实已经累加过 a[0]...a[i-1] 了。把这部分重复劳动去掉吧。

        ```text
        maxSum = 0
        foreach rowStart in rows
            clear array partialSum
            foreach rowEnd in rows
                foreach col in columns
                    partialSum[col] += matrix[rowEnd, col]
                runningMaxSum = maxSubArray(partialSum)
            maxSum = max(runningMaxSum, maxSum)
        return maxSum
        ```

        完整代码是这样的：

        ```java
        SubMatrix getMaxMatrix(int[][] matrix) {
            int rowCount = matrix.length;
            int colCount = matrix[0].length;
            SubMatrix best = null;

            for (int rowStart = 0; rowStart < rowCount; rowStart++) {
                int[] partialSum = new int[colCount];

                for (int rowEnd = rowStart; rowEnd < rowCount; rowEnd++) {
                    /* 把第 rowEnd 行的值加进来。 */
                    for (int i = 0; i < colCount; i++) {
                        partialSum[i] += matrix[rowEnd][i];
                    }

                    Range bestRange = maxSubArray(partialSum, colCount);
                    if (best == null || best.getSum() < bestRange.sum) {
                        best = new SubMatrix(rowStart, bestRange.start, rowEnd,
                                             bestRange.end, bestRange.sum);
                    }
                }
            }
            return best;
        }

        Range maxSubArray(int[] array, int N) {
            Range best = null;
            int start = 0;
            int sum = 0;

            for (int i = 0; i < N; i++) {
                sum += array[i];
                if (best == null || sum > best.sum) {
                    best = new Range(start, i, sum);
                }

                /* 如果 running_sum 小于 0，再往下接这一串就没有意义了。重置。 */
                if (sum < 0) {
                    start = i + 1;
                    sum = 0;
                }
            }
            return best;
        }

        public class Range {
            public int start, end, sum;
            public Range(int start, int end, int sum) {
                this.start = start;
                this.end = end;
                this.sum = sum;
            }
        }
        ```

        这是一道极其复杂的问题。在面试中，如果没有面试官的大量帮助，你不会被指望能完整解出这道题。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1723-最大黑方块max-black-square/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.23 最大黑方块（Max Black Square）</strong></a>
<a class="section-pager__link section-pager__next" href="../1725-单词矩形word-rectangle/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.25 单词矩形（Word Rectangle）</strong></a>
</nav>
