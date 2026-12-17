
[[Allocator/Allocator 总览|返回总览]] · [下一篇 placement new](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F02%20placement%20new)

原文件 `demo01.cpp`

`new Test` 是一个 new 表达式，会先取得存储空间，再构造 `Test` 对象。对该指针执行 `delete` 时，会先调用析构函数，再释放内存。

直接调用 `::operator new(sizeof(Test))` 得到的是原始内存，返回值类型是 `void*`。这里还没有 `Test` 对象，直接用对应的 `::operator delete` 归还内存即可。

## 完整示例

```cpp
#include <iostream>
#include <new>

class Test {
public:
    Test() { std::cout << "构造函数\n"; }
    ~Test() { std::cout << "析构函数\n"; }
};

int main() {
    std::cout << "第一种方式\n";
    Test* p1 = new Test;
    delete p1;

    std::cout << "第二种方式\n";
    void* p2 = ::operator new(sizeof(Test));
    ::operator delete(p2);
}
```

预期输出

```text
第一种方式
构造函数
析构函数
第二种方式
```

## 对应到 STL 容器

| 合在一起的操作 | 拆开后的步骤 |
| --- | --- |
| `new Test` | `allocate` → `construct` |
| `delete p` | `destroy` → `deallocate` |

`std::vector` 可以先取得一整段容量，再随着插入逐个构造元素。下一篇用 placement new 补上从原始内存到对象这一步。
