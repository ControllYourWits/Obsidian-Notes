
[[Allocator/Allocator 总览|返回总览]] · [上一篇](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F01%20new%20%E5%92%8C%20operator%20new) · [下一篇 手写简易 Allocator](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F03%20%E6%89%8B%E5%86%99%E7%AE%80%E6%98%93%20Allocator)

原文件 `demo02.cpp`

`::new (mem) Test(100)` 是 placement new（定位 new）。它在 `mem` 指向的地址构造 `Test` 并返回指向新对象的指针。调用方需要先准备好大小和对齐都满足 `Test` 要求的存储空间。

## 完整示例

```cpp
#include <iostream>
#include <new>

class Test {
public:
    int data;

    explicit Test(int value) : data(value) {
        std::cout << "构造对象: " << data << '\n';
    }

    ~Test() {
        std::cout << "析构对象: " << data << '\n';
    }
};

int main() {
    void* mem = ::operator new(sizeof(Test));

    Test* first = ::new (mem) Test(100);
    std::cout << first->data << '\n';
    first->~Test();

    // 对象已经析构，存储仍然可用。
    Test* second = ::new (mem) Test(200);
    std::cout << second->data << '\n';
    second->~Test();

    ::operator delete(mem);
}
```

预期输出

```text
构造对象: 100
100
析构对象: 100
构造对象: 200
200
析构对象: 200
```

## 在同一地址重新构造

原 demo 还尝试了在调用旧对象的析构函数之前构造新对象。复用存储会结束旧对象的生命周期，并跳过它的析构函数。本例的析构函数负责输出日志，实际类型的析构函数还可能负责归还资源。

上面的示例先显式析构旧对象，再对同一块内存执行 placement new。`first->~Test()` 只结束旧对象的生命周期，最后的 `::operator delete(mem)` 才归还内存。
