---
title: "17.22 单词转换（Word Transformer）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.22 单词转换（Word Transformer） {#1722-单词转换word-transformer}

<div class="chap-meta section-meta"><span>约 1898 字</span><span>阅读约 4 分钟</span></div>

给定词典中两个长度相同的单词，写一个方法，每次只改动一个字母，把一个单词变成另一个单词。每一步得到的新单词都必须在词典中。

**示例**

输入：DAMP, LIKE

输出：DAMP -> LAMP -> LIMP -> LIME -> LIKE

??? tip "提示（7 条）"
    === "提示 1"

        从暴力的递归解法入手。先生成所有与目标单词相差一次编辑的单词，检查它们是否在字典里，然后沿这条路径继续尝试。

    === "提示 2"

        有了暴力解法之后，试着找一种更快的方法来获得所有“相差一次编辑”的合法单词。你不想在绝大多数结果都不是合法字典单词的情况下，把相差一次编辑的字符串全都造出来。

    === "提示 3"

        要想快速得到相差一次编辑的合法单词，试着用某种有用的方式给字典里的单词分组。注意：所有形如 b_ll 的单词（比如 bill、ball、bell 和 bull）都只差一次编辑。不过，它们并不是与 bill 相差一次编辑的全部单词。

    === "提示 4"

        建立一个从**通配符（wildcard）**形式（例如 `b_ll`）到该形式下所有单词的映射。这样，当你想找出与 `bill` 只差一次编辑的所有单词时，只要在这个映射里查 `_ill`、`b_ll`、`bi_l` 和 `bil_` 就可以了。

    === "提示 5"

        你之前的算法大概类似于深度优先搜索。你能让它更快吗？

    === "提示 6"

        广度优先搜索往往比深度优先搜索更快——不一定是在最坏情况下，但在很多情况下确实如此。为什么？你能做出比它更快的方法吗？

    === "提示 7"

        如果从源单词和目标单词同时出发做广度优先搜索，会怎样？


