
[[Allocator/Allocator 总览|返回总览]] · [上一篇](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F04%20%E7%A7%BB%E5%8A%A8%E8%AF%AD%E4%B9%89%E4%B8%8E%E5%AE%8C%E7%BE%8E%E8%BD%AC%E5%8F%91) · [下一篇 allocator_traits](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F06%20allocator_traits)

原文件 `demo05.cpp`

配置器的 `construct` 在指定地址启动对象的生命周期。它把调用方给出的参数逐个转发给 `T` 的构造函数，由重载决议选出适用的构造函数。

```cpp
template<class... Args>
static void construct(T* p, Args&&... args) {
    ::new (static_cast<void*>(p)) T(std::forward<Args>(args)...);
}
```

这段成员函数取自 [简易 Allocator](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F03%20%E6%89%8B%E5%86%99%E7%AE%80%E6%98%93%20Allocator)。`::new` 在全局作用域查找分配函数，`static_cast<void*>(p)` 让标准的定位分配形式参与匹配，避免类型专用的指针重载影响选择。`p` 指向的存储应有足够大小并满足 `T` 的对齐要求。

## 以 `std::vector<int>` 的构造为例

下表中 `a` 是非 `const` 的 `std::vector<int>`，两列的调用分别考虑。

| `construct` 内部的写法 | `construct(p, a)` | `construct(p, std::move(a))` |
| --- | --- | --- |
| `T(args...)` | 拷贝 | 拷贝 |
| `T(std::move(args)...)` | 移动 | 移动 |
| `T(std::forward<Args>(args)...)` | 拷贝 | 移动 |

传入 `a` 时，参数包中的类型是 `std::vector<int>&`，折叠后的 `Args&&` 为左值引用，`std::forward` 把左值传给拷贝构造函数。传入 `std::move(a)` 时，包中的类型是 `std::vector<int>`，形参类型为 `std::vector<int>&&`。具名形参 `args` 在函数体内仍是左值，`std::forward` 将它转成将亡值，因而选中移动构造函数。

## 为什么展开式的省略号在外面

- `class... Args` 定义模板类型参数包。
- `Args&&... args` 定义函数形参包，每个形参分别推导并应用引用折叠。
- `std::forward<Args>(args)...` 对每个形参分别调用 `std::forward`。`std::forward<Args>(args...)` 会把省略号作用在实参列表上，无法逐个转发。

以 `int n = 3; construct(p, n, 10);` 为例，推导得到 `Args = {int&, int}`。展开后相当于 `std::forward<int&>(n), std::forward<int>(第二个形参)`，最终匹配 `std::vector<int>` 的填充构造，创建三个值为 `10` 的元素。同一个模板也能处理空参数包和单个参数。

## 完整示例

这里用一块对齐的字节数组演示 placement new。通过 placement new 表达式返回的指针访问新对象，然后显式调用析构函数。

```cpp
#include <iostream>
#include <new>
#include <utility>
#include <vector>

template<class T, class... Args>
T* construct(void* storage, Args&&... args) {
    return ::new (storage) T(std::forward<Args>(args)...);
}

int main() {
    using Vec = std::vector<int>;
    alignas(Vec) unsigned char storage[sizeof(Vec)];
    Vec source{1, 2, 3};
    const int* source_data = source.data();
    std::cout << std::boolalpha;

    Vec* p = construct<Vec>(storage, source);
    std::cout << "拷贝后共享原地址: " << (p->data() == source_data) << '\n';
    p->~Vec();

    p = construct<Vec>(storage, std::move(source));
    std::cout << "移动后接管原地址: " << (p->data() == source_data) << '\n';
    p->~Vec();

    int n = 3;
    p = construct<Vec>(storage, n, 10);
    std::cout << "填充构造: " << p->size() << " 个 " << p->front() << '\n';
    p->~Vec();

    p = construct<Vec>(storage);
    std::cout << "默认构造的大小: " << p->size() << '\n';
    p->~Vec();
}
```

预期输出

```text
拷贝后共享原地址: false
移动后接管原地址: true
填充构造: 3 个 10
默认构造的大小: 0
```
