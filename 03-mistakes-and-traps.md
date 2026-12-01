# C++ 期末错题与高频陷阱本

> 按「题型 — 知识点 — 原题代码 — 错因分析 — 避坑口诀」持续归档，供考前集中复盘。

---

## 陷阱 1：静态成员函数访问非静态数据成员（第 11 章 选择题第 2 题）

- **题型**：选择题 / 程序改错题
- **知识点**：`static` 静态成员函数与 `this` 指针
- **原题核心代码**：

```cpp
class MyClass {
public:
    void function1(MyClass &c) { cout << c.data; }        // 正确
    static void function2(MyClass &c) { cout << c.data; } // 正确（高频陷阱！）
    void function3() { cout << data; }                    // 正确
    static void function4() { cout << data; }             // 编译错误！
private:
    int data;
};
```

- **错因与陷阱分析**：
  - 容易误以为「静态成员函数绝对不能访问非静态成员」，从而误选 `function2`。
  - 实际上，静态成员函数只是 **没有 `this` 指针**，因此无法 **直接** 写 `data`（相当于 `this->data`），导致 `function4` 编译报错。
  - 但只要通过参数传入了该类的 **对象、指针或引用**（如 `MyClass &c`），静态成员函数就明确知道要访问哪一个对象的成员，因此 `c.data` 完全合法（且因为它在类内，可以直接访问 `private` 成员）。
- **避坑口诀**：
  > **静态函数无 `this`，直接访问必报错；只要传参给对象，点号箭头都能找。**
  > ---

## 陷阱 8：派生类含指针成员（`new`/`delete`）的析构顺序（教材第 13 章 填空题第 2 题）

- **题型**：读程序写结果
- **知识点**：派生类构造与析构顺序、指针成员 vs 普通子对象
- **原题核心代码**：

```cpp
#include <iostream>
using namespace std;
class A {
public:
    A() { cout << "A"; }
    ~A() { cout << "~A"; }
};
class B : public A {
    A *p;
public:
    B() {
        cout << "B";
        p = new A();
    }
    ~B() {
        cout << "~B";
        delete p;
    }
};
int main() {
    B obj;
    return 0;
}

