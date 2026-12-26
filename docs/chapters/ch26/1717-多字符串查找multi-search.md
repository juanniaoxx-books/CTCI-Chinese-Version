---
title: "17.17 多字符串查找（Multi Search）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.17 多字符串查找（Multi Search） {#1717-多字符串查找multi-search}

<div class="chap-meta section-meta"><span>约 1429 字</span><span>阅读约 3 分钟</span><span>图 2</span></div>

给定一个字符串 b 和一个较短字符串组成的数组 T，设计一个方法，在 b 中查找 T 里的每个小字符串。

??? tip "提示（4 条）"
    === "提示 1"

        从暴力解法入手。运行时间是多少？

    === "提示 2"

        你能用前缀树吗？

    === "提示 3"

        一种解法是把较大字符串的每一个**后缀（suffix）**都插进前缀树。例如，如果单词是 `dogs`，那么后缀就是 `dogs`、`ogs`、`gs` 和 `s`。这能怎样帮你解题？这里的运行时间是多少？

    === "提示 4"

        另一种做法是，把每个较短的字符串插入前缀树。这会怎样帮你解决问题？运行时间是多少？


??? note "查看解答"
    === "概述"

        我们先从一个例子开始：

        ```text
        T = {"is", "ppi", "hi", "sis", "i", "ssippi"}
        b = "mississippi"
        ```

        注意，在我们的例子里，特意安排了一些会在 b 中多次出现的字符串（比如 “is”）。

    === "解法一"

        暴力解法相当直接：对每一个小字符串，都在大字符串里搜一遍它出现的所有位置。

        ```java
        HashMapList<String, Integer> searchAll(String big, String[] smalls) {
            HashMapList<String, Integer> lookup =
                    new HashMapList<String, Integer>();
            for (String small : smalls) {
                ArrayList<Integer> locations = search(big, small);
                lookup.put(small, locations);
            }
            return lookup;
        }
        /* 找出小字符串在大字符串中所有出现的位置。 */
        ArrayList<Integer> search(String big, String small) {
            ArrayList<Integer> locations = new ArrayList<Integer>();
            for (int i = 0; i < big.length() - small.length() + 1; i++) {
                if (isSubstringAtLocation(big, small, i)) {
                    locations.add(i);
                }
            }
            return locations;
        }
        /* 检查 small 是否出现在 big 中下标 offset 处。 */
        boolean isSubstringAtLocation(String big, String small, int offset) {
            for (int i = 0; i < small.length(); i++) {
                if (big.charAt(offset + i) != small.charAt(i)) {
                    return false;
                }
            }
            return true;
        }

        /* HashMapList<String, Integer> 是一个从 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        我们也可以不自己写 `isSubstringAtLocation`，而是用子串加 `equals` 函数。这样会略快一点（虽然在大 O 意义上没有区别），因为它不必创建一大堆子串。

        这个解法需要 O(kbt) 时间，其中 k 是 T 中最长字符串的长度，b 是大字符串的长度，t 是 T 中小字符串的个数。

    === "解法二"

        要优化它，我们应该想想怎样才能一次性处理 T 中的所有元素，或者设法复用已经做过的工作。

        一种做法是用大字符串的每个**后缀（suffix）**构建一个类似前缀树的数据结构。对于字符串 `bibs`，后缀列表是：`bibs`、`ibs`、`bs`、`s`。

        对应的树如下。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p590.jpg" alt="图（原书 PDF 第 590 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 590 页）：用 “bibs” 的四个后缀构建的前缀树，根节点下有 B、I、S 三棵子树</figcaption>
        </figure>

        ```text
        root
        ├── B
        │   ├── I
        │   │   └── B
        │   │       └── S
        │   └── S
        ├── I
        │   └── B
        │       └── S
        └── S
        ```

        之后你要做的，就是拿 T 中的每个字符串到这棵**后缀树（suffix tree）**里查一遍。注意，如果 “B” 也是一个词，你会查出两个位置。

        ```java
        HashMapList<String, Integer> searchAll(String big, String[] smalls) {
            HashMapList<String, Integer> lookup = new HashMapList<String, Integer>();
            Trie tree = createTrieFromString(big);
            for (String s : smalls) {
                /* 得到每次出现的终止位置。*/
                ArrayList<Integer> locations = tree.search(s);

                /* 换算成起始位置。*/
                subtractValue(locations, s.length());

                /* 插入。*/
                lookup.put(s, locations);
            }
            return lookup;
        }
        Trie createTrieFromString(String s) {
            Trie trie = new Trie();
            for (int i = 0; i < s.length(); i++) {
                String suffix = s.substring(i);
                trie.insertString(suffix, i);
            }
            return trie;
        }

        void subtractValue(ArrayList<Integer> locations, int delta) {
            if (locations == null) return;
            for (int i = 0; i < locations.size(); i++) {
                locations.set(i, locations.get(i) - delta);
            }
        }
        public class Trie {
            private TrieNode root = new TrieNode();

            public Trie(String s) { insertString(s, 0); }
            public Trie() {}

            public ArrayList<Integer> search(String s) {
                return root.search(s);
            }

            public void insertString(String str, int location) {
                root.insertString(str, location);
            }

            public TrieNode getRoot() {
                return root;
            }
        }
        public class TrieNode {
            private HashMap<Character, TrieNode> children;
            private ArrayList<Integer> indexes;
            private char value;

            public TrieNode() {
                children = new HashMap<Character, TrieNode>();
                indexes = new ArrayList<Integer>();
            }

            public void insertString(String s, int index) {
                indexes.add(index);
                if (s != null && s.length() > 0) {
                    value = s.charAt(0);
                    TrieNode child = null;
                    if (children.containsKey(value)) {
                        child = children.get(value);
                    } else {
                        child = new TrieNode();
                        children.put(value, child);
                    }
                    String remainder = s.substring(1);
                    child.insertString(remainder, index + 1);
                } else {
                    children.put('\0', null); // 终止字符
                }
            }

            public ArrayList<Integer> search(String s) {
                if (s == null || s.length() == 0) {
                    return indexes;
                } else {
                    char first = s.charAt(0);
                    if (children.containsKey(first)) {
                        String remainder = s.substring(1);
                        return children.get(first).search(remainder);
                    }
                }
                return null;
            }

            public boolean terminates() {
                return children.containsKey('\0');
            }

            public TrieNode getChild(char c) {
                return children.get(c);
            }
        }

        /* HashMapList<String, Integer> 是一个从 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        创建这棵树需要 O(b²) 时间，查询各个小字符串的位置需要 O(kt) 时间。

        > **提醒**：k 是 T 中最长字符串的长度，b 是大字符串的长度，t 是 T 中小字符串的个数。

        总运行时间是 O(b² + kt)。

        在不知道输入大致长什么样的前提下，你没法把 O(bkt)（上一个解法的运行时间）和 O(b² + kt) 直接比出高下。如果 b 非常大，那么 O(bkt) 更可取。但如果你手上有很多小字符串，那么 O(b² + kt) 可能更好。

    === "解法三"

        另一种做法是，把所有小字符串都塞进一棵前缀树。例如，字符串 `{i, is, pp, ms}` 会得到下面这棵前缀树。节点下面挂着的星号（*）表示这个节点正好是一个完整单词的结尾。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p593.jpg" alt="图（原书 PDF 第 593 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 593 页）：由 {i, is, pp, ms} 构建的前缀树，根节点下有 I、P、M 三棵子树，带 * 的节点表示单词结尾</figcaption>
        </figure>

        ```text
        root
        ├── I
        │   ├── S
        │   │   └── *
        │   └── *
        ├── P
        │   └── P
        │       └── *
        └── M
            └── S
                └── *
        ```

        现在，我们想找出 `mississippi` 中的所有单词，于是从每一个字符开始，沿着这棵前缀树往下走。

        - `m`：先拿 `mississippi` 的第一个字母 m 到前缀树里查。刚走到 mi，就走不下去了。
        - `i`：接着看 `mississippi` 的第二个字符 i。我们看到 i 是一个完整单词，就把它加进列表。我们还可以沿着 i 继续走到 is，字符串 is 也是一个完整单词，同样加进列表。这个节点下面没有更多子节点了，于是移到 `mississippi` 的下一个字符。
        - `s`：现在看 s。顶层没有 s 节点，所以直接看下一个字符。
        - `s`：又是一个 s。继续看下一个字符。
        - `i`：又看到一个 i。我们走到前缀树里的 i 节点。i 是一个完整单词，于是把它加进列表。我们还沿着 i 继续走到 is，字符串 is 也是一个完整单词，同样加进列表。这个节点下面没有更多子节点了，于是移到 `mississippi` 的下一个字符。
        - `s`：看 s。顶层没有 s 节点。
        - `s`：又是一个 s。继续看下一个字符。
        - `i`：走到 i 节点。i 是一个完整单词，把它加进去。`mississippi` 的下一个字符是 p，而这里没有 p 节点，于是到此为止。
        - `p`：看到一个 p，这里没有 p 节点。
        - `p`：又是一个 p。
        - `i`：走到 i 节点。i 是一个完整单词，把它加进去。`mississippi` 后面没有字符了，于是到此结束。

        !!! note "译注"
            原文第 8、11 条写的是“把它加入前缀树”（add it to the trie），从上下文看应为加入结果列表。

        每当我们找到一个完整的“小”单词，就把它加进一个列表，同时记下它在大字符串（`mississippi`）中被找到的位置。

        下面的代码实现了这个算法。

        ```java
        HashMapList<String, Integer> searchAll(String big, String[] smalls) {
            HashMapList<String, Integer> lookup = new HashMapList<String, Integer>();
            int maxLen = big.length();
            TrieNode root = createTreeFromStrings(smalls, maxLen).getRoot();

            for (int i = 0; i < big.length(); i++) {
                ArrayList<String> strings = findStringsAtLoc(root, big, i);
                insertIntoHashMap(strings, lookup, i);
            }

            return lookup;
        }
        /* 把每个字符串插入前缀树（前提是字符串长度不超过 maxLen）。*/
        Trie createTreeFromStrings(String[] smalls, int maxLen) {
            Trie tree = new Trie("");
            for (String s : smalls) {
                if (s.length() <= maxLen) {
                    tree.insertString(s, 0);
                }
            }
            return tree;
        }
        /* 找出前缀树中以 big 的下标 “start” 处开头的字符串。*/
        ArrayList<String> findStringsAtLoc(TrieNode root, String big, int start) {
            ArrayList<String> strings = new ArrayList<String>();
            int index = start;
            while (index < big.length()) {
                root = root.getChild(big.charAt(index));
                if (root == null) break;
                if (root.terminates()) { // 是完整的字符串，加入列表
                    strings.add(big.substring(start, index + 1));
                }
                index++;
            }
            return strings;
        }

        /* HashMapList<String, Integer> 是一个从 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        这个算法创建前缀树需要 O(kt) 时间，搜索所有字符串需要 O(bk) 时间。

        > **提醒**：k 是 T 中最长字符串的长度，b 是大字符串的长度，t 是 T 中小字符串的个数。

        解决这道题的总时间是 O(kt + bk)。

        解法一的时间是 O(kbt)，我们知道 O(kt + bk) 一定比 O(kbt) 快。

        解法二的时间是 O(b² + kt)。由于 b 总是大于 k（如果不是这样，那么我们就知道那个特别长的字符串 k 根本不可能在 b 中找到），所以解法三也比解法二快。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1716-按摩师the-masseuse/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.16 按摩师（The Masseuse）</strong></a>
<a class="section-pager__link section-pager__next" href="../1718-最短超序列shortest-supersequence/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.18 最短超序列（Shortest Supersequence）</strong></a>
</nav>
