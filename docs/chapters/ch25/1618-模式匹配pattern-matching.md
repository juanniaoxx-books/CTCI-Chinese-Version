---
title: "16.18 模式匹配（Pattern Matching）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.18 模式匹配（Pattern Matching） {#1618-模式匹配pattern-matching}

<div class="chap-meta section-meta"><span>约 1399 字</span><span>阅读约 3 分钟</span></div>

给定两个字符串 `pattern` 和 `value`。`pattern` 字符串只由字母 a 和 b 组成，描述字符串内部的一种模式。例如，字符串 catcatgocatgo 匹配模式 aabab（其中 cat 是 a，go 是 b）。它也匹配 a、ab、b 这样的模式。写一个方法，判断 `value` 是否匹配 `pattern`。

??? tip "提示（7 条）"
    === "提示 1"

        先从暴力解法入手。你能把 a 和 b 的所有可能性都试一遍吗？

    === "提示 2"

        注意，两个子串 a 和 b 中必有一个是从字符串开头开始的。这就减少了很多可能性。

    === "提示 3"

        别忘了处理这种可能：模式串的第一个字符是 b。

    === "提示 4"

        分析运行时间时要小心。如果你遍历 O(n²) 个子串，而每个子串都做一次 O(n) 的字符串比较，那么总运行时间就是 O(n³)。

    === "提示 5"

        假设你给模式中“a”那部分定下了一个具体的值，那么 b 有多少种可能？

    === "提示 6"

        由于 a 的取值决定了 b 的取值（反之亦然），而且 a 或 b 之中必有一个从整个值的开头开始，所以把模式切分开的方式只应该有 O(n) 种可能。

    === "提示 7"

        你应该能给出一个 O(n²) 的算法。


