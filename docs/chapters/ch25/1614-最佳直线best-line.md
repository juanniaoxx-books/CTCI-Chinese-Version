---
title: "16.14 最佳直线（Best Line）"
---

<div class="section-context"><a class="section-back" href="../"><span aria-hidden="true">←</span> 第 25 章目录</a><span>第 25 章 题目与解答：中等难度</span></div>

# 16.14 最佳直线（Best Line） {#1614-最佳直线best-line}

<div class="chap-meta section-meta"><span>约 823 字</span><span>阅读约 2 分钟</span></div>

给定一张画有若干点的二维图，找出一条经过最多点的直线。

??? tip "提示（4 条）"
    === "提示 1"

        有时候暴力解法就是相当不错的解法。你能枚举所有可能的直线吗？

    === "提示 2"

        你不可能真的枚举世界上所有直线——那是无限的。但你知道一条“最好”的直线一定经过至少两个点。你能把每一对点都连成直线吗？你能检查每条直线是否确实是最优的那条吗？

    === "提示 3"

        你应该能做到 O(N²) 的解法。

    === "提示 4"

        你试过用哈希表吗？


??? note "查看解答"
    === "解答"

        #### 解法

        这个解法乍一看相当直接。而它确实也直接——从某种意义上说。

        我们只是在每两个点之间“画”一条无限长的直线（也就是说，不是线段），然后用哈希表记录哪条直线出现得最多。这需要 O(N²) 的时间，因为一共有 N² 条线段。

        我们把一条直线表示成斜率和 y 截距（而不是一对点），这样就能方便地检查从 (x1, y1) 到 (x2, y2) 的直线是否等价于从 (x3, y3) 到 (x4, y4) 的直线。

        那么，要找出出现最多的那条直线，我们只需遍历所有线段，用哈希表统计每条直线被看到过多少次。够简单了！

        不过，这里有个小小的麻烦。我们把斜率相同、y 截距相同的两条直线定义为相等，然后又基于这些值（具体说是基于斜率）对直线做哈希。问题在于，**浮点数（floating point number）**无法总在二进制中被精确表示。我们的解决办法是：检查两个浮点数是否处于彼此的 epsilon 值范围内。

        这对我们的哈希表意味着什么？意味着斜率“相等”的两条直线可能不会哈希到同一个值。为了解决这个问题，我们把斜率向下取整到最近的 epsilon 整数倍，并用这个 flooredSlope 作为哈希键。然后，为了取出所有可能相等的直线，我们在哈希表的三个位置查找：flooredSlope、flooredSlope - epsilon 和 flooredSlope + epsilon。这样就能确保我们检查过所有可能相等的直线。

        ```java
        /* 找出经过最多点的直线。*/
        Line findBestLine(GraphPoint[] points) {
            HashMapList<Double, Line> linesBySlope = getListOfLines(points);
            return getBestLine(linesBySlope);
        }

        /* 把每一对点构成的直线加入列表。*/
        HashMapList<Double, Line> getListOfLines(GraphPoint[] points) {
            HashMapList<Double, Line> linesBySlope = new HashMapList<Double, Line>();
            for (int i = 0; i < points.length; i++) {
                for (int j = i + 1; j < points.length; j++) {
                    Line line = new Line(points[i], points[j]);
                    double key = Line.floorToNearestEpsilon(line.slope);
                    linesBySlope.put(key, line);
                }
            }
            return linesBySlope;
        }

        /* 返回与其他直线等价数量最多的那条直线。*/
        Line getBestLine(HashMapList<Double, Line> linesBySlope) {
            Line bestLine = null;
            int bestCount = 0;

            Set<Double> slopes = linesBySlope.keySet();

            for (double slope : slopes) {
                ArrayList<Line> lines = linesBySlope.get(slope);
                for (Line line : lines) {
                    /* 统计与当前直线等价的直线数量 */
                    int count = countEquivalentLines(linesBySlope, line);

                    /* 如果优于当前的最佳直线，就替换它 */
                    if (count > bestCount) {
                        bestLine = line;
                        bestCount = count;
                        bestLine.Print();
                        System.out.println(bestCount);
                    }
                }
            }
            return bestLine;
        }

        /* 在哈希表中查找等价的直线。注意我们需要检查实际斜率上下各一个 epsilon，
         * 因为我们把彼此相差在 epsilon 以内的两条直线定义为等价。*/
        int countEquivalentLines(HashMapList<Double, Line> linesBySlope, Line line) {
            double key = Line.floorToNearestEpsilon(line.slope);
            int count = countEquivalentLines(linesBySlope.get(key), line);
            count += countEquivalentLines(linesBySlope.get(key - Line.epsilon), line);
            count += countEquivalentLines(linesBySlope.get(key + Line.epsilon), line);
            return count;
        }

        /* 统计一个直线数组中与给定直线“等价”（斜率与 y 截距都在 epsilon 值以内）
         * 的直线数量 */
        int countEquivalentLines(ArrayList<Line> lines, Line line) {
            if (lines == null) return 0;

            int count = 0;
            for (Line parallelLine : lines) {
                if (parallelLine.isEquivalent(line)) {
                    count++;
                }
            }
            return count;
        }

        public class Line {
            public static double epsilon = .0001;
            public double slope, intercept;
            private boolean infinite_slope = false;

            public Line(GraphPoint p, GraphPoint q) {
                if (Math.abs(p.x - q.x) > epsilon) { // 如果 x 不同
                    slope = (p.y - q.y) / (p.x - q.x); // 计算斜率
                    intercept = p.y - slope * p.x; // 由 y=mx+b 得到 y 截距
                } else {
                    infinite_slope = true;
                    intercept = p.x; // x 截距，因为斜率为无穷大
                }
            }
        public static double floorToNearestEpsilon(double d) {
            int r = (int) (d / epsilon);
            return ((double) r) * epsilon;
        }

        public boolean isEquivalent(double a, double b) {
            return (Math.abs(a - b) < epsilon);
        }

        public boolean isEquivalent(Object o) {
            Line l = (Line) o;
            if (isEquivalent(l.slope, slope) && isEquivalent(l.intercept, intercept) &&
                    (infinite_slope == l.infinite_slope)) {
                return true;
            }
            return false;
        }

        /* HashMapList<String, Integer> 是一个把 String 映射到
         * ArrayList<Integer> 的 HashMap。实现见附录。 */
        ```

        需要小心计算一条直线的斜率。这条直线可能完全垂直，这意味着它没有 y 轴截距，斜率是无穷大。我们可以用一个单独的标志位（`infinite_slope`）来记录这种情况。我们需要在 `equals` 方法里检查这个条件。

<nav class="section-pager" aria-label="章节翻页">
<a class="section-pager__link section-pager__prev" href="../1613-平分正方形bisect-squares/"><span>上一页 <span aria-hidden="true">←</span></span><strong>16.13 平分正方形（Bisect Squares）</strong></a>
<a class="section-pager__link section-pager__next" href="../1615-猜色游戏master-mind/"><span>下一页 <span aria-hidden="true">→</span></span><strong>16.15 猜色游戏（Master Mind）</strong></a>
</nav>
