---
title: "17.15 最长单词（Longest Word）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.15 最长单词（Longest Word） {#1715-最长单词longest-word}

<div class="chap-meta section-meta"><span>约 776 字</span><span>阅读约 2 分钟</span></div>

给定一个单词列表，写一个程序找出其中最长的、由列表中其他单词组成的单词。

**示例**

输入：cat, banana, dog, nana, walk, walker, dogwalker

输出：dogwalker

??? tip "提示（4 条）"
    === "提示 1"

        试着简化这道题：如果你只需要找出列表中最长的、由另外两个单词拼成的单词，会怎么做？

    === "提示 2"

        如果我们只想知道列表中由其他单词拼成的最长单词，就可以从长到短遍历所有单词，检查每个单词能否由其他单词拼成。检查的办法是：把字符串在所有可能的位置切开。

    === "提示 3"

        把前面的想法推广到多个单词。我们能不能把每个单词都按所有可能的方式拆开？

    === "提示 4"

        当你发现自己的递归算法非常低效时，试着去找找其中重复出现的子问题。


??? note "查看解答"
    === "解答"

        #### 解法

        这道题看上去很复杂，所以我们先把它简化一下。如果只要求找出由列表中另外**两个**单词组成的最长单词，该怎么做？

        我们可以这样解决：从最长的单词到最短的单词遍历这个列表。对每个单词，把它切分成所有可能的两段，然后检查左半段和右半段是否都包含在列表里。

        伪代码大致如下：

        ```java
        String getLongestWord(String[] list) {
            String[] array = list.SortByLength();
            /* 建立映射表以便快速查找 */
            HashMap<String, Boolean> map = new HashMap<String, Boolean>;

            for (String str : array) {
                map.put(str, true);
            }

            for (String s : array) {
                // 切成所有可能的两段
                for (int i = 1; i < s.length(); i++) {
                    String left = s.substring(0, i);
                    String right = s.substring(i);
                    // 检查两段是否都在数组中
                    if (map[left] == true && map[right] == true) {
                        return s;
                    }
                }
            }
            return str;
        }
        ```

        !!! note "注"
            以上是原书给出的伪代码，照原样译出。其中 `new HashMap<String, Boolean>;` 少了构造用的括号，末尾的 `return str;` 也应为返回空值之类的写法——原书在此处只求示意，完整可运行的版本见下页。

        当我们只想找出由两个单词拼成的词时，这个做法非常合适。但如果一个单词可以由任意多个其他单词构成呢？

        在这种情况下，我们可以采用非常相似的思路，只做一处改动：不再只是查一下右半段是否在数组中，而是递归地判断能否用数组中的其他元素把右半段拼出来。

        下面的代码实现了这个算法：

        ```java
        String printLongestWord(String arr[]) {
            HashMap<String, Boolean> map = new HashMap<String, Boolean>();
            for (String str : arr) {
                map.put(str, true);
            }
            Arrays.sort(arr, new LengthComparator()); // 按长度排序
            for (String s : arr) {
                if (canBuildWord(s, true, map)) {
                    System.out.println(s);
                    return s;
                }
            }
            return "";
        }

        boolean canBuildWord(String str, boolean isOriginalWord,
                             HashMap<String, Boolean> map) {
            if (map.containsKey(str) && !isOriginalWord) {
                return map.get(str);
            }
            for (int i = 1; i < str.length(); i++) {
                String left = str.substring(0, i);
                String right = str.substring(i);
                if (map.containsKey(left) && map.get(left) == true &&
                    canBuildWord(right, false, map)) {
                    return true;
                }
            }
            map.put(str, false);
            return false;
        }
        ```

        注意，这个解法里我们做了一点小优化。我们使用**动态规划（dynamic programming）／记忆化（memoization）**的方式，把结果缓存到多次调用之间。这样一来，如果我们需要反复检查“testingtester”能否被拼出来，也只需要计算一次。

        为了完成上述优化，代码里用了一个布尔标志 `isOriginalWord`。`canBuildWord` 方法既会针对原始单词调用，也会针对每个子串调用，而它的第一步就是到缓存里查之前算过的结果。可是对原始单词就有问题了：`map` 里它们的值被初始化成 `true`，而我们并不想返回 `true`（因为一个单词不能仅由它自己组成）。所以，对于原始单词，我们直接用 `isOriginalWord` 标志跳过这项检查。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1714-最小的-k-个数smallest-k/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.14 最小的 K 个数（Smallest K）</strong></a>
<a class="section-pager__link section-pager__next" href="../1716-按摩师the-masseuse/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.16 按摩师（The Masseuse）</strong></a>
</nav>
