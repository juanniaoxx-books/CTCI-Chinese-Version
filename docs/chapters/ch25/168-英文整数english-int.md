---
title: "16.8 英文整数（English Int）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.8 英文整数（English Int） {#168-英文整数english-int}

<div class="chap-meta section-meta"><span>约 261 字</span><span>阅读约 1 分钟</span></div>

给定任意一个整数，打印描述该整数的英文短语（例如 “One Thousand, Two Hundred Thirty Four”）。

??? tip "提示（3 条）"
    === "提示 1"

        试着以三位数字为一组来考虑这个数。

    === "提示 2"

        你考虑过负数吗？你的解法对 100,030,000 这样的值有效吗？

    === "提示 3"

        考虑把一个数拆分成每三位一段的序列。


??? note "查看解答"
    === "解答"

        #### 解法

        这道题算不上特别有挑战性，但相当繁琐。关键在于有条理地推进——并且确保你手上有好的测试用例。

        我们可以把 19,323,984 这样的数看成三段三位数，逐段转换，再按需要在各段之间插入 “thousand” 和 “million”。也就是说，

        ```text
        convert(19,323,984) = convert(19) + " million " + convert(323) + " thousand " +
                              convert(984)
        ```

        下面的代码实现了这个算法。

        ```java
        String[] smalls = {"Zero", "One", "Two", "Three", "Four", "Five", "Six", "Seven",
            "Eight", "Nine", "Ten", "Eleven", "Twelve", "Thirteen", "Fourteen", "Fifteen",
            "Sixteen", "Seventeen", "Eighteen", "Nineteen"};
        String[] tens = {"", "", "Twenty", "Thirty", "Forty", "Fifty", "Sixty", "Seventy",
            "Eighty", "Ninety"};
        String[] bigs = {"", "Thousand", "Million", "Billion"};
        String hundred = "Hundred";
        String negative = "Negative";

        String convert(int num) {
            if (num == 0) {
                return smalls[0];
            } else if (num < 0) {
                return negative + " " + convert(-1 * num);
            }

            LinkedList<String> parts = new LinkedList<String>();
            int chunkCount = 0;

            while (num > 0) {
                if (num % 1000 != 0) {
                    String chunk = convertChunk(num % 1000) + " " + bigs[chunkCount];
                    parts.addFirst(chunk);
                }
                num /= 1000; // 换到下一段
                chunkCount++;
            }

            return listToString(parts);
        }

        String convertChunk(int number) {
            LinkedList<String> parts = new LinkedList<String>();

            /* 转换百位 */
            if (number >= 100) {
                parts.addLast(smalls[number / 100]);
        ```

        ```java
                parts.addLast(hundred);
                number %= 100;
            }

            /* 转换十位 */
            if (number >= 10 && number <= 19) {
                parts.addLast(smalls[number]);
            } else if (number >= 20) {
                parts.addLast(tens[number / 10]);
                number %= 10;
            }

            /* 转换个位 */
            if (number >= 1 && number <= 9) {
                parts.addLast(smalls[number]);
            }

            return listToString(parts);
        }

        /* 把一个字符串链表转换成字符串，各部分之间用空格分隔。*/
        String listToString(LinkedList<String> parts) {
            StringBuilder sb = new StringBuilder();
            while (parts.size() > 1) {
                sb.append(parts.pop());
                sb.append(" ");
            }
            sb.append(parts.pop());
            return sb.toString();
        }
        ```

        这类题目的关键，是确保你考虑到了所有特殊情况。而这里的特殊情况相当多。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../167-两数最大值number-max/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.7 两数最大值（Number Max）</strong></a>
<a class="section-pager__link section-pager__next" href="../169-运算operations/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.9 运算（Operations）</strong></a>
</nav>
