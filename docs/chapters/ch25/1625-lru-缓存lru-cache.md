---
title: "16.25 LRU 缓存（LRU Cache）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.25 LRU 缓存（LRU Cache） {#1625-lru-缓存lru-cache}

<div class="chap-meta section-meta"><span>约 1168 字</span><span>阅读约 3 分钟</span><span>图 1</span></div>

设计并实现一个“最近最少使用”缓存，它会淘汰最近最少使用的项。该缓存应能把键映射到值（允许你插入一个值，以及取出与某个特定键关联的值），并在初始化时指定一个最大容量。当它满了的时候，应当淘汰最近最少使用的项。

??? tip "提示（3 条）"
    === "提示 1"

        先把问题范围界定清楚。你希望有哪些功能？

    === "提示 2"

        哪种数据结构最适合做查找？哪种数据结构最适合用来记录并维护条目的顺序？

    === "提示 3"

        哈希表和双向链表（doubly linked list）都会派上用场。你能把两者结合起来吗？


??? note "查看解答"
    === "解答"

        #### 解法

        我们应该先把问题的范围界定清楚。我们究竟要达成什么？

        - **插入键值对**：我们要能插入一个 (key, value) 对。
        - **按键取值**：我们要能通过键取出对应的值。
        - **找出最近最少使用者**：我们要知道最近最少使用的条目（而且多半还需要知道所有条目的使用顺序）。
        - **更新最近使用者**：当我们按键取出一个值时，需要把该条目的使用顺序更新为最近使用。
        - **淘汰**：缓存应当有最大容量，并在达到容量时移除最近最少使用的条目。

        (key, value) 的映射让人想到哈希表。用哈希表可以很方便地查找到某个特定键所关联的值。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch42/fig-p533.jpg" alt="图（原书 PDF 第 533 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 533 页）：哈希表把键 13、27、45、72 分别映射到 Keychain、Book、Blanket、Food</figcaption>
        </figure>

        ```text
          13         27         45         72
          │          │          │          │
          ▼          ▼          ▼          ▼
        Keychain    Book     Blanket      Food
        ```

        但遗憾的是，哈希表通常无法快速删除最近最少使用的条目。我们可以给每个条目打上时间戳，然后遍历哈希表，把时间戳最小的条目删掉，但这样做会相当慢（插入时要花 O(N)）。

        !!! note "注"
            原文这里写的是“remove the most recently used item”，但按上下文与前一句“给每个条目打上时间戳，删掉时间戳最小的那个”来看，应当理解为最近最少使用的条目。译文照原意处理。

        换一种思路，我们可以用链表，按最近使用的顺序排列。这样就很容易把某个条目标记为最近使用（只要把它放到链表前端），也很容易移除最近最少使用的条目（删掉链表末尾）。

        *图（原书 PDF 第 533 页）：按最近使用顺序排列的链表 72,Food → 13,Keychain → 45,Blanket → 27,Book*

        ```text
        [72, Food] → [13, Keychain] → [45, Blanket] → [27, Book]
        ```

        但遗憾的是，这样做又不能快速按键查找条目了。我们可以遍历链表，按键把条目找出来，但这可能非常慢（查找要花 O(N)）。

        两种做法各自把问题的一半（而且是不同的两半）解决得很好，但没有一种能把两部分都解决好。

        能不能取两者之长呢？可以，把两者结合起来就行！

        链表看起来和前面例子中的一样，但现在它是双向链表。这样我们就能轻松地从链表中间删除一个元素。而哈希表现在映射到各个链表节点，而不是直接映射到值。

        *图（原书 PDF 第 533 页）：双向链表与哈希表结合，哈希表的每个键指向对应的链表节点*

        ```text
           72          13           45           27
           │           │            │            │
           ▼           ▼            ▼            ▼
        [72, Food] ⇄ [13, Keychain] ⇄ [45, Blanket] ⇄ [27, Book]
        ```

        现在，各种算法的运作方式如下：

        - **插入键值对**：创建一个带有 key、value 的链表节点。把它插入链表头部，再把 key -> node 的映射插入哈希表。
        - **按键取值**：在哈希表中查出节点并返回其值。同时更新最近使用者（见下文）。
        - **找出最近最少使用者**：最近最少使用的条目位于链表末尾。
        - **更新最近使用者**：把节点移到链表前端。哈希表不需要更新。
        - **淘汰**：删除链表尾部。从该链表节点中取出键，再把该键从哈希表中删除。

        下面的代码实现了这些类与算法。

        ```java
        public class Cache {
            private int maxCacheSize;
            private HashMap<Integer, LinkedListNode> map =
                    new HashMap<Integer, LinkedListNode>();
            private LinkedListNode listHead = null;
            public LinkedListNode listTail = null;

            public Cache(int maxSize) {
                maxCacheSize = maxSize;
            }

            /* 取出键对应的值，并标记为最近使用。 */
            public String getValue(int key) {
                LinkedListNode item = map.get(key);
                if (item == null) return null;

                /* 移到链表前端，标记为最近使用。 */
                if (item != listHead) {
                    removeFromLinkedList(item);
                    insertAtFrontOfLinkedList(item);
                }
                return item.value;
            }

            /* 从链表中移除节点。 */
            private void removeFromLinkedList(LinkedListNode node) {
                if (node == null) return;

                if (node.prev != null) node.prev.next = node.next;
                if (node.next != null) node.next.prev = node.prev;
                if (node == listTail) listTail = node.prev;
                if (node == listHead) listHead = node.next;
            }

            /* 把节点插入链表前端。 */
            private void insertAtFrontOfLinkedList(LinkedListNode node) {
                if (listHead == null) {
                    listHead = node;
                    listTail = node;
                } else {
                    listHead.prev = node;
                    node.next = listHead;
                    listHead = node;
                }
            }

            /* 从缓存中移除键值对，同时从哈希表和链表中删除。 */
            public boolean removeKey(int key) {
                LinkedListNode node = map.get(key);
                removeFromLinkedList(node);
                map.remove(key);
                return true;
            }

            /* 把键值对放入缓存。必要时先移除该键的旧值。把该键值对
             * 插入链表和哈希表。*/
            public void setKeyValue(int key, String value) {
                /* 如果已经存在，先移除。 */
                removeKey(key);

                /* 如果已满，从缓存中移除最近最少使用的条目。 */
                if (map.size() >= maxCacheSize && listTail != null) {
                    removeKey(listTail.key);
                }

                /* 插入新节点。 */
                LinkedListNode node = new LinkedListNode(key, value);
                insertAtFrontOfLinkedList(node);
                map.put(key, node);
            }

            private static class LinkedListNode {
                private LinkedListNode next, prev;
                public int key;
                public String value;
                public LinkedListNode(int k, String v) {
                    key = k;
                    value = v;
                }
            }
        }
        ```

        注意，我们特意把 LinkedListNode 做成 Cache 的内部类，因为其他类不应该需要访问这个类，它实际上只应该存在于 Cache 的作用域之内。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1624-和为定值的数对pairs-with-sum/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.24 和为定值的数对（Pairs with Sum）</strong></a>
<a class="section-pager__link section-pager__next" href="../1626-计算器calculator/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.26 计算器（Calculator）</strong></a>
</nav>
