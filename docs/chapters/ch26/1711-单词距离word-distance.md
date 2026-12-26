---
title: "17.11 单词距离（Word Distance）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.11 单词距离（Word Distance） {#1711-单词距离word-distance}

<div class="chap-meta section-meta"><span>约 793 字</span><span>阅读约 2 分钟</span></div>

你有一个包含单词的大文本文件。给定任意两个单词，找出它们在文件中的最短距离（以相隔的单词数计）。如果这个操作要在同一个文件上重复很多次（但每次的单词对不同），你能优化你的解法吗？

??? tip "提示（5 条）"
    === "提示 1"

        先考虑只运行一次时求最近距离的算法。你应该能在 O(N) 时间内完成，其中 N 是文档中单词的个数。

    === "提示 2"

        把只运行一次的算法改造成可重复多次运行的算法。慢在哪一步？你能优化它吗？

    === "提示 3"

        你可以建一张查找表，把单词映射到该单词出现的所有位置的列表。那么怎样才能找出最近的两个位置？

    === "提示 4"

        如果你有每个单词出现位置的列表，那你真正要找的，是两个数组（每个数组取一个值）中差值最小的一对值。这跟你的初始算法可能相当相似。

    === "提示 5"

        你能不能用两个指针同时遍历两个数组？你应该能在 O(A+B) 时间内完成，其中 A 和 B 分别是两个数组的大小。


??? note "查看解答"
    === "解答"

        #### 解法

        对于这个问题，我们假设 word1 和 word2 谁先出现都无所谓。这是你该向面试官确认的问题。

        要解决这个问题，我们可以只遍历文件一次。遍历过程中，我们一直记着最近一次看到 word1 和 word2 的位置，分别存到 location1 和 location2。如果当前位置比我们已知的最佳位置更好，就更新最佳位置。

        下面的代码实现了这个算法。

        ```java
        LocationPair findClosest(String[] words, String word1, String word2) {
            LocationPair best = new LocationPair(-1, -1);
            LocationPair current = new LocationPair(-1, -1);
            for (int i = 0; i < words.length; i++) {
                String word = words[i];
                if (word.equals(word1)) {
                    current.location1 = i;
                    best.updateWithMin(current);
                } else if (word.equals(word2)) {
                    current.location2 = i;
                    best.updateWithMin(current); // 如果更短，就更新取值
                }
            }
            return best;
        }

        public class LocationPair {
            public int location1, location2;

            public LocationPair(int first, int second) {
                setLocations(first, second);
            }

            public void setLocations(int first, int second) {
                this.location1 = first;
                this.location2 = second;
            }

            public void setLocations(LocationPair loc) {
                setLocations(loc.location1, loc.location2);
            }

            public int distance() {
                return Math.abs(location1 - location2);
            }

            public boolean isValid() {
                return location1 >= 0 && location2 >= 0;
            }

            public void updateWithMin(LocationPair loc) {
                if (!isValid() || loc.distance() < distance()) {
                    setLocations(loc);
                }
            }
        }
        ```

        如果我们需要对其他单词对重复这个操作，可以建一个哈希表，把每个单词映射到它出现的位置。这样我们只需把单词列表读一遍。之后，我们可以用非常类似的算法，只不过直接在位置列表上迭代。

        考虑下面两个位置列表。

        ```text
        listA: {1, 2, 9, 15, 25}
        listB: {4, 10, 19}
        ```

        设想指针 pA 和 pB 分别指向两个列表的开头。我们的目标是让 pA 和 pB 指向的取值尽可能接近。

        第一个候选对是 (1, 4)。

        我们能找到的下一个对是什么？如果我们移动 pB，距离肯定会变大。但如果我们移动 pA，也许能得到更好的一对。就这么做。

        第二个候选对是 (2, 4)。它比上一对更好，所以我们把它记为最佳对。

        我们再次移动 pA，得到 (9, 4)。这比以前更差。

        现在，由于 pA 的值大于 pB 的值，我们移动 pB。得到 (9, 10)。

        接着我们得到 (15, 10)，然后是 (15, 19)，再然后是 (25, 19)。

        我们可以按下述方式实现这个算法。

        ```java
        LocationPair findClosest(String word1, String word2,
                                HashMapList<String, Integer> locations) {
            ArrayList<Integer> locations1 = locations.get(word1);
            ArrayList<Integer> locations2 = locations.get(word2);
            return findMinDistancePair(locations1, locations2);
        }

        LocationPair findMinDistancePair(ArrayList<Integer> array1,
                                         ArrayList<Integer> array2) {
            if (array1 == null || array2 == null || array1.size() == 0 ||
                    array2.size() == 0) {
                return null;
            }

            int index1 = 0;
            int index2 = 0;
            LocationPair best = new LocationPair(array1.get(0), array2.get(0));
            LocationPair current = new LocationPair(array1.get(0), array2.get(0));

            while (index1 < array1.size() && index2 < array2.size()) {
                current.setLocations(array1.get(index1), array2.get(index2));
                best.updateWithMin(current); // 如果更短，就更新取值
                if (current.location1 < current.location2) {
                    index1++;
                } else {
                    index2++;
                }
            }

            return best;
        }

        /* 预处理。 */
        HashMapList<String, Integer> getWordLocations(String[] words) {
            HashMapList<String, Integer> locations = new HashMapList<String, Integer>();
            for (int i = 0; i < words.length; i++) {
                locations.put(words[i], i);
            }
            return locations;
        }

        /* HashMapList<String, Integer> 是一个从 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        这个算法的预处理步骤将花 O(N) 时间，其中 N 是字符串中单词的个数。

        找出最近的一对位置将花 O(A + B) 时间，其中 A 是第一个单词出现的次数，B 是第二个单词出现的次数。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1710-多数元素majority-element/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.10 多数元素（Majority Element）</strong></a>
<a class="section-pager__link section-pager__next" href="../1712-binodebinode/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.12 BiNode（BiNode）</strong></a>
</nav>
