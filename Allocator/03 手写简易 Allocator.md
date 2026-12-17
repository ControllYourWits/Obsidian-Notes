
[[Allocator/Allocator 总览|返回总览]] · [上一篇](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F02%20placement%20new) · [下一篇 完美转发](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F04%20%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89%E4%B8%8E%E5%AE%8C%E7%BE%8E%E8%BD%AC%E5%8F%91)

原文件 `demo03.cpp`

把原始内存的申请、对象的构造、对象的析构和原始内存的释放封装成四个静态成员函数。先构造 `Test(10)`，析构后复用同一块内存构造 `Test(20)`。

## 完整示例

```cpp
#include <cstddef>
#include <iostream>
#include <new>
#include <utility>

template<class T>
class Allocator {
public:
    static T* allocate(std::size_t count) {
        return static_cast<T*>(::operator new(count * sizeof(T)));
    }

    template<class... Args>
    static void construct(T* p, Args&&... args) {
        ::new (static_cast<void*>(p)) T(std::forward<Args>(args)...);
    }

    static void destroy(T* p) {
        p->~T();
    }

    static void deallocate(T* p) {
        ::operator delete(p);
    }
};

class Test {
public:
    int data;

    explicit Test(int value) : data(value) {
        std::cout << "构造: " << data << '\n';
    }

    ~Test() {
        std::cout << "析构: " << data << '\n';
    }
};

int main() {
    using Alloc = Allocator<Test>;
    Test* p = Alloc::allocate(1);

    Alloc::construct(p, 10);
    std::cout << p->data << '\n';
    Alloc::destroy(p);

    Alloc::construct(p, 20);
    std::cout << p->data << '\n';
    Alloc::destroy(p);

    Alloc::deallocate(p);
}
```

预期输出

```text
构造: 10
10
析构: 10
构造: 20
20
析构: 20
```

## 四个步骤怎样配对

- `allocate` 和 `deallocate` 管理同一块存储。
- 每次成功的 `construct` 都要和一次 `destroy` 配对。同一块存储可以重复使用。
- 这个教学实现演示普通对齐的单个对象。通用实现还要考虑分配大小溢出、过度对齐，以及构造抛出异常时如何清理已构造的对象和已分配的内存。标准容器配置器的访问接口见 [allocator_traits](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F06%20allocator_traits)。

笔记中的示例补齐了头文件，把重复声明与定义合并，并修正了 `construct` 的模板声明、返回类型和 `main` 中的拼写错误。
