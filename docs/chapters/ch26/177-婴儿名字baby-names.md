---
title: "17.7 婴儿名字（Baby Names）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.7 婴儿名字（Baby Names） {#177-婴儿名字baby-names}

<div class="chap-meta section-meta"><span>约 2438 字</span><span>阅读约 6 分钟</span><span>图 1</span><span>表 2</span></div>

每年政府都会公布 10000 个最常见的婴儿名字及其频率（用这个名字的婴儿数量）。唯一的问题是，有些名字有多种拼法。例如，“John”和“Jon”本质上是同一个名字，但在名单里会被分开列出。给定两个列表，一个是名字/频率，另一个是等价名字对，写一个算法打印出每个名字真实频率的新列表。注意，如果 John 和 Jon 是同义词，Jon 和 Johnny 也是同义词，那么 John 和 Johnny 就是同义词。（这种关系既是传递的，也是对称的。）在最终的列表里，任何一个名字都可以作为“真正的”名字。

**示例**

输入：

名字：John (15)、Jon (12)、Chris (13)、Kris (4)、Christopher (19)

同义词：(Jon, John)、(John, Johnny)、(Chris, Kris)、(Chris, Christopher)

输出：John (27)、Kris (36)

??? tip "提示（9 条）"
    === "提示 1"

        讨论一下朴素解法：把同义词对应的名字合并起来。你怎么识别传递关系？A == B、A == C、C == D 意味着 A == D == B == C。

    === "提示 2"

        这道题的核心是把名字按各种拼写分组。做到这一步之后，统计频率就相对容易了。

    === "提示 3"

        可以尝试维护一个映射，把每个名字映射到它“真正”的拼写。你还需要一个从真名到所有同义词的映射。有时候，你可能需要把两组不同的名字合并起来。先把这个算法玩一玩，看看能不能跑通，然后再看能不能简化、优化它。

    === "提示 4"

        上面那种思路有个更省事的做法：让每个名字映射到一个备选拼写列表。当某一组里的名字被置为与另一组里的名字相等时，应该发生什么？

    === "提示 5"

        如果每个名字都映射到一张“它的其他拼写形式”的列表，那么当你把 X 和 Y 设为**同义词（synonym）**时，可能要更新很多张列表。如果 X 是 `{A, B, C}` 的同义词，而 Y 是 `{D, E, F}` 的同义词，那么你就需要把 `{Y, D, E, F}` 加进 A 的同义词列表、B 的同义词列表、C 的同义词列表，以及 X 的同义词列表。对 `{Y, D, E, F}` 也是如此。我们能不能把这件事做得更快？

    === "提示 6"

        换个做法：X、A、B、C 应当映射到同一个集合实例 `{X, A, B, C}`，Y、D、E、F 应当映射到同一个实例 `{Y, D, E, F}`。这样，当我们把 X 和 Y 设为同义词时，只要把其中一个集合复制进另一个就可以了（比如把 `{Y, D, E, F}` 加进 `{X, A, B, C}`）。除此之外，我们还要怎样改动哈希表？

    === "提示 7"

        另一种思路是把它看成一个图。那要怎样实现？

    === "提示 8"

        我们可以把“X、Y 是同义词”看作在 X 节点和 Y 节点之间加一条边。那么接下来，我们怎样找出各个同义词组？

    === "提示 9"

        每个连通子图（connected subgraph）都代表一组同义词。要找出每一组，我们可以反复做广度优先搜索（breadth-first search）或深度优先搜索（depth-first search）。


