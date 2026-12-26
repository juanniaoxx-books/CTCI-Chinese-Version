---
title: "16.3 交点（Intersection）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.3 交点（Intersection） {#163-交点intersection}

<div class="chap-meta section-meta"><span>约 665 字</span><span>阅读约 2 分钟</span></div>

给定两条直线段（用起点和终点表示），计算它们的交点（如果存在的话）。

??? tip "提示（5 条）"
    === "提示 1"

        想一想你究竟在为谁设计。

    === "提示 2"

        所有直线都会相交吗？两条直线是否相交取决于什么？

    === "提示 3"

        无限长的直线几乎总会相交——除非它们平行。而平行线也可能“相交”——如果它们是同一条直线。这对线段意味着什么？

    === "提示 4"

        怎样求两条直线的交点？如果两条线段相交，交点一定与它们“无限延长”后的交点相同。这个交点是否同时落在这两条线段上？

    === "提示 5"

        仔细想一想，斜率和 y 截距都相同的线段该怎么处理。


??? note "查看解答"
    === "解答"

        #### 解法

        我们首先要思考，两条直线段相交到底意味着什么。

        两条无限长的直线要相交，只需要斜率不同即可。如果斜率相同，那么它们必须是同一条直线（y 轴截距相同）。也就是说：

        ```text
        斜率 1 != 斜率 2
        或
        斜率 1 == 斜率 2 且 截距 1 == 截距 2
        ```

        两条直线段要相交，除了上面这个条件必须成立之外，交点还必须落在两条线段各自的范围内。

        ```text
        两条无限长直线相交
        且
        交点位于线段 1 之内（x 与 y 坐标均在内）
        且
        交点位于线段 2 之内（x 与 y 坐标均在内）
        ```

        如果两条线段代表的是同一条无限长直线呢？这种情况下，我们必须保证它们的线段有某一部分重叠。如果把两条线段按 x 的位置排序（起点在终点之前，线段 1 在线段 2 之前），那么交点存在的条件就只是：

        假设：

        ```text
        start1.x < start2.x && start1.x < end1.x && start2.x < end2.x
        ```

        那么相交发生的条件是：

        ```text
        start2 位于 start1 与 end1 之间
        ```

        现在可以动手实现这个算法了。

        ```java
        Point intersection(Point start1, Point end1, Point start2, Point end2) {
            /* 重新排列这些点，使它们按 x 值排序：起点在终点之前，
             * 点 1 在点 2 之前。这会让后面的逻辑简单一些。*/
            if (start1.x > end1.x) swap(start1, end1);
            if (start2.x > end2.x) swap(start2, end2);
            if (start1.x > start2.x) {
                swap(start1, start2);
                swap(end1, end2);
            }

            /* 计算直线（包括斜率和 y 轴截距）。*/
            Line line1 = new Line(start1, end1);
            Line line2 = new Line(start2, end2);

            /* 如果两条直线平行，那么只有当它们的 y 轴截距相同、
             * 且 start2 位于线 1 上时，才会相交。*/
            if (line1.slope == line2.slope) {
                if (line1.yintercept == line2.yintercept &&
                        isBetween(start1, start2, end1)) {
                    return start2;
                }
                return null;
            }

            /* 求交点的坐标。*/
            double x = (line2.yintercept - line1.yintercept) / (line1.slope - line2.slope);
            double y = x * line1.slope + line1.yintercept;
            Point intersection = new Point(x, y);

            /* 检查交点是否落在两条线段的范围内。*/
            if (isBetween(start1, intersection, end1) &&
                    isBetween(start2, intersection, end2)) {
                return intersection;
            }

            return null;
        }

        /* 判断 middle 是否位于 start 与 end 之间。*/
        boolean isBetween(double start, double middle, double end) {
            if (start > end) {
                return end <= middle && middle <= start;
            } else {
                return start <= middle && middle <= end;
            }
        }

        /* 判断 middle 是否位于 start 与 end 之间。*/
        boolean isBetween(Point start, Point middle, Point end) {
            return isBetween(start.x, middle.x, end.x) &&
                        isBetween(start.y, middle.y, end.y);
        }

        /* 交换点 one 与点 two 的坐标。*/
        void swap(Point one, Point two) {
            double x = one.x;
            double y = one.y;
            one.setLocation(two.x, two.y);
            two.setLocation(x, y);
        }
        public class Line {
            public double slope, yintercept;

            public Line(Point start, Point end) {
                double deltaY = end.y - start.y;
                double deltaX = end.x - start.x;
                slope = deltaY / deltaX; // deltaX = 0 时结果会是 Infinity（而不是抛出异常）
                yintercept = end.y - slope * end.x;
            }
        }
        public class Point {
            public double x, y;
            public Point(double x, double y) {
                this.x = x;
                this.y = y;
            }

            public void setLocation(double x, double y) {
                this.x = x;
                this.y = y;
            }
        }
        ```

        为了简单和紧凑（这确实让代码更易读），我们选择把 Point 和 Line 里的变量设为 public。这种做法有哪些优点和缺点，你可以和面试官讨论。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../162-单词频率word-frequencies/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.2 单词频率（Word Frequencies）</strong></a>
<a class="section-pager__link section-pager__next" href="../164-井字棋获胜tic-tac-win/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.4 井字棋获胜（Tic Tac Win）</strong></a>
</nav>
