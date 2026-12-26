---
title: "16.26 计算器（Calculator）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.26 计算器（Calculator） {#1626-计算器calculator}

<div class="chap-meta section-meta"><span>约 1432 字</span><span>阅读约 3 分钟</span><span>表 1</span></div>

给定一个由正整数以及 +、-、*、/ 组成的算术表达式（不含括号），计算结果。

**示例**

输入：2*3+5/6*3+15

输出：23.5

??? tip "提示（4 条）"
    === "提示 1"

        我们能不能直接从左到右处理表达式？为什么这样做可能会失败？

    === "提示 2"

        乘法和除法的优先级更高。在 `3*4 + 5*9/2 + 3` 这样的表达式里，乘法和除法部分需要被归到一起。

    === "提示 3"

        可以这样来想：当你碰到乘号或除号时，就跳进一个单独的“进程”去计算这一小段的结果。

    === "提示 4"

        你也可以维护两个栈，一个放运算符，一个放数字。每看到一个数字，就把它压入栈。那运算符呢？你什么时候从栈中弹出运算符，并把它们作用到数字上？


??? note "查看解答"
    === "概述"

        我们首先应该意识到：那种笨办法——从左到右依次应用每个运算符——是行不通的。乘法和除法被视为“优先级更高”的运算，也就是说它们必须先于加法执行。

        例如，对于 3+6*2 这个简单表达式，必须先做乘法，再做加法。如果你只是从左到右处理这个式子，最后会得到错误的结果 18，而不是正确的结果 15。这些你当然都懂，但把它到底意味着什么讲清楚，仍然是值得的。

    === "解法一"

        我们仍然可以从左到右处理这个等式，只是得稍微聪明一点。乘法和除法需要被归到一组：每当我们遇到这些运算，就立刻对相邻的项执行它们。

        例如，假设有这样一个表达式：

        ```text
        2 - 6 - 7*8/2 + 5
        ```

        立刻算出 2-6 并把它存进 result 变量，这没问题。但当我们看到 7*（某个数）时，就知道必须先把这一项完整算完，才能把它加到结果里。

        要做到这一点，我们可以从左到右读取，并维护两个变量。

        - 第一个是 processing，它维护当前这组项（cluster）的结果（既包括运算符，也包括数值）。对于加法和减法，这一组就只是当前这一项；对于乘法和除法，它就是整段序列（直到你遇到下一个加号或减号）。
        - 第二个是 result 变量。如果下一项是加法或减法（或者后面已经没有项了），那么就把 processing 应用到 result 上。

        对于上面的例子，我们会这样做：

        1. 读入 +2。把它应用到 processing 上。再把 processing 应用到 result 上。清空 processing。

           ```text
           processing = {+, 2}  --> null
           result     = 0       --> 2
           ```

        2. 读入 -6。把它应用到 processing 上。再把 processing 应用到 result 上。清空 processing。

           ```text
           processing = {-, 6}  --> null
           result     = 2       --> -4
           ```

        3. 读入 -7。把它应用到 processing 上。注意下一个符号是 *，继续。

           ```text
           processing = {-, 7}
           result     = -4
           ```

        4. 读入 *8。把它应用到 processing 上。注意下一个符号是 /，继续。

           ```text
           processing = {-, 56}
           result     = -4
           ```

        5. 读入 /2。把它应用到 processing 上。注意下一个符号是 +，它终止了这一段乘除法簇。把 processing 应用到 result 上。清空 processing。

           ```text
           processing = {-, 28}  --> null
           result     = -4       --> -32
           ```

        6. 读入 +5。把它应用到 processing 上。再把 processing 应用到 result 上。清空 processing。

           ```text
           processing = {+, 5}  --> null
           result     = -32     --> -27
           ```

        下面的代码实现了这个算法。

        ```java
        /* 计算算术序列的结果。做法是从左到右读取，
         * 把每一项应用到一个结果上。当我们遇到乘法或
         * 除法时，改为把这一段序列应用到一个临时变量上。 */
        double compute(String sequence) {
            ArrayList<Term> terms = Term.parseTermSequence(sequence);
            if (terms == null) return Integer.MIN_VALUE;

            double result = 0;
            Term processing = null;
            for (int i = 0; i < terms.size(); i++) {
                Term current = terms.get(i);
                Term next = i + 1 < terms.size() ? terms.get(i + 1) : null;

                /* 把当前项应用到 "processing" 上。 */
                processing = collapseTerm(processing, current);

                /* 如果下一项是 + 或 -，那么这一组就结束了，应该把
                 * "processing" 应用到 "result" 上。 */
                if (next == null || next.getOperator() == Operator.ADD
                        || next.getOperator() == Operator.SUBTRACT) {
                    result = applyOp(result, processing.getOperator(), processing.getNumber());
                    processing = null;
                }
            }

            return result;
        }

        /* 用 secondary 中的运算符和两个项中的数值，把两项合并成一项。 */
        Term collapseTerm(Term primary, Term secondary) {
            if (primary == null) return secondary;
            if (secondary == null) return primary;

            double value = applyOp(primary.getNumber(), secondary.getOperator(),
                                secondary.getNumber());
            primary.setNumber(value);
            return primary;
        }

        double applyOp(double left, Operator op, double right) {
            if (op == Operator.ADD) return left + right;
            else if (op == Operator.SUBTRACT) return left - right;
            else if (op == Operator.MULTIPLY) return left * right;
            else if (op == Operator.DIVIDE) return left / right;
            else return right;
        }

        public class Term {
            public enum Operator {
                ADD, SUBTRACT, MULTIPLY, DIVIDE, BLANK
            }

            private double value;
            private Operator operator = Operator.BLANK;

            public Term(double v, Operator op) {
                value = v;
                operator = op;
            }

            public double getNumber() { return value; }
            public Operator getOperator() { return operator; }
            public void setNumber(double v) { value = v; }

            /* 把算术序列解析成一组 Term。例如 3-5*6 会变成
             * 类似这样的东西：[{BLANK, 3}, {SUBTRACT, 5}, {MULTIPLY, 6}]。
             * 如果格式不正确，返回 null。 */
            public static ArrayList<Term> parseTermSequence(String sequence) {
                /* 代码可以在可下载的题解中找到。 */
            }
        }
        ```

        这个算法要花 O(N) 的时间，其中 N 是初始字符串的长度。

    === "解法二"

        另一种做法是用两个栈来解决这个问题：一个存数字，一个存运算符。

        ```text
        2 - 6 - 7 * 8 / 2 + 5
        ```

        处理过程如下：

        - 每当我们读到一个数字，就把它压入 numberStack。
        - 运算符被压入 operatorStack——前提是该运算符的优先级高于当前栈顶的运算符。如果 priority(currentOperator) <= priority(operatorStack.top())，我们就把栈顶“折叠”起来：
            - 折叠（Collapsing）：从 numberStack 弹出两个元素，从 operatorStack 弹出一个运算符，应用这个运算符，再把结果压回 numberStack。
            - 优先级（Priority）：加法与减法优先级相同，且低于乘法与除法（这两者优先级也相同）。
          这个折叠过程会一直持续，直到上述不等式不再成立；此时把 currentOperator 压入 operatorStack。
        - 到最后，我们把整个栈折叠干净。

        我们用例子来看一遍：2 - 6 - 7 * 8 / 2 + 5

        | 读入 | action | numberStack | operatorStack |
        | --- | --- | --- | --- |
        | 2 | `numberStack.push(2)` | 2 | [empty] |
        | - | `operatorStack.push(-)` | 2 | - |
        | 6 | `numberStack.push(6)` | 6, 2 | - |
        | | `collapseStacks [2 - 6]` | -4 | [empty] |
        | | `operatorStack.push(-)` | -4 | - |
        | 7 | `numberStack.push(7)` | 7, -4 | - |
        | * | `operatorStack.push(*)` | 7, -4 | *, - |
        | 8 | `numberStack.push(8)` | 8, 7, -4 | *, - |
        | / | `collapseStack [7 * 8]` | 56, -4 | - |
        | | `numberStack.push(/)` | 56, -4 | /, - |
        | 2 | `numberStack.push(2)` | 2, 56, -4 | /, - |
        | + | `collapseStack [56 / 2]` | 28, -4 | - |
        | | `collapseStack [-4 - 28]` | -32 | [empty] |
        | | `operatorStack.push(+)` | -32 | + |
        | 5 | `numberStack.push(5)` | 5, -32 | + |
        | | `collapseStack [-32 + 5]` | -27 | [empty] |
        | | `return -27` | | |

        下面的代码实现了这个算法。

        ```java
        public enum Operator {
            ADD, SUBTRACT, MULTIPLY, DIVIDE, BLANK
        }

        double compute(String sequence) {
            Stack<Double> numberStack = new Stack<Double>();
            Stack<Operator> operatorStack = new Stack<Operator>();

            for (int i = 0; i < sequence.length(); i++) {
                try {
                    /* 取出数字并压栈。 */
                    int value = parseNextNumber(sequence, i);
                    numberStack.push((double) value);

                    /* 移动到运算符处。 */
                    i += Integer.toString(value).length();
                    if (i >= sequence.length()) {
                        break;
                    }

                    /* 取出运算符，按需折叠栈顶，再把运算符压栈。 */
                    Operator op = parseNextOperator(sequence, i);
                    collapseTop(op, numberStack, operatorStack);
                    operatorStack.push(op);
                } catch (NumberFormatException ex) {
                    return Integer.MIN_VALUE;
                }
            }

            /* 做最后的折叠。 */
            collapseTop(Operator.BLANK, numberStack, operatorStack);
            if (numberStack.size() == 1 && operatorStack.size() == 0) {
                return numberStack.pop();
            }
            return 0;
        }

        /* 反复折叠栈顶，直到 priority(futureTop) > priority(top)。折叠指的是弹出
         * 最上面的两个数字，弹出运算符栈顶的运算符并应用它，
         * 然后把结果压回数字栈。*/
        void collapseTop(Operator futureTop, Stack<Double> numberStack,
                            Stack<Operator> operatorStack) {
            while (operatorStack.size() >= 1 && numberStack.size() >= 2) {
                if (priorityOfOperator(futureTop) <=
                        priorityOfOperator(operatorStack.peek())) {
                    double second = numberStack.pop();
                    double first = numberStack.pop();
                    Operator op = operatorStack.pop();
                    double collapsed = applyOp(first, op, second);
                    numberStack.push(collapsed);
                } else {
                    break;
                }
            }
        }

        /* 返回运算符的优先级。映射关系保证：
         * 加法 == 减法 < 乘法 == 除法。 */
        int priorityOfOperator(Operator op) {
            switch (op) {
                case ADD: return 1;
                case SUBTRACT: return 1;
                case MULTIPLY: return 2;
                case DIVIDE: return 2;
                case BLANK: return 0;
            }
            return 0;
        }

        /* 应用运算符：left [op] right。 */
        double applyOp(double left, Operator op, double right) {
            if (op == Operator.ADD) return left + right;
            else if (op == Operator.SUBTRACT) return left - right;
            else if (op == Operator.MULTIPLY) return left * right;
            else if (op == Operator.DIVIDE) return left / right;
            else return right;
        }

        /* 返回从 offset 处开始的数字。 */
        int parseNextNumber(String seq, int offset) {
            StringBuilder sb = new StringBuilder();
            while (offset < seq.length() && Character.isDigit(seq.charAt(offset))) {
                sb.append(seq.charAt(offset));
                offset++;
            }
            return Integer.parseInt(sb.toString());
        }

        /* 返回出现在 offset 处的运算符。 */
        Operator parseNextOperator(String sequence, int offset) {
            if (offset < sequence.length()) {
                char op = sequence.charAt(offset);
                switch (op) {
                    case '+': return Operator.ADD;
                    case '-': return Operator.SUBTRACT;
                    case '*': return Operator.MULTIPLY;
                    case '/': return Operator.DIVIDE;
                }
            }
            return Operator.BLANK;
        }
        ```

        这段代码同样要花 O(N) 的时间，其中 N 是字符串的长度。

        这个解法包含大量烦人的字符串解析代码。记住，在面试中把这些细节全都写出来并不那么重要。事实上，你的面试官甚至可能允许你假定表达式已经预先解析好、以某种数据结构的形式传进来。

        从一开始就注意把代码模块化，把枯燥或不那么有趣的部分“外包”给其他函数。你要把精力放在让核心的 compute 函数跑通上。其余的细节都可以先放一放！

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1625-lru-缓存lru-cache/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.25 LRU 缓存（LRU Cache）</strong></a>
<a class="section-pager__link section-pager__next" href="../../ch26/"><span>下一页 <span aria-hidden="true">→</span></span><strong>第 26 章 题目与解答：高难度</strong></a>
</nav>
