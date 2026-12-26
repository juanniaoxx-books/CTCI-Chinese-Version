---
title: "16.10 在世人数（Living People）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.10 在世人数（Living People） {#1610-在世人数living-people}

<div class="chap-meta section-meta"><span>约 2133 字</span><span>阅读约 5 分钟</span></div>

给定一份人物列表，其中包含每个人的出生年份和死亡年份，实现一个方法计算在世人数最多的那一年。你可以假设所有人都是在 1900 年到 2000 年之间（含两端）出生的。如果某人在这一年的任何一段时间内活着，就应计入该年的统计。例如，Person (birth = 1908, death = 1909) 会被同时计入 1908 年和 1909 年的统计。

??? tip "提示（9 条）"
    === "提示 1"

        解法一：你能数出每一年活着的人数吗？

    === "提示 2"

        解法一：试试**哈希表（hash table）**，或者用一个数组，把出生年份映射到那一年活着的人数。

    === "提示 3"

        解法二：如果把年份排序呢？按什么排序？

    === "提示 4"

        解法二：你真的需要把出生年份和去世年份配对吗？某个人具体哪一年去世重要吗，还是你只需要一份去世年份的列表？

    === "提示 5"

        解法二：注意人是“可互换的”。谁在哪一年出生、哪一年去世并不重要。你需要的只是一份出生年份列表和一份去世年份列表。这样也许能让“如何给人排序”这个问题变简单。

    === "提示 6"

        解法二：试着建一个出生年份的有序列表和一个去世年份的有序列表。你能同时遍历这两个列表、随时跟踪当前活着的人数吗？

    === "提示 7"

        解法三：每一次出生给人数加一，每一次去世给人数减一。试着写一个人员列表的例子（带出生和去世年份），再把它重新整理成“每一年，出生记 +1、去世记 -1”的形式。

    === "提示 8"

        解法三：如果你建一个数组，记录每一年以及那一年人口的变化量呢？然后你能不能找出人口最多的那一年？

    === "提示 9"

        解法三：小心这道题里的小细节。你的算法或代码能处理“出生当年就去世”的人吗？这个人在人口统计中应当被算作一个人。


