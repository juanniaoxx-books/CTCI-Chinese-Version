---
title: "17.12 BiNode（BiNode）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 26 章目录</a><span>第 26 章 题目与解答：高难度</span></div>

# 17.12 BiNode（BiNode） {#1712-binodebinode}

<div class="chap-meta section-meta"><span>约 1420 字</span><span>阅读约 3 分钟</span><span>图 1</span></div>

考虑一个叫作 BiNode 的简单数据结构，它有两个指向其他节点的指针。

```java
public class BiNode {
    public BiNode node1, node2;
    public int data;
}
```

BiNode 这个数据结构既可以表示**二叉树（binary tree）**（node1 是左节点，node2 是右节点），也可以表示**双向链表（doubly linked list）**（node1 是前一个节点，node2 是后一个节点）。实现一个方法，把一棵**二叉搜索树（binary search tree）**（用 BiNode 实现）转换成双向链表。各值必须保持有序，并且操作必须**原地（in place）**进行（也就是在原来的数据结构上做）。

??? tip "提示（6 条）"
    === "提示 1"

        试试递归的思路。

    === "提示 2"

        这样来想：如果你有 `convertLeft` 和 `convertRight` 两个方法（分别把左子树和右子树转换成双向链表），你能把它们组合起来，把整棵树转换成双向链表吗？

    === "提示 3"

        一旦你对递归算法有了基本思路，可能会卡在这一点上：有时你的递归算法需要返回链表的开头，有时又需要返回链表的结尾。解决这个问题的办法有很多种。头脑风暴一下，想出其中几种。

    === "提示 4"

        为了处理递归（recursion）算法该返回链表（linked list）的头部还是尾部的问题，你可以尝试向下传递一个充当标志的参数。不过，这样做效果并不好。问题在于，当你调用 `convert(current.left)` 时，你想拿到的是 left 链表的尾部。这样你才能把链表的尾部接到 current 上。但是，如果 current 是别人右子树的一部分，`convert(current)` 就需要向上返回链表的头部（实际上也就是 current.left 链表的头部）。可见，你真正需要的是链表的头部和尾部两者。

    === "提示 5"

        很多人卡在这一步，不知道该怎么做。有时他们需要链表的头部，有时又需要尾部。一个给定节点并不一定知道自己该在 `convert` 调用中返回什么。有时候最简单的做法反而最省事：干脆两者都返回。你有哪些办法可以做到这一点？

    === "提示 6"

        你有多种办法同时返回链表的头部和尾部。可以返回一个含两个元素的数组。可以定义一个新的数据结构来保存头部和尾部。可以复用 BiNode 数据结构。如果你使用的语言支持（比如 Python），也可以直接返回多个值。还可以把问题当作循环链表（circular linked list）来解，让头部的 previous 指针指向尾部（然后在外层包装方法里把这个循环链表断开）。请把这些解法都探索一遍。你最喜欢哪一个，为什么？


