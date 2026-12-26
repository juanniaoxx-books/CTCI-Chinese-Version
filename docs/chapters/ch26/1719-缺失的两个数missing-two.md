---
title: "17.19 缺失的两个数（Missing Two）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.19 缺失的两个数（Missing Two） {#1719-缺失的两个数missing-two}

<div class="chap-meta section-meta"><span>约 2215 字</span><span>阅读约 5 分钟</span></div>

给你一个数组，1 到 N 的每个数都恰好出现一次，只少了一个数。你怎样用 O(N) 时间和 O(1) 空间找出缺失的那个数？如果少的是两个数呢？

??? tip "提示（10 条）"
    === "提示 1"

        先做第一部分：只有一个数缺失时，如何找出缺失的那个数。

    === "提示 2"

        第 1 部分：如果要在 O(1) 空间和 O(N) 时间内找出缺失的数，那么你只能对数组做常数次遍历，也只能保存少数几个变量。

    === "提示 3"

        第 1 部分：如果把数组中所有值加起来呢？这样你能推算出缺失的那个数吗？

    === "提示 4"

        第 2 部分：现在我们要找两个缺失的数，记为 a 和 b。第 1 部分的做法能告诉我们 a 与 b 的和，但它并不能真正告诉我们 a 和 b 分别是多少。我们还能做哪些别的计算？

    === "提示 5"

        第 2 部分：我们可以尝试的计算有很多种。例如，我们可以把所有数乘起来，但那只能得到 a 与 b 的乘积。

    === "提示 6"

        第 2 部分：把各个数字加在一起，就能得到 a + b 的结果。把各个数字乘在一起，就能得到 a * b 的结果。我们怎样才能求出 a 和 b 的确切值？

    === "提示 7"

        第 2 部分：两种做法可以合起来用。如果已知 a + b = 87 且 a * b = 962，我们就能解出 a 和 b：a = 13、b = 74。但这样做同样得去乘非常大的数。所有数的乘积可能比 10^157 还大。有没有更简单的计算方式？

    === "提示 8"

        第 2 部分：我们几乎能想出的任何“方程”在这里都行得通（只要它不等价于线性求和）。关键在于让这个和保持得足够小。

    === "提示 9"

        第 2 部分：试试对各值求平方和。

    === "提示 10"

        第 2 部分：你可能要用到求根公式（quadratic formula）。不记得它也没什么大不了，大多数人都记不住。记住：“够用”也是一种可以接受的状态。