??? note "查看解答"
    === "解答"

        #### 解法

        我们先从一个朴素解法开始，然后一步步走向更优的解法。

        ##### 暴力解法

        解决这个问题的一种办法，就是把单词按所有可能的方式转换（当然，每一步都要检查它是不是一个合法的单词），然后看看能不能到达最终的单词。

        举个例子，单词 bold 会被转换成：

        - aold, bold, ..., zold
        - bald, bbld, ..., bzld
        - boad, bobd, ..., bozd
        - bola, bolb, ..., bolz

        如果得到的字符串不是合法的单词，或者我们已经访问过这个单词，我们就终止（不再沿这条路径继续走下去）。

        这本质上是一次深度优先搜索，其中两个单词之间只要差一次编辑，就存在一条“边”。这意味着这个算法不会找到最短路径，它只会找到一条路径。

        如果我们想找到最短路径，就应该改用广度优先搜索。

        ```java
        LinkedList<String> transform(String start, String stop, String[] words) {
            HashSet<String> dict = setupDictionary(words);
            HashSet<String> visited = new HashSet<String>();
            return transform(visited, start, stop, dict);
        }

        HashSet<String> setupDictionary(String[] words) {
            HashSet<String> hash = new HashSet<String>();
            for (String word : words) {
                hash.add(word.toLowerCase());
            }
            return hash;
        }

        LinkedList<String> transform(HashSet<String> visited, String startWord,
                                     String stopWord, Set<String> dictionary) {
            if (startWord.equals(stopWord)) {
                LinkedList<String> path = new LinkedList<String>();
                path.add(startWord);
                return path;
            } else if (visited.contains(startWord) || !dictionary.contains(startWord)) {
                return null;
            }

            visited.add(startWord);
            ArrayList<String> words = wordsOneAway(startWord);

            for (String word : words) {
                LinkedList<String> path = transform(visited, word, stopWord, dictionary);
                if (path != null) {
                    path.addFirst(startWord);
                    return path;
                }
            }

            return null;
        }

        ArrayList<String> wordsOneAway(String word) {
            ArrayList<String> words = new ArrayList<String>();
            for (int i = 0; i < word.length(); i++) {
                for (char c = 'a'; c <= 'z'; c++) {
                    String w = word.substring(0, i) + c + word.substring(i + 1);
                    words.add(w);
                }
            }
            return words;
        }
        ```

        这个算法有一处很大的低效：找出所有只差一次编辑的字符串。我们现在的做法是，先枚举出所有只差一次编辑的字符串，然后把不合法的那些淘汰掉。

        理想情况下，我们只想走向那些合法的单词。

        ##### 优化解法

        要想只走向合法的单词，我们显然需要一种办法，能从每个单词走到一张“所有与之相关的合法单词”的列表。

        是什么让两个单词“相关”（只差一次编辑）？只要除了一个字符之外其余字符都相同，它们就只差一次编辑。例如 ball 和 bill 只差一次编辑，因为它们都符合 b_ll 这个形式。因此，一种做法就是把所有形如 b_ll 的单词归到一起。

        我们可以对整个词典做这件事：建立一个从“通配词（wildcard word）”（比如 b_ll）到所有符合该形式的单词的映射。例如，对于一个很小的词典 {all, ill, ail, ape, ale}，映射可能长这样：

        ```text
        _il -> ail
        _le -> ale
        _ll -> all, ill
        _pe -> ape
        a_e -> ape, ale
        a_l -> all, ail
        i_l -> ill
        ai_ -> ail
        al_ -> all, ale
        ap_ -> ape
        il_ -> ill
        ```

        现在，当我们想知道有哪些单词与 ale 只差一次编辑时，只要在哈希表里查 _le、a_e 和 al_ 就可以了。

        除此之外，算法与前面基本相同。

        ```java
        LinkedList<String> transform(String start, String stop, String[] words) {
            HashMapList<String, String> wildcardToWordList = createWildcardToWordMap(words);
            HashSet<String> visited = new HashSet<String>();
            return transform(visited, start, stop, wildcardToWordList);
        }

        /* 从 startWord 到 stopWord 做深度优先搜索，途经每个只差一次编辑的单词。*/
        LinkedList<String> transform(HashSet<String> visited, String start, String stop,
                                     HashMapList<String, String> wildcardToWordList) {
            if (start.equals(stop)) {
                LinkedList<String> path = new LinkedList<String>();
                path.add(start);
                return path;
            } else if (visited.contains(start)) {
                return null;
            }

            visited.add(start);
            ArrayList<String> words = getValidLinkedWords(start, wildcardToWordList);

            for (String word : words) {
                LinkedList<String> path = transform(visited, word, stop, wildcardToWordList);
                if (path != null) {
                    path.addFirst(start);
                    return path;
                }
            }

            return null;
        }

        /* 把词典中的单词插入到“通配形式 -> 单词”的映射中。*/
        HashMapList<String, String> createWildcardToWordMap(String[] words) {
            HashMapList<String, String> wildcardToWords = new HashMapList<String, String>();
            for (String word : words) {
                ArrayList<String> linked = getWildcardRoots(word);
                for (String linkedWord : linked) {
                    wildcardToWords.put(linkedWord, word);
                }
            }
            return wildcardToWords;
        }

        /* 取得与单词关联的通配形式列表。*/
        ArrayList<String> getWildcardRoots(String w) {
            ArrayList<String> words = new ArrayList<String>();
            for (int i = 0; i < w.length(); i++) {
                String word = w.substring(0, i) + "_" + w.substring(i + 1);
                words.add(word);
            }
            return words;
        }

        /* 返回只差一次编辑的单词。*/
        ArrayList<String> getValidLinkedWords(String word,
                HashMapList<String, String> wildcardToWords) {
            ArrayList<String> wildcards = getWildcardRoots(word);
            ArrayList<String> linkedWords = new ArrayList<String>();
            for (String wildcard : wildcards) {
                ArrayList<String> words = wildcardToWords.get(wildcard);
                for (String linkedWord : words) {
                    if (!linkedWord.equals(word)) {
                        linkedWords.add(linkedWord);
                    }
                }
            }
            return linkedWords;
        }

        /* HashMapList<String, String> 是一个从 String 映射到
         * ArrayList<String> 的 HashMap。实现见附录。*/
        ```

        这样已经能工作了，但我们还能让它更快。

        一个优化方向是把深度优先搜索换成广度优先搜索。如果路径数为零或只有一条，两种算法速度相当。不过，如果存在多条路径，广度优先搜索可能跑得更快。

        广度优先搜索找到的是两个节点之间的最短路径，而深度优先搜索找到的只是任意一条路径。这意味着，深度优先搜索为了找到一个连接，可能沿着一条又长又绕的路走，而事实上这两个节点可能离得很近。

        ##### 最优解法

        如前所述，我们可以用广度优先搜索来优化。这已经是最快的做法了吗？还不完全是。

        想象两个节点之间的路径长度为 4。用广度优先搜索，我们要访问大约 15⁴ 个节点才能找到它们。

        广度优先搜索向外扩散得非常快。

        反过来，如果我们同时从起点节点和终点节点向外搜索呢？在这种情况下，两次广度优先搜索各自扩展大约两层之后就会相遇。

        - 从起点出发访问的节点数：15²
        - 从终点出发访问的节点数：15²
        - 节点总数：15² + 15²

        这比传统的广度优先搜索好得多。

        我们需要在每个节点处记录已经走过的路径。

        为了实现这个思路，我们用了一个额外的类 BFSData。BFSData 帮我们把逻辑理得更清楚一些，也让我们可以为两次同时进行的广度优先搜索保持相似的框架。否则，就得一直传来传去一大堆单独的变量。

        ```java
        LinkedList<String> transform(String startWord, String stopWord, String[] words) {
            HashMapList<String, String> wildcardToWordList = getWildcardToWordList(words);

            BFSData sourceData = new BFSData(startWord);
            BFSData destData = new BFSData(stopWord);

            while (!sourceData.isFinished() && !destData.isFinished()) {
                /* 从起点向外搜索。*/
                String collision = searchLevel(wildcardToWordList, sourceData, destData);
                if (collision != null) {
                    return mergePaths(sourceData, destData, collision);
                }

                /* 从终点向外搜索。*/
                collision = searchLevel(wildcardToWordList, destData, sourceData);
                if (collision != null) {
                    return mergePaths(sourceData, destData, collision);
                }
            }

            return null;
        }

        /* 搜索一层，如有碰撞则返回。*/
        String searchLevel(HashMapList<String, String> wildcardToWordList,
                           BFSData primary, BFSData secondary) {
            /* 我们一次只想搜索一层。数一数主队列当前这一层有多少个节点，
             * 就只处理这么多节点。之后新节点会继续加到队列末尾。*/
            int count = primary.toVisit.size();
            for (int i = 0; i < count; i++) {
                /* 取出第一个节点。*/
                PathNode pathNode = primary.toVisit.poll();
                String word = pathNode.getWord();

                /* 检查是否已经访问过。*/
                if (secondary.visited.containsKey(word)) {
                    return pathNode.getWord();
                }

                /* 把相邻单词加入队列。*/
                ArrayList<String> words = getValidLinkedWords(word, wildcardToWordList);
                for (String w : words) {
                    if (!primary.visited.containsKey(w)) {
                        PathNode next = new PathNode(w, pathNode);
                        primary.visited.put(w, next);
                        primary.toVisit.add(next);
                    }
                }
            }
            return null;
        }

        LinkedList<String> mergePaths(BFSData bfs1, BFSData bfs2, String connection) {
            PathNode end1 = bfs1.visited.get(connection); // end1 -> source
            PathNode end2 = bfs2.visited.get(connection); // end2 -> dest
            LinkedList<String> pathOne = end1.collapse(false); // 正向
            LinkedList<String> pathTwo = end2.collapse(true); // 反向
            pathTwo.removeFirst(); // 去掉连接点
            pathOne.addAll(pathTwo); // 拼接第二条路径
            return pathOne;
        }

        /* 方法 getWildcardRoots、getWildcardToWordList 和 getValidLinkedWords
         * 与前面的解法相同。*/

        public class BFSData {
            public Queue<PathNode> toVisit = new LinkedList<PathNode>();
            public HashMap<String, PathNode> visited = new HashMap<String, PathNode>();

            public BFSData(String root) {
                PathNode sourcePath = new PathNode(root, null);
                toVisit.add(sourcePath);
                visited.put(root, sourcePath);
            }

            public boolean isFinished() {
                return toVisit.isEmpty();
            }
        }

        public class PathNode {
            private String word = null;
            private PathNode previousNode = null;
            public PathNode(String word, PathNode previous) {
                this.word = word;
                previousNode = previous;
            }

            public String getWord() {
                return word;
            }

            /* 沿路径回溯，返回由节点组成的链表。*/
            public LinkedList<String> collapse(boolean startsWithRoot) {
                LinkedList<String> path = new LinkedList<String>();
                PathNode node = this;
                while (node != null) {
                    if (startsWithRoot) {
                        path.addLast(node.word);
                    } else {
                        path.addFirst(node.word);
                    }
                    node = node.previousNode;
                }
                return path;
            }
        }
        ```

        !!! note "注"
            原书这里有一处名称不一致：注释说 `getWildcardToWordList` 与前面相同，但前面真正定义的方法名是 `createWildcardToWordMap`，而且 `transform` 调用的 `getWildcardToWordList` 在本解法中并没有给出定义。译文按原书保留，阅读时把两者视为同一个方法即可。

        ```java
        /* HashMapList<String, Integer> 是一个从 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        这个算法的运行时间不太好描述，因为它既取决于这门语言长什么样，也取决于实际的源词和目标词。一种说法是：如果每个词都有 E 个与它只差一次编辑的词，而源词与目标词之间的距离为 D，那么运行时间是 O(E^(D/2))。这正是每一次广度优先搜索所要做的工作量。

        当然，要在面试里敲完这么多代码是不现实的，根本不可能。更现实的情况是，你会省掉大量细节：也许只写出 `transform` 和 `searchLevel` 的骨架代码，其余部分略过。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1721-直方图的水量volume-of-histogram/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.21 直方图的水量（Volume of Histogram）</strong></a>
<a class="section-pager__link section-pager__next" href="../1723-最大黑方块max-black-square/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.23 最大黑方块（Max Black Square）</strong></a>
</nav>
