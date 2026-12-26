---
title: "16.12 XML 编码（XML Encoding）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.12 XML 编码（XML Encoding） {#1612-xml-编码xml-encoding}

<div class="chap-meta section-meta"><span>约 296 字</span><span>阅读约 1 分钟</span></div>

由于 XML 非常冗长，这里给你一种编码方式：每个标签都映射到一个预先定义好的整数值。该语言／文法如下：

```text
Element   --> Tag Attributes END Children END
Attribute --> Tag Value
END       --> 0
Tag       --> some predefined mapping to int
Value     --> string value
```

例如，下面的 XML 可以转换成下面这个压缩字符串（假设映射关系为 family -> 1，person -> 2，firstName -> 3，lastName -> 4，state -> 5）。

```text
<family lastName="McDowell" state="CA">
    <person firstName="Gayle">Some Message</person>
</family>
```

变为：

`1 4 McDowell 5 CA 0 2 3 Gayle 0 Some Message 0 0`

写代码打印一个 XML 元素的编码版本（该元素通过 Element 和 Attribute 对象传入）。

??? tip "提示（1 条）"
    === "提示 1"

        考虑递归或类似树的解法。


??? note "查看解答"
    === "解答"

        #### 解法

        既然我们知道元素会以 Element 和 Attribute 的形式传入，代码就相当简单。我们可以用类似树的思路来实现：对 XML 结构的各个部分反复调用 `encode()`，并根据 XML 元素的类型，用略微不同的方式处理代码。

        ```java
        void encode(Element root, StringBuilder sb) {
            encode(root.getNameCode(), sb);
            for (Attribute a : root.attributes) {
                encode(a, sb);
            }
            encode("0", sb);
            if (root.value != null && root.value != "") {
                encode(root.value, sb);
            } else {
                for (Element e : root.children) {
                    encode(e, sb);
                }
            }
            encode("0", sb);
        }

        void encode(String v, StringBuilder sb) {
            sb.append(v);
            sb.append(" ");
        }

        void encode(Attribute attr, StringBuilder sb) {
            encode(attr.getTagCode(), sb);
            encode(attr.value, sb);
        }
        String encodeToString(Element root) {
            StringBuilder sb = new StringBuilder();
            encode(root, sb);
            return sb.toString();
        }
        ```

        注意第 17 行用到的那个非常简单的、针对字符串的 `encode` 方法。它其实有些多余，它所做的只是插入这个字符串以及其后的一个空格。不过，用这个方法是个不错的做法，因为它能确保每个元素插入时，前后都带着空格。否则，很容易因为忘记追加空字符串而破坏编码。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1611-跳板diving-board/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.11 跳板（Diving Board）</strong></a>
<a class="section-pager__link section-pager__next" href="../1613-平分正方形bisect-squares/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.13 平分正方形（Bisect Squares）</strong></a>
</nav>
