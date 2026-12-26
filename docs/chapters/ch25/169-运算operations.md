---
title: "16.9 运算（Operations）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.9 运算（Operations） {#169-运算operations}

<div class="chap-meta section-meta"><span>约 1505 字</span><span>阅读约 4 分钟</span></div>

写方法实现整数的乘法、减法和除法运算。这些运算的结果都是整数。只能使用加法运算符。

??? tip "提示（4 条）"
    === "提示 1"

        一个一个地攻，从减法开始。一旦你完成了一个函数，就可以用它来实现其他几个函数。

    === "提示 2"

        减法：一个取负函数（把正整数转成负数）会有帮助吗？你能用加法运算符来实现它吗？

    === "提示 3"

        乘法：用加法来实现乘法是很容易的。但负数你打算怎么处理？

    === "提示 4"

        除法：如果你要计算的是 `a/b`，其中 `x = a/b`，记住 `a = bx`。你能找到最接近的 x 值吗？记住这是整数除法，x 应当是一个整数。 !!! note "译注" 原书此句印作“如果你要计算的是 ，其中 x = a/b”，句中被计算的表达式在印刷时缺失（按上下文应为 a/b）。此处按上下文补全，特此说明。


??? note "查看解答"
    === "解答"

        #### 解法

        我们手头唯一的运算就是加法运算符。在这几个问题里，深入思考这些运算究竟在做什么、或者如何用其他运算（加法，或者我们已经实现好的运算）来表述它们，都是很有用的。

        ##### 减法

        怎样用加法来表述减法？这个相当直接。运算 a - b 与 a + (-1) * b 是同一回事。不过，由于不允许使用 *（乘法）运算符，我们必须自己实现一个**取负（negate）**函数。

        ```java
        /* 把正号翻转成负号，或把负号翻转成正号。*/
        int negate(int a) {
            int neg = 0;
            int newSign = a < 0 ? 1 : -1;
            while (a != 0) {
                neg += newSign;
                a += newSign;
            }
            return neg;
        }

        /* 先对 b 取负再相加，实现两个数相减 */
        int minus(int a, int b) {
            return a + negate(b);
        }
        ```

        对数值 k 的取负，是把 -1 加 k 次来实现的。注意，这会花 O(k) 的时间。

        如果我们在这里确实看重优化，可以设法让 a 更快地降到 0。（为便于解释，这里假定 a 是正数。）做法是：先让 a 减 1，再减 2，再减 4，再减 8，依此类推。我们把这个值称为 delta。我们希望 a 恰好降到 0。当按下一个 delta 去减 a 会让 a 变号时，就把 delta 重置回 1，再重复这个过程。

        例如：

        ```text
        a:      29  28  26  22  14  13  11   7   6   4   0
        delta:  -1  -2  -4  -8  -1  -2  -4  -1  -2  -4
        ```

        下面的代码实现了这个算法。

        ```java
        int negate(int a) {
            int neg = 0;
            int newSign = a < 0 ? 1 : -1;
            int delta = newSign;
            while (a != 0) {
                boolean differentSigns = (a + delta > 0) != (a > 0);
                if (a + delta != 0 && differentSigns) { // 如果 delta 太大，就重置它。
                    delta = newSign;
                }
                neg += delta;
                a += delta;
                delta += delta; // 让 delta 翻倍
            }
            return neg;
        }
        ```

        要算出这里的运行时间，得稍微做点计算。

        注意，把 a 减少一半需要 O(log a) 的工作量。为什么？在每一轮“把 a 减少一半”里，a 与 delta 的绝对值之和始终等于同一个数。delta 与 a 的取值会在 a/2 处汇合。由于 delta 每次都会翻倍，因此要走 O(log a) 步才能到达 a 的一半。

        我们一共做 O(log a) 轮。

        1. 把 a 降到 a/2 需要 O(log a) 时间。
        2. 把 a/2 降到 a/4 需要 O(log a/2) 时间。
        3. 把 a/4 降到 a/8 需要 O(log a/4) 时间。

        ……依此类推，共 O(log a) 轮。

        因此运行时间是 O(log a + log(a/2) + log(a/4) + ...)，表达式中一共有 O(log a) 项。

        回忆对数的两条规则：

        - log(xy) = log x + log y

        - log(x/y) = log x - log y。

        把这两条规则用到上面的表达式上，我们得到：

        ```text
        1. O(log a + log(a/2) + log(a/4) + ...)
        2. O(log a + (log a - log 2) + (log a - log 4) + (log a - log 8) + ...
        3. O((log a)*(log a) - (log 2 + log 4 + log 8 + ... + log a)) // O(log a) 项
        4. O((log a)*(log a) - (1 + 2 + 3 + ... + log a)) // 计算各对数的值
        5. O((log a)*(log a) - (log a)(1 + log a)/2) // 套用 1 到 k 的求和公式
        6. O((log a)²) // 丢弃第 5 步中的第二项
        ```

        因此，运行时间是 O((log a)²)。

        这套数学推导比大多数人在面试中能做出的（或被期望做出的）要复杂得多。你可以做一个简化：你一共做 O(log a) 轮，而最长的一轮需要 O(log a) 的工作量。因此作为上界，negate 需要 O((log a)²) 的时间。在这个例子里，这个上界恰好就是真实的时间。

        也存在一些更快的解法。例如，与其在每一轮把 delta 重置为 1，我们可以把 delta 改成它先前的值。这样做的效果是让 delta 以 2 的倍数“递增”，然后再以 2 的倍数“递减”。这种做法的运行时间会是 O(log a)。不过，这个实现需要用到栈、除法或位移——其中任何一种都可能违背题目的本意。当然，你完全可以在面试中和面试官讨论这些实现。

        ##### 乘法

        加法与乘法之间的联系同样直截了当。要把 a 乘以 b，我们只需把 a 自身相加 b 次。

        ```java
        /* 通过把 a 自身相加 b 次，计算 a 乘以 b */
        int multiply(int a, int b) {
            if (a < b) {
                return multiply(b, a); // 当 b < a 时算法更快
            }
            int sum = 0;
            for (int i = abs(b); i > 0; i = minus(i, 1)) {
                sum += a;
            }
            if (b < 0) {
                sum = negate(sum);
            }
            return sum;
        }

        /* 返回绝对值 */
        int abs(int a) {
            if (a < 0) {
                return negate(a);
            } else {
                return a;
            }
        }
        ```

        上面这段代码唯一需要小心的地方，是正确处理负数的乘法。如果 b 是负数，我们就需要翻转 sum 的值。所以，这段代码实际做的事情是：

        multiply(a, b) <-- abs(b) * a * (-1 if b < 0)。

        我们还实现了一个简单的 abs 函数来帮忙。

        ##### 除法

        在这三个运算中，除法显然是最难的。好在我们可以用现在已有的 multiply、minus 和 negate 方法来实现 divide。

        我们要计算的，是满足 x = a/b 的 x。换一种说法，就是找出满足 a = bx 的 x。这样我们就把它变成了一个可以用我们已知怎么做的事情来表述的问题：乘法。我们可以把 b 依次乘以越来越大的值，直到达到 a，以此来实现。这相当低效，尤其是考虑到我们的 multiply 实现包含大量加法。

        另一种思路是，观察等式 a = xb 可以发现，我们可以不断把 b 加到自身上，直到达到 a，从而算出 x。需要相加的次数就等于 x。

        当然，a 不一定能被 b 整除，这没关系。我们要实现的是**整数除法（integer division）**，它本来就应该对结果做**截断（truncate）**。

        下面的代码实现了这个算法。

        ```java
        int divide(int a, int b) throws java.lang.ArithmeticException {
            if (b == 0) {
                throw new java.lang.ArithmeticException("ERROR");
            }
            int absa = abs(a);
            int absb = abs(b);

            int product = 0;
            int x = 0;
            while (product + absb <= absa) { /* 不要超过 a */
                product += absb;
                x++;
            }

            if ((a < 0 && b < 0) || (a > 0 && b > 0)) {
                return x;
            } else {
                return negate(x);
            }
        }
        ```

        在应对这个问题时，你应该意识到以下几点：

        - 回到乘法和除法究竟在做什么，这种合乎逻辑的思路会很有用。记住这一点。所有（好的）面试题，都可以用合乎逻辑、有条不紊的方式来攻克！

        - 面试官想看到的，正是这种合乎逻辑、一步步把问题解开的思路。

        - 这是一道展示你写整洁代码能力的好题——尤其是展示你复用代码的能力。举例来说，如果你在写这个解法时没有把 negate 单独抽成一个方法，那么一旦发现会多次用到它，就应该把它移到独立的方法里。

        - 写代码时要小心别乱做假设。不要假定所有数都是正数，也不要假定 a 比 b 大。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../168-英文整数english-int/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.8 英文整数（English Int）</strong></a>
<a class="section-pager__link section-pager__next" href="../1610-在世人数living-people/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.10 在世人数（Living People）</strong></a>
</nav>
