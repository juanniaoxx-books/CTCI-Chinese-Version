---
title: "17.13 重新加空格（Re-Space）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.13 重新加空格（Re-Space） {#1713-重新加空格re-space}

<div class="chap-meta section-meta"><span>约 1763 字</span><span>阅读约 4 分钟</span></div>

哦，不！你一不小心把一份长文档里所有的空格、标点和大小写都弄丢了。像“I reset the computer. It still didn't boot!”这样的句子变成了“iresetthecomputeritstilldidntboot”。标点和大小写你稍后再处理；现在你需要把空格重新插回去。大多数单词都在字典里，但有几个不在。给定一个字典（一个字符串列表）和文档（一个字符串），设计一个算法把文档重新断开，使得无法识别的字符数最少。

**示例：**

输入：jesslookedjustliketimherbrother

输出：jess looked just like tim her brother（7 个无法识别的字符）

??? tip "提示（6 条）"
    === "提示 1"

        试试递归的思路。

    === "提示 2"

        你能把所有可能性都试一遍吗？那大概会是什么样子？

    === "提示 3"

        你可以从两种角度来理解递归算法所做的选择：（1）在每个字符处，我该不该在这里放一个空格？（2）下一个空格应该放在哪里？这两种角度都能用递归来解。

    === "提示 4"

        这个递归算法会反复遇到相同的子问题吗？你能用哈希表（hash table）来优化吗？

    === "提示 5"

        在现实中我们知道，有些路径根本走不成一个单词。比如，没有任何单词以 hellothisism 开头。当我们沿着一条明知行不通的路径往下走时，能不能提前终止？

    === "提示 6"

        想要提前终止，试试前缀树。


