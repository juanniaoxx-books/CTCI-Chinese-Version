---
title: "16.4 井字棋获胜（Tic Tac Win）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.4 井字棋获胜（Tic Tac Win） {#164-井字棋获胜tic-tac-win}

<div class="chap-meta section-meta"><span>约 1217 字</span><span>阅读约 3 分钟</span></div>

设计一个算法，判断在一局井字棋（tic-tac-toe）中是否有人获胜。

??? tip "提示（2 条）"
    === "提示 1"

        如果你要多次调用 `hasWon`，你的解法会有什么变化？

    === "提示 2"

        如果要把这个解法设计成适用于 N×N 的棋盘，它会有哪些变化？


??? note "查看解答"
    === "概述"

        乍看之下，这道题似乎非常直白。我们不过是在检查一个井字棋棋盘，能有多难？事实证明，这道题要稍微复杂一些，而且并不存在唯一的“完美”答案。最优解法取决于你的偏好。

        有几个重要的设计决策需要考虑：

        1. hasWon 只会被调用一次，还是会被调用很多次（例如，作为一个井字棋网站的一部分）？如果是后者，我们可能愿意增加预处理时间，来优化 hasWon 的运行时间。

        2. 我们知道最后一步走的是哪里吗？

        3. 井字棋通常是在 3x3 的棋盘上。我们是想只针对这种情况设计，还是要实现一个 NxN 的解法？

        4. 总的来说，在代码的紧凑程度、执行速度与代码清晰度之间，我们该如何取舍？记住：最高效的代码未必总是最好的代码。你理解和维护代码的能力同样重要。

    === "解法一：如果 hasWon 会被多次调用"

        井字棋棋盘（假设是 3x3 的棋盘）一共只有 3⁹ 种，也就是大约 20,000 种。因此，我们可以把井字棋棋盘表示成一个 int，其中每一位数字代表一个棋子（0 表示 Empty，1 表示 Red，2 表示 Blue）。我们预先建立一个哈希表或数组，以所有可能的棋盘为键，值为谁获胜。这样我们的函数就只是这样：

        ```java
        Piece hasWon(int board) {
            return winnerHashtable[board];
        }
        ```

        要把一个棋盘（用 char 数组表示）转换成 int，我们可以用本质上属于“三进制”的表示法。每个棋盘表示为 3⁰v₀ + 3¹v₁ + 3²v₂ + … + 3⁸v₈，其中如果该格为空，vᵢ 就是 0；如果该格是“蓝格”，vᵢ 就是 1；如果该格是“红格”，vᵢ 就是 2。

        ```java
        enum Piece { Empty, Red, Blue };

        int convertBoardToInt(Piece[][] board) {
            int sum = 0;
            for (int i = 0; i < board.length; i++) {
                for (int j = 0; j < board[i].length; j++) {
                    /* 枚举中的每个值都关联着一个整数，我们直接用它即可。*/
                    int value = board[i][j].ordinal();
                    sum = sum * 3 + value;
                }
            }
            return sum;
        }
        ```

        现在，要查某个棋盘的获胜方，就只是在哈希表里查一下而已。

        当然，如果我们每次检查获胜方时都要把棋盘转换成这种格式，那么与别的解法相比，我们并没有为自己省下任何时间。但是，如果我们从一开始就能以这种方式存储棋盘，那么查找过程将会非常高效。

    === "解法二：如果我们知道最后一步"

        如果我们知道最后走的那一步（并且在此之前我们一直在检查获胜方），那么我们只需检查与该位置重叠的那一行、那一列和那一条对角线。

        ```java
        Piece hasWon(Piece[][] board, int row, int column) {
            if (board.length != board[0].length) return Piece.Empty;

            Piece piece = board[row][column];

            if (piece == Piece.Empty) return Piece.Empty;

            if (hasWonRow(board, row) || hasWonColumn(board, column)) {
                return piece;
            }

            if (row == column && hasWonDiagonal(board, 1)) {
                return piece;
            }

            if (row == (board.length - column - 1) && hasWonDiagonal(board, -1)) {
                return piece;
            }

            return Piece.Empty;
        }
        boolean hasWonRow(Piece[][] board, int row) {
            for (int c = 1; c < board[row].length; c++) {
                if (board[row][c] != board[row][0]) {
                    return false;
                }
            }
            return true;
        }

        boolean hasWonColumn(Piece[][] board, int column) {
            for (int r = 1; r < board.length; r++) {
                if (board[r][column] != board[0][column]) {
                    return false;
                }
            }
            return true;
        }

        boolean hasWonDiagonal(Piece[][] board, int direction) {
            int row = 0;
            int column = direction == 1 ? 0 : board.length - 1;
            Piece first = board[0][column];
            for (int i = 0; i < board.length; i++) {
                if (board[row][column] != first) {
                    return false;
                }
                row += 1;
                column += direction;
            }
            return true;
        }
        ```

        其实有办法整理这段代码，去掉一部分重复。我们会在后面的某个函数里看到这种做法。

    === "解法三：只针对 3x3 棋盘设计"

        如果我们确实只想为 3x3 棋盘实现一个解法，代码会相当简短。唯一复杂的部分，是在不写太多重复代码的前提下，尽量保持整洁和有组织。

        下面的代码检查每一行、每一列和每一条对角线，看是否存在获胜方。

        ```java
        Piece hasWon(Piece[][] board) {
            for (int i = 0; i < board.length; i++) {
                /* 检查行 */
                if (hasWinner(board[i][0], board[i][1], board[i][2])) {
                    return board[i][0];
                }

                /* 检查列 */
                if (hasWinner(board[0][i], board[1][i], board[2][i])) {
                    return board[0][i];
                }
            }

            /* 检查对角线 */
            if (hasWinner(board[0][0], board[1][1], board[2][2])) {
                return board[0][0];
            }

            if (hasWinner(board[0][2], board[1][1], board[2][0])) {
                return board[0][2];
            }

            return Piece.Empty;
        }
        boolean hasWinner(Piece p1, Piece p2, Piece p3) {
            if (p1 == Piece.Empty) {
                return false;
            }
            return p1 == p2 && p2 == p3;
        }
        ```

        这是一个还不错的解法，因为相对容易看懂它到底在做什么。问题在于，这些值都是硬编码的，很容易不小心打错下标。

        此外，把它扩展到 NxN 的棋盘上也不容易。

    === "解法四：为 NxN 棋盘设计"

        在 NxN 棋盘上实现这个算法，有很多种方式。

        **嵌套 for 循环**

        最显而易见的方式，是写一组嵌套的 for 循环。

        ```java
        Piece hasWon(Piece[][] board) {
            int size = board.length;
            if (board[0].length != size) return Piece.Empty;
            Piece first;

            /* 检查行。*/
            for (int i = 0; i < size; i++) {
                first = board[i][0];
                if (first == Piece.Empty) continue;
                for (int j = 1; j < size; j++) {
                    if (board[i][j] != first) {
                        break;
                    } else if (j == size - 1) { // 最后一个元素
                        return first;
                    }
                }
            }

            /* 检查列。*/
            for (int i = 0; i < size; i++) {
                first = board[0][i];
                if (first == Piece.Empty) continue;
                for (int j = 1; j < size; j++) {
                    if (board[j][i] != first) {
                        break;
                    } else if (j == size - 1) { // 最后一个元素
                        return first;
                    }
                }
            }

            /* 检查对角线。*/
            first = board[0][0];
            if (first != Piece.Empty) {
                for (int i = 1; i < size; i++) {
                    if (board[i][i] != first) {
                        break;
                    } else if (i == size - 1) { // 最后一个元素
                        return first;
                    }
                }
            }

            first = board[0][size - 1];
            if (first != Piece.Empty) {
                for (int i = 1; i < size; i++) {
                    if (board[i][size - i - 1] != first) {
                        break;
                    } else if (i == size - 1) { // 最后一个元素
                        return first;
                    }
                }
            }

            return Piece.Empty;
        }
        ```

        这段代码相当难看，毫不夸张地说。我们每一次都在做几乎相同的事情。我们应该找一种能复用代码的办法。

        **递增/递减函数**

        一种更好地复用代码的方式，是把这些值传给另一个函数，由它负责对行和列做递增/递减。这样 hasWon 就只需要起始位置，以及行、列各自要递增的量。

        ```java
        class Check {
            public int row, column;
            private int rowIncrement, columnIncrement;
            public Check(int row, int column, int rowI, int colI) {
                this.row = row;
                this.column = column;
                this.rowIncrement = rowI;
                this.columnIncrement = colI;
            }

            public void increment() {
                row += rowIncrement;
                column += columnIncrement;
            }

            public boolean inBounds(int size) {
                return row >= 0 && column >= 0 && row < size && column < size;
            }
        }
        Piece hasWon(Piece[][] board) {
            if (board.length != board[0].length) return Piece.Empty;
            int size = board.length;

            /* 把要检查的对象放进一个列表。*/
            ArrayList<Check> instructions = new ArrayList<Check>();
            for (int i = 0; i < board.length; i++) {
                instructions.add(new Check(0, i, 1, 0));
                instructions.add(new Check(i, 0, 0, 1));
            }
            instructions.add(new Check(0, 0, 1, 1));
            instructions.add(new Check(0, size - 1, 1, -1));

            /* 逐条检查。*/
            for (Check instr : instructions) {
                Piece winner = hasWon(board, instr);
                if (winner != Piece.Empty) {
                    return winner;
                }
            }
            return Piece.Empty;
        }

        Piece hasWon(Piece[][] board, Check instr) {
            Piece first = board[instr.row][instr.column];
            while (instr.inBounds(board.length)) {
                if (board[instr.row][instr.column] != first) {
                    return Piece.Empty;
                }
                instr.increment();
            }
            return first;
        }
        ```

        Check 函数本质上是在充当一个**迭代器（iterator）**的角色。

        **迭代器**

        当然，另一种做法是干脆真的实现一个迭代器。

        ```java
        Piece hasWon(Piece[][] board) {
            if (board.length != board[0].length) return Piece.Empty;
            int size = board.length;

            ArrayList<PositionIterator> instructions = new ArrayList<PositionIterator>();
            for (int i = 0; i < board.length; i++) {
                instructions.add(new PositionIterator(new Position(0, i), 1, 0, size));
                instructions.add(new PositionIterator(new Position(i, 0), 0, 1, size));
            }
            instructions.add(new PositionIterator(new Position(0, 0), 1, 1, size));
            instructions.add(new PositionIterator(new Position(0, size - 1), 1, -1, size));

            for (PositionIterator iterator : instructions) {
                Piece winner = hasWon(board, iterator);
                if (winner != Piece.Empty) {
                    return winner;
                }
            }
            return Piece.Empty;
        }

        Piece hasWon(Piece[][] board, PositionIterator iterator) {
            Position firstPosition = iterator.next();
            Piece first = board[firstPosition.row][firstPosition.column];
            while (iterator.hasNext()) {
                Position position = iterator.next();
                if (board[position.row][position.column] != first) {
                    return Piece.Empty;
                }
            }
            return first;
        }

        class PositionIterator implements Iterator<Position> {
            private int rowIncrement, colIncrement, size;
            private Position current;

            public PositionIterator(Position p, int rowIncrement,
                                    int colIncrement, int size) {
                this.rowIncrement = rowIncrement;
                this.colIncrement = colIncrement;
                this.size = size;
                current = new Position(p.row - rowIncrement, p.column - colIncrement);
            }

            @Override
            public boolean hasNext() {
                return current.row + rowIncrement < size &&
                       current.column + colIncrement < size;
            }

            @Override
            public Position next() {
                current = new Position(current.row + rowIncrement,
                                       current.column + colIncrement);
                return current;
            }
        }

        public class Position {
            public int row, column;
            public Position(int row, int column) {
                this.row = row;
                this.column = column;
            }
        }
        ```

        这些做法可能都算是小题大做，但值得和面试官把这些方案都讨论一遍。这道题的目的，是考察你是否理解如何把代码写得干净、可维护。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../163-交点intersection/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.3 交点（Intersection）</strong></a>
<a class="section-pager__link section-pager__next" href="../165-阶乘末尾零factorial-zeros/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.5 阶乘末尾零（Factorial Zeros）</strong></a>
</nav>
