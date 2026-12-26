---
title: "17.23 最大黑方块（Max Black Square）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.23 最大黑方块（Max Black Square） {#1723-最大黑方块max-black-square}

<div class="chap-meta section-meta"><span>约 893 字</span><span>阅读约 2 分钟</span><span>图 1</span></div>

想象你有一个方阵，每个格子（像素）要么是黑色要么是白色。设计一个算法，找出四条边都由黑色像素填满的最大子方阵。

??? tip "提示（6 条）"
    === "提示 1"

        从暴力解法（brute force）入手。你能先尝试可能的最大正方形吗？

    === "提示 2"

        可能的最大正方形是 N×N。所以，如果你先试这个正方形并且它成立，那么你就知道自己已经找到了最好的正方形。否则，你可以再试次小的正方形。

    === "提示 3"

        描述一下暴力解法的运行时间。

    === "提示 4"

        你能做预处理（preprocessing）来优化这个解法吗？

    === "提示 5"

        你应该能做到 O(N³) 时间，其中 N 是正方形一边的长度。

    === "提示 6"

        当你检查某个正方形是否有效（四周边框全黑）时，你要看某个坐标上方（或下方）以及左侧（或右侧）有多少黑色像素。你能预处理出给定格子之上和之左的黑色像素数量吗？


