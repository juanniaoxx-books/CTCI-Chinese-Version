# 破解编程面试：189 道编程题与解答

**Cracking the Coding Interview, 6th Edition**

中文译注 · Gayle Laakmann McDowell · CareerCup · 第六版

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) · [完整目录](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/contents/) · [术语表](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/CTCI-Chinese-Version)

> 189 道面试题配折叠提示与多解，按专题组织，面试准备的一站式题集。

## 导读

《Cracking the Coding Interview》第 6 版是算法面试的经典题集。前 9 章讲面试流程、行为问题、大 O 与技术题的思考方法；后面 17 章按数组与字符串、链表、栈与队列、树与图、位操作、数学与逻辑、面向对象设计、递归、排序、动态规划等专题组织 189 道题，配 749 条提示与逐题解答。

本译本把题目、提示、解答放在同一页：先自己思考，再逐条展开提示，最后看多解与复杂度分析。这样不必在页码和提示编号之间来回跳转，更接近真实面试的思考节奏。

**适合读者**：准备校招/社招算法面试的人；想按专题系统刷题的读者；需要一本面试方法书而不只是题库的人。

**阅读建议**

- 先读第 1–9 章，建立面试流程、复杂度分析与沟通方法。
- 按专题刷第 10–26 章的题目：每题先独立思考，再逐条看提示。
- 最后读第 27–29 章的进阶话题与附录；用术语表查不熟悉的英文术语。

## 内容概览

第 1–29 章；189 道题、749 条提示与全部题解。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第一卷 | 前言 | 第 1 章 | 1 |
| 第二卷 | 面试准备 | 第 2–9 章 | 8 |
| 第三卷 | 题目与解答 | 第 10–26 章 | 17 |
| 第四卷 | 进阶与附录 | 第 27–29 章 | 3 |

<details>
<summary>展开完整章目（29 篇）</summary>

**第一卷　前言**

- 第 1 章　前言与导读

**第二卷　面试准备**

- 第 2 章　面试流程
- 第 3 章　幕后
- 第 4 章　特殊情况
- 第 5 章　面试之前
- 第 6 章　行为问题
- 第 7 章　大 O 记号
- 第 8 章　技术问题
- 第 9 章　Offer 与之后

**第三卷　题目与解答**

- 第 10 章　题目与解答：数组与字符串
- 第 11 章　题目与解答：链表
- 第 12 章　题目与解答：栈与队列
- 第 13 章　题目与解答：树与图
- 第 14 章　题目与解答：位操作
- 第 15 章　题目与解答：数学与逻辑谜题
- 第 16 章　题目与解答：面向对象设计
- 第 17 章　题目与解答：递归与动态规划
- 第 18 章　题目与解答：系统设计与可扩展性
- 第 19 章　题目与解答：排序与查找
- 第 20 章　题目与解答：测试
- 第 21 章　题目与解答：C 与 C++
- 第 22 章　题目与解答：Java
- 第 23 章　题目与解答：数据库
- 第 24 章　题目与解答：线程与锁
- 第 25 章　题目与解答：中等难度
- 第 26 章　题目与解答：高难度

**第四卷　进阶与附录**

- 第 27 章　进阶话题
- 第 28 章　代码库
- 第 29 章　关于作者

</details>

## 译本特色

- 189 道题、749 条提示、逐题解答，题目下方折叠展开。
- 提示与多解以标签页并列，先思考再看答案。
- 97 幅示意图，代码保持原书语言。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/glossary/)收录 460 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | [操作系统：三个简单部分](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · [Linux/UNIX 系统编程接口](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · [C++ 模板：完整指南](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · [C++ 并发编程实战](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · **破解编程面试：189 道编程题与解答** |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 Gayle Laakmann McDowell 与 CareerCup 所有，请勿用于商业用途。
