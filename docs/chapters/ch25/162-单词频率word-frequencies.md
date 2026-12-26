---
title: "16.2 单词频率（Word Frequencies）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.2 单词频率（Word Frequencies） {#162-单词频率word-frequencies}

<div class="chap-meta section-meta"><span>约 373 字</span><span>阅读约 1 分钟</span></div>

设计一个方法，找出任意给定单词在一本书中出现的频率。如果我们要把这个算法运行多次呢？

??? tip "提示（2 条）"
    === "提示 1"

        想一想这道题理论上最好的运行时间是多少。如果你的解法达到了这个最好可能的运行时间，那你大概也没法做得更好了。

    === "提示 2"

        你能用哈希表来优化重复查询的情况吗？


??? note "查看解答"
    === "概述"

        我们先从简单的情形说起。

    === "解法：单次查询"

        在这种情况下，我们只需逐词遍历这本书，统计某个单词出现的次数。这需要 O(n) 的时间。我们知道无法做得更好，因为书里的每个单词都必须看一遍。

        ```java
        int getFrequency(String[] book, String word) {
            word = word.trim().toLowerCase();
            int count = 0;
            for (String w : book) {
                if (w.trim().toLowerCase().equals(word)) {
                    count++;
                }
            }
            return count;
        }
        ```

        我们还把字符串转成了小写，并去掉了首尾空白。至于这一步是否必要（甚至是否可取），你可以和面试官讨论。

    === "解法：重复查询"

        如果这个操作要反复执行，那我们多半可以承担一些时间和额外的内存，先对这本书做预处理。我们可以建一个哈希表，把单词映射到它的频率。这样任何单词的频率都能在 O(1) 时间内查到。代码如下。

        ```java
        HashMap<String, Integer> setupDictionary(String[] book) {
            HashMap<String, Integer> table =
                    new HashMap<String, Integer>();
            for (String word : book) {
                word = word.toLowerCase();
                if (word.trim() != "") {
                    if (!table.containsKey(word)) {
                        table.put(word, 0);
                    }
                    table.put(word, table.get(word) + 1);
                }
            }
            return table;
        }

        int getFrequency(HashMap<String, Integer> table, String word) {
            if (table == null || word == null) return -1;
            word = word.toLowerCase();
            if (table.containsKey(word)) {
                return table.get(word);
            }
            return 0;
        }
        ```

        注意，这类题目实际上相当容易。因此，面试官会特别盯着你有多细心。你检查各种错误情况了吗？

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../161-数字交换number-swapper/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.1 数字交换（Number Swapper）</strong></a>
<a class="section-pager__link section-pager__next" href="../163-交点intersection/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.3 交点（Intersection）</strong></a>
</nav>
