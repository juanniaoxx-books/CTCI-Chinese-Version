---
title: "16.22 兰顿蚂蚁（Langton&#x27;s Ant）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.22 兰顿蚂蚁（Langton's Ant） {#1622-兰顿蚂蚁langtons-ant}

<div class="chap-meta section-meta"><span>约 1745 字</span><span>阅读约 4 分钟</span></div>

一只蚂蚁坐在由白色方格和黑色方格组成的无限大网格上。它一开始面朝右。每一步，它做如下操作：

(1) 在白格上，翻转该格的颜色，向右（顺时针）旋转 90 度，然后向前移动一个单位。

(2) 在黑格上，翻转该格的颜色，向左（逆时针）旋转 90 度，然后向前移动一个单位。

写一个程序，模拟蚂蚁的前 K 步移动，并把最终的棋盘以网格形式打印出来。注意，你并没有拿到表示网格的数据结构。这个东西需要你自己设计。你的方法唯一的输入是 K。你应当打印出最终网格，不返回任何内容。方法签名可能类似 `void printKMoves(int K)`。

??? tip "提示（9 条）"
    === "提示 1"

        难对付的地方是无限大的网格。你有哪些选择？

    === "提示 2"

        方案一：你真的需要无限大的网格吗？再读一遍题目。你知道网格的最大尺寸吗？

    === "提示 3"

        方案二：想一想 ArrayList 是怎么工作的。你能用 ArrayList 来做这件事吗？

    === "提示 4"

        方案二：用 ArrayList 并非不可能，但会很繁琐。也许自己造一个、专门针对矩阵的结构会更省事。

    === "提示 5"

        方案二：一种做法是，当蚂蚁走到边缘时就把数组尺寸翻倍。可是蚂蚁走到负坐标时你怎么办？数组不能有负下标。

    === "提示 6"

        方案二：注意，题目中没有任何地方规定坐标的标号必须保持不变。你能否把蚂蚁和所有格子都搬到正坐标上去？换句话说，每当你需要向负方向扩展数组时，就把所有下标重新标号、让它们依然为正，会发生什么？

    === "提示 7"

        方案三：还有一点值得想想——实现这道题，你到底需不需要一个网格？在这道题里，你真正需要的信息是什么？

    === "提示 8"

        方案三：你实际上只需要一种办法，能查出某个格子是白还是黑（当然还需要蚂蚁的位置）。你能不能就维护一张所有白格的列表？

    === "提示 9"

        方案三：你可以考虑用一个哈希集合保存所有白格。不过这样一来，你要怎样把整个网格打印出来？


