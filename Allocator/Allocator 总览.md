
这组笔记来自 `E:\CppPlus\STL\Allocator` 的六个 demo。主线是把**内存的分配与释放**和**对象的构造与析构**分开理解，再看标准库容器怎样通过 `std::allocator_traits` 使用配置器。

| 操作 | 职责 |
| --- | --- |
| `allocate` | 取得存放元素的原始内存 |
| `construct` | 在指定地址构造一个对象 |
| `destroy` | 调用已构造对象的析构函数 |
| `deallocate` | 归还原始内存 |

以 `std::vector` 为例，`reserve(10)` 可以提前取得至少容纳 10 个元素的空间，`size()` 仍然表示当前已经存在的元素个数。随后调用 `emplace_back(...)`，才会用传入的参数构造新元素。

## 阅读顺序

| 原文件 | 笔记 | 对应问题 |
| --- | --- | --- |
| `demo01.cpp` | [new 和 operator new](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F01%20new%20%E5%92%8C%20operator%20new) | 哪些操作会调用构造与析构函数？ |
| `demo02.cpp` | [placement new](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F02%20placement%20new) | 怎样在已有的内存上构造对象？ |
| `demo03.cpp` | [手写简易 Allocator](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F03%20%E6%89%8B%E5%86%99%E7%AE%80%E6%98%93%20Allocator) | 怎样把四个步骤封装起来？ |
| `demo04.cpp` | [移动语义与完美转发](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F04%20%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89%E4%B8%8E%E5%AE%8C%E7%BE%8E%E8%BD%AC%E5%8F%91) | 为什么具名的右值引用传下去会匹配左值重载？ |
| `demo05.cpp` | [construct 与参数包](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F05%20construct%20%E4%B8%8E%E5%8F%82%E6%95%B0%E5%8C%85) | 怎样把任意数量的参数传给构造函数？ |
| `demo06.cpp` | [allocator_traits](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F06%20allocator_traits) | 容器通过什么接口取得配置器的类型和操作？ |

各篇的完整示例可以分别复制到独立的 `.cpp` 文件中。第 04 篇的 `std::remove_reference_t` 简化实现使用 C++14，可用 C++17 或更高版本统一阅读和练习。