??? note "查看解答"
    === "概述"

        我们先从一个好例子开始。我们希望这个例子里既有一些带多个同义词的名字，也有一些一个同义词都没有的名字。此外，我们还希望同义词列表在“哪个名字在左边、哪个名字在右边”这一点上是多样的。举例来说，在构造 (John, Jonathan, Jon, Johnny) 这一组时，我们可不希望 Johnny 永远是左边那个名字。

        下面这份列表应该就挺合适。

        | 名字 | 数量 |
        | --- | --- |
        | John | 10 |
        | Jon | 3 |
        | Davis | 2 |
        | Kari | 3 |
        | Johnny | 11 |
        | Carlton | 8 |
        | Carleton | 2 |
        | Jonathan | 9 |
        | Carrie | 5 |

        | 名字 | 别名 |
        | --- | --- |
        | Jonathan | John |
        | Jon | Johnny |
        | Johnny | John |
        | Kari | Carrie |
        | Carleton | Carlton |

        最终列表应该大致是这样：John (33)、Kari (8)、Davis (2)、Carleton (10)。

    === "解法一"

        假设婴儿名字列表是以哈希表的形式给到我们的。（如果不是，自己建一个也很容易。）

        我们可以开始从同义词列表里读入一对对名字。读到 (Jonathan, John) 这一对时，我们就可以把 Jonathan 和 John 的计数合并到一起。不过我们得记住自己见过这一对，因为将来可能会发现 Jonathan 还等价于别的名字。

        我们可以用一个哈希表（L1），把每个名字映射到它的“真正”名字。我们还需要知道，给定一个“真正”的名字，有哪些名字与它等价。这些会存放在哈希表 L2 里。注意，L2 相当于 L1 的反向查找。

        ```text
        READ (Jonathan, John)
            L1.ADD Jonathan -> John
            L2.ADD John -> Jonathan
        READ (Jon, Johnny)
            L1.ADD Jon -> Johnny
            L2.ADD Johnny -> Jon
        READ (Johnny, John)
            L1.ADD Johnny -> John
            L1.UPDATE Jon -> John
            L2.UPDATE John -> Jonathan, Johnny, Jon
        ```

        如果之后我们发现 John 等价于（比方说）Jonny，就需要在 L1 和 L2 里查找这些名字，并把所有与它们等价的名字合并起来。

        这样做是可行的，但维护这两个列表未免过于复杂。

        换个思路，我们可以把这些名字看成**等价类（equivalence class）**。当我们找到 (Jonathan, John) 这一对时，就把它们放进同一个集合（也就是等价类）里。每个名字都映射到它的等价类。集合中的所有元素都映射到同一个集合实例。

        如果我们需要合并两个集合，就把其中一个集合复制进另一个，并更新哈希表，让它指向新的集合。

        ```text
        READ (Jonathan, John)
            CREATE Set1 = Jonathan, John
            L1.ADD Jonathan -> Set1
            L1.ADD John -> Set1
        READ (Jon, Johnny)
            CREATE Set2 = Jon, Johnny
            L1.ADD Jon -> Set2
            L1.ADD Johnny -> Set2
        READ (Johnny, John)
            COPY Set2 into Set1.
                Set1 = Jonathan, John, Jon, Johnny
            L1.UPDATE Jon -> Set1
            L1.UPDATE Johnny -> Set1
        ```

        在上面的最后一步里，我们遍历了 Set2 中的所有元素，并把引用更新为指向 Set1。在做这件事的同时，我们记录下名字的总频率。

        ```java
        HashMap<String, Integer> trulyMostPopular(HashMap<String, Integer> names,
                                                  String[][] synonyms) {
            /* 解析列表并初始化等价类。*/
            HashMap<String, NameSet> groups = constructGroups(names);

            /* 合并等价类。 */
            mergeClasses(groups, synonyms);

            /* 转换回哈希表。 */
            return convertToMap(groups);
        }

        /* 这是算法的核心。逐对读出名字，合并它们的等价类，并把次要类的映射更新为
         * 指向第一个集合。*/
        void mergeClasses(HashMap<String, NameSet> groups, String[][] synonyms) {
            for (String[] entry : synonyms) {
                String name1 = entry[0];
                String name2 = entry[1];
                NameSet set1 = groups.get(name1);
                NameSet set2 = groups.get(name2);
                if (set1 != set2) {
                    /* 总是把较小的集合合并进较大的集合。 */
                    NameSet smaller = set2.size() < set1.size() ? set2 : set1;
                    NameSet bigger = set2.size() < set1.size() ? set1 : set2;

                    /* 合并列表 */
                    Set<String> otherNames = smaller.getNames();
                    int frequency = smaller.getFrequency();
                    bigger.copyNamesWithFrequency(otherNames, frequency);

                    /* 更新映射 */
                    for (String name : otherNames) {
                        groups.put(name, bigger);
                    }
                }
            }
        }

        /* 读入（名字, 频率）对，并初始化名字到 NameSet（等价类）的映射。*/
        HashMap<String, NameSet> constructGroups(HashMap<String, Integer> names) {
            HashMap<String, NameSet> groups = new HashMap<String, NameSet>();
            for (Entry<String, Integer> entry : names.entrySet()) {
                String name = entry.getKey();
                int frequency = entry.getValue();
                NameSet group = new NameSet(name, frequency);
                groups.put(name, group);
            }
            return groups;
        }

        HashMap<String, Integer> convertToMap(HashMap<String, NameSet> groups) {
            HashMap<String, Integer> list = new HashMap<String, Integer>();
            for (NameSet group : groups.values()) {
                list.put(group.getRootName(), group.getFrequency());
            }
            return list;
        }

        public class NameSet {
            private Set<String> names = new HashSet<String>();
            private int frequency = 0;
            private String rootName;

            public NameSet(String name, int freq) {
                names.add(name);
                frequency = freq;
                rootName = name;
            }

            public void copyNamesWithFrequency(Set<String> more, int freq) {
                names.addAll(more);
                frequency += freq;
            }

            public Set<String> getNames() { return names; }
            public String getRootName() { return rootName; }
            public int getFrequency() { return frequency; }
            public int size() { return names.size(); }
        }
        ```

        这个算法的运行时间有点难算。一种思考方式是去想最坏情况是什么。

        对这个算法来说，最坏情况是所有名字都等价——于是我们必须不停地合并集合。而且，最坏情况下合并还应该以最糟的顺序发生：反复地两两合并集合。每次合并都要把一个集合的元素复制进另一个已有集合，并更新这些元素上的指针。集合越大，这一步就越慢。

        如果你注意到它与归并排序（那里要把单元素数组合并成双元素数组，再把双元素数组合并成四元素数组，直到最终得到完整的数组）的相似之处，你可能会猜它是 O(N log N)。这个猜测是对的。

        如果你没看出这种相似性，这里还有另一种思考方式。

        假设我们有名字 (a, b, c, d, ..., z)。在最坏情况下，我们先把这些元素配对成等价类：(a, b)、(c, d)、(e, f)、……、(y, z)。然后，我们再把它们两两合并：(a, b, c, d)、(e, f, g, h)、……、(w, x, y, z)。我们一直这样做，直到最后只剩下一个类。

        在每一轮“扫描”列表、合并集合的过程中，有一半的元素被搬进新的集合。每轮扫描需要 O(N) 的工作量。（要合并的集合变少了，但每个集合变大了。）

        我们要扫描多少轮？每一轮扫描之后，集合的数量都是之前的一半。因此，我们会做 O(log N) 轮扫描。

        既然要做 O(log N) 轮扫描，每轮 O(N) 的工作量，总运行时间就是 O(N log N)。

        这已经相当不错了，但我们来看看能不能做得更快。

        ##### 优化解法

        要优化旧解法，我们应当想清楚到底是什么让它慢。本质上，是合并和更新指针这两件事。

        那么，如果我们干脆不做这些呢？如果我们只是把两个名字之间存在等价关系这件事标记出来，而暂时不对这些信息做任何处理呢？

        在这种情况下，我们实际上是在构建一张图。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p555.jpg" alt="图（原书 PDF 第 555 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 555 页）：名字之间的等价关系构成的无向图，John/Jonathan/Johnny/Jon、Carlton/Carleton、Kari/Carrie 各为一个连通分量，Davis 孤立无连接</figcaption>
        </figure>

        ```text
           Kari          Carlton             John
            │               │              ╱      ╲
          Carrie        Carleton       Johnny    Jonathan
                                           │
                                          Jon

                       Davis
        ```

        接下来呢？从视觉上看这似乎很简单。每个连通分量（component）都是一组等价的名字。我们只需要按连通分量把名字分组，把它们的频率加总，然后返回一个列表，每组里随便挑一个名字作为代表。

        在实践中这该怎么做？我们可以选一个名字，做一次深度优先（或广度优先）搜索，把一个连通分量里所有名字的频率加起来。我们必须确保每个连通分量恰好被访问一次。这很容易做到：在图搜索中，一个节点被发现之后就标记为已访问，并且只对 `visited` 为 false 的节点启动搜索。

        ```java
        HashMap<String, Integer> trulyMostPopular(HashMap<String, Integer> names,
                                                  String[][] synonyms) {
            /* 创建数据。 */
            Graph graph = constructGraph(names);
            connectEdges(graph, synonyms);

            /* 找出连通分量。 */
            HashMap<String, Integer> rootNames = getTrueFrequencies(graph);
            return rootNames;
        }

        /* 把所有名字作为节点加入图中。 */
        Graph constructGraph(HashMap<String, Integer> names) {
            Graph graph = new Graph();
            for (Entry<String, Integer> entry : names.entrySet()) {
                String name = entry.getKey();
                int frequency = entry.getValue();
                graph.createNode(name, frequency);
            }
            return graph;
        }

        /* 连接同义的拼法。 */
        void connectEdges(Graph graph, String[][] synonyms) {
            for (String[] entry : synonyms) {
                String name1 = entry[0];
                String name2 = entry[1];
                graph.addEdge(name1, name2);
            }
        }

        /* 对每个连通分量做一次 DFS。如果某个节点之前已经被访问过，那么它所在的
         * 连通分量已经计算过了。 */
        HashMap<String, Integer> getTrueFrequencies(Graph graph) {
            HashMap<String, Integer> rootNames = new HashMap<String, Integer>();
            for (GraphNode node : graph.getNodes()) {
                if (!node.isVisited()) { // 已经访问过这个连通分量
                    int frequency = getComponentFrequency(node);
                    String name = node.getName();
                    rootNames.put(name, frequency);
                }
            }
            return rootNames;
        }

        /* 做深度优先搜索，求出这个连通分量的总频率，并把每个节点标记为已访问。*/
        int getComponentFrequency(GraphNode node) {
            if (node.isVisited()) return 0; // 已经访问过

            node.setIsVisited(true);
            int sum = node.getFrequency();
        ```

        ```java
            for (GraphNode child : node.getNeighbors()) {
                sum += getComponentFrequency(child);
            }
            return sum;
        }

        /* GraphNode 与 Graph 的代码本身相当直白，可在随书下载的代码答案中找到。*/
        ```

        要分析效率，可以分别考察算法各个部分的效率。

        - 读取数据相对于数据的规模是线性的，因此需要 O(B + P) 时间，其中 B 是婴儿名字的数量，P 是同义词对的数量。这是因为我们对每一条输入数据只做常数量的工作。

        - 计算频次时，在所有的图搜索过程中，每条边都恰好被“碰”一次，每个节点也恰好被碰一次，用来检查它是否已被访问过。这一部分的时间是 O(B + P)。

        因此，算法的总时间是 O(B + P)。我们知道不可能做得比这更好，因为至少必须把 B + P 条数据读进来。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../176-数-2-的个数count-of-2s/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.6 数 2 的个数（Count of 2s）</strong></a>
<a class="section-pager__link section-pager__next" href="../178-马戏团叠塔circus-tower/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.8 马戏团叠塔（Circus Tower）</strong></a>
</nav>