??? note "查看解答"
    === "解答"

        #### 解法

        我们先从第一部分开始：在 O(N) 时间和 O(1) 空间内找出一个缺失的数字。

        ##### 第一部分：找出一个缺失的数

        这里的问题约束非常紧。我们不能把所有值都存下来（那会需要 O(N) 空间），但又必须以某种方式给它们留一份“记录”，才能找出缺失的那个数。

        这说明我们需要对这些值做某种计算。这种计算需要具备哪些特性？

        - **唯一（unique）**。如果这个计算在两个数组上（都符合题目描述）得到相同的结果，那么这两个数组必然等价（缺失的是同一个数字）。也就是说，计算结果必须与具体的数组和缺失数字一一对应。
        - **可逆（reversible）**。我们需要有办法从计算结果反推出缺失的数字。
        - **常数时间（constant time）**。这个计算本身可以很慢，但对数组中的每个元素必须只花常数时间。
        - **常数空间（constant space）**。这个计算可以需要额外的内存，但必须是 O(1) 内存。

        “唯一”这一要求最有趣，也最具挑战性。对一组数字做什么样的计算，才能让缺失的数字变得可被发现呢？

        其实有不少可能。

        我们可以借助质数做点文章。例如，对数组中的每个值 x，把 `result` 乘以第 x 个质数。这样得到的结果确实是唯一的（因为两组不同的质数不可能有相同的乘积）。

        这个计算可逆吗？可以。我们可以把 `result` 依次除以各个质数：2、3、5、7，依此类推。当除到第 i 个质数得到非整数时，我们就知道数组里缺的是 i。

        但它是常数时间和常数空间吗？只有当你有办法在 O(1) 时间和 O(1) 空间内取得第 i 个质数时才行。而我们并没有这种办法。

        还能做哪些计算呢？其实完全不必搞质数这一套。为什么不直接把所有数字乘起来呢？

        - **唯一吗？** 是的。设想 1 * 2 * 3 * ... * n。现在，想象划掉其中一个数字。这样得到的结果，与划掉任何其他数字得到的结果都不同。
        - **常数时间和常数空间吗？** 是的。

        - **可逆吗？** 我们来想想。如果把“当前的乘积”与“没有去掉任何数字时应有的乘积”作比较，我们能找出缺失的数字吗？当然可以。只要用 `full_product` 除以 `actual_product`，就能知道 `actual_product` 中缺的是哪个数字。

        只存在一个问题：这个乘积实在太大、太大、太大了。如果 n 是 20，乘积大约在 2,000,000,000,000,000,000 这个量级。

        我们仍然可以走这条路，但需要用 `BigInteger` 类。

        ```java
        int missingOne(int[] array) {
            BigInteger fullProduct = productToN(array.length + 1);

            BigInteger actualProduct = new BigInteger("1");
            for (int i = 0; i < array.length; i++) {
                BigInteger value = new BigInteger(array[i] + "");
                actualProduct = actualProduct.multiply(value);
            }

            BigInteger missingNumber = fullProduct.divide(actualProduct);
            return Integer.parseInt(missingNumber.toString());
        }

        BigInteger productToN(int n) {
            BigInteger fullProduct = new BigInteger("1");
            for (int i = 2; i <= n; i++) {
                fullProduct = fullProduct.multiply(new BigInteger(i + ""));
            }
            return fullProduct;
        }
        ```

        不过，完全没必要搞这么复杂。我们可以改用求和。它同样是唯一的。

        求和还有一个好处：计算 1 到 n 之间所有数字之和，已经有闭式表达式（closed form expression）了。即 `n(n + 1) / 2`。

        !!! note "注"
            大多数候选人大概不会记得 1 到 n 的求和公式，这没关系。不过面试官可能会让你推导它。可以这样想：把序列 0 + 1 + 2 + 3 + ... + n 中的最小值和最大值配对，得到：(0, n) + (1, n-1) + (2, n-3)，以此类推。每一对的和都是 n，一共有 (n+1)/2 对。但万一 n 是偶数，使得 (n+1)/2 不是整数呢？这种情况下，同样把最小值和最大值配对，可以得到 n/2 对，每对的和为 n+1。两种情况下，结果都归结为 `n(n + 1) / 2`。

        改为求和会大幅推迟溢出（overflow）问题，但并不能完全避免它。你应该和面试官讨论这个问题，看看他/她希望你如何处理。对许多面试官来说，只要提到这一点就已经足够了。

        ##### 第二部分：找出两个缺失的数

        这部分要难得多。我们先看看，在两个数字缺失的情况下，前面那几种方法能告诉我们什么。

        - 求和：用这种方法，我们得到的是两个缺失数字之和。
        - 求积：用这种方法，我们得到的是两个缺失数字之积。

        不幸的是，只知道和是不够的。例如，如果和是 10，那它可能对应 (1, 9)、(2, 8)，还有另外几种组合。乘积也是同样的道理。

        我们又回到了问题第一部分所处的同一个境地。我们需要一种计算，使得结果在所有可能的缺失数字对上都是唯一的。

        或许真的存在这样的计算（质数那种方法可行，但它不是常数时间），不过面试官大概并不指望你懂这类数学。

        那我们还能做什么？回到我们已经能做到的事情上。我们可以得到 x + y，也可以得到 x * y。单独看每个结果，都会留下一堆可能性；但把它们结合起来，就能把范围缩小到具体的两个数字。

        ```text
        x + y = sum      -> y = sum - x
        x * y = product  -> x(sum - x) = product
                            x*sum - x² = product
                            x*sum - x² - product = 0
                            -x² + x*sum - product = 0
        ```

        到这里，我们就可以套用求根公式（quadratic formula）解出 x。一旦得到 x，也就能算出 y。

        实际上你还可以做许多别的计算。事实上，几乎任何其他（非“线性”的）计算都能给出 x 和 y 的值。

        就这一部分而言，我们换一种计算。与其用 1 * 2 * ... * n 的乘积，不如用平方和：1² + 2² + ... + n²。这样对 `BigInteger` 的依赖就没那么关键了，因为代码至少在小 n 上还能跑得动。我们可以和面试官讨论这一点是否重要。

        ```text
        x + y = s      -> y = s - x
        x² + y² = t    -> x² + (s - x)² = t
                          2x² - 2sx + s² - t = 0
        ```

        回想求根公式：

        ```text
        x = [-b +- sqrt(b² - 4ac)] / 2a
        ```

        其中，在这个问题里：

        ```text
        a = 2
        b = -2s
        c = s² - t
        ```

        实现起来就相当直接了。

        ```java
        int[] missingTwo(int[] array) {
            int max_value = array.length + 2;
            int rem_square = squareSumToN(max_value, 2);
            int rem_one = max_value * (max_value + 1) / 2;

            for (int i = 0; i < array.length; i++) {
                rem_square -= array[i] * array[i];
                rem_one -= array[i];
            }

            return solveEquation(rem_one, rem_square);
        }

        int squareSumToN(int n, int power) {
            int sum = 0;
            for (int i = 1; i <= n; i++) {
                sum += (int) Math.pow(i, power);
            }
            return sum;
        }
        int[] solveEquation(int r1, int r2) {
            /* ax^2 + bx + c
             * -->
             * x = [-b +- sqrt(b^2 - 4ac)] / 2a
             * 在这个问题里，必须取 + 号，不能取 - 号 */
            int a = 2;
            int b = -2 * r1;
            int c = r1 * r1 - r2;

            double part1 = -1 * b;
            double part2 = Math.sqrt(b*b - 4 * a * c);
            double part3 = 2 * a;

            int solutionX = (int) ((part1 + part2) / part3);
            int solutionY = r1 - solutionX;

            int[] solution = {solutionX, solutionY};
            return solution;
        }
        ```

        你可能会注意到，求根公式通常会给出两个答案（就是其中的 + 或 - 部分），但在我们的代码里，只用了 (+) 的结果，从没检查 (-) 那个答案。这是为什么？

        “另一个”解的存在，并不意味着其中一个是正确解、另一个是“假”的。它的意思是：恰好有两个 x 值都能正确满足我们的方程：2x² - 2sx + (s² - t) = 0。

        确实如此，确实有两个。那另一个是谁呢？另一个值就是 y！

        如果这没能让你立刻想通，请记住 x 和 y 是可以互换的。假如我们之前解的是 y 而不是 x，最终会得到完全相同的方程：2y² - 2sy + (s² - t) = 0。所以 y 当然能满足 x 的方程，x 也能满足 y 的方程——它们本就是同一个方程。既然 x 和 y 都是形如 2[something]² - 2s[something] + s² - t = 0 的方程的解，那么满足该方程的另一个 something 必然就是 y。

        还没被说服？好吧，我们来做点数学推导。假设我们取 x 的另一个值：[-b - sqrt(b² - 4ac)] / 2a。那么 y 是多少？

        ```text
        x + y = r1
            y = r1 - x
              = r1 - [-b - sqrt(b² - 4ac)]/2a
              = [2a*r1 + b + sqrt(b² - 4ac)]/2a
        ```

        把 a 和 b 的值部分代入，其余部分保持原样：

        ```text
              = [2(2)*r1 + (-2r1) + sqrt(b² - 4ac)]/2a
              = [2r1 + sqrt(b² - 4ac)]/2a
        ```

        记得 b = -2r1。于是我们得到：

        ```text
              = [-b + sqrt(b² - 4ac)]/2a
        ```

        因此，如果我们用 x = `(part1 + part2) / part3`，那么 y 的值就会是 `(part1 - part2) / part3`。

        我们并不在乎哪个叫 x、哪个叫 y，所以用哪个都行。最终结果是一样的。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1718-最短超序列shortest-supersequence/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.18 最短超序列（Shortest Supersequence）</strong></a>
<a class="section-pager__link section-pager__next" href="../1720-持续中位数continuous-median/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.20 持续中位数（Continuous Median）</strong></a>
</nav>
