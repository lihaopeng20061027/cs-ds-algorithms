# cs-ds-algorithms

> C++ implementations of core data structures and algorithms, prepared for Nanjing University CS postgraduate entrance exam.

## 项目介绍
本仓库用于系统实现考研408核心数据结构与算法，所有代码均附带详细注释、复杂度分析和测试用例，旨在夯实编程基础，为南京大学计算机考研复试做准备。

## 已实现内容

### 数据结构
| 名称 | 实现文件 | 核心功能 | 时间复杂度 |
|------|----------|----------|------------|
| 单链表 | `linked_list.h/cpp` | 增删改查、内存管理 | 访问O(n)，插入/删除O(1)（已知节点） |
| 栈 | `stack.h/cpp` | 入栈、出栈、判空 | 所有操作O(1) |
| 队列 | `queue.h/cpp` | 入队、出队、判空 | 所有操作O(1) |
| 二叉树 | `tree.h/cpp` | 前/中/后序遍历、层序遍历 | 遍历O(n) |
| 图（邻接表） | `graph.h/cpp` | BFS、DFS、最短路径 | BFS/DFS O(V+E) |
| 哈希表 | `hash_table.h/cpp` | 插入、查找、删除 | 平均O(1)，最坏O(n) |

### 算法
| 类型 | 实现文件 | 算法名称 | 时间复杂度 |
|------|----------|----------|------------|
| 排序 | `sort.h/cpp` | 快速排序 | 平均O(nlogn)，最坏O(n²) |
| 排序 | `sort.h/cpp` | 归并排序 | O(nlogn) |
| 排序 | `sort.h/cpp` | 堆排序 | O(nlogn) |
| 查找 | `search.h/cpp` | 二分查找 | O(logn) |
| 图算法 | `search.h/cpp` | BFS/DFS | O(V+E) |

## 环境要求
- C++11 及以上
- GCC/Clang/MSVC 编译器
- CMake 3.10+（可选）

## 快速开始
```bash
# 克隆仓库
git clone https://github.com/lihaopeng20061027/cs-ds-algorithms.git

# 编译测试用例
g++ test/test_sort.cpp src/algorithms/sort.cpp -o test_sort -std=c++11

# 运行测试
./test_sort