??? note "查看解答"
    === "解答"

        #### 解法

        和往常一样，我们可以从简单的暴力解法开始。

        **暴力解法**

        暴力算法的思路就是：把 a 和 b 的所有可能取值都试一遍，然后检查是否可行。

        我们可以枚举 a 的所有子串和 b 的所有可能子串。长度为 n 的字符串一共有 O(n²) 个子串，所以光这一层实际就要花 O(n⁴) 时间。但接下来，对 a 和 b 的每一组取值，我们还需要按这个模式拼出新字符串并比较是否相等。这个拼接/比较步骤需要 O(n) 时间，因此总运行时间是 O(n⁵)。

        ```text
        for each possible substring a
            for each possible substring b
                candidate = buildFromPattern(pattern, a, b)
                if candidate equals value
                    return true
        ```

        哎哟。

        一个简单的优化是注意到：如果模式以 'a' 开头，那么 a 对应的字符串必须从 `value` 的开头开始。（否则，就是 b 对应的字符串必须从 `value` 的开头开始。）因此，a 的可能取值不是 O(n²) 个，而是 O(n) 个。

        于是算法就是：检查模式是以 a 还是以 b 开头。如果以 b 开头，我们就把它“取反”（把每个 'a' 翻成 'b'，把每个 'b' 翻成 'a'），让它以 'a' 开头。然后，枚举 a 的所有可能子串（每个都必须从下标 0 开始）和 b 的所有可能子串（每个都必须从 a 结束之后的某个字符开始）。和之前一样，我们再把这个模式拼出的字符串与原字符串比较。

        这个算法现在需要 O(n⁴) 时间。

        我们还能再做一处小的（可选的）优化。如果字符串以 'b' 而不是 'a' 开头，我们其实不需要真的做这个“取反”。`buildFromPattern` 方法可以处理好这件事。我们可以把模式中的第一个字符看作“主字符串”（main string），另一个字符看作“备用字符串”（alternate string）。`buildFromPattern` 方法可以根据 'a' 是主字符串还是备用字符串，拼出对应的字符串。

        ```java
        boolean doesMatch(String pattern, String value) {
            if (pattern.length() == 0) return value.length() == 0;

            int size = value.length();
            for (int mainSize = 0; mainSize < size; mainSize++) {
                String main = value.substring(0, mainSize);
                for (int altStart = mainSize; altStart <= size; altStart++) {
                    for (int altEnd = altStart; altEnd <= size; altEnd++) {
                        String alt = value.substring(altStart, altEnd);
                        String cand = buildFromPattern(pattern, main, alt);
                        if (cand.equals(value)) {
                            return true;
                        }
                    }
                }
            }
            return false;
        }

        String buildFromPattern(String pattern, String main, String alt) {
            StringBuffer sb = new StringBuffer();
            char first = pattern.charAt(0);
            for (char c : pattern.toCharArray()) {
                if (c == first) {
                    sb.append(main);
                } else {
                    sb.append(alt);
                }
            }
            return sb.toString();
        }
        ```

        我们应该找一个更优的算法。

        **优化**

        让我们梳理一下当前的算法。枚举主字符串的所有取值相当快（只需要 O(n) 时间）。慢的是备用字符串：O(n²) 时间。我们应该研究怎么优化这一部分。

        假设我们有 `aabab` 这样的模式，并把它与字符串 `catcatgocatgo` 比较。一旦我们选定“cat”作为 a 的候选值，那么 a 对应的字符串总共要占九个字符（三个 a，每个长度为三）。因此，b 对应的字符串必须占掉剩下的四个字符，每个长度为二。而且，我们其实也确切知道它们必须出现在哪些位置。如果 a 是 cat，模式是 aabab，那么 b 必须是 go。

        换句话说，一旦选定了 a，b 也就确定了，不需要再去枚举。只要收集关于 `pattern` 的一些基本统计量（a 的个数、b 的个数、各自首次出现的位置），再枚举 a（或者说主字符串）的取值就足够了。

        ```java
        boolean doesMatch(String pattern, String value) {
            if (pattern.length() == 0) return value.length() == 0;

            char mainChar = pattern.charAt(0);
            char altChar = mainChar == 'a' ? 'b' : 'a';
            int size = value.length();

            int countOfMain = countOf(pattern, mainChar);
            int countOfAlt = pattern.length() - countOfMain;
            int firstAlt = pattern.indexOf(altChar);
            int maxMainSize = size / countOfMain;

            for (int mainSize = 0; mainSize <= maxMainSize; mainSize++) {
                int remainingLength = size - mainSize * countOfMain;
                String first = value.substring(0, mainSize);
                if (countOfAlt == 0 || remainingLength % countOfAlt == 0) {
                    int altIndex = firstAlt * mainSize;
                    int altSize = countOfAlt == 0 ? 0 : remainingLength / countOfAlt;
                    String second = countOfAlt == 0 ? "" :
                                    value.substring(altIndex, altSize + altIndex);

                    String cand = buildFromPattern(pattern, first, second);
                    if (cand.equals(value)) {
                        return true;
                    }
                }
            }
            return false;
        }

        int countOf(String pattern, char c) {
            int count = 0;
            for (int i = 0; i < pattern.length(); i++) {
                if (pattern.charAt(i) == c) {
                    count++;
                }
            }
            return count;
        }

        String buildFromPattern(...) { /* 与前面相同 */ }
        ```

        这个算法需要 O(n²) 时间，因为我们枚举了主字符串的 O(n) 种可能，而每一种都要花 O(n) 的时间拼接并比较字符串。

        另外注意，我们也缩小了要尝试的主字符串长度范围。如果主字符串在模式里出现了三次，那么它的长度不可能超过 `value` 长度的三分之一。

        **优化（另一种写法）**

        如果你不喜欢“先拼出一个字符串、只为了比较它、然后又把它丢掉”这种活，我们可以把它去掉。

        取而代之的是，我们仍然像之前那样枚举 a 和 b 的取值。但这一次，为了检查字符串是否匹配模式（在给定 a、b 取值的情况下），我们沿着 `value` 走一遍，把每个子串与 a、b 字符串的第一次出现做比较。

        ```java
        boolean doesMatch(String pattern, String value) {
            if (pattern.length() == 0) return value.length() == 0;

            char mainChar = pattern.charAt(0);
            char altChar = mainChar == 'a' ? 'b' : 'a';
            int size = value.length();

            int countOfMain = countOf(pattern, mainChar);
            int countOfAlt = pattern.length() - countOfMain;
            int firstAlt = pattern.indexOf(altChar);
            int maxMainSize = size / countOfMain;

            for (int mainSize = 0; mainSize <= maxMainSize; mainSize++) {
                int remainingLength = size - mainSize * countOfMain;
                if (countOfAlt == 0 || remainingLength % countOfAlt == 0) {
                    int altIndex = firstAlt * mainSize;
                    int altSize = countOfAlt == 0 ? 0 : remainingLength / countOfAlt;
                    if (matches(pattern, value, mainSize, altSize, altIndex)) {
                        return true;
                    }
                }
            }
            return false;
        }

        /* 遍历 pattern 和 value。对 pattern 中的每个字符，判断它对应的是主字符串还是
         * 备用字符串；然后检查 value 中接下来的这组字符是否与这些字符最初的那一组
         * （主字符串或备用字符串）相同。 */
        boolean matches(String pattern, String value, int mainSize, int altSize,
                        int firstAlt) {
            int stringIndex = mainSize;
            for (int i = 1; i < pattern.length(); i++) {
                int size = pattern.charAt(i) == pattern.charAt(0) ? mainSize : altSize;
                int offset = pattern.charAt(i) == pattern.charAt(0) ? 0 : firstAlt;
                if (!isEqual(value, offset, stringIndex, size)) {
                    return false;
                }
                stringIndex += size;
            }
            return true;
        }

        /* 检查两个子串是否相等：从给定的偏移量开始，一直比较 size 个字符。 */
        boolean isEqual(String s1, int offset1, int offset2, int size) {
            for (int i = 0; i < size; i++) {
                if (s1.charAt(offset1 + i) != s1.charAt(offset2 + i)) {
                    return false;
        ```

        （`isEqual` 方法在第 513 页版面末尾处被截断，其余部分接下一页。）

        ```java
                }
            }
            return true;
        }
        ```

        这个算法仍然要花 O(n²) 的时间，但好处是当匹配很早就失败时（通常都会如此）可以短路。上一个算法必须先做完构造字符串的所有工作，才能知道它已经失败了。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1617-连续子序列contiguous-sequence/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.17 连续子序列（Contiguous Sequence）</strong></a>
<a class="section-pager__link section-pager__next" href="../1619-池塘大小pond-sizes/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.19 池塘大小（Pond Sizes）</strong></a>
</nav>