??? note "查看解答"
    === "解答"

        #### 解法

        和许多题一样，这道题有简单解法和困难解法。我们把两种解法都过一遍。

        ##### “简单”解法：O(N⁴)

        我们知道，可能的最大方块边长就是 N，而 N×N 的方块只有一种可能。我们可以很轻松地检查这个方块，找到就返回。

        如果找不到 N×N 的方块，那就退而求其次，试更小的子方阵（subsquare）：(N-1) × (N-1)。我们遍历这个尺寸的所有方块，返回找到的第一个。接着对 N-2、N-3 依此类推。由于我们是按尺寸递减的顺序搜索的，所以第一个找到的方块一定就是最大的那个。

        我们的代码是这样写的：

        ```java
        Subsquare findSquare(int[][] matrix) {
            for (int i = matrix.length; i >= 1; i--) {
                Subsquare square = findSquareWithSize(matrix, i);
                if (square != null) return square;
            }
            return null;
        }
        Subsquare findSquareWithSize(int[][] matrix, int squareSize) {
            /* 在一条长度为 N 的边上，长度为 sz 的方块共有 (N - sz + 1) 个。 */
            int count = matrix.length - squareSize + 1;

            /* 遍历所有边长为 squareSize 的方块。 */
            for (int row = 0; row < count; row++) {
                for (int col = 0; col < count; col++) {
                    if (isSquare(matrix, row, col, squareSize)) {
                        return new Subsquare(row, col, squareSize);
                    }
                }
            }
            return null;
        }

        boolean isSquare(int[][] matrix, int row, int col, int size) {
            // 检查上边界和下边界。
            for (int j = 0; j < size; j++){
                if (matrix[row][col+j] == 1) {
                    return false;
                }
                if (matrix[row+size-1][col+j] == 1){
                    return false;
                }
            }

            // 检查左边界和右边界。
            for (int i = 1; i < size - 1; i++){
                if (matrix[row+i][col] == 1){
                    return false;
                }
                if (matrix[row+i][col+size-1] == 1) {
                    return false;
                }
            }
            return true;
        }
        ```

        ##### 预处理解法：O(N³)

        上面这个“简单”解法之所以慢，很大一部分原因在于：每次检查一个候选方块，我们都要花 O(N) 的时间。做一点**预处理（pre-processing）**，我们就能把 `isSquare` 的时间降到 O(1)，整个算法的运行时间也随之降到 O(N³)。

        如果分析一下 `isSquare` 到底做了什么，就会发现它需要知道的全部信息无非是：某些格子的右边以及下边，连续 squareSize 个格子是不是全为零。我们可以用直截了当的迭代方式把这些数据预先算出来。

        我们从右往左、从下往上遍历。在每个格子上做如下计算：

        ```text
        如果 A[r][c] 是白色，则右侧零的个数和下方零的个数都为 0
        否则 A[r][c].zerosRight = A[r][c + 1].zerosRight + 1
             A[r][c].zerosBelow = A[r + 1][c].zerosBelow + 1
        ```

        下面是一个可能矩阵上这些值的例子。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p620.jpg" alt="图（原书 PDF 第 620 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 620 页）：左表为每个格子的（右侧零的个数，下方零的个数），右表为原矩阵</figcaption>
        </figure>

        ```text
            （右侧 0 的个数，下方 0 的个数）              原矩阵
            ┌──────┬──────┬──────┐              ┌───┬───┬───┐
            │ 0,0  │ 1,3  │ 0,0  │              │ W │ B │ W │
            ├──────┼──────┼──────┤              ├───┼───┼───┤
            │ 2,2  │ 1,2  │ 0,0  │              │ B │ B │ W │
            ├──────┼──────┼──────┤              ├───┼───┼───┤
            │ 2,1  │ 1,1  │ 0,0  │              │ B │ B │ W │
            └──────┴──────┴──────┘              └───┴───┴───┘
        ```

        *图：预处理得到的（右侧零的个数，下方零的个数）与原矩阵的对照。*

        现在，`isSquare` 方法不再需要遍历 O(N) 个元素，只要检查四个角上的 zerosRight 和 zerosBelow 就够了。

        这个算法的代码如下。注意，除了多调用一次 `processMatrix`、以及之后改用一种新的数据类型之外，`findSquare` 与 `findSquareWithSize` 和前面是一样的。

        ```java
        public class SquareCell {
            public int zerosRight = 0;
            public int zerosBelow = 0;
            /* 声明、getter、setter */
        }
        Subsquare findSquare(int[][] matrix) {
            SquareCell[][] processed = processSquare(matrix);
            for (int i = matrix.length; i >= 1; i--) {
                Subsquare square = findSquareWithSize(processed, i);
                if (square != null) return square;
            }
            return null;
        }
        Subsquare findSquareWithSize(SquareCell[][] processed, int size) {
            /* 与第一个算法相同 */
        }
        boolean isSquare(SquareCell[][] matrix, int row, int col, int sz) {
            SquareCell topLeft = matrix[row][col];
            SquareCell topRight = matrix[row][col + sz - 1];
            SquareCell bottomLeft = matrix[row + sz - 1][col];

            /* 依次检查上、左、右、下四条边。 */
            if (topLeft.zerosRight < sz || topLeft.zerosBelow < sz ||
                    topRight.zerosBelow < sz || bottomLeft.zerosRight < sz) {
                return false;
            }
            return true;
        }
        SquareCell[][] processSquare(int[][] matrix) {
            SquareCell[][] processed =
                new SquareCell[matrix.length][matrix.length];

            for (int r = matrix.length - 1; r >= 0; r--) {
                for (int c = matrix.length - 1; c >= 0; c--) {
                    int rightZeros = 0;
                    int belowZeros = 0;
                    // 只有黑色格子才需要处理
                    if (matrix[r][c] == 0) {
                        rightZeros++;
                        belowZeros++;
                        // 右边相邻的格子在同一行上
                        if (c + 1 < matrix.length) {
                            SquareCell previous = processed[r][c + 1];
                            rightZeros += previous.zerosRight;
                        }
                        if (r + 1 < matrix.length) {
                            SquareCell previous = processed[r + 1][c];
                            belowZeros += previous.zerosBelow;
                        }
                    }
                    processed[r][c] = new SquareCell(rightZeros, belowZeros);
                }
            }
            return processed;
        }
        ```

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1722-单词转换word-transformer/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.22 单词转换（Word Transformer）</strong></a>
<a class="section-pager__link section-pager__next" href="../1724-最大子矩阵max-submatrix/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.24 最大子矩阵（Max Submatrix）</strong></a>
</nav>
