# std::optional

C++ 17 
定义在 `<optional>` 头文件中 
用于表达一个值 可能存在, 也可能不存在的语义

可以避免使用 -1 nullptr等特殊值来表示无结果 是代码更加安全 清晰


## 1. 基本用法

```cpp
#include <optional>
#include <iostream>

std::optional<int> a = 10;
std::optional<int> b = std::nullopt;
std::optional<int> c;
```

## 2. 常用成员函数

| 成员函数 | 作用 |
| --- | --- |
| `has_value( )` | 判断是否存在值 |
| `operator bool( )` | 判断是否存在值 |
| `value( )` | 获取值 无值是抛异常 |
| `*opt` | 直接访问值 不检查是否存在 |
| `opt -> number` | 访问内部对象成员 |
| `value_or(default)` | 无值时返回默认值 |
| `reset( )` | 销毁内部对象 变为空 |
| `emplace(args...)` | 原地构造内部对象 |

```cpp
std::optional<int> opt = 42;

if (opt.has_value())
{
    std::cout << opt.value();
}

if (opt)
{
    std::cout << *opt;
}

opt.reset()
std::cout << opt.value_or(0);
```

## 3. 实际应用

实现一个安全的除法函数
```cpp
std::optional<double> divide(double a, double b)
{
    if (b==0)
        return std::nullopt;

    return a / b
}

int  main()
{
    auto result = divide(10, 2);
    if(result)
    {
        std::cout << *result;
    }
    else
    {
        std::cout << "Division failed";
    }
}
```
与返回 -1 相比 这种方式不会将合法结果与错误状态混淆

## 4. 内部实现原理

![[images/Pasted image 20261222192621.png]]

它并不是简单地封装一个 `T` 和一个 `bool`，因为当 optional 为空时，内部的 `T` 对象并未被构造。

因此：

- 不要求 `T` 具有默认构造函数。
    
- 具有值语义，支持复制和移动（取决于 `T`）。
    
- 自动管理内部对象的生命周期。
    
- 通常存在额外的状态标志及内存对齐开销。

## 5. 与其他类型区别

|类型|表达的语义|
|---|---|
|`T`|一定存在一个值|
|`std::optional<T>`|可能存在一个值|
|`T*`|指向对象的地址，可能为空|
|`std::unique_ptr<T>`|对象的独占所有权|
|`std::shared_ptr<T>`|对象的共享所有权|
|`std::variant<T, U>`|多种类型中的一种|
|`std::expected<T, E>`|成功结果或具体错误（C++23）|

## 6. 注意事项

### **①**不要直接解引用

```cpp
std::optional<int> opt;
int a = *opt;           // 未定义行为
int b = opt.value(); // 抛出 std::bad_optional_access
```

### **②** `optional<bool>` 的判断容易产生误解

```cpp
std::optional<bool> opt = false;
if (opt)
{ // 仍然会进行}
```
因为if (opt) 判断值是否存在 不是内部值是否为true

### **③**的默认值会提前求值

```cpp
int getDefault()
{
    std::cout << "getDefault 被调用了\n";
    return 100;
}

int main()
{
    std::optional<int> opt = 42;

    int result = opt.value_or(getDefault());

    std::cout << result << '\n';
}
```
输出:

```text
    getDefault 被调用了
     42
```

opt.value_or(getDefault()) -> 执行 getDefault() 返回100 -> value_or(100) 判断 opt 是否有值-> 有值 返回42 无值 返回100
即使 opt 有值 expensive_function() 仍然会进行

## C++23 单子操作

C++ 23对 `std::optional` 最核心的增强，是引入了三个 **Monadic Operations（单子操作）**，让你可以像流水线一样处理可能不存在的值，而不必反复编写 `if (opt)`

|新增方法|作用|返回类型|
|---|---|---|
|`transform()`|有值时转换内部值|`optional<U>`|
|`and_then()`|有值时执行下一步可能失败的操作|函数返回的 `optional<U>`|
|`or_else()`|无值时执行备用操作|`optional<T>`|

### 1. transform( ) 转换值

如果存在值 就对值进行转换 并自动将结果包装成 optional
如果不存在值 就直接返回nullpot
```cpp
std::optional<int> opt = 10;

auto result = opt.transform([](int x) {
    return x * 2;
});

// result: std::optional<int>{20}
```
也可以改变内部数据类型
```cpp
auto result = opt.transform([ ](int x))
{
    return std::to_string(x)
}
// result: std::optional<std::string>{"10"}
```
相当于
```cpp
std::optional<int>result;
if (opt)
{
    result = *opt * 2;
}
```

### 2. and_then() 串联可能失败的操作

```cpp
std::optional<int> divide(int x)
{
    if (x == 0)
        return std::nullopt;

    return 100 / x;
}

std::optional<int> opt = 5;

auto result = opt.and_then(divide);

// result: std::optional<int>{20}
```
如果 `opt` 为空，`divide()` 不会执行。如果 `divide()` 返回空，结果也是空。

optional(5) -> divide(5) -> optional(20)

optional(0) -> divide(0) -> nullopt

nullopt -> 跳过执行 -> nullopt

### 3. or_else() 失败执行备用操作

这个方法正好解决 value_or 提前求值问题
```cpp
std::optional<int> opt = 42;

auto result = opt.or_else([] {
    std::cout << "执行备用操作\n";
    return std::optional<int>{100};
});
```
因为 `opt` 有值，所以 lambda 函数体不会执行。
如果 `opt` 为空，才会执行备用操作

### 4. 链式调用

假设我们有一个业务需求：

1. 根据 ID 查找用户。
    
2. 获取用户的邮箱。
    
3. 将邮箱转换成小写。
    
4. 如果任何一步缺失，使用默认邮箱。
    

假设已经定义了以下函数：

```cpp
std::optional<User> findUser(int id);

std::optional<std::string> getEmail(const User& user);

std::string toLower(std::string email);
```

#### **C++17 写法**

```cpp
std::string result = "unknown@example.com";

auto user = findUser(123);

if (user) {
    auto email = getEmail(*user);

    if (email) {
        result = toLower(*email);
    }
}
```

#### **C++23 写法**

```cpp
auto result = findUser(123)
    .and_then(getEmail)
    .transform(toLower)
    .value_or("unknown@example.com");
```

不需要手动判断每一步是否有值。