??? note "查看解答"
    === "概述"

        这个看似复杂的问题，用递归可以写得相当优雅。你需要对递归有很好的理解，才能解出它。

        设想一棵简单的二叉搜索树：

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch43/fig-p571.jpg" alt="图（原书 PDF 第 571 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 571 页）：一棵以 4 为根的二叉搜索树，节点为 0—6</figcaption>
        </figure>

        `convert` 方法应该把它转换成下面这个双向链表：

        ```text
        0 <-> 1 <-> 2 <-> 3 <-> 4 <-> 5 <-> 6
        ```

        我们递归地来做，从根节点（节点 4）开始。我们知道，树的左半部分和右半部分各自构成链表的“子部分”（也就是说，它们在链表中是连续出现的）。那么，如果我们递归地把左子树和右子树都转换成双向链表，能不能用这些部分拼出最终的链表呢？

        可以！我们只要把各部分合并起来。

        伪代码大致是这样：

        ```java
        BiNode convert(BiNode node) {
            BiNode left = convert(node.left);
            BiNode right = convert(node.right);
            mergeLists(left, node, right);
            return left; // 左半部分的头部
        }
        ```

        要真正实现其中的琐碎细节，我们需要拿到每个链表的头节点和尾节点。这有几种不同的做法。

    === "解法一：额外的数据结构"

        第一种做法更简单：新建一个叫作 NodePair 的数据结构，只存放链表的头节点和尾节点。这样 convert 方法就可以返回 NodePair 类型。

        下面的代码实现了这个做法。

        ```java
        private class NodePair {
            BiNode head, tail;

            public NodePair(BiNode head, BiNode tail) {
                this.head = head;
                this.tail = tail;
            }
        }

        public NodePair convert(BiNode root) {
            if (root == null) return null;

            NodePair part1 = convert(root.node1);
            NodePair part2 = convert(root.node2);

            if (part1 != null) {
                concat(part1.tail, root);
            }

            if (part2 != null) {
                concat(root, part2.head);
            }

            return new NodePair(part1 == null ? root : part1.head,
                                part2 == null ? root : part2.tail);
        }

        public static void concat(BiNode x, BiNode y) {
            x.node2 = y;
            y.node1 = x;
        }
        ```

        上面的代码仍然是在原地转换 BiNode 数据结构。我们只是用 NodePair 来返回额外的数据。我们也可以改用一个两元素的 BiNode 数组来达到同样的目的，但那样看起来会乱一些（而我们喜欢干净的代码，面试中尤其如此）。

        不过，如果能不用这些额外的数据结构就做到，那就更好了——而我们确实可以。

    === "解法二：改为取回尾节点"

        与其用 NodePair 返回链表的头节点和尾节点，我们可以只返回头节点，然后用这个头节点去找到链表的尾节点。

        ```java
        BiNode convert(BiNode root) {
            if (root == null) return null;

            BiNode part1 = convert(root.node1);
            BiNode part2 = convert(root.node2);

            if (part1 != null) {
                concat(getTail(part1), root);
            }

            if (part2 != null) {
                concat(root, part2);
            }

            return part1 == null ? root : part1;
        }

        public static BiNode getTail(BiNode node) {
            if (node == null) return null;
            while (node.node2 != null) {
                node = node.node2;
            }
            return node;
        }
        ```

        除了多了一次 getTail 调用，这段代码与第一个解法几乎完全相同。然而，它并不很高效。深度为 d 的叶节点会被 getTail 方法“触碰” d 次（它上方的每个节点各一次），导致整体运行时间为 O(N²)，其中 N 是树中节点的个数。

    === "解法三：构造循环链表"

        我们可以在第二个解法的基础上构建第三个、也是最后一个做法。

        这个做法要求用 BiNode 同时返回链表的头节点和尾节点。我们可以把每个链表都当成一个**循环链表（circular linked list）**，返回它的头节点。这样要取尾节点，只需调用 head.node1。

        ```java
        BiNode convertToCircular(BiNode root) {
            if (root == null) return null;

            BiNode part1 = convertToCircular(root.node1);
            BiNode part3 = convertToCircular(root.node2);

            if (part1 == null && part3 == null) {
                root.node1 = root;
                root.node2 = root;
                return root;
            }
            BiNode tail3 = (part3 == null) ? null : part3.node1;

            /* 把左边接到根节点上 */
            if (part1 == null) {
                concat(part3.node1, root);
            } else {
                concat(part1.node1, root);
            }

            /* 把右边接到根节点上 */
            if (part3 == null) {
                concat(root, part1);
            } else {
                concat(root, part3);
            }

            /* 把右边接到左边上 */
            if (part1 != null && part3 != null) {
                concat(tail3, part1);
            }

            return part1 == null ? root : part1;
        }

        /* 把链表转换成循环链表，然后断开循环连接。 */
        BiNode convert(BiNode root) {
            BiNode head = convertToCircular(root);
            head.node1.node2 = null;
            head.node1 = null;
            return head;
        }
        ```

        注意，我们已经把代码的主体部分挪进了 `convertToCircular`。`convert` 方法调用它拿到循环链表的头节点，然后把环断开。

        这个做法要花 O(N) 时间，因为每个节点平均只被访问一次（更准确地说，是 O(1) 次）。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1711-单词距离word-distance/"><span>上一页 <span aria-hidden="true">←</span></span><strong>17.11 单词距离（Word Distance）</strong></a>
<a class="section-pager__link section-pager__next" href="../1713-重新加空格re-space/"><span>下一页 <span aria-hidden="true">→</span></span><strong>17.13 重新加空格（Re-Space）</strong></a>
</nav>
