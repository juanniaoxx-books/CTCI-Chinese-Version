---
title: "16.13 平分正方形（Bisect Squares）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.13 平分正方形（Bisect Squares） {#1613-平分正方形bisect-squares}

<div class="chap-meta section-meta"><span>约 763 字</span><span>阅读约 2 分钟</span><span>图 1</span></div>

给定二维平面上的两个正方形，找出一条能把这两个正方形都平分成两半的直线。假设正方形的上下两条边都与 x 轴平行。

??? tip "提示（4 条）"
    === "提示 1"

        画一个正方形，再画一堆把它平分成两半的直线。这些直线都在什么位置？

    === "提示 2"

        任何把正方形平分成两半的直线都会穿过正方形的中心。那么，怎样才能找到一条同时把两个正方形平分的直线？

    === "提示 3"

        要把两个正方形都平分，直线必须同时穿过两个正方形的中心。

    === "提示 4"

        给定一条直线（斜率和 y 截距），你能求出它与另一条直线的交点吗？


??? note "查看解答"
    === "解答"

        #### 解法

        在开始之前，我们应该先想清楚这道题里的“直线”到底指什么。直线是由斜率和 y 截距定义的？还是由直线上的任意两点定义的？又或者，这条“直线”其实应该是一条**线段（line segment）**，它从正方形的边缘开始、到正方形的边缘结束？

        我们假设是第三种含义，因为这样题目会更有意思一点：直线应该在正方形的边缘处结束。在面试情境下，你应该和面试官讨论这一点。

        这条把两个正方形都切成两半的直线，必须连接两个中心点。

        <figure class="book-figure">
          <img class="zoomable" src="../../../images/ch42/fig-p501.jpg" alt="图（原书 PDF 第 501 页）" loading="lazy" decoding="async">
          <figcaption>图（原书 PDF 第 501 页）：斜率公式 slope = (y1 - y2) / (x1 - x2)，原书以排版公式呈现。</figcaption>
        </figure>

        已知 slope = (y1 - y2) / (x1 - x2)，我们就能轻松算出**斜率（slope）**。用两个中心点算出斜率之后，我们可以用同一个方程算出线段的起点和终点。

        在下面的代码中，我们假设原点 (0, 0) 位于左上角。

        ```java
        public class Square {
            ...
            public Point middle() {
                return new Point((this.left + this.right) / 2.0,
                                (this.top + this.bottom) / 2.0);
            }

            /* 返回连接 mid1 与 mid2 的线段和正方形 1 的边的交点。也就是说，
             * 从 mid2 向 mid1 画一条直线，并继续延伸，直到正方形的边。*/
            public Point extend(Point mid1, Point mid2, double size) {
                /* 判断 mid2 -> mid1 这条直线朝哪个方向走。*/
                double xdir = mid1.x < mid2.x ? -1 : 1;
                double ydir = mid1.y < mid2.y ? -1 : 1;

                /* 如果 mid1 和 mid2 的 x 值相同，那么斜率计算会抛出除以 0 的异常。
                 * 所以这里单独处理。*/
                if (mid1.x == mid2.x) {
                    return new Point(mid1.x, mid1.y + ydir * size / 2.0);
                }

                double slope = (mid1.y - mid2.y) / (mid1.x - mid2.x);
                double x1 = 0;
                double y1 = 0;

                /* 用方程 (y1 - y2) / (x1 - x2) 计算斜率。
                 * 注意：如果斜率“陡峭”（>1），那么线段的端点会落在 y 轴上距离中心
                 * size / 2 的位置。如果斜率“平缓”（<1），线段的端点会落在 x 轴上
                 * 距离中心 size / 2 的位置。*/
                if (Math.abs(slope) == 1) {
                    x1 = mid1.x + xdir * size / 2.0;
                    y1 = mid1.y + ydir * size / 2.0;
                } else if (Math.abs(slope) < 1) { // 斜率平缓
                    x1 = mid1.x + xdir * size / 2.0;
                    y1 = slope * (x1 - mid1.x) + mid1.y;
                } else { // 斜率陡峭
                    y1 = mid1.y + ydir * size / 2.0;
                    x1 = (y1 - mid1.y) / slope + mid1.x;
                }
                return new Point(x1, y1);
            }

            public Line cut(Square other) {
                /* 计算两个中心点之间的直线会与两个正方形的边相交于何处 */
                Point p1 = extend(this.middle(), other.middle(), this.size);
                Point p2 = extend(this.middle(), other.middle(), -1 * this.size);
                Point p3 = extend(other.middle(), this.middle(), other.size);
                Point p4 = extend(other.middle(), this.middle(), -1 * other.size);

                /* 在以上各点中找出线段的起点和终点。起点是最靠左的点（最靠上者
                 * 优先），终点是最靠右的点（最靠下者优先）。*/
                Point start = p1;
                Point end = p1;
                Point[] points = {p2, p3, p4};
                for (int i = 0; i < points.length; i++) {
                    if (points[i].x < start.x ||
                            (points[i].x == start.x && points[i].y < start.y)) {
                        start = points[i];
                    } else if (points[i].x > end.x ||
                            (points[i].x == end.x && points[i].y > end.y)) {
                        end = points[i];
                    }
                }

                return new Line(start, end);
            }
        ```

        这道题的主要目的是看你写代码有多仔细。各种特殊情况很容易被忽略（比如两个正方形的中心点相同）。你应该在开始做题之前先把这些特殊情况列出来，并确保妥善处理它们。这是一道需要仔细、彻底测试的题目。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1612-xml-编码xml-encoding/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.12 XML 编码（XML Encoding）</strong></a>
<a class="section-pager__link section-pager__next" href="../1614-最佳直线best-line/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.14 最佳直线（Best Line）</strong></a>
</nav>