??? note "查看解答"
    === "解答"

        #### 解法

        乍看之下，这道题似乎很直白：建一张网格，记住蚂蚁的位置和朝向，翻转格子，转向，移动。有意思的部分在于如何处理一张无限大的网格。

        **解法一：固定数组**

        严格来说，既然我们只跑前 K 步，网格的最大尺寸是确定的。蚂蚁朝任何一个方向都不会移动超过 K 步。如果我们建一张宽 2K、高 2K 的网格（并把蚂蚁放在中心），我们就知道它一定够大。

        问题在于，这个做法不太容易扩展。如果你跑完 K 步之后还想再跑 K 步，可能就没办法了。

        此外，这个解法浪费了相当多的空间。在某个维度上最大值或许是 K 步，但蚂蚁多半在附近绕圈，你多半用不到全部空间。

        **解法二：可扩容数组**

        一个思路是使用可扩容数组，比如 Java 的 `ArrayList` 类。它让我们可以在需要时扩大数组，同时仍然保持 O(1) 的摊还插入时间。

        问题在于，我们的网格需要在两个维度上增长，而 `ArrayList` 只有一个一维数组。此外，我们还需要向“负方向”增长，`ArrayList` 类不支持这一点。

        不过，我们可以采用类似的做法，自己实现一个可扩容网格。蚂蚁每次碰到边界，我们就把网格在该维度上的尺寸翻倍。

        负方向的扩展怎么办？虽然我们在概念上可以谈论某个东西位于负坐标，但实际访问数组下标时不能使用负值。

        一种处理办法是制造“假下标”。我们可以把蚂蚁看作位于坐标 `(-3, -10)`，但另外维护某种偏移量，把这些坐标换算成数组下标。

        不过这其实没有必要。蚂蚁的位置不需要对外公开，也不需要保持一致（当然，除非面试官要求）。当蚂蚁走进负坐标时，我们可以把数组尺寸翻倍，然后把蚂蚁和所有格子一起挪进正坐标区域。本质上，我们是在给所有下标重新编号。

        这种重新编号不会影响大 O 时间，因为无论如何我们都必须新建一个矩阵。

        ```java
        public class Grid {
            private boolean[][] grid;
            private Ant ant = new Ant();

            public Grid() {
                grid = new boolean[1][1];
            }

            /* 把旧值复制到新数组，并对行和列施加一个偏移量。 */
            private void copyWithShift(boolean[][] oldGrid, boolean[][] newGrid,
                                       int shiftRow, int shiftColumn) {
                for (int r = 0; r < oldGrid.length; r++) {
                    for (int c = 0; c < oldGrid[0].length; c++) {
                        newGrid[r + shiftRow][c + shiftColumn] = oldGrid[r][c];
                    }
                }
            }

            /* 确保给定位置能放进数组。如有必要，把矩阵尺寸翻倍，复制旧值，
             * 并调整蚂蚁的位置，使它落在正数范围内。 */
            private void ensureFit(Position position) {
                int shiftRow = 0;
                int shiftColumn = 0;

                /* 计算新的行数。 */
                int numRows = grid.length;
                if (position.row < 0) {
                    shiftRow = numRows;
                    numRows *= 2;
                } else if (position.row >= numRows) {
                    numRows *= 2;
                }

                /* 计算新的列数。 */
                int numColumns = grid[0].length;
                if (position.column < 0) {
                    shiftColumn = numColumns;
                    numColumns *= 2;
                } else if (position.column >= numColumns) {
                    numColumns *= 2;
                }

                /* 如有必要，扩大数组。同时平移蚂蚁的位置。 */
                if (numRows != grid.length || numColumns != grid[0].length) {
                    boolean[][] newGrid = new boolean[numRows][numColumns];
                    copyWithShift(grid, newGrid, shiftRow, shiftColumn);
                    ant.adjustPosition(shiftRow, shiftColumn);
                    grid = newGrid;
                }
            }

            /* 翻转格子的颜色。 */
            private void flip(Position position) {
                int row = position.row;
                int column = position.column;
                grid[row][column] = grid[row][column] ? false : true;
            }

            /* 移动蚂蚁。 */
            public void move() {
                ant.turn(grid[ant.position.row][ant.position.column]);
                flip(ant.position);
                ant.move();
                ensureFit(ant.position); // 扩容
            }

            /* 打印棋盘。 */
            public String toString() {
                StringBuilder sb = new StringBuilder();
                for (int r = 0; r < grid.length; r++) {
                    for (int c = 0; c < grid[0].length; c++) {
                        if (r == ant.position.row && c == ant.position.column) {
                            sb.append(ant.orientation);
                        } else if (grid[r][c]) {
                            sb.append("X");
                        } else {
                            sb.append("_");
                        }
                    }
                    sb.append("\n");
                }
                sb.append("Ant: " + ant.orientation + ". \n");
                return sb.toString();
            }
        }
        ```

        我们把 Ant 的代码抽成了一个单独的类。这样做的好处是：如果由于某种原因需要多只蚂蚁，我们可以很容易地扩展代码来支持。

        ```java
        public class Ant {
            public Position position = new Position(0, 0);
            public Orientation orientation = Orientation.right;

            public void turn(boolean clockwise) {
                orientation = orientation.getTurn(clockwise);
            }

            public void move() {
                if (orientation == Orientation.left) {
                    position.column--;
                } else if (orientation == Orientation.right) {
                    position.column++;
                } else if (orientation == Orientation.up) {
                    position.row--;
                } else if (orientation == Orientation.down) {
                    position.row++;
                }
            }

            public void adjustPosition(int shiftRow, int shiftColumn) {
                position.row += shiftRow;
                position.column += shiftColumn;
            }
        }
        ```

        Orientation 也是一个独立的枚举，带有几个有用的函数。

        ```java
        public enum Orientation {
            left, up, right, down;

            public Orientation getTurn(boolean clockwise) {
                if (this == left) {
                    return clockwise ? up : down;
                } else if (this == up) {
                    return clockwise ? right : left;
                } else if (this == right) {
                    return clockwise ? down : up;
                } else { // down
                    return clockwise ? left : right;
                }
            }

            @Override
            public String toString() {
                if (this == left) {
                    return "\u2190";
                } else if (this == up) {
                    return "\u2191";
                } else if (this == right) {
                    return "\u2192";
                } else { // down
                    return "\u2193";
                }
            }
        }
        ```

        我们还把 Position 放进了一个简单的类。其实我们完全可以把行和列分开记录。

        ```java
        public class Position {
            public int row;
            public int column;

            public Position(int row, int column) {
                this.row = row;
                this.column = column;
            }
        }
        ```

        这个方案能用，但实际上比必要的更复杂。

        **解法三：HashSet**

        用矩阵来表示网格看似“理所当然”，但其实不用矩阵反而更简单。我们真正需要的只是一份白格的列表（以及蚂蚁的位置和朝向）。

        我们可以用一个存放白格的 `HashSet` 来实现。如果某个位置在哈希集合中，该方格就是白色；否则就是黑色。

        唯一棘手的地方是如何打印棋盘：从哪里开始打印？到哪里结束？

        既然要打印网格，我们可以追踪网格的左上角和右下角分别应该在哪儿。蚂蚁每次移动后，我们把蚂蚁的位置与“最左上位置”和“最右下位置”比较，必要时更新它们。

        ```java
        public class Board {
            private HashSet<Position> whites = new HashSet<Position>();
            private Ant ant = new Ant();
            private Position topLeftCorner = new Position(0, 0);
            private Position bottomRightCorner = new Position(0, 0);

            public Board() { }

            /* 移动蚂蚁。 */
            public void move() {
                ant.turn(isWhite(ant.position)); // 转向
                flip(ant.position); // 翻转
                ant.move(); // 移动
                ensureFit(ant.position);
            }

            /* 翻转格子的颜色。 */
            private void flip(Position position) {
                if (whites.contains(position)) {
                    whites.remove(position);
                } else {
                    whites.add(position.clone());
                }
            }

            /* 通过追踪最左上和最右下位置来扩展网格。 */
            private void ensureFit(Position position) {
                int row = position.row;
                int column = position.column;

                topLeftCorner.row = Math.min(topLeftCorner.row, row);
                topLeftCorner.column = Math.min(topLeftCorner.column, column);

                bottomRightCorner.row = Math.max(bottomRightCorner.row, row);
                bottomRightCorner.column = Math.max(bottomRightCorner.column, column);
            }

            /* 检查格子是否为白色。 */
            public boolean isWhite(Position p) {
                return whites.contains(p);
            }

            /* 检查格子是否为白色。 */
            public boolean isWhite(int row, int column) {
                return whites.contains(new Position(row, column));
            }

            /* 打印棋盘。 */
            public String toString() {
                StringBuilder sb = new StringBuilder();
                int rowMin = topLeftCorner.row;
                int rowMax = bottomRightCorner.row;
                int colMin = topLeftCorner.column;
                int colMax = bottomRightCorner.column;
                for (int r = rowMin; r <= rowMax; r++) {
                    for (int c = colMin; c <= colMax; c++) {
                        if (r == ant.position.row && c == ant.position.column) {
                            sb.append(ant.orientation);
                        } else if (isWhite(r, c)) {
                            sb.append("X");
                        } else {
                            sb.append("_");
                        }
                    }
                    sb.append("\n");
                }
                sb.append("Ant: " + ant.orientation + ". \n");
                return sb.toString();
            }
        }
        ```

        Ant 和 Orientation 的实现与前面相同。

        Position 的实现略有修改，以支持 HashSet 的功能。位置将作为键，所以我们需要实现 `hashCode()` 函数。

        ```java
        public class Position {
            public int row;
            public int column;

            public Position(int row, int column) {
                this.row = row;
                this.column = column;
            }

            @Override
            public boolean equals(Object o) {
                if (o instanceof Position) {
                    Position p = (Position) o;
                    return p.row == row && p.column == column;
                }
                return false;
            }

            @Override
            public int hashCode() {
                /* 哈希函数有很多种选择。这只是其中一种。 */
                return (row * 31) ^ column;
            }

            public Position clone() {
                return new Position(row, column);
            }
        }
        ```

        这个实现的好处在于：如果以后我们确实需要在别处访问某个特定的格子，我们的行、列编号是一致的。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1621-交换使和相等sum-swap/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.21 交换使和相等（Sum Swap）</strong></a>
<a class="section-pager__link section-pager__next" href="../1623-由-rand5-生成-rand7rand7-from-rand5/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.23 由 Rand5 生成 Rand7（Rand7 from Rand5）</strong></a>
</nav>
