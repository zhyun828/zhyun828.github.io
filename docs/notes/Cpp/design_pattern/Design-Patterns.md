# C++ 设计模式：从问题到实现

[打开设计模式速查手册](Design-Patterns-Cheatsheet.md)

## 怎么读这份笔记 {#beginner-entry}

先找一个你熟悉的场景，按“普通写法 → 新需求带来的麻烦 → 拆分职责 → 注释代码与输出 → UML 和使用边界”阅读。不必先背下 23 个名字，也不必先看 UML。

每个模式各选适合自己的例子：买咖啡理解功能叠加，翻播放列表理解独立游标，复制游戏怪物理解多态复制。关键解释放在相关代码旁；正文侧重说明为什么要改、哪里可以扩展、又增加了什么代价。

想先体验几种常见设计，可以从 [策略](#strategy)、[适配器](#adapter)、[观察者](#observer) 开始，再按下面的问题索引选择。编号只用于定位，不表示难度或必须遵守的学习顺序。

## 按问题查找模式

| 模式 | 你遇到的问题 |
| --- | --- |
| [Chain of Responsibility / 责任链模式](#chain-of-responsibility) | 请求可以由多个对象处理，但入口不想判断最终交给谁。 |
| [Command / 命令模式](#command) | 一次操作需要被保存、排队、记录或撤销。 |
| [Interpreter / 解释器模式](#interpreter) | 需要保存和计算由少量语法规则组合的小型表达式。 |
| [Iterator / 迭代器模式](#iterator) | 希望隐藏集合存储，并让不同遍历各自保存进度。 |
| [Mediator / 中介者模式](#mediator) | 多个对象彼此协调，规则散落在各对象中。 |
| [Memento / 备忘录模式](#memento) | 希望保存并恢复内部状态，又不把内部字段交给外部管理。 |
| [Observer / 观察者模式](#observer) | 一个事件需要通知多个可增减的接收者。 |
| [State / 状态模式](#state) | 同一对象的相同操作，随其内部状态产生不同结果。 |
| [Strategy / 策略模式](#strategy) | 同一任务有不同算法，需要独立替换。 |
| [Template Method / 模板方法模式](#template-method) | 多个实现遵循同一流程，只在若干步骤上不同。 |
| [Visitor / 访问者模式](#visitor) | 类型种类稳定，但需要经常为这些类型增加不同操作。 |
| [Adapter / 适配器模式](#adapter) | 已有组件有用，但调用接口不兼容。 |
| [Bridge / 桥接模式](#bridge) | 两个维度都在扩展，继承类正在按组合数量膨胀。 |
| [Composite / 组合模式](#composite) | 对象存在部分与整体的树形关系，希望统一调用。 |
| [Decorator / 装饰器模式](#decorator) | 希望给单个对象按需叠加功能，避免枚举所有子类组合。 |
| [Facade / 外观模式](#facade) | 完成一项常见任务需要懂太多子系统接口和顺序。 |
| [Flyweight / 享元模式](#flyweight) | 大量小对象含有重复、可只读共享的数据。 |
| [Proxy / 代理模式](#proxy) | 希望控制某对象何时、以何种方式被访问。 |
| [Abstract Factory / 抽象工厂模式](#abstract-factory) | 多种相关产品需要作为兼容的一整套切换。 |
| [Builder / 建造者模式](#builder) | 复杂对象需要分步构建，且有多种表示或配置。 |
| [Factory Method / 工厂方法模式](#factory-method) | 公共流程要复用，但其中的产品创建应由扩展者定制。 |
| [Prototype / 原型模式](#prototype) | 希望复制已有配置，并在不知道具体派生类型时保留该类型。 |
| [Singleton / 单例模式](#singleton) | 业务明确要求受控范围内的唯一实例，且需统一访问入口。 |

## 阅读和运行 C++17 示例

每章的“完整 C++17 示例”都是独立程序；前面的思路片段用于展示原始写法，不要和完整程序拼接。保存某章完整代码为 example.cpp 后，可以编译并运行：

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic example.cpp -o example
./example
```

Windows 可运行生成的 example.exe。示例用控制台输出模拟设备、网络或界面动作，不执行真实业务。

不熟悉语法时可查阅 [C++ 基础笔记](../basics.md)。先看注释中的调用职责，再区分：虚函数决定执行哪个实现，引用表示借用对象，unique_ptr 表示独占管理。模式不强制统一使用继承或智能指针；生命周期约定写在相应案例中。

## UML 按需阅读 {#uml-reading}

<details markdown="1">
<summary>先理解案例，再展开查看图例</summary>

图中的名字是通用角色，不要求与示例类名相同。每章的对应表说明映射与简化，理解意图和调用过程比背类名更重要。

| 图中标记 | 含义 | C++ 中的常见表达 |
| --- | --- | --- |
| +、-、# | public、private、protected | 成员访问权限 |
| 实线加空心三角 | 泛化/继承 | 派生类继承基类 |
| 虚线加空心三角 | 接口实现 | 实现纯虚函数接口 |
| 实线箭头 | 可导航关联 | 保存引用或指针，不自动表示拥有 |
| 虚线箭头 | 依赖 | 参数、调用或创建 |
| 实心菱形，位于整体端 | 组合/拥有 | 值成员或受控的独占对象 |
| 空心菱形 | 共享聚合 | 需要结合领域含义判断，不等同于 shared_ptr |

1、0..1、0..* 分别表示一个、可选一个、任意多个。借用对象必须在使用期间存活；shared_ptr 的共享所有权不能直接证明 UML 中的组合或聚合。现有角色图保留为复习参考，示例中没有使用的角色和不同的所有权关系会在图旁说明。

</details>

## Behavioral / 行为型：分配行为与协作

### 01. Chain of Responsibility / 责任链模式 {#chain-of-responsibility}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#chain-of-responsibility)

#### 1. 报销单该找组长、经理，还是总监？

公司规定：组长最多批 100 元，经理最多批 1000 元，总监最多批 10000 元。员工只想提交报销单，不想自己判断应该找谁。最直接的写法，是在入口集中判断金额。

```cpp
// 思路片段：这些审批函数已存在。
if (amount <= 100) teamLeadApprove(amount);
else if (amount <= 1000) managerApprove(amount);
else directorApprove(amount);
```

金额很少变化时，这样写没有问题。但部门可能插入财务审核、调整权限或跳过某个层级；若提交入口知道所有审批者和顺序，每次调整都要回来改它。

#### 2. 怎样改造：每个审批者只决定“我能不能处理”

给审批者统一的 approve 入口：先尝试自己处理，超出权限就交给下一个。提交者只持有链首，组装链的代码决定审批顺序。

这就是责任链：请求沿着一串处理者传递，直到有人接手，或整条链都无能为力。本例是“找到一个处理者就停止”，不是让所有层级都签字。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

class Approver {
public:
    virtual ~Approver() = default;
    void setNext(std::unique_ptr<Approver> next) {
        next_ = std::move(next); // 当前节点拥有后继，链随链首一起销毁
    }
    bool approve(int amount) const {
        if (tryApprove(amount)) return true; // 有人接手后，不再往下传
        return next_ ? next_->approve(amount) : false;
    }
protected:
    virtual bool tryApprove(int amount) const = 0;
private:
    std::unique_ptr<Approver> next_;
};

class LimitApprover final : public Approver {
public:
    LimitApprover(std::string name, int limit)
        : name_(std::move(name)), limit_(limit) {}
protected:
    bool tryApprove(int amount) const override {
        if (amount > limit_) return false; // 超过权限，让后继尝试
        std::cout << name_ << " approves " << amount << '\n';
        return true;
    }
private:
    std::string name_;
    int limit_;
};

int main() {
    auto head = std::make_unique<LimitApprover>("Team lead", 100);
    auto manager = std::make_unique<LimitApprover>("Manager", 1000);
    manager->setNext(std::make_unique<LimitApprover>("Director", 10000));
    head->setNext(std::move(manager)); // 先组装，提交入口不再判断权限

    head->approve(60);
    head->approve(600);
    head->approve(6000);
    if (!head->approve(20000)) std::cout << "No approver\n";
}
```

输出：

```text
Team lead approves 60
Manager approves 600
Director approves 6000
No approver
```

600 元先被组长拒绝，再由经理接手，总监不会收到它；20000 元走完整条链后返回 false。调整顺序发生在组装处，不是在员工提交逻辑中。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Approver | Handler | 统一入口并保存后继 |
| LimitApprover 的三个实例 | ConcreteHandler | 各自检查权限 |
| main | Client | 组装链并提交金额 |

![Chain of Responsibility 标准角色 UML](assert/chain-of-responsibility.svg)

图中的 successor 对应 next_。图画出不同具体处理者类型，本例用同一个可配置类的三个实例表达不同权限，链的机制相同。 [可编辑 PlantUML 源码](assert/chain-of-responsibility.puml)。

#### 5. 使用边界与相似模式

适合处理者可配置、发送者不应指定接收者的场景；固定的两级判断不必拆成链。需要明确无人处理、节点顺序和是否允许重复处理；链太长也增加排查成本。本例只接受非负演示金额，不实现真实报销政策。

命令模式把“要执行的请求”包装起来，责任链解决“让谁尝试处理”。逐个执行所有检查的流水线可以借用链结构，但与本例找到接手者后停止的语义不同。

**一句话回忆：报销单交给链首，谁有权限谁接手，否则继续往下传。**

### 02. Command / 命令模式 {#command}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#command)

#### 1. 遥控器不只要开灯，还想撤销刚才的操作

遥控器按下开灯按钮，直接调用灯的接口就能工作。如果以后想保存按键历史、延迟执行或撤销，就需要把“这次操作”留下来，而不只是立即调用一个函数。

```cpp
// 思路片段：light 是已经存在的灯。
light.set(true); // 调用结束后，并没有保存“这次开灯”的信息
```

把每种设备、每种撤销逻辑都塞进遥控器，会让它既管按钮又管设备细节。我们希望遥控器只负责触发与记录，具体命令自己知道该操作哪个设备、如何恢复。

#### 2. 怎样改造：把一次按键变成可以保存的对象

命令对象保存接收设备和必要参数，提供 execute；如果业务要求撤销，再提供 undo，并在执行前记录旧状态。遥控器保存已执行命令，撤销时取出最近一条。

“撤销”不是命令模式自动赠送的能力：必须由每种命令设计可逆操作或保存恢复信息。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <vector>

class Light {
public:
    bool isOn() const { return on_; }
    void set(bool on) {
        on_ = on;
        std::cout << (on_ ? "Light on\n" : "Light off\n");
    }
private:
    bool on_ = false;
};

struct Command {
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
};

class SwitchOn final : public Command {
public:
    explicit SwitchOn(Light& light) : light_(light) {}
    void execute() override {
        wasOn_ = light_.isOn(); // 保存执行前的状态，撤销不一定等于“关灯”
        light_.set(true);
    }
    void undo() override { light_.set(wasOn_); }
private:
    Light& light_; // 借用设备；设备须比命令活得更久
    bool wasOn_ = false;
};

class Remote {
public:
    void press(std::unique_ptr<Command> command) {
        if (!command) throw std::invalid_argument("command is required");
        command->execute(); // 遥控器不知道具体设备如何工作
        history_.push_back(std::move(command)); // 保存这一次操作
    }
    void undoLast() {
        if (history_.empty()) return;
        history_.back()->undo();
        history_.pop_back(); // 这条记录已撤销，不再次撤销
    }
private:
    std::vector<std::unique_ptr<Command>> history_;
};

int main() {
    Light light; // 先创建设备，后创建借用设备的命令
    Remote remote;
    remote.press(std::make_unique<SwitchOn>(light));
    remote.undoLast();
}
```

输出：

```text
Light on
Light off
```

press 接收的是命令对象，真正改变灯状态的是 SwitchOn 对 Light 的调用。灯原来关闭，所以撤销恢复为关闭；如果原来已经亮着，撤销应恢复为亮着。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Remote | Invoker | 触发并保存命令 |
| Command / SwitchOn | Command / ConcreteCommand | 统一操作接口与一次具体开灯请求 |
| Light | Receiver | 实际控制灯状态 |
| main | Client | 把设备和命令连接起来 |

![Command 标准角色 UML](assert/command.svg)

图中命令持有接收者的关系，在本例中是引用；Remote 独占历史中的命令对象，却不拥有灯。 [可编辑 PlantUML 源码](assert/command.puml)。

#### 5. 使用边界与相似模式

适合操作需要排队、记录、统一触发或撤销的场景；一次简单调用不必增加对象。真实撤销还涉及重复执行、外部状态变化和失败处理；本例按顺序撤销，不处理设备故障或记录历史时的分配失败。

策略表示“怎样做某类工作”，命令表示“执行这一次工作”。备忘录保存状态，可以帮助命令撤销；转账、发信等外部操作不能简单靠 undo 把世界恢复原状。

**一句话回忆：把一次按键装进对象，遥控器负责触发，命令负责执行和恢复。**

### 03. Interpreter / 解释器模式 {#interpreter}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#interpreter)

#### 1. 游乐园的优惠规则：成年并且是会员

入口要判断“年龄至少 18 岁，并且是会员”。规则只有这一条时，普通布尔表达式就足够清楚。

```cpp
// 思路片段：age 和 member 已给定。
bool eligible = age >= 18 && member;
```

如果系统允许运营人员组合“年龄条件、会员条件、并且、或者”等小规则，我们希望复用每个条件，并把组合结构保存下来；否则各个页面可能重复拼接条件。

#### 2. 怎样改造：把规则拆成能求值的小表达式

年龄判断和会员判断是叶子表达式；“并且”是包含两个子表达式的组合节点。整条规则成为一棵树，执行时递归计算。

这就是解释器模式：为一个小语言的语法建立对象结构，再按该结构解释。本例手工组装表达式树，不实现把用户输入的字符串解析成树的过程。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>

struct VisitorInfo { int age; bool member; }; // 求值所需的环境

struct Expression {
    virtual ~Expression() = default;
    virtual bool evaluate(const VisitorInfo& info) const = 0;
};

class AgeAtLeast final : public Expression {
public:
    explicit AgeAtLeast(int minimum) : minimum_(minimum) {}
    bool evaluate(const VisitorInfo& info) const override {
        return info.age >= minimum_;
    }
private:
    int minimum_;
};

class IsMember final : public Expression {
public:
    bool evaluate(const VisitorInfo& info) const override { return info.member; }
};

class And final : public Expression {
public:
    And(const Expression& left, const Expression& right)
        : left_(left), right_(right) {}
    bool evaluate(const VisitorInfo& info) const override {
        return left_.evaluate(info) && right_.evaluate(info); // 递归解释两个条件
    }
private:
    const Expression& left_; // 借用子表达式，子表达式须先创建且保持存活
    const Expression& right_;
};

int main() {
    AgeAtLeast adult(18);
    IsMember member;
    And rule(adult, member); // 组装的就是“成年 AND 会员”的语法树
    std::cout << std::boolalpha;
    std::cout << "Adult member: " << rule.evaluate({20, true}) << '\n';
    std::cout << "Young member: " << rule.evaluate({16, true}) << '\n';
}
```

输出：

```text
Adult member: true
Young member: false
```

rule 先问 adult，再按逻辑与的短路规则决定是否询问 member。把输入换成 16 岁会员时，年龄条件失败，整条规则为 false。增加 Or 组合不需要重写现有叶子条件。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Expression | AbstractExpression | 约定求值接口 |
| AgeAtLeast / IsMember | TerminalExpression | 读取环境并判断一个条件 |
| And | NonterminalExpression | 组合并递归解释子表达式 |
| VisitorInfo | Context | 提供年龄和会员数据 |

![Interpreter 标准角色 UML](assert/interpreter.svg)

图中组合节点引用子表达式，和 And 保存左右表达式相对应。本例的终结条件内部含一个常量阈值，但不再包含可递归求值的子表达式。 [可编辑 PlantUML 源码](assert/interpreter.puml)。

#### 5. 使用边界与相似模式

适合规模小、语法稳定且需要组合的规则语言；一条固定条件不必建树。复杂语言还需要分词、解析、类型与错误检查，节点过多会带来类和对象开销，应考虑成熟解析器或规则引擎。

组合模式关注树形对象的统一操作，解释器进一步给这棵树赋予语言语义。策略替换完整算法，而这里将一条规则拆成可组合的语法节点。

**一句话回忆：把一条规则拼成表达式树，让每个节点解释自己那一小部分。**

### 04. Iterator / 迭代器模式 {#iterator}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#iterator)

#### 1. 两个人同时翻同一张播放列表

播放列表里有两首歌。想从头到尾读取它们，最简单的办法是用下标。

```cpp
// 思路片段：songs 是歌曲数组。
for (std::size_t i = 0; i < songs.size(); ++i) play(songs[i]);
```

如果列表以后不再直接公开数组，调用者就不该依赖内部存储；而且两个人浏览同一列表时，应各自记住翻到了哪首，不应该共享一个全局位置。

#### 2. 怎样改造：把“当前位置”放到独立的游标里

播放列表保存歌曲，迭代器只保存列表引用和自己的下标，提供 hasNext、next。创建两个迭代器，就有两个互不干扰的位置。

迭代器模式把遍历进度从集合本身分离，让调用者按统一方式前进，而不需要读写集合的内部字段。

#### 3. 完整 C++17 示例

```cpp
#include <cstddef>
#include <initializer_list>
#include <iostream>
#include <stdexcept>
#include <string>
#include <vector>

class Playlist {
    std::vector<std::string> songs_; // 存储细节不向调用者公开
public:
    explicit Playlist(std::initializer_list<std::string> songs) : songs_(songs) {}

    class Iterator {
    public:
        explicit Iterator(const Playlist& playlist) : playlist_(playlist) {}
        bool hasNext() const { return position_ < playlist_.songs_.size(); }
        const std::string& next() {
            if (!hasNext()) throw std::out_of_range("end of playlist");
            return playlist_.songs_[position_++]; // 先返回当前项，再前进
        }
    private:
        const Playlist& playlist_; // 不复制歌曲，也不拥有播放列表
        std::size_t position_ = 0; // 每个迭代器有自己的位置
    };

    Iterator iterator() const { return Iterator(*this); }
};

int main() {
    Playlist songs{"Morning", "Evening"};
    auto alice = songs.iterator();
    auto bob = songs.iterator();
    std::cout << alice.next() << '\n';
    std::cout << alice.next() << '\n';
    std::cout << bob.next() << '\n'; // Alice 已读完，Bob 仍从第一首开始
}
```

输出：

```text
Morning
Evening
Morning
```

alice 的两次 next 只改变它自己的 position_，bob 的 position_ 仍是 0。列表内容只有一份，游标却可以有多份；调用者无需直接访问 songs_。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Playlist | Aggregate / ConcreteAggregate | 保存集合并创建游标 |
| Playlist::Iterator | Iterator / ConcreteIterator | 保存独立进度并提供遍历操作 |
| main | Client | 通过游标读取元素 |

![Iterator 标准角色 UML](assert/iterator.svg)

图中抽象集合与抽象迭代器在本例各合并为一个具体类型，没有强行为只有一种存储的示例增加虚基类。 [可编辑 PlantUML 源码](assert/iterator.puml)。

#### 5. 使用边界与相似模式

适合隐藏集合结构、提供多种遍历或并行维护多个位置。游标引用的集合必须存活；真实可变集合还要约定插入删除后哪些迭代器失效。本例没有修改歌曲的接口，next 越界会抛异常。

这是说明机制的教学游标，不是满足标准迭代器要求的完整 STL 实现。实际 C++ 项目通常直接使用容器迭代器和范围 for；访问者则解决“对不同具体元素执行不同操作”，可与迭代器配合。

**一句话回忆：列表管歌曲，迭代器管“我读到哪一首”。**

### 05. Mediator / 中介者模式 {#mediator}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#mediator)

#### 1. 两架飞机都想降落，谁来分配跑道？

机场只有一条跑道。飞机 A、B 都需要降落，如果各架飞机互相询问“你是否正在用跑道”，飞机越多，彼此之间的通信关系就越复杂。

```cpp
// 思路片段：把协调规则写进飞机，会让它依赖其他飞机。
if (!planeA.isLanding() && !planeB.isLanding()) planeC.land();
```

增加飞机时，不应该修改每架飞机的降落代码。我们需要一个地方统一管理跑道占用，而不是让每架飞机维护对所有同伴的判断。

#### 2. 怎样改造：由塔台集中协调，而不是让飞机两两协商

飞机把降落请求交给 Tower；Tower 知道跑道是否占用，决定放行或等待。飞机只认识塔台，不认识其他飞机。

中介者模式把一组对象之间的交互规则集中到一个协调者中。本例是单跑道的同步演示，不实现真实的航空调度。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <string>
#include <utility>

class Tower {
public:
    bool requestLanding(const std::string& flight) {
        if (!occupant_.empty()) {
            std::cout << flight << ": wait\n";
            return false;
        }
        occupant_ = flight; // 放行与登记放在同一处，避免各飞机各说各话
        return true;
    }
    void releaseRunway(const std::string& flight) {
        if (occupant_ == flight) occupant_.clear(); // 只有占用者可释放
    }
private:
    std::string occupant_;
};

class Plane {
public:
    Plane(std::string flight, Tower& tower)
        : flight_(std::move(flight)), tower_(tower) {}
    void land() {
        if (tower_.requestLanding(flight_)) {
            std::cout << flight_ << ": landing\n";
        }
    }
    void leaveRunway() { tower_.releaseRunway(flight_); }
private:
    std::string flight_;
    Tower& tower_; // 借用塔台，不保存其他飞机的地址
};

int main() {
    Tower tower; // 塔台先创建，比飞机活得久
    Plane a("A", tower);
    Plane b("B", tower);
    a.land();
    b.land();        // 塔台知道跑道已被 A 占用
    a.leaveRunway();
    b.land();        // 释放后才允许 B 进入
}
```

输出：

```text
A: landing
B: wait
B: landing
```

B 不需要知道占用者是 A，只根据塔台的答复等待。修改放行规则时主要修改 Tower，而不是在每架飞机中复制协调逻辑；加入飞机的组装代码仍然需要配置塔台。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Tower | Mediator / ConcreteMediator | 保存共享状态并决定是否放行 |
| Plane 的 A、B 实例 | Colleague | 经由中介者协调访问跑道 |

![Mediator 标准角色 UML](assert/mediator.svg)

图中同事对象与中介者的连接，对应 Plane 保存 Tower 引用；本例合并了抽象与具体中介者，并用航班名表示当前占用者，不要求塔台拥有飞机对象。 [可编辑 PlantUML 源码](assert/mediator.puml)。

#### 5. 使用边界与相似模式

适合交互规则分散、对象互相依赖太多的场景。代价是中介者可能越来越庞大，应按业务范围拆分。示例没有等待队列、公平性、重试调度或并发锁，也未处理重复申请等完整航班状态。

观察者侧重广播事件、接收者各自响应；本例塔台决定哪个请求可以通过，是协调规则。外观给外部提供简化入口，中介者主要处理系统内部对象之间的交互。

**一句话回忆：飞机不彼此打听，统一让塔台决定谁能用跑道。**

### 06. Memento / 备忘录模式 {#memento}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#memento)

#### 1. 写错一段文字，能回到编辑前吗？

编辑器里原本是 Hello，追加 world 后想恢复原状。保存一份旧文本就能做到，但如果外部历史记录直接操作编辑器的所有内部字段，封装就被打破了。

```cpp
// 思路片段：只适用于把文本状态公开给外部的简单写法。
auto oldText = editor.text;
editor.text += " world";
editor.text = oldText;
```

编辑器以后还可能保存光标、选择区域等状态。我们希望由编辑器自己决定“哪些数据才是一份完整快照”，历史管理者只负责保存和交还。

#### 2. 怎样改造：编辑器制作快照，历史记录不解释快照

Editor 提供 save 和 restore；Snapshot 包装状态，内容对外隐藏。外部保存 Snapshot，但不逐字段恢复编辑器。

备忘录模式让对象在不向外暴露内部表示的情况下，保存并恢复自己的状态。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <string>
#include <vector>

class Editor {
public:
    class Snapshot {
        friend class Editor; // 只有编辑器知道如何制作和解释快照
        explicit Snapshot(std::string text) : text_(text) {}
        std::string text_; // 默认 private；历史管理者不能读写它
    };

    void append(const std::string& text) { text_ += text; }
    Snapshot save() const { return Snapshot(text_); } // 值拷贝，与后续修改隔离
    void restore(const Snapshot& snapshot) { text_ = snapshot.text_; }
    void show() const { std::cout << text_ << '\n'; }

private:
    std::string text_;
};

int main() {
    Editor editor;
    editor.append("Hello");

    std::vector<Editor::Snapshot> history;
    history.push_back(editor.save()); // 历史只保存，不读取快照内部字段

    editor.append(" world");
    editor.show();
    editor.restore(history.back());  // 对象自己恢复，不由外部逐项改字段
    editor.show();
}
```

输出：

```text
Hello world
Hello
```

快照保留的是修改前的独立文本，追加操作不会同步改变它。history 不需要知道 Editor 里还有哪些字段，快照格式变化主要由 Editor 内部处理。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Editor | Originator | 产生并恢复自身状态 |
| Editor::Snapshot | Memento | 封装一次状态快照 |
| main 中的 history | Caretaker | 保存快照而不解释内容 |

![Memento 标准角色 UML](assert/memento.svg)

图中外部管理者保存 Memento 的关系，对应 history；Editor 与嵌套 Snapshot 的访问授权保证恢复逻辑留在原对象内部。 [可编辑 PlantUML 源码](assert/memento.puml)。

#### 5. 使用边界与相似模式

适合撤销、检查点和有限状态回退。大对象频繁完整复制可能耗费内存，可考虑增量记录；需要约定快照属于哪个对象、哪些字段需恢复。本例只保存文本，不做跨对象快照校验、持久化或多级撤销栈。

命令保存操作，备忘录保存状态，两者可配合实现撤销；原型从旧对象创建新对象，而本例恢复的是同一个 Editor。快照也不会自动撤销已经发生的外部 I/O。

**一句话回忆：编辑器自己封存状态，历史只替它保管，恢复时原样交还。**

### 07. Observer / 观察者模式 {#observer}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#observer)

#### 1. 新闻社发新闻：谁订阅，就通知谁

新闻社发布一条新闻，有人想在手机上看到，有人想收到邮件。以后还可能增加网站订阅者，也有人随时取消订阅。

最直接的实现是发布时固定调用各个接收者：

```cpp
// 演示片段：phone、mailbox 都已存在，并提供 receive(string)。
void publish(const std::string& headline) {
    phone.receive(headline);
    mailbox.receive(headline);
    // 新增网站接收者时，还得回来增加一次调用。
}
```

如果接收者固定，直接调用没有问题；但接收者不断变化时，新闻社不应该每次都修改发布代码，也不应该继续通知已经退订的人。

#### 2. 怎样改造：维护名单，不写死接收者

规定所有订阅者提供 `receive(标题)`；新闻社只保存订阅名单。`subscribe()` 加入名单，`unsubscribe()` 移出名单，`publish()` 把消息交给名单里的每一个接收者。

```text
手机、邮箱 → 各自订阅 NewsAgency

NewsAgency.publish("Library opens")
    ├→ Phone.receive(...)   显示新闻
    └→ Mailbox.receive(...) 发送邮件（示例只打印文字）
```

**一个对象发出变化通知，多个已订阅对象分别响应，就是观察者模式。** 不需要新闻社了解手机怎样显示、邮箱怎样发信；它只负责按名单通知。

#### 3. 完整 C++17 示例：跟着订阅与退订看输出

这是单线程、同步通知的教学版本。名单中的指针只借用对象；订阅期间对象必须存活，销毁前应退订。回调中不增删订阅、不销毁接收者，也不递归发布，避免本例没有处理的迭代失效和重入问题。

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

// 共同接口：收到新闻后怎样响应，由每个订阅者自己实现。
struct Subscriber {
    virtual ~Subscriber() = default;
    virtual void receive(const std::string& headline) = 0;
};

class NewsAgency {
public:
    void subscribe(Subscriber& subscriber) {
        auto found = std::find(subscribers_.begin(), subscribers_.end(), &subscriber);
        if (found == subscribers_.end()) { // 同一个对象不重复登记
            subscribers_.push_back(&subscriber);
        }
    }

    void unsubscribe(Subscriber& subscriber) {
        auto end = std::remove(subscribers_.begin(), subscribers_.end(), &subscriber);
        subscribers_.erase(end, subscribers_.end()); // 从名单移除，不销毁接收者
    }

    void publish(const std::string& headline) {
        for (Subscriber* subscriber : subscribers_) {
            subscriber->receive(headline); // 核心：只认接口，不判断手机还是邮箱
        }
    }

private:
    std::vector<Subscriber*> subscribers_; // 非拥有关系，不能在这里 delete
};

class Phone final : public Subscriber {
public:
    void receive(const std::string& headline) override {
        std::cout << "Phone: " << headline << '\n';
    }
};

class Mailbox final : public Subscriber {
public:
    void receive(const std::string& headline) override {
        std::cout << "Mailbox: " << headline << '\n'; // 模拟发信，没有网络请求
    }
};

int main() {
    Phone phone;
    Mailbox mailbox;
    NewsAgency agency; // 接收者先创建，因此会比新闻社更晚销毁

    agency.subscribe(phone);
    agency.subscribe(mailbox);
    agency.publish("Library opens"); // 第一条新闻：两人都收到

    agency.unsubscribe(mailbox);
    agency.publish("Concert tonight"); // 第二条新闻：只有手机收到

    agency.unsubscribe(phone); // 示例中显式解除剩余订阅
}
```

输出：

```text
Phone: Library opens
Mailbox: Library opens
Phone: Concert tonight
```

第一次发布时名单里有两个对象，因此调用两次 receive；邮箱退订后，第二次名单里只剩手机。**继承 Subscriber 只代表“能收消息”，调用 subscribe 才代表“已经订阅”。**

以后新增网站接收者，实现 Subscriber 并注册即可。新闻社的 publish 不需要增加“如果是网站就……”的分支，组装订阅关系的代码仍需更新。

#### 4. 从代码看几个容易误解的地方

| 代码或动作 | 真正含义 |
| --- | --- |
| `Subscriber&` 参数 | 要求传入一个实际接收者，再取地址记入名单 |
| 通过指针调用虚函数 receive | 运行时进入 Phone 或 Mailbox 的实现 |
| remove 后再 erase | 前者整理保留项，后者真正缩短 vector；不删除接收者对象 |
| publish 逐个调用 receive | 同步执行，不会自动创建后台线程 |
| unsubscribe | 解除关系，不是销毁对象，也不是撤回已经送达的消息 |

通知也不必对应某个数据成员赋值：本例“发布新新闻”就是触发点，直接推送标题，不保存可供查询的完整新闻状态。若使用持续变化的数据对象，则可以更新其状态后再通知。这两种情况都要先约定好通知时机和数据含义。

<details markdown="1">
<summary>进阶：真实窗口提前关闭，怎样避免悬空订阅</summary>

本例接收者的生命周期简单且明确，所以使用非拥有指针；若接收者可能随时销毁，应额外设计自动退订的连接对象，或让新闻社保存 weak_ptr，发布前 lock 成临时 shared_ptr。不能只把所有裸指针替换成 shared_ptr：那可能让已经关闭的接收者因订阅关系继续存活。

如果允许回调期间退订，可先复制本轮接收者快照再通知，但必须约定：已经进入快照的对象即使退订，也可能收到本轮消息；新订阅者通常从下一轮开始收到。原始指针快照本身不能防止对象销毁，仍需保证生命周期。

还需考虑慢接收者、回调抛异常、递归发布和并发访问。本例不提供这些保证；使用弱引用也不自动带来线程安全。进程内观察者通知不等于带重试和可靠投递的跨进程消息系统。

</details>

#### 5. 回头认识标准角色与 UML

| 例子里的角色 | 标准名称 | 职责 |
| --- | --- | --- |
| NewsAgency 新闻社 | Subject，主题/被观察者 | 管理名单并发出通知 |
| Subscriber 订阅接口 | Observer | 约定如何接收通知 |
| Phone / Mailbox | ConcreteObserver | 各自处理收到的新闻 |
| main 中的订阅与退订 | 连接过程 | 决定谁在什么时间接收通知 |

![Observer 标准角色 UML](assert/observer.svg)

本例把主题的管理功能直接写在 NewsAgency 中，没有另拆 Subject 抽象类；receive 对应图中的 update。图中观察者反向读取主题的箭头是“拉取”变体，本例直接推送标题，不需要这条反向引用，也未保留 subjectState。[可编辑 PlantUML 源码](assert/observer.puml)。

#### 6. 使用边界：广播消息，不接管每个人的工作

接收者的数量或类型会变化，且各自可以独立响应同一事件时，观察者很合适；固定的一次调用通常不需要订阅机制。代价是调用链变得间接，还要管理订阅关系、生命周期和通知失败。

新闻社通知手机和邮箱“有新新闻了”，由它们各自响应，是观察者；如果一个中心还决定“先审核、失败后改走备用通道、成功后更新界面”等协作规则，则更接近中介者关注的问题。

**一句话回忆：新闻社按订阅名单发消息，订阅者各自决定收到后做什么。**

### 08. State / 状态模式 {#state}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#state)

#### 1. 自动售货机：投币前后按购买键，结果不同

没有投币时按购买键，应提示先投币；投币后按同一个键，才出饮料。直观写法是在每个操作里检查当前状态。

```cpp
// 思路片段：coinInserted 表示是否已投币。
if (!coinInserted) showInsertCoinMessage();
else dispenseDrink();
```

操作增加后，投币、购买、退款等方法都可能重复判断状态。状态一多，各处容易漏改。我们希望把“在某状态下允许怎样操作”集中在对应状态中。

#### 2. 怎样改造：每个状态负责自己的行为，并提出下一个状态

Machine 接收用户操作并转给当前 State。NoCoin 负责未投币的响应，HasCoin 负责已投币的响应；操作完成后，返回下一状态，由 Machine 替换。

状态模式把状态相关行为封装起来。这里在状态方法返回后才更换对象，避免在旧状态仍执行时销毁它。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <utility>

struct State {
    virtual ~State() = default;
    virtual std::unique_ptr<State> insertCoin() const = 0;
    virtual std::unique_ptr<State> buy() const = 0;
};

class NoCoin final : public State {
public:
    std::unique_ptr<State> insertCoin() const override;
    std::unique_ptr<State> buy() const override {
        std::cout << "Insert coin first\n";
        return nullptr; // 没有转换，保持当前状态
    }
};

class HasCoin final : public State {
public:
    std::unique_ptr<State> insertCoin() const override {
        std::cout << "Coin already inserted\n";
        return nullptr;
    }
    std::unique_ptr<State> buy() const override {
        std::cout << "Drink dispensed\n";
        return std::make_unique<NoCoin>(); // 出货后回到未投币状态
    }
};

std::unique_ptr<State> NoCoin::insertCoin() const {
    std::cout << "Coin accepted\n";
    return std::make_unique<HasCoin>(); // 需要先有完整的 HasCoin 类型
}

class Machine {
public:
    void insertCoin() { change(state_->insertCoin()); }
    void buy() { change(state_->buy()); }
private:
    void change(std::unique_ptr<State> next) {
        if (next) state_ = std::move(next); // 状态回调已结束，现在才销毁旧状态
    }
    std::unique_ptr<State> state_ = std::make_unique<NoCoin>();
};

int main() {
    Machine machine;
    machine.buy();        // 未投币，不出货
    machine.insertCoin(); // 进入已投币状态
    machine.buy();        // 出货并回到未投币状态
    machine.buy();        // 所以再次提示先投币
}
```

输出：

```text
Insert coin first
Coin accepted
Drink dispensed
Insert coin first
```

buy 的入口一直相同，但当前状态分别给出不同结果。转换由状态处理结果提出、Machine 执行；客户端无需直接给内部状态指针赋值。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Machine | Context | 保存当前状态并接收请求 |
| State | State | 约定各状态可处理的操作 |
| NoCoin / HasCoin | ConcreteState | 实现行为并决定转换结果 |

![State 标准角色 UML](assert/state.svg)

图中的 Context 持有 State，对应 Machine 的 state_。本例通过返回下一状态表达转换，不让状态在回调内部直接替换并销毁自己。 [可编辑 PlantUML 源码](assert/state.puml)。

#### 5. 使用边界与相似模式

适合状态较多、同一操作在不同状态下差异明显的对象。少量稳定状态用 enum 和 switch 往往更清楚；类拆分也会增加数量与对象管理开销。示例没有金额累计、库存、退款或异常补偿，是两状态演示。

策略通常由任务选择一种算法；状态围绕对象当前阶段及合法转换。本例投币改变了下一次购买的行为，不是仅替换一个计算公式。

**一句话回忆：按钮不变，当前状态决定响应；操作完成后再进入下一状态。**

### 09. Strategy / 策略模式 {#strategy}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#strategy)

#### 1. 商场收银：今天打九折，明天满额减价

买同一批商品，原价都是 100 元，但活动可能是“不打折”“打九折”“满 100 减 20”。结账流程一样，**计算优惠价的方法不同**。

先用最直接的条件判断就能实现：

```cpp
// 演示片段：金额用整数“分”表示，10000 分即 100 元。
enum class Offer { Normal, TenPercentOff, Spend100Save20 };

int calculate(int original, Offer offer) {
    if (offer == Offer::TenPercentOff) {
        return original * 9 / 10;
    }
    if (offer == Offer::Spend100Save20 && original >= 10000) {
        return original - 2000;
    }
    return original; // 不优惠，或者未满足满减门槛
}
```

这段代码没有问题。如果优惠只有几种且很少变化，保留它就很好。

假设不同门店不断增加活动，而且各种活动需要单独测试、复用。所有优惠都堆进一个函数后，每加一种就得修改这个分支集合。我们希望：收银员仍然做同样的结账动作，只需要换一张“优惠计算规则”。

#### 2. 怎样拆：把“结账”与“怎么算优惠”分开

先规定所有规则都有 `apply(原价)`，返回优惠后的价格；再让每种优惠单独实现它。收银台保存一种规则，只调用 apply，不再判断“今天是哪种活动”。

```text
收银台 Checkout：负责结账
    └── 当前优惠规则 Discount：负责算价
            ├── 不优惠 NormalPrice
            ├── 九折 TenPercentOff
            └── 满 100 减 20 Spend100Save20
```

**同一个任务的不同做法可以独立替换，这就是策略模式。** 本例的策略是“怎么算优惠”，不是商品、收银台或某一次付款记录。

#### 3. 完整 C++17 示例：看注释理解每个类的职责

这是独立程序；上面的分支片段不用复制进来。金额仅用于演示非负小额整数计算，除法不足一分的部分截去，不是完整的货币计算规则。

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <utility>

// 共同约定：无论什么优惠，都接受原价、返回优惠价。
struct Discount {
    virtual ~Discount() = default;
    virtual int apply(int original) const = 0;
};

class NormalPrice final : public Discount {
public:
    int apply(int original) const override {
        return original;
    }
};

class TenPercentOff final : public Discount {
public:
    int apply(int original) const override {
        return original * 9 / 10; // 九折只负责自己的算法
    }
};

class Spend100Save20 final : public Discount {
public:
    int apply(int original) const override {
        return original >= 10000 ? original - 2000 : original;
    }
};

class Checkout {
public:
    explicit Checkout(std::unique_ptr<Discount> discount) {
        setDiscount(std::move(discount));
    }

    void setDiscount(std::unique_ptr<Discount> discount) {
        if (!discount) throw std::invalid_argument("discount is required");
        discount_ = std::move(discount); // 接管新规则；旧规则自动销毁
    }

    int total(int original) const {
        return discount_->apply(original); // 关键：这里不判断具体优惠种类
    }

private:
    std::unique_ptr<Discount> discount_; // 收银台独占当前规则
};

int main() {
    Checkout checkout(std::make_unique<NormalPrice>());
    std::cout << checkout.total(10000) << '\n'; // 同一原价：先不优惠

    checkout.setDiscount(std::make_unique<TenPercentOff>());
    std::cout << checkout.total(10000) << '\n'; // 同一收银台：切换到九折

    checkout.setDiscount(std::make_unique<Spend100Save20>());
    std::cout << checkout.total(10000) << '\n'; // 再切换到满减
}
```

输出单位为分：

```text
10000
9000
8000
```

三次调用都经过 `Checkout::total()`，再由当前规则的 apply 算出结果。变化的是规则对象，total 的代码没有变。以后增加“会员八五折”，新增一个 Discount 实现，并在选择活动的位置安装它即可；**选择活动的代码可能变化，结账代码不必增加分支**。

`virtual` / `override` 让统一调用落到具体优惠实现；`unique_ptr` / `std::move` 负责对象所有权，避免手动释放。这两组语法解决不同问题；前者支撑本例的行为替换，后者是本例选择的资源管理方式。不要对被移动后的 Checkout 继续调用 total，示例也不涉及并发切换规则。

#### 4. 回头认识标准角色与 UML

| 例子里的角色 | 标准名称 | 职责 |
| --- | --- | --- |
| Checkout 收银台 | Context | 使用某种规则，不实现所有规则 |
| Discount 优惠接口 | Strategy | 约定规则共同的操作 |
| 三个优惠类 | ConcreteStrategy | 分别实现一种算法 |
| main | Client | 决定当前使用哪种规则 |

![Strategy 标准角色 UML](assert/strategy.svg)

图中 Context 的 execute 对应 total，Strategy 的 execute 对应 apply；名称可以不同，重要的是收银台把算价交给规则。实心菱形表示图中的拥有关系，本例用 unique_ptr 表达。[可编辑 PlantUML 源码](assert/strategy.puml)。

#### 5. 使用边界：不是所有 if 都值得拆成类

优惠种类多、常扩展、需要复用或运行时切换时，可以考虑策略；代价是多了类、接口和组装过程。只有两种稳定算法时，分支或普通函数可能更清楚。小策略还可以用函数指针、Lambda 或 `std::function`，不必一律建立继承层次。

本例每次选一种优惠，**不处理优惠叠加**；如果要先打折再用券，还需明确组合顺序和业务规则，不能仅靠多建几个策略类解决。

策略与状态都可能保存一个接口指针，但意图不同：选择“哪种优惠算法”是策略；订单处于“待支付、已支付、已取消”而允许不同操作，是状态模式关注的问题。模板方法则通过继承替换固定流程中的步骤，而本例替换的是收银台持有的算法对象。

**一句话回忆：收银台继续结账，优惠怎么算交给当前选择的规则。**

### 10. Template Method / 模板方法模式 {#template-method}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#template-method)

#### 1. 泡茶和冲咖啡：流程相同，中间步骤不同

泡茶要烧水、泡茶、倒杯、加柠檬；冲咖啡要烧水、冲咖啡、倒杯、加牛奶。把两个流程分别写一遍，会重复烧水和倒杯的步骤。

```cpp
// 思路片段：两个入口分别重复流程。
boilWater(); brewTea(); pourIntoCup(); addLemon();
boilWater(); brewCoffee(); pourIntoCup(); addMilk();
```

如果共同流程改变，比如倒杯前增加消毒，两处都要同步维护。我们希望固定步骤顺序，只开放真正不同的环节。

#### 2. 怎样改造：基类排好步骤，派生类填入可变内容

HotDrink 的 prepare 固定完整流程；brew 和 addExtras 由 Tea、Coffee 实现或覆盖。调用者只调用 prepare，不自己拼步骤。

模板方法的“模板”是流程骨架，不是 C++ 的 template 泛型语法。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>

class HotDrink {
public:
    virtual ~HotDrink() = default;
    void prepare() const { // 模板方法：统一规定步骤顺序
        std::cout << "Boil water\n";
        brew();            // 可变步骤，动态调用具体饮品的实现
        std::cout << "Pour into cup\n";
        addExtras();       // 钩子：默认不加，派生类可以选择覆盖
    }
protected:
    virtual void brew() const = 0; // 必须提供
    virtual void addExtras() const {} // 可选扩展点
};

class Tea final : public HotDrink {
protected:
    void brew() const override { std::cout << "Steep tea\n"; }
    void addExtras() const override { std::cout << "Add lemon\n"; }
};

class Coffee final : public HotDrink {
protected:
    void brew() const override { std::cout << "Brew coffee\n"; }
    void addExtras() const override { std::cout << "Add milk\n"; }
};

int main() {
    Tea tea;
    Coffee coffee;
    tea.prepare();    // 完整流程来自同一个基类
    coffee.prepare();
}
```

输出：

```text
Boil water
Steep tea
Pour into cup
Add lemon
Boil water
Brew coffee
Pour into cup
Add milk
```

两次 prepare 都按同样顺序执行，只在 brew 和 addExtras 处进入不同派生实现。增加一种热饮，只要实现可变步骤，已有骨架不需要再复制。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| HotDrink | AbstractClass | 定义流程和扩展点 |
| prepare | Template Method | 组织固定步骤 |
| Tea / Coffee | ConcreteClass | 实现具体步骤 |

![Template Method 标准角色 UML](assert/template-method.svg)

图中的 templateMethod 对应 prepare，primitive operations 对应 brew 等扩展点。调用方向是基类流程主动调用派生实现，不是派生类自行重排完整流程。 [可编辑 PlantUML 源码](assert/template-method.puml)。

#### 5. 使用边界与相似模式

适合流程稳定、少数步骤需要定制的场景。骨架频繁变化、步骤需要自由组合时，继承可能变得僵硬，扩展点也不宜过多。本例把 prepare 设计为非虚函数；使用基类协议时流程固定，不代表 C++ 禁止派生类另写同名函数。

策略把某项工作交给可替换对象，模板方法通过继承定制骨架中的步骤。工厂方法也常作为模板流程中的一个“创建对象”扩展点。

**一句话回忆：基类安排冲泡顺序，茶和咖啡只填入各自不同的步骤。**

### 11. Visitor / 访问者模式 {#visitor}

**所属类别：Behavioral / 行为型。** [速查卡片](Design-Patterns-Cheatsheet.md#visitor)

#### 1. 同一组猫狗，兽医和讲解员要做不同的事

宠物中心保存猫和狗。兽医需要按动物类型检查，讲解员需要按动物类型介绍。如果每增加一种服务就给每个动物类加入一个新方法，动物类会不断承担新的职责。

```cpp
// 思路片段：每增加一种服务，都往动物类里加方法。
cat.checkHealth(); cat.explainToVisitors();
dog.checkHealth(); dog.explainToVisitors();
```

我们希望动物类型暂时稳定，而“对这些动物做什么服务”能单独扩展。服务又需要区分猫狗，不能只看到一个 Animal 接口就丢掉具体类型。

#### 2. 怎样改造：动物接待服务对象，服务对象按动物类型执行

Animal 提供 accept；Cat 的 accept 调用服务的 visit(Cat)，Dog 则调用 visit(Dog)。兽医和讲解员分别实现一整组 visit。

访问者模式将操作从元素类型中分离。两次调用分别确定“当前是哪种动物”和“当前是哪种服务”，常称为双分派。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>

class Cat;
class Dog;

struct Visitor {
    virtual ~Visitor() = default;
    virtual void visit(const Cat&) = 0; // 为每一种稳定的元素类型提供入口
    virtual void visit(const Dog&) = 0;
};

struct Animal {
    virtual ~Animal() = default;
    virtual void accept(Visitor& visitor) const = 0;
};

class Cat final : public Animal {
public:
    void accept(Visitor& visitor) const override {
        visitor.visit(*this); // 这里 *this 是 Cat，选中 visit(Cat)
    }
};

class Dog final : public Animal {
public:
    void accept(Visitor& visitor) const override {
        visitor.visit(*this); // 这里选中 visit(Dog)，不需要 dynamic_cast
    }
};

class Vet final : public Visitor {
public:
    void visit(const Cat&) override { std::cout << "Cat: check teeth\n"; }
    void visit(const Dog&) override { std::cout << "Dog: check vaccines\n"; }
};

class Guide final : public Visitor {
public:
    void visit(const Cat&) override { std::cout << "Cat: likes climbing\n"; }
    void visit(const Dog&) override { std::cout << "Dog: likes walking\n"; }
};

int main() {
    Cat cat;
    Dog dog;
    const Animal* animals[] = {&cat, &dog}; // 借用对象，不负责销毁
    Vet vet;
    Guide guide;
    for (const Animal* animal : animals) animal->accept(vet);
    for (const Animal* animal : animals) animal->accept(guide);
}
```

输出：

```text
Cat: check teeth
Dog: check vaccines
Cat: likes climbing
Dog: likes walking
```

animal->accept(vet) 先动态进入 Cat 或 Dog，再以具体参数类型调用 Vet 的相应 visit。新增一个 Photographer 服务时，可新增访问者；但新增 Rabbit 动物时，就必须扩展 Visitor 接口并处理所有服务。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Animal / Cat / Dog | Element / ConcreteElement | 保存元素类型并接待访问者 |
| Visitor / Vet / Guide | Visitor / ConcreteVisitor | 按元素类型执行一组操作 |
| animals | ObjectStructure | 提供待访问的元素集合 |

![Visitor 标准角色 UML](assert/visitor.svg)

图中 accept 与重载 visit 的往返调用，就是本例的两阶段分派。集合只负责枚举对象，不负责根据类型决定具体服务。 [可编辑 PlantUML 源码](assert/visitor.puml)。

#### 5. 使用边界与相似模式

适合元素类型集合相对稳定、操作经常增加的场景。增加元素类型会影响所有访问者，且访问者可能需要较多公开读取接口。本例只是区分服务，不实现实际医疗建议；对象生命周期由 main 保证。

迭代器解决怎样遍历集合，访问者解决遍历到不同元素时做什么，两者可以一起使用。策略通常选择一种算法，访问者则把跨多个元素类型的一组操作集中在一个对象里。

**一句话回忆：动物接待同一个服务接口，兽医和讲解员各自知道怎样对待猫狗。**

## Structural / 结构型：组织对象

### 12. Adapter / 适配器模式 {#adapter}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#adapter)

#### 1. 新软件遇到一台“还很好用”的旧打印机

新软件规定：打印设备必须提供 `print(std::string)`。旧打印机偏偏只有 `printText(const char*)`，驱动来自厂商，我们不能随意修改它。

虽然两者都能打印文字，但**会做这件事，不等于符合相同的调用接口**。

```cpp
// 演示片段：oldPrinter 是已有旧驱动，message 是 std::string。
oldPrinter.printText(message.c_str()); // 直接使用旧驱动当然可以打印
// oldPrinter.print(message);         // 错误：旧驱动没有这个成员函数
```

只有一个调用点时，直接调用旧驱动就足够；但如果整个软件都按统一 Printer 接口打印，我们不想让每个业务模块都特判这台旧设备。

#### 2. 怎样接起来：增加一个“转接头”

保留新软件的 Printer 接口，也保留旧驱动。中间增加 LegacyPrinterAdapter：对外说“我支持 print”，对内调用 printText，并把字符串转换成旧接口接受的参数。

```text
文档程序 printDocument
    → Printer::print(string)           软件认识的接口
    → LegacyPrinterAdapter::print     转接头
    → LegacyPrinter::printText(const char*)  旧驱动的函数
```

这就是**适配器模式：用一个包装者，让已有组件符合调用者需要的接口**。转接头没有重新制造打印机，只是在连接两边已有的能力。

#### 3. 完整 C++17 示例：重点看适配器里的那一行

```cpp
#include <iostream>
#include <string>

// 旧驱动：假设来自第三方，不能为了新软件改名或修改参数类型。
class LegacyPrinter {
public:
    void printText(const char* text) const {
        std::cout << "Old printer: " << text << '\n';
    }
};

// 新软件要求的接口：业务模块只按这个约定打印。
struct Printer {
    virtual ~Printer() = default;
    virtual void print(const std::string& text) const = 0;
};

class LegacyPrinterAdapter final : public Printer {
public:
    explicit LegacyPrinterAdapter(const LegacyPrinter& printer)
        : printer_(printer) {} // 借用已有设备，不创建或销毁它

    void print(const std::string& text) const override {
        printer_.printText(text.c_str()); // 核心：改调用接口，并转换参数
    }

private:
    const LegacyPrinter& printer_;
};

void printDocument(const Printer& printer) {
    printer.print("Hello, adapter!"); // 业务不知道旧驱动叫 printText
}

int main() {
    LegacyPrinter oldPrinter;                   // 先准备真实设备
    LegacyPrinterAdapter adapter(oldPrinter);   // 再套上转接头
    printDocument(adapter);                    // 业务仍只接收 Printer
}
```

输出：

```text
Old printer: Hello, adapter!
```

从 main 往下追踪：printDocument 调用 print，实际进入适配器，再调用旧驱动的 printText。**文字最终仍由旧驱动打印，适配器只是转接。** 换另一台不兼容设备时，可以提供另一个 Printer 实现，业务函数仍保持原样。

本例的 `c_str()` 返回字符串内部的字符指针，只在同步 printText 调用期间使用；若旧驱动要保存指针、稍后异步打印，就必须另外管理文本生命周期。适配不仅要对上函数签名，也要对上编码、错误处理、同步/异步等语义。

`printer_` 是非拥有引用，旧打印机必须在适配器使用期间存活。main 先构造设备、后构造适配器，退出时顺序相反。如果适配器负责设备的生命周期，可以改用值成员或智能指针，但这属于所有权设计。

#### 4. 回头认识标准角色与 UML

| 例子里的角色 | 标准名称 | 职责 |
| --- | --- | --- |
| printDocument 文档程序 | Client | 按统一接口打印 |
| Printer | Target | 调用者需要的接口 |
| LegacyPrinter | Adaptee | 已存在但接口不兼容的组件 |
| LegacyPrinterAdapter | Adapter | 实现新接口，转调旧接口 |

![Adapter 标准角色 UML](assert/adapter.svg)

图中历史命名 `Adapter (Target)` 指 Printer 接口，`ConcreteAdapter` 指实际包装者 LegacyPrinterAdapter。本例通过引用连接旧对象，所以是关联，不是独占拥有。[可编辑 PlantUML 源码](assert/adapter.puml)。

这里采用保存旧对象的**对象适配器**。C++ 也可利用多重继承实现类适配器，理解本例并不需要先学习那种写法。

#### 5. 使用边界：转接，不是凭空增加设备能力

适配器适合复用接口不匹配的旧类、库或设备。它多了一层调用，还可能无法无损转换数据；不能用包装把不支持彩色打印的设备变成彩色打印机。双方能够直接统一接口时，不必一定增加包装层。

仍以打印为例：让 print 转调 printText 是适配器；保留 print 接口，额外添加水印或记录打印次数，偏向装饰器；把选纸、排版、打印等多个步骤合成一个入口，偏向外观。桥接则更关注从设计阶段分开两个可独立变化的维度，而这里是在接入一个已有的不兼容组件。

**一句话回忆：新软件继续按 print 调用，由转接头去和旧打印机打交道。**

### 13. Bridge / 桥接模式 {#bridge}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#bridge)

#### 1. 普通遥控器、静音遥控器，都要支持电视和收音机

有电视和收音机，又有普通遥控器和带静音键的遥控器。如果为每种组合写一个类，设备和遥控功能会纠缠在一起。

```cpp
// 思路片段：如果把两种维度都写进类名，组合会越来越多。
// TvRemote、RadioRemote、MuteTvRemote、MuteRadioRemote……
```

增加一台投影仪，可能要再补多种遥控器；增加一套遥控功能，又要为每种设备重写。真正独立变化的是“控制功能”和“设备实现”。

#### 2. 怎样改造：遥控器持有设备接口，两边分别扩展

Device 约定开机、设音量等底层能力；Remote 调用这些能力，MuteRemote 只增加静音功能。电视、收音机各自实现 Device，遥控器不继承某个具体设备。

桥接模式把两个可独立扩展的维度连接起来，避免用一棵继承树枚举所有组合。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>

struct Device {
    virtual ~Device() = default;
    virtual void turnOn() = 0;
    virtual void setVolume(int value) = 0;
};

class Tv final : public Device {
public:
    void turnOn() override { std::cout << "TV on\n"; }
    void setVolume(int value) override { std::cout << "TV volume=" << value << '\n'; }
};

class Radio final : public Device {
public:
    void turnOn() override { std::cout << "Radio on\n"; }
    void setVolume(int value) override { std::cout << "Radio volume=" << value << '\n'; }
};

class Remote {
public:
    explicit Remote(Device& device) : device_(device) {}
    virtual ~Remote() = default;
    void powerOn() { device_.turnOn(); } // 高层控制交给底层设备实现
protected:
    Device& device_; // 借用设备，设备须在遥控器使用期间存活
};

class MuteRemote final : public Remote {
public:
    explicit MuteRemote(Device& device) : Remote(device) {}
    void mute() { device_.setVolume(0); } // 新控制功能，不判断具体设备
};

int main() {
    Tv tv;
    Radio radio;
    MuteRemote tvRemote(tv);
    MuteRemote radioRemote(radio); // 同一种遥控器搭配另一种设备
    tvRemote.powerOn();
    tvRemote.mute();
    radioRemote.powerOn();
    radioRemote.mute();
}
```

输出：

```text
TV on
TV volume=0
Radio on
Radio volume=0
```

静音功能只写了一遍，却能通过各自 Device 实现作用于两种设备。增加投影仪主要新增 Device 实现；增加定时遥控功能主要扩展 Remote，两边通过稳定接口组合。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Remote / MuteRemote | Abstraction / RefinedAbstraction | 高层控制功能 |
| Device | Implementor | 约定底层设备能力 |
| Tv / Radio | ConcreteImplementor | 实现具体设备操作 |

![Bridge 标准角色 UML](assert/bridge.svg)

图中 Abstraction 引用 Implementor，对应 Remote 的 device_；这里的“抽象”指高层功能，不要求 Remote 本身必须是抽象类。 [可编辑 PlantUML 源码](assert/bridge.puml)。

#### 5. 使用边界与相似模式

适合确实存在两个独立变化维度的设计。只有一台设备、一个按钮时，拆出两套层次可能徒增复杂度；底层协议也必须足够稳定。演示只打印操作，不接入真实设备。

适配器通常把已有不兼容接口接起来；桥接是在设计时分开功能和实现，让两侧都能增长。策略主要替换某项算法，不一定形成两套独立扩展的类型维度。

**一句话回忆：遥控功能和设备类型各自增长，靠设备接口自由搭配。**

### 14. Composite / 组合模式 {#composite}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#composite)

#### 1. 统计文件夹大小：里面可能还有文件夹

一个文件可以直接报告大小；文件夹需要把内部所有文件和子文件夹的大小加起来。若外部统计程序每到一层都判断“文件还是文件夹”，树的结构就泄漏到所有调用者中。

```cpp
// 思路片段：调用者必须反复区分叶子和容器。
// if (entry 是文件) 累加文件大小;
// else 遍历子文件夹，再继续区分;
```

我们希望外部只问 size，不管拿到的是单个文件，还是嵌套了多层的文件夹。

#### 2. 怎样改造：文件和文件夹实现同一种读取接口

Node 约定 size；File 返回自己的大小，Folder 保存一组 Node，递归求和。外部操作一个 Node 就像操作整棵子树。

组合模式把“部分”和“整体”组织成树，用统一接口处理它们，而不是强迫所有节点都支持无意义的新增子节点操作。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <utility>
#include <vector>

struct Node {
    virtual ~Node() = default;
    virtual int size() const = 0;
};

class File final : public Node {
public:
    explicit File(int bytes) : bytes_(bytes) {}
    int size() const override { return bytes_; } // 叶子不再递归
private:
    int bytes_;
};

class Folder final : public Node {
public:
    void add(std::unique_ptr<Node> child) {
        if (!child) throw std::invalid_argument("child is required");
        children_.push_back(std::move(child)); // 文件夹拥有子节点
    }
    int size() const override {
        int total = 0;
        for (const auto& child : children_) total += child->size();
        return total; // 子节点是文件还是文件夹，都按同一个接口计算
    }
private:
    std::vector<std::unique_ptr<Node>> children_;
};

int main() {
    Folder root;
    root.add(std::make_unique<File>(10));
    auto photos = std::make_unique<Folder>();
    photos->add(std::make_unique<File>(20));
    photos->add(std::make_unique<File>(30));
    root.add(std::move(photos)); // 将一个整体作为另一个整体的部分
    std::cout << "Total bytes: " << root.size() << '\n';
}
```

输出：

```text
Total bytes: 60
```

root 计算 10 加上 photos.size()；photos 再计算 20 加 30。调用者只写一次 root.size()，递归发生在文件夹内部。File 没有 add，因为给文件添加子节点没有意义。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Node | Component | 统一读取接口 |
| File | Leaf | 叶子节点 |
| Folder | Composite | 拥有子节点并组合结果 |

![Composite 标准角色 UML](assert/composite.svg)

组合节点的子元素类型必须是 Component，本例就是 vector 中的 Node，而不是只能保存 Folder。unique_ptr 表达严格树形拥有关系。 [可编辑 PlantUML 源码](assert/composite.puml)。

#### 5. 使用边界与相似模式

适合目录、菜单、组织结构等真正的树。共享节点或环状图需要额外定义生命周期与遍历规则，不能直接套用树递归。示例用小整数模拟大小，不处理溢出、符号链接或真实文件系统。

装饰器通常包装一个对象并增加功能，组合则把多个子对象组织成整体。解释器也常形成树，但节点还具有某种语言的求值含义。

**一句话回忆：文件给自己的大小，文件夹让每个孩子给大小再相加。**

### 15. Decorator / 装饰器模式 {#decorator}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#decorator)

#### 1. 咖啡加奶再加糖，难道每种组合都建一个类？

一杯浓缩咖啡可以加奶、加糖，也可以都加。如果创建 MilkCoffee、SugarCoffee、MilkSugarCoffee 等类，配料越多，组合越难枚举。

```cpp
// 思路片段：通过子类枚举每种组合，很快就失控。
// Espresso、MilkEspresso、SugarEspresso、MilkSugarEspresso……
```

我们想在点单时自由搭配配料，而且对外仍然把结果当作一杯 Drink，读取描述和价格即可。

#### 2. 怎样改造：每种配料包住一杯饮品，再提供相同接口

Espresso 是基础对象；Milk、Sugar 各自持有一个 Drink，先取得内部结果，再加上自己的描述和价格。包装之后仍然是 Drink，所以可以继续包装。

装饰器模式通过叠加对象扩展职责，而不是用子类列出所有组合。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <stdexcept>
#include <string>
#include <utility>

struct Drink {
    virtual ~Drink() = default;
    virtual std::string description() const = 0;
    virtual int cost() const = 0;
};

class Espresso final : public Drink {
public:
    std::string description() const override { return "Espresso"; }
    int cost() const override { return 10; } // 演示价格，单位元
};

class DrinkDecorator : public Drink {
public:
    explicit DrinkDecorator(std::unique_ptr<Drink> drink)
        : drink_(std::move(drink)) {
        if (!drink_) throw std::invalid_argument("drink is required");
    }
protected:
    std::unique_ptr<Drink> drink_; // 拥有被包装的饮品，也可能是另一层配料
};

class Milk final : public DrinkDecorator {
public:
    explicit Milk(std::unique_ptr<Drink> drink) : DrinkDecorator(std::move(drink)) {}
    std::string description() const override { return drink_->description() + " + milk"; }
    int cost() const override { return drink_->cost() + 2; } // 只负责加奶这一层
};

class Sugar final : public DrinkDecorator {
public:
    explicit Sugar(std::unique_ptr<Drink> drink) : DrinkDecorator(std::move(drink)) {}
    std::string description() const override { return drink_->description() + " + sugar"; }
    int cost() const override { return drink_->cost() + 1; }
};

int main() {
    std::unique_ptr<Drink> drink = std::make_unique<Espresso>();
    drink = std::make_unique<Milk>(std::move(drink));  // 第一层包装
    drink = std::make_unique<Sugar>(std::move(drink)); // 第二层包装
    std::cout << drink->description() << ": " << drink->cost() << '\n';
}
```

输出：

```text
Espresso + milk + sugar: 13
```

最外层 Sugar 的 cost 先问 Milk，Milk 再问 Espresso；结果依次为 10、12、13。调用者不需要另写一个“奶糖咖啡”类，始终通过 Drink 接口使用结果。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Drink / Espresso | Component / ConcreteComponent | 统一接口与基础饮品 |
| DrinkDecorator | Decorator | 持有另一个 Component |
| Milk / Sugar | ConcreteDecorator | 分别叠加一种功能 |

![Decorator 标准角色 UML](assert/decorator.svg)

图中 Decorator 也实现 Component，并引用另一个 Component，本例既允许包装 Espresso，也允许包装另一层配料。 [可编辑 PlantUML 源码](assert/decorator.puml)。

#### 5. 使用边界与相似模式

适合可按对象选择、自由叠加的功能。代价是多层调用、对象数量和排查复杂度；顺序也可能影响语义，例如先压缩后加密与反过来不同。成本简单相加的例子不代表所有装饰器都可任意交换。

适配器改变接口，装饰器保持客户端协议并增加职责；代理主要控制访问，外观主要简化多个子系统入口。相似包装结构应按主要目的区分。

**一句话回忆：每层配料仍是一杯饮品，先问里面那杯，再加自己的部分。**

### 16. Facade / 外观模式 {#facade}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#facade)

#### 1. 看电影只想按一次“开始”，不想依次操作三台设备

播放电影前，需要打开投影仪、打开音响，再启动播放器。把这串调用散落在遥控器、手机 App 等入口里，会反复复制设备启动顺序。

```cpp
// 思路片段：这些子系统对象已存在。
projector.on();
speakers.on();
player.play("Toy story");
```

用户想表达的是“看电影”，不想每次记住所有设备和顺序；流程调整也应该有一个集中修改的位置。

#### 2. 怎样改造：提供面向用户任务的高层入口

HomeTheater 的 watchMovie 组织子系统调用。它不替代投影仪或音响，只隐藏一次常见任务的操作细节。

外观模式是在复杂子系统前面提供一层便于使用的入口；外部仍可按需访问底层接口，不必强制经过外观。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <string>

class Projector {
public:
    void on() { std::cout << "Projector on\n"; }
};
class Speakers {
public:
    void on() { std::cout << "Speakers on\n"; }
};
class Player {
public:
    void play(const std::string& movie) { std::cout << "Playing: " << movie << '\n'; }
};

class HomeTheater {
public:
    void watchMovie(const std::string& movie) {
        projector_.on();  // 外观负责约定顺序，调用者无需逐个操作设备
        speakers_.on();
        player_.play(movie);
    }
private:
    Projector projector_; // 本例直接拥有这些子系统对象
    Speakers speakers_;
    Player player_;
};

int main() {
    HomeTheater theater;
    theater.watchMovie("Toy story"); // 一个入口表达一次完整任务
}
```

输出：

```text
Projector on
Speakers on
Playing: Toy story
```

main 只知道 watchMovie；外观再依次调用三个子系统。以后要先检查音响状态，可在外观中调整这条流程，而不必让每个调用者复制同样改动。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| HomeTheater | Facade | 提供高层任务入口 |
| Projector / Speakers / Player | Subsystem | 各自实现设备能力 |
| main | Client | 调用简化入口 |

![Facade 标准角色 UML](assert/facade.svg)

图中 Facade 依赖多个子系统，对应 watchMovie 的三次调用。本例用值成员管理生命周期，但模式不要求外观一定拥有所有设备。 [可编辑 PlantUML 源码](assert/facade.puml)。

#### 5. 使用边界与相似模式

适合子系统入口多、常用流程可集中组织的场景。只有一个简单函数时不必再包一层；外观过大也可能变成万能服务。本例未实现设备启动失败后的重试、回滚或关闭流程。

适配器解决接口不兼容，外观解决使用过程太复杂。中介者协调同事对象之间的交互，而外观主要服务外部调用者，子系统不必认识外观。

**一句话回忆：用户只说“看电影”，外观替他安排设备启动顺序。**

### 17. Flyweight / 享元模式 {#flyweight}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#flyweight)

#### 1. 游戏里一万棵橡树，真的要存一万份外观吗？

森林里的树位置不同，但同一种树可以共用模型和贴图。如果每棵树都复制完整外观数据，会浪费大量存储。

```cpp
// 思路片段：每次都创建外观，重复部分没有共享。
// Tree a{0, 0, loadOakTexture()};
// Tree b{5, 3, loadOakTexture()};
```

我们要分清：树种外观属于可共享的共同数据，坐标属于每棵树自己的数据。不能为了共享而让两棵树的位置也跟着一起变化。

#### 2. 怎样改造：共享不随实例变化的部分，独立保存位置

TreeType 保存同树种的共享外观；Tree 保存坐标和 TreeType 引用。工厂按完整的外观标识复用 TreeType，绘制时把坐标传给共享对象。

享元模式通过共享细粒度对象中重复的内在状态，减少重复数据。下面只用名字模拟外观，不实际读取模型文件或测量内存。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <string>
#include <utility>

class TreeType {
public:
    explicit TreeType(std::string name) : name_(std::move(name)) {
        std::cout << "Load " << name_ << " appearance\n";
    }
    void draw(int x, int y) const { // 坐标从外部传入，不写进共享外观
        std::cout << name_ << " at (" << x << ',' << y << ")\n";
    }
private:
    std::string name_; // 模拟可重复使用的模型/贴图信息
};

class TreeTypes {
public:
    std::shared_ptr<const TreeType> get(const std::string& name) {
        auto found = cache_.find(name);
        if (found != cache_.end()) return found->second;
        auto type = std::make_shared<const TreeType>(name);
        cache_.emplace(name, type); // 同一标识只创建一次
        return type;
    }
private:
    std::map<std::string, std::shared_ptr<const TreeType>> cache_;
};

struct Tree {
    int x;
    int y;
    std::shared_ptr<const TreeType> type; // 只读共享；位置仍各自保存
    void draw() const { type->draw(x, y); }
};

int main() {
    TreeTypes types;
    Tree a{0, 0, types.get("oak")};
    Tree b{5, 3, types.get("oak")};
    a.draw();
    b.draw();
    std::cout << std::boolalpha << "Shared type: " << (a.type == b.type) << '\n';
}
```

输出：

```text
Load oak appearance
oak at (0,0)
oak at (5,3)
Shared type: true
```

第二次 get 没有再次输出 Load，说明两棵树复用了同一个 TreeType；绘制位置却不同。相等的指针和独立坐标分别体现共享状态与外部状态。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| TreeType | Flyweight / ConcreteFlyweight | 保存共享的树种外观 |
| TreeTypes | FlyweightFactory | 按标识复用外观 |
| Tree 的 x、y | Extrinsic State | 每次使用的非共享位置 |

![Flyweight 标准角色 UML](assert/flyweight.svg)

图中工厂管理享元，客户端传入外部状态。本例不额外拆共享外观的抽象基类，也不需要未共享享元角色。 [可编辑 PlantUML 源码](assert/flyweight.puml)。

#### 5. 使用边界与相似模式

适合重复对象很多、共享数据明显且能保持只读的场景。缓存和指针本身也有成本；本例缓存强引用会保留已加载外观，真实系统需决定淘汰策略。标识必须覆盖影响外观的全部属性，不能只按名字错误共享不同数据。

单例限制一个类只有一份，享元通常按键共享很多份；原型复制出独立对象，享元让多个使用者共用相同状态。普通缓存只说明复用，本例还明确把每棵树的坐标与共享外观拆开。

**一句话回忆：每棵树有自己的位置，同一种树只共用一份外观。**

### 18. Proxy / 代理模式 {#proxy}

**所属类别：Structural / 结构型。** [速查卡片](Design-Patterns-Cheatsheet.md#proxy)

#### 1. 相册打开时，不想把所有大图立即加载

相册页面有很多图片。若创建每张图片对象时就读入大图，即使用户只查看第一张，也可能等待所有图片加载。

```cpp
// 思路片段：假设构造 RealImage 会加载文件。
RealImage image("photo.jpg"); // 页面初始化阶段就付出加载成本
image.show();
```

页面想先拿到一个“可以显示的图片对象”，只有真正查看时才加载。业务代码最好仍然调用同一个 show，不必自己维护是否加载的判断。

#### 2. 怎样改造：代理先代替真实图片，访问时再决定加载

ImageProxy 和 RealImage 实现同一个 Image 接口；代理保存路径，第一次 show 才创建真实图片，以后的调用继续转发。

代理模式提供相同协议的替身，控制客户端怎样访问真实对象。本例展示延迟加载，其他代理也可控制权限或远程访问。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>

struct Image {
    virtual ~Image() = default;
    virtual void show() = 0;
};

class RealImage final : public Image {
public:
    explicit RealImage(std::string path) : path_(std::move(path)) {
        std::cout << "Load " << path_ << '\n'; // 模拟昂贵加载，不读真实文件
    }
    void show() override { std::cout << "Show " << path_ << '\n'; }
private:
    std::string path_;
};

class ImageProxy final : public Image {
public:
    explicit ImageProxy(std::string path) : path_(std::move(path)) {}
    void show() override {
        if (!real_) real_ = std::make_unique<RealImage>(path_); // 第一次访问才创建
        real_->show(); // 对调用者仍然是同一个 show 接口
    }
private:
    std::string path_;
    std::unique_ptr<RealImage> real_; // 代理拥有已经加载的真实对象
};

int main() {
    ImageProxy image("photo.jpg"); // 此时还没有 RealImage
    std::cout << "Page ready\n";
    image.show();
    image.show(); // 重复访问不再加载
}
```

输出：

```text
Page ready
Load photo.jpg
Show photo.jpg
Show photo.jpg
```

Page ready 出现在 Load 之前，说明代理构造没有加载大图；两次 show 只有一次 Load。调用者只使用 Image 协议，不用手动判断真实对象是否存在。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Image | Subject | 客户端看到的统一协议 |
| RealImage | RealSubject | 真正加载并显示 |
| ImageProxy | Proxy | 控制真实对象的创建与访问 |

![Proxy 标准角色 UML](assert/proxy.svg)

图中 Proxy 和 RealSubject 实现同一 Subject，代理再连接真实对象，本例以 unique_ptr 表达创建后的独占管理。 [可编辑 PlantUML 源码](assert/proxy.puml)。

#### 5. 使用边界与相似模式

适合昂贵对象的延迟创建、权限检查等访问控制；加载并未消失，只是推迟到第一次 show。首次访问失败、并发首次加载和缓存释放仍需设计，本例不提供这些保证。

装饰器的主要目的是叠加功能，代理主要控制访问；适配器改变协议，本例则维持相同 Image 接口。远程代理也不会消除网络失败或让远端调用等同本地调用。

**一句话回忆：先给页面一张图片的替身，真正查看时再加载原图。**

## Creational / 创建型：控制创建方式

### 19. Abstract Factory / 抽象工厂模式 {#abstract-factory}

**所属类别：Creational / 创建型。** [速查卡片](Design-Patterns-Cheatsheet.md#abstract-factory)

#### 1. 给客厅配家具：现代椅子要配现代沙发

家具店同时卖现代风格和复古风格，每种风格又有椅子、沙发。布置房间时，希望一次选择风格，就得到一整套搭配一致的家具。

```cpp
// 思路片段：在各处分别选具体类型，容易配错风格。
// chair = ModernChair();
// sofa = VintageSofa(); // 能使用，却不符合整套搭配要求
```

如果创建每件家具时都重复判断风格，新增风格或修改搭配要求就会影响许多业务位置。我们想把“选择哪一整套”集中在同一个对象中。

#### 2. 怎样改造：工厂代表风格，工厂中的方法代表家具种类

FurnitureFactory 提供 createChair 和 createSofa；ModernFactory 只创建现代系列，VintageFactory 只创建复古系列。布置程序接收一个工厂，并只使用 Chair、Sofa 抽象接口。

抽象工厂提供一族相关产品的创建协议。关键是隔离整套产品的兼容关系，不是简单地数“一次创建几件”。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>

struct Chair {
    virtual ~Chair() = default;
    virtual void sit() const = 0;
};
struct Sofa {
    virtual ~Sofa() = default;
    virtual void relax() const = 0;
};

class ModernChair final : public Chair {
public:
    void sit() const override { std::cout << "Modern chair\n"; }
};
class ModernSofa final : public Sofa {
public:
    void relax() const override { std::cout << "Modern sofa\n"; }
};
class VintageChair final : public Chair {
public:
    void sit() const override { std::cout << "Vintage chair\n"; }
};
class VintageSofa final : public Sofa {
public:
    void relax() const override { std::cout << "Vintage sofa\n"; }
};

struct FurnitureFactory {
    virtual ~FurnitureFactory() = default;
    virtual std::unique_ptr<Chair> createChair() const = 0;
    virtual std::unique_ptr<Sofa> createSofa() const = 0; // 另一种产品，不是另一种风格
};

class ModernFactory final : public FurnitureFactory {
public:
    std::unique_ptr<Chair> createChair() const override {
        return std::make_unique<ModernChair>();
    }
    std::unique_ptr<Sofa> createSofa() const override {
        return std::make_unique<ModernSofa>(); // 同一工厂维持同一系列
    }
};
class VintageFactory final : public FurnitureFactory {
public:
    std::unique_ptr<Chair> createChair() const override {
        return std::make_unique<VintageChair>();
    }
    std::unique_ptr<Sofa> createSofa() const override {
        return std::make_unique<VintageSofa>();
    }
};

void furnish(const FurnitureFactory& factory) {
    auto chair = factory.createChair(); // 业务不点名具体风格
    auto sofa = factory.createSofa();
    chair->sit();
    sofa->relax(); // 产品由当前作用域独占，离开后自动释放
}

int main() {
    ModernFactory modern;
    VintageFactory vintage;
    furnish(modern);
    furnish(vintage); // 换工厂，不改房间布置流程
}
```

输出：

```text
Modern chair
Modern sofa
Vintage chair
Vintage sofa
```

furnish 的两次调用使用相同代码，却分别得到两套家具。增加北欧系列时可以新增一套产品和工厂；如果增加“桌子”这种新产品种类，就要扩展工厂接口及各个具体工厂。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| FurnitureFactory | AbstractFactory | 定义整族产品的创建协议 |
| ModernFactory / VintageFactory | ConcreteFactory | 创建一个风格系列 |
| Chair / Sofa | AbstractProduct A / B | 两种产品等级 |
| 具体家具类 | ConcreteProduct | 某风格中的某种产品 |

![Abstract Factory 标准角色 UML](assert/abstract-factory.svg)

图中产品 A/B 对应椅子/沙发，具体工厂对应风格。选择一个具体工厂保证本例返回同系列，但接口本身不会阻止错误实现混搭产品。 [可编辑 PlantUML 源码](assert/abstract-factory.puml)。

#### 5. 使用边界与相似模式

适合相关产品需成套切换、客户端应远离具体创建类型的系统。新增产品种类会影响所有工厂，类的数量也会增加；只有一个简单产品时不必创建庞大产品族。

工厂方法把某个创建步骤交给派生类；抽象工厂由一个对象提供整族创建服务，内部可使用工厂方法。建造者关注分步骤组装结果，而这里是创建同一系列的独立产品。

**一句话回忆：先选家具系列的工厂，再让它配齐同风格的椅子和沙发。**

### 20. Builder / 建造者模式 {#builder}

**所属类别：Creational / 创建型。** [速查卡片](Design-Patterns-Cheatsheet.md#builder)

#### 1. 安排周末旅行：穷游和度假都要确定交通、住宿与活动

两种周末旅行都需要选择交通、安排住宿、选择活动。穷游用大巴、青旅和徒步；度假用飞机、酒店和水疗。如果直接传一串参数，顺序和必填项就容易混乱。

```cpp
// 思路片段：长参数列表本身没有说明构建过程和完整性要求。
// Trip trip("Bus", "Hostel", "Hiking");
// Trip holiday("Plane", "Resort", "Spa");
```

参数少时直接构造完全合理。但构建步骤更多、结果有多种搭配时，我们希望复用一套安排流程，让不同构建者决定每一步填入什么，并在交付前检查是否完整。

#### 2. 怎样改造：流程由安排者组织，每一步由构建者完成

TripBuilder 约定交通、住宿、活动三个构建步骤；BudgetBuilder 与 LuxuryBuilder 填写不同内容。Planner 执行同一流程，最后取得 Trip。

建造者把复杂结果的构建过程与具体表示或配置分开。这里确实有统一流程、可替换步骤和结果交付，不是仅仅给 setter 返回自身实现链式调用。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <stdexcept>
#include <string>

struct Trip {
    std::string transport;
    std::string hotel;
    std::string activity;
    void show() const {
        std::cout << transport << " | " << hotel << " | " << activity << '\n';
    }
};

class TripBuilder {
public:
    virtual ~TripBuilder() = default;
    void reset() { trip_ = Trip{}; } // 重用构建者前清理上一次结果
    virtual void arrangeTransport() = 0;
    virtual void bookHotel() = 0;
    virtual void chooseActivity() = 0;
    Trip result() const {
        if (trip_.transport.empty() || trip_.hotel.empty() || trip_.activity.empty()) {
            throw std::logic_error("incomplete trip"); // 不能交付半成品
        }
        return trip_; // 交付独立的值，不暴露构建者内部引用
    }
protected:
    Trip trip_; // 构建期间的状态由构建者保存
};

class BudgetBuilder final : public TripBuilder {
public:
    void arrangeTransport() override { trip_.transport = "Bus"; }
    void bookHotel() override { trip_.hotel = "Hostel"; }
    void chooseActivity() override { trip_.activity = "Hiking"; }
};
class LuxuryBuilder final : public TripBuilder {
public:
    void arrangeTransport() override { trip_.transport = "Plane"; }
    void bookHotel() override { trip_.hotel = "Resort"; }
    void chooseActivity() override { trip_.activity = "Spa"; }
};

class Planner {
public:
    Trip weekend(TripBuilder& builder) const {
        builder.reset();
        builder.arrangeTransport();
        builder.bookHotel();
        builder.chooseActivity();
        return builder.result(); // 同一流程，不知道每一步的具体选项
    }
};

int main() {
    Planner planner;
    BudgetBuilder budget;
    LuxuryBuilder luxury;
    planner.weekend(budget).show();
    planner.weekend(luxury).show();
}
```

输出：

```text
Bus | Hostel | Hiking
Plane | Resort | Spa
```

Planner 两次都调用相同三步，却得到不同旅行计划。结果按值返回，构建者下一次 reset 不会把已经交付的计划清空；增加新套餐主要增加另一种构建者。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Planner | Director | 组织构建步骤 |
| TripBuilder | Builder | 规定步骤并保存中间状态 |
| BudgetBuilder / LuxuryBuilder | ConcreteBuilder | 填写具体内容 |
| Trip | Product | 交付的完整结果 |

![Builder 标准角色 UML](assert/builder.svg)

Director 使用 Builder，但不要求拥有它；本例以引用借用构建者。不同结果既可以是不同表示，也可以像本例一样是同一结果类型的不同配置。 [可编辑 PlantUML 源码](assert/builder.puml)。

#### 5. 使用边界与相似模式

适合构建步骤多、有多种生成方式、需控制完整性的对象。小型值对象优先用清晰构造函数或聚合初始化；不要为了模式增加重复的 setter。本例只生成计划，不做真实预订或跨服务事务。

抽象工厂创建整族独立产品；建造者逐步产生一个复杂结果。模板方法把流程和可变步骤放在同一继承体系，建造者的 Director 与 Builder 则是分开的对象。

**一句话回忆：安排者负责按步骤做事，不同构建者负责每一步怎样填，最后交付完整计划。**

### 21. Factory Method / 工厂方法模式 {#factory-method}

**所属类别：Creational / 创建型。** [速查卡片](Design-Patterns-Cheatsheet.md#factory-method)

#### 1. 披萨店和面馆，接单流程相同，做出的餐点不同

餐馆都先接单，再准备餐点、交给顾客。若公共接单流程直接创建 Pizza，它就被绑在披萨店上；换成面馆时可能又得复制整个流程。

```cpp
// 思路片段：公共流程里直接写死具体产品。
// receiveOrder();
// Pizza meal;
// meal.eat();
```

我们希望公共流程保留在 Restaurant，具体做披萨还是面条，由具体店铺决定，而不是在公共流程里加越来越多的类型分支。

#### 2. 怎样改造：把“创建餐点”留成派生类可替换的一步

Restaurant::serve 固定接单和使用餐点的流程，内部调用虚函数 createMeal。PizzaShop、NoodleShop 覆盖这个创建步骤，返回 Meal 接口。

工厂方法模式的重点是通过派生实现定制创建决定；不是任意一个名字叫 create 的函数都属于这个模式。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>

struct Meal {
    virtual ~Meal() = default;
    virtual void eat() const = 0;
};
class Pizza final : public Meal {
public:
    void eat() const override { std::cout << "Eat pizza\n"; }
};
class Noodles final : public Meal {
public:
    void eat() const override { std::cout << "Eat noodles\n"; }
};

class Restaurant {
public:
    virtual ~Restaurant() = default;
    void serve() const {
        std::cout << "Order received\n";
        auto meal = createMeal(); // 工厂方法：把创建决定交给派生店铺
        meal->eat(); // 公共流程只依赖 Meal 协议
    }
protected:
    virtual std::unique_ptr<Meal> createMeal() const = 0;
};

class PizzaShop final : public Restaurant {
protected:
    std::unique_ptr<Meal> createMeal() const override {
        return std::make_unique<Pizza>();
    }
};
class NoodleShop final : public Restaurant {
protected:
    std::unique_ptr<Meal> createMeal() const override {
        return std::make_unique<Noodles>();
    }
};

int main() {
    PizzaShop pizzaShop;
    NoodleShop noodleShop;
    pizzaShop.serve();
    noodleShop.serve(); // 同一个 serve 流程，得到不同具体产品
}
```

输出：

```text
Order received
Eat pizza
Order received
Eat noodles
```

serve 没有判断店铺类型；调用虚函数时，具体店铺决定创建哪种 Meal。新增饺子馆需要增加餐点与对应店铺，公共接单流程不必复制。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Restaurant | Creator | 提供公共流程并声明工厂方法 |
| PizzaShop / NoodleShop | ConcreteCreator | 实现具体创建决定 |
| Meal / Pizza / Noodles | Product / ConcreteProduct | 被公共流程使用的产品 |

![Factory Method 标准角色 UML](assert/factory-method.svg)

图中 Creator 不只负责构造，还会使用创建出的 Product；本例 serve 正是那个复用产品接口的公共操作。各工厂实现承诺返回非空产品。 [可编辑 PlantUML 源码](assert/factory-method.puml)。

#### 5. 使用边界与相似模式

适合框架要复用流程、但允许扩展者决定具体产品的情况。代价是多了创建者层次；只是按一个字符串创建对象时，普通函数或简单工厂往往更直接。本例通过 unique_ptr 返回拥有权，不做缓存共享。

一个内部 switch(type) 的创建函数通常称为简单工厂，不是这里通过派生类覆盖创建步骤的结构。抽象工厂提供整族创建服务；两者不能只按返回产品的数量来区分。

**一句话回忆：接单流程写在餐馆里，做哪种餐点由具体店铺决定。**

### 22. Prototype / 原型模式 {#prototype}

**所属类别：Creational / 创建型。** [速查卡片](Design-Patterns-Cheatsheet.md#prototype)

#### 1. 游戏编辑器：复制已经配好装备的怪物

关卡设计师已经给一个守卫配置了名字和装备，希望复制它，再把副本改成巡逻兵。如果重新调用复杂构造流程并手动逐项复制配置，就容易漏掉字段。

```cpp
// 思路片段：每增加一个可配置字段，手工复制都可能漏改。
// Goblin copy(templateMonster.name(), templateMonster.items());
```

编辑器可能只持有 Monster 接口，不知道具体是哥布林还是其他怪物。它需要“复制这个已有对象”，同时保留对象的具体类型，不能只拷贝基类那一部分。

#### 2. 怎样改造：让每种对象自己实现 clone

Monster 提供 clone，Goblin 用自己的拷贝构造生成同类型对象。调用者通过抽象接口取得拥有权，再独立修改副本。

原型模式通过复制已有实例创建新对象。复制怎样处理资源，必须由具体类型决定，不能假设任何成员都能安全地深拷贝。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

struct Monster {
    virtual ~Monster() = default;
    virtual std::unique_ptr<Monster> clone() const = 0;
    virtual void rename(std::string name) = 0;
    virtual void addItem(std::string item) = 0;
    virtual void show() const = 0;
};

class Goblin final : public Monster {
public:
    Goblin(std::string name, std::vector<std::string> items)
        : name_(std::move(name)), items_(std::move(items)) {}
    std::unique_ptr<Monster> clone() const override {
        return std::make_unique<Goblin>(*this); // 保留 Goblin 类型，不切片
    }
    void rename(std::string name) override { name_ = std::move(name); }
    void addItem(std::string item) override { items_.push_back(std::move(item)); }
    void show() const override {
        std::cout << name_ << ':';
        for (const auto& item : items_) std::cout << ' ' << item;
        std::cout << '\n';
    }
private:
    std::string name_;
    std::vector<std::string> items_; // 值成员的复制会得到独立内容
};

int main() {
    Goblin guard("Guard", {"spear"});
    const Monster& prototype = guard; // 编辑器只认识抽象接口
    auto patrol = prototype.clone();
    patrol->rename("Patrol");
    patrol->addItem("shield");
    guard.show();   // 原对象不受副本修改影响
    patrol->show();
}
```

输出：

```text
Guard: spear
Patrol: spear shield
```

clone 虽然从 Monster 接口调用，实际创建的是 Goblin；副本多一件盾牌，原守卫仍只有长矛。新增怪物类型时，编辑器继续使用同一 clone 协议。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Monster | Prototype | 约定多态复制接口 |
| Goblin | ConcretePrototype | 决定具体类型的复制方式 |
| main 中的编辑器调用 | Client | 从已有实例创建副本 |

![Prototype 标准角色 UML](assert/prototype.svg)

图中客户端通过 Prototype 发起 clone，对应 prototype.clone()；原型注册表是可选的，本例不需要为了演示再加一层查表。 [可编辑 PlantUML 源码](assert/prototype.puml)。

#### 5. 使用边界与相似模式

适合需要复制复杂配置或运行时具体类型的对象。clone 不保证比构造更快；含 shared_ptr 的成员可能继续共享资源，unique_ptr、文件句柄等需显式设计复制语义。返回基类值可能切片，应使用合适的多态返回协议。

备忘录恢复已有对象的状态，原型创建一个新对象；享元强调共享同一份可复用状态，原型通常希望副本可以独立修改，但也可按明确契约共享只读资源。

**一句话回忆：先复制一只配好的怪物，再只改副本不同的地方。**

### 23. Singleton / 单例模式 {#singleton}

**所属类别：Creational / 创建型。** [速查卡片](Design-Patterns-Cheatsheet.md#singleton)

#### 1. 应用里只有一套全局设置，怎样避免随手创建第二份？

假设一个小应用明确只需要一套进程内设置，各个界面读取同一份主题。普通类允许任意构造，窗口各自 new 一份后，主题可能不同步。

```cpp
// 思路片段：构造公开时，调用者可创建互不相关的设置。
// Settings first;
// Settings second; // first 改成深色，并不会自动影响 second
```

只有在业务确实要求这种唯一范围时，才需要限制实例数；“大家目前用同一份”也可以通过 main 创建对象后传引用实现，不必自动选择单例。

#### 2. 怎样改造：限制构造与复制，用统一入口返回同一个实例

私有构造阻止类外随意创建，禁用复制与移动阻止再造一个对象。instance 中的函数局部 static 首次调用时构造，后续返回同一引用。

单例模式同时强调受约束的实例数量和可访问入口。它带来全局依赖，方便调用的同时也使测试隔离与生命周期安排更难。

#### 3. 完整 C++17 示例

```cpp
#include <iostream>
#include <string>
#include <utility>

class AppSettings {
public:
    static AppSettings& instance() {
        static AppSettings settings; // C++11 起，首次初始化有并发保护
        return settings; // 返回借用引用；调用者不得 delete
    }

    AppSettings(const AppSettings&) = delete;
    AppSettings& operator=(const AppSettings&) = delete;
    AppSettings(AppSettings&&) = delete;
    AppSettings& operator=(AppSettings&&) = delete; // 禁止复制或移动出第二份

    void setTheme(std::string theme) { theme_ = std::move(theme); }
    const std::string& theme() const { return theme_; }

private:
    AppSettings() = default; // 类外不能直接构造
    std::string theme_ = "light";
};

int main() {
    auto& first = AppSettings::instance(); // 必须用引用，不复制返回对象
    auto& second = AppSettings::instance();
    first.setTheme("dark");
    std::cout << second.theme() << '\n'; // 同一个对象，所以看到同一次修改
    std::cout << std::boolalpha << "Same instance: " << (&first == &second) << '\n';
}
```

输出：

```text
dark
Same instance: true
```

两次 instance 返回相同地址，并不是每次创建新设置。修改后另一处读取到 dark，证明它们访问同一个对象；构造私有和禁用复制共同限制了常规创建路径。

#### 4. 回头认识标准角色与 UML

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| AppSettings | Singleton | 限制构造并保存唯一实例 |
| instance | 全局访问入口 | 返回已构造对象的引用 |

![Singleton 标准角色 UML](assert/singleton.svg)

图中的 uniqueInstance 在本例用函数局部 static 表达，而不是手工管理静态裸指针。该变体通常称为 Meyers Singleton。 [可编辑 PlantUML 源码](assert/singleton.puml)。

#### 5. 使用边界与相似模式

局部 static 只保护初始化，不自动保护 setTheme 与 theme 的并发访问；本例单线程使用。退出时的静态析构顺序、初始化递归和动态库边界也要单独考虑，不能宣称全系统永远只有一份。

若真实需求只是“本次应用运行共用一个对象”，优先考虑在 main 创建并传引用，测试时就能换另一份。只有确需类型级唯一约束时再选择单例。

享元按键共享多份数据，单例限制一个类型的实例；普通全局对象提供共享访问，却不一定禁止创建同类型的其他对象。依赖注入能保持业务中共用一份，同时避免把唯一性写死在类型里。

**一句话回忆：确实只允许一份时，收起构造入口，通过 instance 借用同一个对象。**

## 容易混淆的选择

先问“我主要想隔离什么变化”，不要只比较类图长得像不像。

| 对比 | 关键问题 |
| --- | --- |
| [策略](#strategy) / [状态](#state) | 主动选择一种做法，还是对象当前阶段决定允许的行为与转换？ |
| [适配器](#adapter) / [装饰器](#decorator) / [代理](#proxy) | 要对齐接口、叠加职责，还是控制真实对象的访问？ |
| [外观](#facade) / [中介者](#mediator) | 为外部简化入口，还是集中协调内部对象交互？ |
| [工厂方法](#factory-method) / [抽象工厂](#abstract-factory) / [建造者](#builder) | 定制创建步骤、切换兼容产品族，还是按步骤交付一个复杂结果？ |
| [命令](#command) / [备忘录](#memento) | 保存要执行的行为，还是保存可恢复的状态？ |
| [原型](#prototype) / [享元](#flyweight) | 创建可独立修改的副本，还是共享重复的数据？ |

只有变化确实带来维护成本时，增加抽象才有价值。普通函数、值类型、条件分支和 Lambda 仍然是合理选择，模式也可以组合使用。

## 参考与图示说明 {#audit-record}

原有角色图参考 Jason S. McDonald 的 2007 年两页 GoF 图解卡（00designpatternscard.pdf）。SVG 与可编辑 PlantUML 源码保存在相邻 assert 目录；两份文档复用同一组资源。本版重新选择业务案例，角色图用于说明结构，不表示每个可选角色和拥有关系都必须照搬。

模式的动机、结构与取舍可进一步对照 [GoF 原著出版方介绍](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-software-9780201633610)。文中的程序以 C++17 为准；局部静态初始化与数据竞争规则可分别查阅标准工作草案 [stmt.dcl](https://eel.is/c++draft/stmt.dcl) 与 [intro.races](https://eel.is/c++draft/intro.races)，当前草案并非 C++17 的正式发布文本。
