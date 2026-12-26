---
title: "17.25 单词矩形（Word Rectangle）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.25 单词矩形（Word Rectangle） {#1725-单词矩形word-rectangle}

<div class="chap-meta section-meta"><span>约 1627 字</span><span>阅读约 4 分钟</span></div>

给定一个包含数百万个单词的列表，设计一个算法，构造尽可能大的字母矩形，使每一行都构成一个单词（从左到右读），每一列也都构成一个单词（从上到下读）。单词不必从列表中连续选取，但所有行必须等长，所有列必须等高。

??? tip "提示（3 条）"
    === "提示 1"

        先按单词长度给字典分组，因为你知道每一列的长度必须相同、每一行的长度也必须相同。

    === "提示 2"

        你能找出指定长度和宽度的**单词矩形（word rectangle）**吗？如果干脆把所有可能都试一遍呢？

    === "提示 3"

        你能用前缀树在矩形看起来已经无效时提前终止吗？


??? note "查看解答"
    === "解答"

        #### 解法

        凡是涉及词典的问题，大多可以通过做一些预处理来解决。那么，预处理可以做在哪里呢？

        如果我们要构造一个由单词组成的矩形，我们知道每一行的长度必须相同，每一列的长度也必须相同。那就按长度把词典里的单词分组吧。把这个分组记作 D，其中 `D[i]` 存放所有长度为 i 的单词。

        接下来想想，我们要找的是最大的矩形。那么可能构造出来的最大矩形是多大？它的面积是（最长单词的长度）²。

        ```text
        int maxRectangle = longestWord * longestWord;
        for z = maxRectangle to 1 {
            for each pair of numbers (i, j) where i*j = z {
                /* 尝试构造矩形。成功则返回。 */
            }
        }
        ```

        从可能的最大矩形开始，由大到小地遍历，我们就能保证：第一个构造成功的矩形一定是最大的那个。

        现在来看真正困难的部分：`makeRectangle(int l, int h)`。这个方法试图构造一个长为 l、高为 h 的单词矩形。

        一种做法是遍历 h 个单词的所有（有序）组合，然后检查各列是否也是合法的单词。这样做能行，但效率相当低。

        设想我们要构造一个 6x5 的矩形，前几行是这样的：

        ```text
        there
        queen
        pizza
        ....
        ```

        此时我们已经知道，第一列的开头是 `tqp`。我们知道——或者说应该知道——词典里没有任何单词以 `tqp` 开头。既然明知最终构造不出合法矩形，我们干吗还要继续往下构造呢？

        这就引出了一个更优的解法。我们可以构造一棵**前缀树（trie）**，用来方便地查询某个子串是否是词典中某个单词的前缀。然后，当我们一行一行地构造矩形时，检查各列是否都是合法前缀。如果不是，就立刻失败，而不是继续尝试构造这个矩形。

        下面的代码实现了这个算法。它又长又复杂，所以我们一步一步来看。

        首先做一些预处理，按长度给单词分组。我们创建一个前缀树数组（每种单词长度对应一棵），但先不急着把树建好，等需要时再建。

        ```java
        WordGroup[] groupList = WordGroup.createWordGroups(list);
        int maxWordLength = groupList.length;
        Trie trieList[] = new Trie[maxWordLength];
        ```

        `maxRectangle` 方法是我们代码的“主干”。它从可能的最大矩形面积（也就是 `maxWordLength`²）开始，尝试构造这个尺寸的矩形。如果失败，就把面积减一，再尝试这个更小的新尺寸。第一个能成功构造出来的矩形，一定就是最大的。

        ```java
        Rectangle maxRectangle() {
            int maxSize = maxWordLength * maxWordLength;

            for (int z = maxSize; z > 0; z--) { // 从最大的面积开始
                for (int i = 1; i <= maxWordLength; i++) {
                    if (z % i == 0) {
                        int j = z / i;
                        if (j <= maxWordLength) {
                            /* 构造长为 i、高为 j 的矩形。注意 i * j = z。 */
                            Rectangle rectangle = makeRectangle(i, j);
                            if (rectangle != null) return rectangle;
                        }
                    }
                }
            }
            return null;
        }
        ```

        `makeRectangle` 方法由 `maxRectangle` 调用，负责尝试构造指定长度和高度的矩形。

        ```java
        Rectangle makeRectangle(int length, int height) {
            if (groupList[length-1] == null || groupList[height-1] == null) {
                return null;
            }

            /* 如果还没为这个单词长度建过前缀树，就建一棵 */
            if (trieList[height - 1] == null) {
                LinkedList<String> words = groupList[height - 1].getWords();
                trieList[height - 1] = new Trie(words);
            }

            return makePartialRectangle(length, height, new Rectangle(length));
        }
        ```

        `makePartialRectangle` 方法才是真正干活的地方。传给它的是最终期望的长度和高度，以及一个已经部分成形的矩形。如果这个矩形的高度已经达到最终高度，我们就只需检查各列是否构成合法的完整单词，然后返回。

        否则，我们检查各列是否构成合法前缀。如果不是，就立刻中断，因为不可能在这个半成品的基础上构造出合法矩形。

        但是，如果目前一切正常，所有列都是单词的合法前缀，我们就遍历所有长度合适的单词，把每一个追加到当前矩形上，并以“当前矩形 + 新单词”为基础递归地尝试构造矩形。

        ```java
        Rectangle makePartialRectangle(int l, int h, Rectangle rectangle) {
            if (rectangle.height == h) { // 检查矩形是否已完整
                if (rectangle.isComplete(l, h, groupList[h - 1])) {
                    return rectangle;
                }
                return null;
            }

            /* 把各列拿到前缀树里比对，看是否还有可能构成合法矩形 */
            if (!rectangle.isPartialOK(l, trieList[h - 1])) {
                return null;
            }

            /* 遍历所有长度合适的单词。把每一个加到当前的半成品矩形上，
             * 并递归地尝试构造矩形。 */
            for (int i = 0; i < groupList[l-1].length(); i++) {
                /* 创建一个新矩形，即“当前矩形 + 新单词”。 */
                Rectangle orgPlus = rectangle.append(groupList[l-1].getWord(i));

                /* 用这个新的半成品矩形，试着构造出完整矩形 */
                Rectangle rect = makePartialRectangle(l, h, orgPlus);
                if (rect != null) {
                    return rect;
                }
            }
            return null;
        }
        ```

        `Rectangle` 类表示一个部分或完整成形的单词矩形。可以调用 `isPartialOK` 方法检查这个矩形到目前为止是否合法（也就是说，所有列都是单词的前缀）。`isComplete` 方法的作用类似，但它检查的是每一列是否都构成一个完整单词。

        ```java
        public class Rectangle {
            public int height, length;
            public char[][] matrix;

            /* 构造一个“空”矩形。长度是固定的，但高度会随着我们不断添加
             * 单词而变化。 */
            public Rectangle(int l) {
                height = 0;
                length = l;
            }

            /* 构造一个指定长度和高度的字母矩形数组，底层由指定的字母矩阵
             * 支撑。（这里假定作为参数传入的长度和高度与数组参数的维度
             * 是一致的。） */
            public Rectangle(int length, int height, char[][] letters) {
                this.height = letters.length;
                this.length = letters[0].length;
                matrix = letters;
            }

            public char getLetter(int i, int j) { return matrix[i][j]; }
            public String getColumn(int i) { ... }

            /* 检查所有列是否合法。所有行已经知道是合法的，因为它们都是
             * 直接按词典里的单词加进来的。 */
            public boolean isComplete(int l, int h, WordGroup groupList) {
                if (height == h) {
                    /* 检查每一列是否都是词典里的一个单词。 */
                    for (int i = 0; i < l; i++) {
                        String col = getColumn(i);
                        if (!groupList.containsWord(col)) {
                            return false;
                        }
                    }
                    return true;
                }
                return false;
            }

            public boolean isPartialOK(int l, Trie trie) {
                if (height == 0) return true;
                for (int i = 0; i < l; i++) {
                    String col = getColumn(i);
                    if (!trie.contains(col)) {
                        return false;
                    }
                }
                return true;
            }

            /* 把字符串 s 追加到当前矩形的各行之后，创建一个新矩形。 */
            public Rectangle append(String s) { ... }
        }
        ```

        `WordGroup` 类是存放某一特定长度所有单词的简单容器。为了方便查找，我们把这些单词同时存进一个哈希表和一个 `ArrayList`。

        `WordGroup` 里的这些列表是通过静态方法 `createWordGroups` 创建的。

        ```java
        public class WordGroup {
            private HashMap<String, Boolean> lookup = new HashMap<String, Boolean>();
            private ArrayList<String> group = new ArrayList<String>();
            public boolean containsWord(String s) { return lookup.containsKey(s); }
            public int length() { return group.size(); }
            public String getWord(int i) { return group.get(i); }
            public ArrayList<String> getWords() { return group; }

            public void addWord(String s) {
                group.add(s);
                lookup.put(s, true);
            }

            public static WordGroup[] createWordGroups(String[] list) {
                WordGroup[] groupList;
                int maxWordLength = 0;
                /* 找出最长单词的长度 */
                for (int i = 0; i < list.length; i++) {
                    if (list[i].length() > maxWordLength) {
                        maxWordLength = list[i].length();
                    }
                }

                /* 把词典里的单词按相同长度分组。
                 * groupList[i] 将存放一组单词，每个单词的长度都是 (i+1)。 */
                groupList = new WordGroup[maxWordLength];
                for (int i = 0; i < list.length; i++) {
                    /* 这里用 wordLength - 1 而不是 wordLength，因为它要作为
                     * 下标使用，而且没有长度为 0 的单词 */
                    int wordLength = list[i].length() - 1;
                    if (groupList[wordLength] == null) {
                        groupList[wordLength] = new WordGroup();
                    }
                    groupList[wordLength].addWord(list[i]);
                }
                return groupList;
            }
        }
        ```

        这道题的完整代码（包括 `Trie` 和 `TrieNode` 的代码）可以在代码附件里找到。要注意的是，在这么复杂的问题里，你很可能只需要写出伪代码。想在这么短的时间里写出完整代码，几乎是不可能的。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1724-最大子矩阵max-submatrix/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.24 最大子矩阵（Max Submatrix）</strong></a>
<a class="section-pager__link section-pager__next" href="../1726-稀疏相似度sparse-similarity/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.26 稀疏相似度（Sparse Similarity）</strong></a>
</nav>