??? note "查看解答"
    === "解答"

        #### 解法

        有些面试官喜欢直奔主题，直接把具体问题抛给你。但也有些面试官喜欢先铺一大堆无关的背景，这道题就是如此。遇到这种情况，把问题提炼到它真正要问的东西上会很有用。

        就这道题而言，真正要问的是：怎样把字符串切分成一个个单词，使得被“排除在”解析之外的字符尽可能少。

        注意，我们并不打算“理解”这个字符串。把“thisisawesome”解析成“this is a we some”和解析成“this is awesome”，在我们眼里是一回事。

        ##### 暴力解法

        这道题的关键在于：用子问题的解来定义整个问题的解（也就是切分后的字符串）。一种做法是沿着字符串递归下去。

        我们要做的第一个选择是：第一个空格插在哪里？第一个字符之后？第二个字符之后？还是第三个字符之后？

        拿 `thisismikesfavoritefood` 这样的字符串来想一下。第一个空格插在哪儿？

        - 如果把空格插在 t 之后，我们就得到 1 个无效字符。
        - 插在 th 之后，是 2 个无效字符。
        - 插在 thi 之后，是 3 个无效字符。
        - 到 this，我们得到了一个完整的单词，无效字符为 0。
        - 到 thisi，是 5 个无效字符。
        - ……以此类推。

        选好第一个空格之后，我们可以递归地再选第二个空格，然后是第三个空格，依此类推，直到把整个字符串处理完。

        我们从所有这些选择里挑出最好的那个（无效字符最少），然后返回。

        函数应该返回什么？我们既需要这条递归路径上的无效字符数，也需要实际切分出来的结果。所以，我们用一个自己写的 `ParseResult` 类把两者一起返回。

        ```java
        String bestSplit(HashSet<String> dictionary, String sentence) {
            ParseResult r = split(dictionary, sentence, 0);
            return r == null ? null : r.parsed;
        }

        ParseResult split(HashSet<String> dictionary, String sentence, int start) {
            if (start >= sentence.length()) {
                return new ParseResult(0, "");
            }

            int bestInvalid = Integer.MAX_VALUE;
            String bestParsing = null;
            String partial = "";
            int index = start;
            while (index < sentence.length()) {
                char c = sentence.charAt(index);
                partial += c;
                int invalid = dictionary.contains(partial) ? 0 : partial.length();
                if (invalid < bestInvalid) { // 短路
                    /* 递归：在这个字符之后放一个空格。如果这比当前的最优结果更好，
                     * 就替换掉最优结果。 */
                    ParseResult result = split(dictionary, sentence, index + 1);
                    if (invalid + result.invalid < bestInvalid) {
                        bestInvalid = invalid + result.invalid;
                        bestParsing = partial + " " + result.parsed;
                        if (bestInvalid == 0) break; // 短路
                    }
                }

                index++;
            }
            return new ParseResult(bestInvalid, bestParsing);
        }

        public class ParseResult {
            public int invalid = Integer.MAX_VALUE;
            public String parsed = "";
            public ParseResult(int inv, String p) {
                invalid = inv;
                parsed = p;
            }
        }
        ```

        这里我们用到了两处**短路（short circuit）**。

        - 第 22 行：如果当前的无效字符数已经超过了已知的最优值，那我们就知道这条递归路径不可能是理想的，根本没必要再走下去。
        - 第 30 行：如果某条路径的无效字符数为 0，那我们知道不可能做得比这更好了，直接采用这条路径就行。

        这个算法的运行时间是多少？实际上很难准确描述，因为它取决于（英语）这门语言本身。

        一种看法是：想象一门古怪的语言，递归中的几乎所有路径都会被走到。这种情况下，我们每处理一个字符都要做两个选择。如果字符串有 n 个字符，运行时间就是 O(2ⁿ)。

        ##### 优化

        通常，当一个递归算法具有指数级的运行时间时，我们会用**记忆化（memoization）**（也就是把结果缓存起来）来优化它。要做到这一点，我们得先找出公共子问题。

        递归路径在哪里重叠？换句话说，公共子问题在哪里？

        还是拿 `thisismikesfavoritefood` 这个字符串来想象。同样，假设每一个子串都是合法的单词。

        这种情况下，我们会尝试把第一个空格插在 t 之后，也会尝试插在 th 之后（还有很多别的选择）。想一想接下来的选择是什么。

        ```text
        split(thisismikesfavoritefood) ->
            t + split(hisismikesfavoritefood)
            OR th + split(isismikesfavoritefood)
            OR ...

        split(hisismikesfavoritefood) ->
            h + split(isismikesfavoritefood)
            OR ...
        ```

        在 t 之后和 h 之后各加一个空格，跟在 th 之后加一个空格，走的是同一条递归路径。既然 `split(isismikesfavoritefood)` 的结果每次都一样，算两遍就没有意义了。

        我们应该把结果缓存起来。做法是用一张**哈希表（hash table）**，把当前子串映射到 `ParseResult` 对象上。

        其实我们不必拿当前子串当键。字符串里的起始下标就足以代表这个子串了。毕竟，如果真要用子串，我们用的也不过是 `sentence.substring(start, sentence.length)`。这张哈希表只需要把起始下标映射到“从该下标一直到字符串末尾的最优切分”。

        而且，既然键是起始下标，我们根本不需要真正的哈希表，用一个 `ParseResult` 对象数组就够了。它同样能起到“从下标映射到对象”的作用。

        代码和前面的函数基本相同，只是多接收一个 memo 表（缓存）。我们在函数开头先查表，在返回前把结果写进表里。

        ```java
        String bestSplit(HashSet<String> dictionary, String sentence) {
            ParseResult[] memo = new ParseResult[sentence.length()];
            ParseResult r = split(dictionary, sentence, 0, memo);
            return r == null ? null : r.parsed;
        }

        ParseResult split(HashSet<String> dictionary, String sentence, int start,
                          ParseResult[] memo) {
            if (start >= sentence.length()) {
                return new ParseResult(0, "");
            } if (memo[start] != null) {
                return memo[start];
            }

            int bestInvalid = Integer.MAX_VALUE;
            String bestParsing = null;
            String partial = "";
            int index = start;
            while (index < sentence.length()) {
                char c = sentence.charAt(index);
                partial += c;
                int invalid = dictionary.contains(partial) ? 0 : partial.length();
                if (invalid < bestInvalid) { // 短路
                    /* 递归：在这个字符之后放一个空格。如果这比当前的最优结果更好，
                     * 就替换掉最优结果。 */
                    ParseResult result = split(dictionary, sentence, index + 1, memo);
                    if (invalid + result.invalid < bestInvalid) {
                        bestInvalid = invalid + result.invalid;
                        bestParsing = partial + " " + result.parsed;
                        if (bestInvalid == 0) break; // 短路
                    }
                }

                index++;
            }
            memo[start] = new ParseResult(bestInvalid, bestParsing);
            return memo[start];
        }
        ```

        !!! note "注"
            原书此处印作 `} if (memo[start] != null) {`（第 11 行），疑为 `} else if (memo[start] != null) {` 漏排。两种写法在本函数中行为一致，译文照原样转录。

        理解这个算法的运行时间，比前一个解法还要费劲。同样，我们还是想象那种极其古怪的情况：几乎任何子串看起来都像合法的单词。

        一种分析思路是意识到：对每个 i 的取值，`split(i)` 只会被计算一次。假设我们已经调用过 `split(i+1)` 一直到 `split(n - 1)`，那么调用 `split(i)` 时会发生什么？

        ```text
        split(i) -> calls:
            split(i + 1)
            split(i + 2)
            split(i + 3)
            split(i + 4)
            ...
            split(n - 1)
        ```

        每一次递归调用都已经算过了，所以它们只是立刻返回。做 n - i 次、每次 O(1) 时间的调用，总共要花 O(n - i) 时间。也就是说，`split(i)` 最多花 O(i) 时间。

        用同样的逻辑，可以再看 `split(i - 1)`、`split(i - 2)` 等等。如果计算 `split(n - 1)` 要 1 次调用，计算 `split(n - 2)` 要 2 次调用，计算 `split(n - 3)` 要 3 次调用……计算 `split(0)` 要 n 次调用，那我们总共做了多少次调用？这基本上就是从 1 加到 n，也就是 O(n²)。因此，这个函数的运行时间是 O(n²)。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1712-binodebinode/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.12 BiNode（BiNode）</strong></a>
<a class="section-pager__link section-pager__next" href="../1714-最小的-k-个数smallest-k/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.14 最小的 K 个数（Smallest K）</strong></a>
</nav>