??? note "查看解答"
    === "解答"

        #### 解法

        我们首先应该做的，是勾勒出这个解法大致会是什么样子。这道面试题并没有规定输入的确切形式。在真实面试中，我们可以问面试官输入是如何组织的。另一种做法是，明确说出你（合理的）假设。

        这里我们就得自己做假设了。我们假设有一个由简单的 Person 对象组成的数组：

        ```java
        public class Person {
            public int birth;
            public int death;
            public Person(int birthYear, int deathYear) {
                birth = birthYear;
                death = deathYear;
            }
        }
        ```

        我们也可以给 Person 配上 getBirthYear() 和 getDeathYear() 两个方法。有人会说那样风格更好，但为了紧凑和清晰，我们就让这些变量保持 public。

        这里重要的是真正去用一个 Person 对象。这比另一种写法风格更好：比如用两个整数数组分别存放出生年份和死亡年份（隐含地假定 births[i] 与 deaths[i] 属于同一个人）。展示优秀编码风格的机会并不多，所以当机会出现时，就值得抓住。

        想清楚这些，我们就从暴力解法开始。

        ##### 暴力解法

        暴力解法直接从题目的措辞中就能得出。我们要找出在世人数最多的那一年。因此，我们逐年检查，看那一年有多少人在世。

        ```java
        int maxAliveYear(Person[] people, int min, int max) {
            int maxAlive = 0;
            int maxAliveYear = min;

            for (int year = min; year <= max; year++) {
                int alive = 0;
                for (Person person : people) {
                    if (person.birth <= year && year <= person.death) {
                        alive++;
                    }
                }
                if (alive > maxAlive) {
                    maxAlive = alive;
                    maxAliveYear = year;
                }
            }
            return maxAliveYear;
        }
        ```

        注意，我们把最小年份（1900）和最大年份（2000）作为参数传了进来。我们不应该把这些值硬编码在代码里。

        它的运行时间是 O(RP)，其中 R 是年份区间的长度（本例中为 100），P 是人数。

        ##### 稍好的暴力解法

        一个稍好一点的做法，是创建一个数组，用来记录每年出生的人数。然后遍历人员列表，对他们活着的每一年，把数组对应位置加一。

        ```java
        int maxAliveYear(Person[] people, int min, int max) {
            int[] years = createYearMap(people, min, max);
            int best = getMaxIndex(years);
            return best + min;
        }

        /* 把每个人活过的年份加到年份映射中。*/
        int[] createYearMap(Person[] people, int min, int max) {
            int[] years = new int[max - min + 1];
            for (Person person : people) {
                incrementRange(years, person.birth - min, person.death - min);
            }
            return years;
        }

        /* 对 left 与 right 之间的每个值给数组加一。*/
        void incrementRange(int[] values, int left, int right) {
            for (int i = left; i <= right; i++) {
                values[i]++;
            }
        }

        /* 获取数组中最大元素的下标。*/
        int getMaxIndex(int[] values) {
            int max = 0;
            for (int i = 1; i < values.length; i++) {
                if (values[i] > values[max]) {
                    max = i;
                }
            }
            return max;
        }
        ```

        要小心第 9 行数组的大小。如果年份区间是 1900 到 2000（含两端），那么一共是 101 年，不是 100 年。这就是数组大小为 max - min + 1 的原因。

        我们把运行时间拆成几部分来考虑。

        - 我们创建了一个大小为 R 的数组，其中 R 由最小年份和最大年份决定。

        - 然后，对 P 个人，我们遍历这个人活着的那些年份（Y）。

        - 最后，我们再次遍历这个大小为 R 的数组。

        总运行时间是 O(PY + R)。在最坏情况下，Y 就是 R，那我们并不比第一个算法做得更好。

        ##### 更优解

        我们来构造一个例子。（事实上，例子在几乎所有问题里都非常有用。理想情况下，你早就该这么做了。）下面每一列是一组配对，同一列中的项对应同一个人。为了紧凑，我们只写年份的后两位。

        ```text
        birth:  12  20  10  01  10  23  13  90  83  75
        death:  15  90  98  72  98  82  98  98  99  94
        ```

        值得注意的是，这些年份是否配对，其实并不重要。每一次出生都增加一个人，每一次死亡都减少一个人。

        既然我们其实不需要把出生和死亡配对，那就把两者都排序。排好序的年份或许能帮我们解决这个问题。

        ```text
        birth:  01  10  10  12  13  20  23  75  83  90
        death:  15  72  82  90  94  98  98  98  98  99
        ```

        我们可以试着逐年走一遍。

        - 在第 0 年，没有人在世。

        - 到第 1 年，我们看到一次出生。

        - 第 2 年到第 9 年之间，什么也没有发生。

        - 让我们快进到第 10 年，这里有两次出生。此时在世的人有三个。

        - 到第 15 年，一个人去世了。在世人数降到两个。

        - 依此类推。

        如果像这样同时走一遍两个数组，我们就能追踪每个时间点的在世人数。

        ```java
        int maxAliveYear(Person[] people, int min, int max) {
            int[] births = getSortedYears(people, true);
            int[] deaths = getSortedYears(people, false);

            int birthIndex = 0;
            int deathIndex = 0;
            int currentlyAlive = 0;
            int maxAlive = 0;
            int maxAliveYear = min;

            /* 遍历两个数组。*/
            while (birthIndex < births.length) {
                if (births[birthIndex] <= deaths[deathIndex]) {
                    currentlyAlive++; // 计入出生
                    if (currentlyAlive > maxAlive) {
                        maxAlive = currentlyAlive;
                        maxAliveYear = births[birthIndex];
                    }
                    birthIndex++; // 移动出生下标
                } else if (births[birthIndex] > deaths[deathIndex]) {
                    currentlyAlive--; // 计入死亡
                    deathIndex++; // 移动死亡下标
                }
            }

            return maxAliveYear;
        }

        /* 把出生年份或死亡年份（取决于 copyBirthYear 的取值）复制到
         * 整数数组中，然后对数组排序。*/
        int[] getSortedYears(Person[] people, boolean copyBirthYear) {
            int[] years = new int[people.length];
            for (int i = 0; i < people.length; i++) {
                years[i] = copyBirthYear ? people[i].birth : people[i].death;
            }
            Arrays.sort(years);
            return years;
        }
        ```

        这里有一些非常容易搞错的地方。

        第 13 行，我们需要仔细想清楚这里该用小于（<）还是小于等于（<=）。我们要担心的情况是：在同一年里同时看到一次出生和一次死亡。（这次出生和这次死亡是否属于同一个人，并不重要。）

        当出生和死亡落在同一年时，我们要**先**计入出生、再计入死亡，这样才会把这个人算作在该年活着。这就是第 13 行用 <= 的原因。

        我们还要小心把 maxAlive 和 maxAliveYear 的更新放在哪里。它必须放在 currentlyAlive++ 之后，这样才会把更新后的总数算进去。但它必须放在 birthIndex++ 之前，否则年份就不对了。

        这个算法的运行时间是 O(P log P)，其中 P 是人数。

        ##### 更优解（也许）

        我们还能进一步优化吗？要优化它，就得去掉排序这一步。于是我们又回到未排序的数值：

        ```text
        birth:  12  20  10  01  10  23  13  90  83  75
        death:  15  90  98  72  98  82  98  98  99  94
        ```

        前面我们有过这样的逻辑：出生就是加一个人，死亡就是减一个人。因此，我们按这个逻辑来表示数据：

        ```text
        01: +1   10: +1   10: +1   12: +1   13: +1
        15: -1   20: +1   23: +1   72: -1   75: +1
        82: -1   83: +1   90: +1   90: -1   94: -1
        98: -1   98: -1   98: -1   98: -1   99: -1
        ```

        我们可以创建一个按年份索引的数组，其中 array[year] 处的值表示该年人口的变化量。要创建这个数组，我们遍历人员列表，在他们出生时加一，在他们死亡时减一。

        有了这个数组之后，我们就可以逐年走一遍，边走边追踪当前人口（每次都把 array[year] 处的值加上去）。

        这个逻辑相当不错，但我们还应该再想想。它真的可行吗？

        我们应该考虑的一个边界情况是：一个人在他出生的同一年去世。加一和减一这两个操作会相互抵消，人口变化为 0。按照题目的措辞，这个人应该被算作在该年活着。

        事实上，我们这个算法里的“缺陷”比这还要普遍。同样的问题适用于所有人。1908 年去世的人，要到 1909 年才应该从人口计数中移除。

        有个简单的修正办法：我们不去对 array[deathYear] 减一，而应该对 array[deathYear + 1] 减一。

        ```java
        int maxAliveYear(Person[] people, int min, int max) {
            /* 构建人口变化量数组。*/
            int[] populationDeltas = getPopulationDeltas(people, min, max);
            int maxAliveYear = getMaxAliveYear(populationDeltas);
            return maxAliveYear + min;
        }

        /* 把出生年份和死亡年份记入变化量数组。*/
        int[] getPopulationDeltas(Person[] people, int min, int max) {
            int[] populationDeltas = new int[max - min + 2];

            for (Person person : people) {
                int birth = person.birth - min;
                populationDeltas[birth]++;

                int death = person.death - min;
                populationDeltas[death + 1]--;
            }
            return populationDeltas;
        }

        /* 计算前缀和，返回存活人数最多的年份下标。*/
        int getMaxAliveYear(int[] deltas) {
            int maxAliveYear = 0;
            int maxAlive = 0;
            int currentlyAlive = 0;
            for (int year = 0; year < deltas.length; year++) {
                currentlyAlive += deltas[year];
                if (currentlyAlive > maxAlive) {
                    maxAliveYear = year;
                    maxAlive = currentlyAlive;
                }
            }

            return maxAliveYear;
        }
        ```

        这个算法需要 O(R + P) 的时间，其中 R 是年份的跨度，P 是人数。虽然对许多预期输入来说，O(R + P) 可能比 O(P log P) 更快，但你不能直接比较这两种速度，就断言其中一个更快。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../169-运算operations/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.9 运算（Operations）</strong></a>
<a class="section-pager__link section-pager__next" href="../1611-跳板diving-board/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.11 跳板（Diving Board）</strong></a>
</nav>
