
[[Allocator/Allocator 总览|返回总览]] · [上一篇](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F05%20construct%20%E4%B8%8E%E5%8F%82%E6%95%B0%E5%8C%85)

原文件 `demo06.cpp`

`std::allocator_traits<Alloc>` 是 C++11 引入的类模板，定义在 `<memory>`，模板参数是配置器类型。例如，`std::allocator_traits<std::allocator<int>>` 为 `std::allocator<int>` 提供统一的类型别名与操作接口。

```text
容器 → allocator_traits → 配置器 → 底层内存
```

| 接口                                 | 行为                                        |
| ---------------------------------- | ----------------------------------------- |
| `Traits::value_type`               | 读取 `Alloc::value_type`                    |
| `Traits::pointer`                  | 优先采用 `Alloc::pointer`，缺省时使用 `value_type*` |
| `Traits::allocate(alloc, n)`       | 调用配置器的 `allocate`                         |
| `Traits::deallocate(alloc, p, n)`  | 调用配置器的 `deallocate`                       |
| `Traits::construct(alloc, p, ...)` | 调用可用的成员 `construct`，否则在指定地址构造对象           |
| `Traits::destroy(alloc, p)`        | 调用可用的成员 `destroy`，否则销毁对象                  |

`alloc` 是配置器实例，`Traits` 把它作为参数接收，所以接口也能处理具有自身状态的配置器。`n` 是分配的元素数，归还本例的内存时传入与分配时相同的 `n`。

## 为什么容器通过 traits 取 `pointer`

下面的两个结构只演示类型提取。直接写 `typename Alloc::pointer`，实例化 `AllocatorB<int>` 时会因为找不到这个别名而编译失败。通过 traits 取类型时，两个例子都能得到 `int*`。

```cpp
#include <memory>
#include <type_traits>

template<class T>
struct AllocatorA {
    using value_type = T;
    using pointer = T*;
};

template<class T>
struct AllocatorB {
    using value_type = T;
};

template<class Alloc>
class MyVector {
public:
    using pointer = typename std::allocator_traits<Alloc>::pointer;
};

static_assert(std::is_same<MyVector<AllocatorA<int>>::pointer, int*>::value,
              "AllocatorA supplies pointer");
static_assert(std::is_same<MyVector<AllocatorB<int>>::pointer, int*>::value,
              "AllocatorB uses value_type*");
```

## 完整示例

```cpp
#include <iostream>
#include <memory>

int main() {
    using Alloc = std::allocator<int>;
    using Traits = std::allocator_traits<Alloc>;

    Alloc alloc;
    Traits::pointer p = Traits::allocate(alloc, 1);
    Traits::construct(alloc, p, 42);
    std::cout << *p << '\n';
    Traits::destroy(alloc, p);
    Traits::deallocate(alloc, p, 1);
}
```

预期输出为 `42`。

[第 03 篇](obsidian://open?vault=Obsidian-Notes&file=Allocator%2F03%20%E6%89%8B%E5%86%99%E7%AE%80%E6%98%93%20Allocator) 用简易类演示生命周期。面向标准容器的配置器还需要遵循标准规定的类型与操作接口，例如 `value_type` 和接收元素数的 `deallocate`。
