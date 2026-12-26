---
title: "16.15 猜色游戏（Master Mind）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.15 猜色游戏（Master Mind） {#1615-猜色游戏master-mind}

<div class="chap-meta section-meta"><span>约 497 字</span><span>阅读约 1 分钟</span></div>

Master Mind 这个游戏的玩法如下：

计算机有四个槽位，每个槽位里会放一个球，球是红色（R）、黄色（Y）、绿色（G）或蓝色（B）。例如，计算机可能是 RGGB（1 号槽位是红色，2 号和 3 号槽位是绿色，4 号槽位是蓝色）。

你作为玩家，要猜出答案。例如，你可能猜 YRGB。

如果你猜对了某个槽位的颜色，就得到一次“命中”（hit）。如果你猜的颜色存在、但位置不对，就得到一次“伪命中”（pseudo-hit）。注意，已经算作命中的槽位永远不能算作伪命中。

例如，如果实际答案是 RGBY，而你猜 GGRR，那么你得到一次命中和一次伪命中。

写一个方法，给定猜测和答案，返回命中和伪命中的数量。

??? tip "提示（2 条）"
    === "提示 1"

        先试着创建一个数组，记录每个条目出现的频率。

    === "提示 2"

        为了让实现更简单、更清晰，你也许可以借助别的方法和类。


??? note "查看解答"
    === "解答"

        #### 解法

        这道题很直白，但出人意料地容易犯小错。你应该用各种测试用例极其彻底地检查自己的代码。

        我们实现的思路是：先创建一个频次数组（frequency array），记录 `solution` 中每个字符出现的次数，但不计入槽位已经“命中”的那些位置。然后，我们遍历 `guess` 来统计伪命中的数量。

        下面的代码实现了这个算法。

        ```java
        class Result {
            public int hits = 0;
            public int pseudoHits = 0;

            public String toString() {
                return "(" + hits + ", " + pseudoHits + ")";
            }
        }

        int code(char c) {
            switch (c) {
                case 'B':
                    return 0;
                case 'G':
                    return 1;
                case 'R':
                    return 2;
                case 'Y':
                    return 3;
                default:
                    return -1;
            }
        }

        int MAX_COLORS = 4;

        Result estimate(String guess, String solution) {
            if (guess.length() != solution.length()) return null;

            Result res = new Result();
            int[] frequencies = new int[MAX_COLORS];

            /* 统计命中次数，并建立频次表 */
            for (int i = 0; i < guess.length(); i++) {
                if (guess.charAt(i) == solution.charAt(i)) {
                    res.hits++;
                } else {
                    /* 只有在不是命中的情况下，才增加频次表（频次表用于统计伪命中）；
                     * 如果这个槽位是命中，说明它已经被“用掉”了。 */
                    int code = code(solution.charAt(i));
                    frequencies[code]++;
                }
            }

            /* 统计伪命中 */
            for (int i = 0; i < guess.length(); i++) {
                int code = code(guess.charAt(i));
                if (code >= 0 && frequencies[code] > 0 &&
                        guess.charAt(i) != solution.charAt(i)) {
                    res.pseudoHits++;
                    frequencies[code]--;
                }
            }
            return res;
        }
        ```

        注意，题目的算法越简单，写出干净、正确的代码就越重要。在这个例子里，我们把 `code(char c)` 抽成了单独的方法，还创建了一个 `Result` 类来承载结果，而不是直接把结果打印出来。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1614-最佳直线best-line/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.14 最佳直线（Best Line）</strong></a>
<a class="section-pager__link section-pager__next" href="../1616-子数组排序sub-sort/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.16 子数组排序（Sub Sort）</strong></a>
</nav>
