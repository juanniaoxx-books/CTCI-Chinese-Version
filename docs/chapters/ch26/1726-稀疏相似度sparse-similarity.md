---
title: "17.26 稀疏相似度（Sparse Similarity）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.26 稀疏相似度（Sparse Similarity） {#1726-稀疏相似度sparse-similarity}

<div class="chap-meta section-meta"><span>约 4114 字</span><span>阅读约 10 分钟</span></div>

两份文档（各含互不相同的单词）的相似度定义为交集大小除以并集大小。例如，如果文档由整数组成，{1, 5, 3} 和 {1, 7, 2, 3} 的相似度是 0.4，因为交集大小为 2，并集大小为 5。

我们有一长串文档（值互不相同，每个文档带一个 ID），并且认为它们之间的相似度是“稀疏的”。也就是说，任意挑两份文档，它们的相似度极可能是 0。设计一个算法，返回文档 ID 对及其相似度组成的列表。

只打印相似度大于 0 的对。空文档完全不应打印。为简单起见，你可以假设每份文档都表示为一个互不相同整数的数组。

**示例**

输入：

```text
13: {14, 15, 100, 9, 3}
16: {32, 1, 9, 3, 5}
19: {15, 29, 2, 6, 8, 7}
24: {7, 10}
```

输出：

```text
ID1, ID2 : SIMILARITY
13, 19   : 0.1
13, 16   : 0.25
19, 24   : 0.14285714285714285
```

??? tip "提示（14 条）"
    === "提示 1"

        解法一：先从一个简单算法开始——把每个文档与所有其他文档逐一比较。怎样才能尽可能快地算出两个文档的相似度？

    === "提示 2"

        解法一：要计算两个文档的相似度，试着用某种方式重新组织数据。排序？换一种数据结构？

    === "提示 3"

        解法一：你应该能做出一个 O(A+B) 的算法来计算两个文档的相似度。

    === "提示 4"

        解法一：交集与并集之间是什么关系？你能由其中一个算出另一个吗？

    === "提示 5"

        解法一：要理解两个集合的并集与交集之间的关系，可以想想**韦恩图（Venn diagram）**——两个圆相互重叠的那种图。

    === "提示 6"

        解法二：人们很容易去想一些小优化——比如记录每个数组中的最小值和最大值。这样在特定情况下，你可以很快判断两个数组是否不重叠。这种做法（以及类似的小优化）的问题在于：你仍然需要把每个文档与所有其他文档比较。它没有利用“相似度是稀疏的”这一事实。既然文档数量很多，我们就真的不能把所有文档两两比较（哪怕这种比较很快）。所有这类解法都是 O(D²)，其中 D 是文档数量。我们不应该把所有文档两两比较。

    === "提示 7"

        解法二：如果不能让所有文档两两比较，我们就得往下钻，从元素层面看问题。先考虑一个朴素解法，再看能不能把它推广到多个文档。

    === "提示 8"

        解法二：一种思路是，我们需要能够极快地取出“与某个特定文档有一定相似度的所有文档”的列表。（再次强调，不能靠“看一遍所有文档、快速剔除不相似的文档”来做，那至少是 O(D²)。）

    === "提示 9"

        解法二：沿着前面那条提示继续想，我们可以问：与 `{13, 16, 21, 3}` 这样的文档有一定相似度的文档列表，是由什么决定的？这个列表具有哪些属性？我们又怎样把所有这样的文档收集起来？

    === "提示 10"

        解法二：与 `{13, 16, 21, 3}` 相似的文档列表，包含所有含 13、16、21 和 3 的文档。我们怎样才能高效地找出这个列表？记住，我们要对很多文档做这件事，所以做一些预处理是说得通的。

    === "提示 11"

        解法二：试着建一张哈希表，从每个单词映射到包含该单词的文档。这样我们就能轻松找出所有与 `{13, 16, 21, 3}` 有一定相似度的文档。

    === "提示 12"

        解法二：一旦你有了轻松找出与某个文档相似的文档的办法，就可以把这些文档过一遍，用一个简单算法计算它们的相似度。你能做得更快吗？具体来说，你能直接从哈希表算出相似度吗？

    === "提示 13"

        解法二：设想你要用一张从单词映射到文档的哈希表，来查找与 `{1, 4, 6}` 相似的文档。做这次查找时，同一个文档 ID 会多次出现。这说明什么？

    === "提示 14"

        解法三：还有一种不同的解法。考虑把所有文档中的所有单词都取出来，扔进一个巨大的列表里，然后对这个列表排序。假设你依然知道每个单词来自哪个文档。你要怎样追踪那些相似的文档对？


??? note "查看解答"
    === "解答"

        #### 解法

        这听起来是道相当棘手的题，所以我们先从**暴力解法（brute force）**入手。就算没别的用处，它至少能帮我们把问题想明白。

        记住，每个文档都是一个由互不相同的“单词”构成的数组，而每个“单词”其实就是一个整数。

        ##### 暴力解法

        暴力算法简单到不能再简单：把所有数组两两比较一遍就行。每次比较时，计算两个数组**交集（intersection）**的大小和**并集（union）**的大小。

        注意，我们只想在相似度大于 0 时打印这一对。两个数组的并集永远不可能为零（除非两个数组都是空的，而那种情况下我们本来也不想打印它们）。因此，实际上我们只在交集大于 0 时才打印相似度。

        那么，交集和并集的大小该怎么算呢？

        交集指的是两个数组共有元素的个数。因此，我们只要遍历第一个数组（A），检查每个元素是否在第二个数组（B）里。如果在，就把表示交集的变量加一。

        要计算并集，得确保两个数组共有的元素不会被重复计数。一种做法是先数出 A 中所有不在 B 里的元素，再加上 B 中所有的元素。这样就不会重复计数，因为重复的元素只在 B 那边被数一次。

        换个角度想也可以。假如真的重复计数了，那就意味着交集里的元素（既在 A 又在 B）被数了两次。所以最简单的修法，就是把这些重复的元素去掉。

        ```text
        union(A, B) = A + B - intersection(A, B)
        ```

        也就是说，我们真正需要算的只有交集。由交集可以立刻推出并集，进而得到相似度。

        这样，仅仅比较两个数组（或两个文档），我们就得到了一个 O(AB) 的算法。

        但是，我们要对所有 D 个文档两两执行这个操作。假设每个文档最多有 W 个单词，那么运行时间是 O(D²W²)。

        ##### 稍好一点的暴力解法

        有个立竿见影的改进：优化两个数组相似度的计算。具体来说，就是要优化交集的求法。

        我们需要知道两个数组共有多少个元素。可以把 A 的所有元素都丢进一个哈希表，然后遍历 B，每当发现一个元素也在 A 里，就把 `intersection` 加一。

        这要花 O(A + B) 时间。如果每个数组的大小为 W，并且我们对 D 个数组都这样做，那么总共要花 O(D²W)。

        在实现之前，先想想我们需要哪些类。

        我们需要返回一组文档对及其相似度。为此用一个 `DocPair` 类。确切的返回类型将是一个哈希表，把 `DocPair` 映射到表示相似度的 `double`。

        ```java
        public class DocPair {
            public int doc1, doc2;

            public DocPair(int d1, int d2) {
                doc1 = d1;
                doc2 = d2;
            }

            @Override
            public boolean equals(Object o) {
                if (o instanceof DocPair) {
                    DocPair p = (DocPair) o;
                    return p.doc1 == doc1 && p.doc2 == doc2;
                }
                return false;
            }

            @Override
            public int hashCode() { return (doc1 * 31) ^ doc2; }
        }
        ```

        再有一个表示文档的类也会很有用。

        ```java
        public class Document {
            private ArrayList<Integer> words;
            private int docId;

            public Document(int id, ArrayList<Integer> w) {
                docId = id;
                words = w;
            }

            public ArrayList<Integer> getWords() { return words; }
            public int getId() { return docId; }
            public int size() { return words == null ? 0 : words.size(); }
        }
        ```

        严格来说，这些我们都不需要。不过可读性很重要，读 `ArrayList<Document>` 比读 `ArrayList<ArrayList<Integer>>` 要轻松得多。

        做这类封装不仅能体现良好的编码风格，还能让你在面试中的日子好过很多——你要写的东西少得多。（除非你时间富余，或者面试官要求，否则你大概不会把整个 `Document` 类都定义出来。）

        ```java
        HashMap<DocPair, Double> computeSimilarities(ArrayList<Document> documents) {
            HashMap<DocPair, Double> similarities = new HashMap<DocPair, Double>();
            for (int i = 0; i < documents.size(); i++) {
                for (int j = i + 1; j < documents.size(); j++) {
                    Document doc1 = documents.get(i);
                    Document doc2 = documents.get(j);
                    double sim = computeSimilarity(doc1, doc2);
                    if (sim > 0) {
                        DocPair pair = new DocPair(doc1.getId(), doc2.getId());
                        similarities.put(pair, sim);
                    }
                }
            }
            return similarities;
        }

        double computeSimilarity(Document doc1, Document doc2) {
            int intersection = 0;
            HashSet<Integer> set1 = new HashSet<Integer>();
            set1.addAll(doc1.getWords());

            for (int word : doc2.getWords()) {
                if (set1.contains(word)) {
                    intersection++;
                }
            }

            double union = doc1.size() + doc2.size() - intersection;
            return intersection / union;
        }
        ```

        注意第 28 行发生了什么。`union` 明明是个整数，为什么我们把它声明成 `double`？

        这么做是为了避免**整数除法（integer division）**的缺陷。如果不这样做，除法结果就会向下“取整”成整数。这就意味着相似度几乎总是返回 0。哎呀！

        ##### 稍好一点的暴力解法（另一种）

        如果文档是有序的，你就可以按有序顺序同时遍历两个文档来求交集，很像对两个数组做有序合并时那样。

        这要花 O(A + B) 时间。这和当前算法的时间一样，但占用的空间更少。对 D 个各含 W 个单词的文档做这件事，要花 O(D²W) 时间。

        由于我们并不知道这些数组是否有序，可以先对它们排序。排序要花 O(D * W log W) 时间。那么完整的运行时间就是 O(D * W log W + D²W)。

        我们不能想当然地认为后一项会“主导”前一项，因为它未必如此。这取决于 D 与 log W 的相对大小。所以，运行时间的表达式里必须把两项都保留下来。

        ##### 优化（略有改进）

        造一个更大的例子，对于真正理解这个问题很有帮助。

        ```text
        13: {14, 15, 100, 9, 3}
        16: {32, 1, 9, 3, 5}
        19: {15, 29, 2, 6, 8, 7}
        24: {7, 10, 3}
        ```

        一开始，我们可能会尝试各种能更快排除潜在比较的技巧。比如说，能不能先算出每个数组里的最小值和最大值？如果这样做了，我们就能知道：取值范围没有重叠的数组，根本不需要互相比较。

        问题在于，这并没有真正解决运行时间上的毛病。到目前为止，我们最好的运行时间是 O(D²W)。做了这个改动，我们仍然要比较全部 O(D²) 个数对，只是 O(W) 那一部分有时会降到 O(1)。而当 D 变大时，那个 O(D²) 的部分会变成真正的麻烦。

        因此，我们把重点放在降低 O(D²) 这个因子上。它就是我们的解法里的“瓶颈”。具体来说，给定一个文档 docA，我们要找出所有与它有一定相似度的文档——而且要在不“挨个去问”每个文档的前提下做到这一点。

        那么，是什么让一个文档与 docA 相似呢？换句话说，相似度 > 0 的文档具有哪些特征？

        假设 docA 是 {14, 15, 100, 9, 3}。一个文档要与它有相似度 > 0，就必须含有 14、15、100、9 或 3 中的某一个。我们怎样才能迅速地收集出含有这些元素之一的所有文档的清单？

        慢的办法（其实也是唯一的办法）是把每个文档里的每一个单词都读一遍，找出含有 14、15、100、9 或 3 的文档。这要花 O(DW) 的时间。不太好。

        不过要注意，我们是在反复做同一件事。我们可以把一次调用中的成果复用到下一次。

        如果我们建一张哈希表，把每个单词映射到所有含有该单词的文档，那么就能很快知道哪些文档与 docA 有重叠。

        ```text
        1 -> 16
        2 -> 19
        3 -> 13, 16, 24
        5 -> 16
        6 -> 19
        7 -> 19, 24
        8 -> 19
        9 -> 13, 16
        ...
        ```

        当想知道所有与 docA 重叠的文档时，我们只需拿 docA 的每一个元素去这张哈希表里查一次。这样就能得到所有与它有一定重叠的文档清单。接下来要做的，就是把 docA 与这些文档逐一比较。

        如果有 P 个数对的相似度 > 0，而每个文档有 W 个单词，那么这个做法要花 O(PW) 的时间（另外还要 O(DW) 的时间来建立和读取这张哈希表）。由于我们预期 P 远小于 D²，这比以前好多了。

        ##### 优化（更进一步）

        我们来想想上一个算法。有没有办法让它更优？

        如果把运行时间 O(PW + DW) 摆出来看——O(DW) 那一项大概是去不掉的。我们每个单词至少都要碰一次，而单词一共有 O(DW) 个。所以，如果还有优化的余地，那多半在 O(PW) 这一项上。

        要消掉 O(PW) 里的 P 是很难的，因为我们至少得把所有 P 个数对打印出来（这本身就要 O(P) 的时间）。于是最值得下功夫的地方就是 W。对每一对相似的文档，我们有没有办法做少于 O(W) 的工作？

        一个入手点是分析一下哈希表到底给了我们哪些信息。考虑下面这组文档：

        ```text
        12: {1, 5, 9}
        13: {5, 3, 1, 8}
        14: {4, 3, 2}
        15: {1, 5, 9, 8}
        17: {1, 6}
        ```

        如果拿文档 12 的元素去查这组文档的哈希表，会得到：

        ```text
        1 -> {12, 13, 15, 17}
        5 -> {12, 13, 15}
        9 -> {12, 15}
        ```

        这说明文档 13、15、17 都与它有一定相似度。在当前的算法里，接下来就要把文档 12 分别与文档 13、15、17 比较，看文档 12 与它们各自有多少个共同的元素（也就是交集的大小）。并集可以像之前那样，由文档大小和交集算出来。

        不过请注意，文档 13 在哈希表里出现了两次，文档 15 出现了三次，文档 17 只出现了一次。我们把这条信息丢掉了。能不能反过来利用它呢？有的文档出现了多次、有的只出现一次，这说明了什么？

        文档 13 出现两次，是因为它与文档 12 有两个共同的元素（1 和 5）。文档 17 只出现一次，是因为它只有一个共同元素（1）。文档 15 出现了三次，是因为它有三个共同元素（1、5 和 9）。这条信息其实可以直接给出交集的大小。

        我们本来可以依次遍历每个文档，拿它的元素去哈希表里查，然后统计每个文档在每个元素的清单里出现了多少次。不过还有一个更直接的做法。

        1. 像之前一样，为文档清单建一张哈希表。
        2. 再建一张新的哈希表，把文档对映射到一个整数（这个整数表示交集的大小）。
        3. 遍历第一张哈希表里的每一个文档清单。
        4. 对每个文档清单，遍历其中所有的数对，把每一对的交集计数加一。

        把这个运行时间和上一个相比有点麻烦。一种看法是：以前我们对每一对相似的文档都要做 O(W) 的工作，那是因为一旦发现两个文档相似，就要把两个文档里的每个单词都碰一遍。改用这个算法后，我们只碰真正重叠的那些单词。最坏情况还是一样的，但对很多输入来说，这个算法会更快。

        ```java
        HashMap<DocPair, Double> computeSimilarities(HashMap<Integer, Document> documents) {
            HashMapList<Integer, Integer> wordToDocs = groupWords(documents);
            HashMap<DocPair, Double> similarities = computeIntersections(wordToDocs);
            adjustToSimilarities(documents, similarities);
            return similarities;
        }

        /* 建立一张从每个单词到它出现位置的哈希表。 */
        HashMapList<Integer, Integer> groupWords(HashMap<Integer, Document> documents) {
            HashMapList<Integer, Integer> wordToDocs = new HashMapList<Integer, Integer>();

            for (Document doc : documents.values()) {
                ArrayList<Integer> words = doc.getWords();
                for (int word : words) {
                    wordToDocs.put(word, doc.getId());
                }
            }

            return wordToDocs;
        }

        /* 计算文档之间的交集。遍历每一个文档清单，
         * 再遍历该清单中的每一个数对，把每对文档的交集加一。 */
        HashMap<DocPair, Double> computeIntersections(
                HashMapList<Integer, Integer> wordToDocs) {
            HashMap<DocPair, Double> similarities = new HashMap<DocPair, Double>();
            Set<Integer> words = wordToDocs.keySet();
            for (int word : words) {
                ArrayList<Integer> docs = wordToDocs.get(word);
                Collections.sort(docs);
                for (int i = 0; i < docs.size(); i++) {
                    for (int j = i + 1; j < docs.size(); j++) {
                        increment(similarities, docs.get(i), docs.get(j));
                    }
                }
            }

            return similarities;
        }

        /* 把每一对文档的交集大小加一。 */
        void increment(HashMap<DocPair, Double> similarities, int doc1, int doc2) {
            DocPair pair = new DocPair(doc1, doc2);
            if (!similarities.containsKey(pair)) {
                similarities.put(pair, 1.0);
            } else {
                similarities.put(pair, similarities.get(pair) + 1);
            }
        }

        /* 把交集的值调整为相似度。 */
        void adjustToSimilarities(HashMap<Integer, Document> documents,
                                  HashMap<DocPair, Double> similarities) {
            for (Entry<DocPair, Double> entry : similarities.entrySet()) {
                DocPair pair = entry.getKey();
                Double intersection = entry.getValue();
                Document doc1 = documents.get(pair.doc1);
                Document doc2 = documents.get(pair.doc2);
                double union = (double) doc1.size() + doc2.size() - intersection;
                entry.setValue(intersection / union);
            }
        }

        /* HashMapList<Integer, Integer> 是一个把 Integer 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        !!! note "注"
            以上代码按原书版式转录，只对两处印刷脱漏做了必要修补：原书第 26 行印作 `HashMapList<Integer, Integer> wordToDocs {`，漏了右括号，此处补作 `wordToDocs)`；第 65 行注释 `/* Adjust the intersection value to become the similarity. *` 缺结尾的 `/`，此处补作 `*/`。另外，原书加在 `computeIntersections` 上方的那条注释（`Adjust the intersection value to become the similarity.`）与函数内容并不相符，按上下文应为“计算文档之间的交集”，译文照原书保留。

        对于相似度很稀疏的一组文档，这个算法会比原先的朴素算法快得多——朴素算法是要把所有文档两两直接比较的。

        ##### 优化（另一种做法）

        有些候选人可能会想到另一种算法。它稍微慢一点，但依然相当不错。

        回想一下我们先前那个通过排序来计算两个文档相似度的算法。我们可以把这个思路推广到多个文档。

        设想我们把所有单词都拿出来，标注上它来自哪个文档，然后排序。前面那组文档就会变成这样：

        ```text
        1₁₂, 1₁₃, 1₁₅, 1₁₆, 2₁₄, 3₁₃, 3₁₄, 4₁₄, 5₁₂, 5₁₃, 5₁₅, 6₁₆, 8₁₃, 8₁₅, 9₁₂, 9₁₅
        ```

        !!! note "注"
            这串下标里，原书把第五个文档写作 16（`1₁₆`、`6₁₆`），而上一段文档清单里同一个文档写作 17。两处译文均照原书保留。

        现在，做法和之前本质上是一样的。我们遍历这个元素列表。对每一段相同的元素，把对应那一对文档的交集计数加一。

        我们会用 `Element` 类把文档和单词打包在一起。排序时先按单词排，单词相同再按文档 ID 排。

        ```java
        class Element implements Comparable<Element> {
            public int word, document;
            public Element(int w, int d) {
                word = w;
                document = d;
            }

            /* 排序单词时，用这个函数来比较单词。 */
            public int compareTo(Element e) {
                if (word == e.word) {
                    return document - e.document;
                }
                return word - e.word;
            }
        }

        HashMap<DocPair, Double> computeSimilarities(
                HashMap<Integer, Document> documents) {
            ArrayList<Element> elements = sortWords(documents);
            HashMap<DocPair, Double> similarities = computeIntersections(elements);
            adjustToSimilarities(documents, similarities);
            return similarities;
        }

        /* 把所有单词丢进一个列表，先按单词、再按文档排序。 */
        ArrayList<Element> sortWords(HashMap<Integer, Document> docs) {
            ArrayList<Element> elements = new ArrayList<Element>();

            for (Document doc : docs.values()) {
                ArrayList<Integer> words = doc.getWords();
                for (int word : words) {
                    elements.add(new Element(word, doc.getId()));
                }
            }
            Collections.sort(elements);
            return elements;
        }

        /* 把每一对文档的交集大小加一。 */
        void increment(HashMap<DocPair, Double> similarities, int doc1, int doc2) {
            DocPair pair = new DocPair(doc1, doc2);
            if (!similarities.containsKey(pair)) {
                similarities.put(pair, 1.0);
            } else {
                similarities.put(pair, similarities.get(pair) + 1);
            }
        }

        /* 把交集的值调整为相似度。 */
        HashMap<DocPair, Double> computeIntersections(ArrayList<Element> elements) {
            HashMap<DocPair, Double> similarities = new HashMap<DocPair, Double>();

            for (int i = 0; i < elements.size(); i++) {
                Element left = elements.get(i);
                for (int j = i + 1; j < elements.size(); j++) {
                    Element right = elements.get(j);
                    if (left.word != right.word) {
                        break;
                    }
                    increment(similarities, left.document, right.document);
                }
            }
            return similarities;
        }

        /* 把交集的值调整为相似度。 */
        void adjustToSimilarities(HashMap<Integer, Document> documents,
                                  HashMap<DocPair, Double> similarities) {
            for (Entry<DocPair, Double> entry : similarities.entrySet()) {
                DocPair pair = entry.getKey();
                Double intersection = entry.getValue();
                Document doc1 = documents.get(pair.doc1);
                Document doc2 = documents.get(pair.doc2);
                double union = (double) doc1.size() + doc2.size() - intersection;
                entry.setValue(intersection / union);
            }
        }
        ```

        在这个算法里，第一步比上一个算法要慢，因为它需要排序，而不只是往列表里添加。第二步则基本相同。

        两者的运行速度都会比原先的朴素算法快得多。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1725-单词矩形word-rectangle/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.25 单词矩形（Word Rectangle）</strong></a>
<a class="section-pager__link section-pager__next" href="../../ch27/"><span>下一页 <span aria-hidden="true">→</span></span><strong>第 27 章 进阶话题</strong></a>
</nav>
