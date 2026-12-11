# C++ 设计模式速查：按问题选方案

[打开详细教材](Design-Patterns.md)

## 先定位问题，再看卡片 {#beginner-entry}

每张卡先给出问题信号和具体案例，再概括改造动作与代价。第一次接触时，点击“完整推导与注释代码”；已有印象时，直接查看卡片或展开 UML。模式编号仅用于检索，不是学习顺序。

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

## Behavioral / 行为型

### 01. Chain of Responsibility / 责任链模式 {#chain-of-responsibility}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#chain-of-responsibility)

**遇到的问题：** 请求可以由多个对象处理，但入口不想判断最终交给谁。

**例子：** 组长批小额、经理批中额、总监批大额报销。

**怎样改造：** 审批者尝试自己处理，超权限时交给后继；客户端只提交给链首。

```text
提交 → 组长尝试 → 经理尝试 → 总监尝试 → 仍失败则报告无人处理
```

**先别急着用：** 明确停止条件和无人处理的结果；固定的少量分支可能更清楚。

**区分：** 责任链选择处理者；命令封装一次请求。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Approver | Handler | 统一入口并保存后继 |
| LimitApprover 的三个实例 | ConcreteHandler | 各自检查权限 |
| main | Client | 组装链并提交金额 |

![Chain of Responsibility 标准角色 UML](assert/chain-of-responsibility.svg)

图中的 successor 对应 next_。图画出不同具体处理者类型，本例用同一个可配置类的三个实例表达不同权限，链的机制相同。

</details>

### 02. Command / 命令模式 {#command}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#command)

**遇到的问题：** 一次操作需要被保存、排队、记录或撤销。

**例子：** 遥控器保存开灯命令，撤销时恢复灯原来的状态。

**怎样改造：** 命令保存设备和操作信息，遥控器按统一 execute/undo 接口工作。

```text
按键 → 执行命令 → 操作设备并记入历史 → 撤销最近命令
```

**先别急着用：** 撤销必须另外设计；不是每种外部操作都可逆。

**区分：** 命令保存行为，备忘录保存状态，策略选择算法。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Remote | Invoker | 触发并保存命令 |
| Command / SwitchOn | Command / ConcreteCommand | 统一操作接口与一次具体开灯请求 |
| Light | Receiver | 实际控制灯状态 |
| main | Client | 把设备和命令连接起来 |

![Command 标准角色 UML](assert/command.svg)

图中命令持有接收者的关系，在本例中是引用；Remote 独占历史中的命令对象，却不拥有灯。

</details>

### 03. Interpreter / 解释器模式 {#interpreter}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#interpreter)

**遇到的问题：** 需要保存和计算由少量语法规则组合的小型表达式。

**例子：** 把“年龄至少 18 岁 AND 是会员”组装成可求值的条件树。

**怎样改造：** 叶子判断基础条件，组合节点递归计算子条件。

```text
And.evaluate → AgeAtLeast.evaluate + IsMember.evaluate → 布尔结果
```

**先别急着用：** 固定条件直接写 if 即可；表达式树不等于已经实现字符串解析器。

**区分：** 组合组织树；解释器用树表达并执行小语言。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Expression | AbstractExpression | 约定求值接口 |
| AgeAtLeast / IsMember | TerminalExpression | 读取环境并判断一个条件 |
| And | NonterminalExpression | 组合并递归解释子表达式 |
| VisitorInfo | Context | 提供年龄和会员数据 |

![Interpreter 标准角色 UML](assert/interpreter.svg)

图中组合节点引用子表达式，和 And 保存左右表达式相对应。本例的终结条件内部含一个常量阈值，但不再包含可递归求值的子表达式。

</details>

### 04. Iterator / 迭代器模式 {#iterator}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#iterator)

**遇到的问题：** 希望隐藏集合存储，并让不同遍历各自保存进度。

**例子：** 两个人翻同一播放列表，互不影响阅读位置。

**怎样改造：** 集合创建游标，游标保存集合引用与自己的当前位置。

```text
创建游标 → 检查是否有下一项 → 读取并前进
```

**先别急着用：** 明确越界、集合生命周期及修改导致的失效；优先复用 STL。

**区分：** 迭代器负责怎么遍历；访问者负责对不同元素做什么。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Playlist | Aggregate / ConcreteAggregate | 保存集合并创建游标 |
| Playlist::Iterator | Iterator / ConcreteIterator | 保存独立进度并提供遍历操作 |
| main | Client | 通过游标读取元素 |

![Iterator 标准角色 UML](assert/iterator.svg)

图中抽象集合与抽象迭代器在本例各合并为一个具体类型，没有强行为只有一种存储的示例增加虚基类。

</details>

### 05. Mediator / 中介者模式 {#mediator}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#mediator)

**遇到的问题：** 多个对象彼此协调，规则散落在各对象中。

**例子：** 两架飞机争用一条跑道，由塔台放行和记录占用。

**怎样改造：** 同事对象只联系中介者，中介者集中保存共享状态与协调规则。

```text
飞机请求 → 塔台检查跑道 → 放行或等待 → 离开后释放
```

**先别急着用：** 避免把所有业务塞进一个万能中介者；同步演示不代表并发调度已安全。

**区分：** 中介者决定协作规则；观察者广播变化。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Tower | Mediator / ConcreteMediator | 保存共享状态并决定是否放行 |
| Plane 的 A、B 实例 | Colleague | 经由中介者协调访问跑道 |

![Mediator 标准角色 UML](assert/mediator.svg)

图中同事对象与中介者的连接，对应 Plane 保存 Tower 引用；本例合并了抽象与具体中介者，并用航班名表示当前占用者，不要求塔台拥有飞机对象。

</details>

### 06. Memento / 备忘录模式 {#memento}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#memento)

**遇到的问题：** 希望保存并恢复内部状态，又不把内部字段交给外部管理。

**例子：** 修改文字前存一份快照，写错后恢复原文本。

**怎样改造：** 对象创建和解释快照，外部历史只保存快照。

```text
save → 保存快照 → 修改对象 → restore → 恢复同一个对象
```

**先别急着用：** 评估复制成本与快照归属；不自动回滚外部世界。

**区分：** 备忘录保存状态，命令记录行为，原型创建副本。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Editor | Originator | 产生并恢复自身状态 |
| Editor::Snapshot | Memento | 封装一次状态快照 |
| main 中的 history | Caretaker | 保存快照而不解释内容 |

![Memento 标准角色 UML](assert/memento.svg)

图中外部管理者保存 Memento 的关系，对应 history；Editor 与嵌套 Snapshot 的访问授权保证恢复逻辑留在原对象内部。

</details>

### 07. Observer / 观察者模式 {#observer}

**类别：Behavioral / 行为型。** [新闻订阅：完整推导与注释代码](Design-Patterns.md#observer)

**遇到的问题：** 一个对象发出事件，多个可加入、可退出的对象需要分别响应。

**例子：** 手机和邮箱订阅新闻社；发布第一条时两者都收到，邮箱退订后，下一条只有手机收到。

```text
subscribe(手机、邮箱) → publish(新闻) → 分别 receive
unsubscribe(邮箱)   → 再次 publish   → 只有手机 receive
```

**怎样改造：** 接收者实现共同的 Subscriber 接口，新闻社维护名单，发布时只遍历名单，不判断具体接收者类型。

**改哪里：** 新建网站订阅者并注册；publish 不增加网站专属分支。继承接口不等于已订阅。

**先别急着用：** 固定的一次调用通常不需要订阅机制。简单版本须保证对象存活并按约定退订；通知默认是同步调用，不自动创建后台线程。

**区分：** 广播消息、各自响应是观察者；中心统一决定多个对象如何协作，偏向中介者。进程内通知不等于可靠消息投递系统。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

NewsAgency 是主题 Subject，Subscriber 是 Observer，Phone/Mailbox 是 ConcreteObserver。详解推送新闻标题，不需要接收者反向查询主题状态。

![Observer 标准角色 UML](assert/observer.svg)

</details>

### 08. State / 状态模式 {#state}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#state)

**遇到的问题：** 同一对象的相同操作，随其内部状态产生不同结果。

**例子：** 自动售货机投币前不能出货，投币后购买会出货并回到初始状态。

**怎样改造：** 上下文转发操作，各状态实现响应和转换结果。

```text
未投币 → 投币 → 已投币 → 购买 → 未投币
```

**先别急着用：** 少量状态可直接 switch；避免在状态方法执行途中销毁该状态。

**区分：** 状态描述阶段和转换，策略选择可替换算法。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Machine | Context | 保存当前状态并接收请求 |
| State | State | 约定各状态可处理的操作 |
| NoCoin / HasCoin | ConcreteState | 实现行为并决定转换结果 |

![State 标准角色 UML](assert/state.svg)

图中的 Context 持有 State，对应 Machine 的 state_。本例通过返回下一状态表达转换，不让状态在回调内部直接替换并销毁自己。

</details>

### 09. Strategy / 策略模式 {#strategy}

**类别：Behavioral / 行为型。** [商场折扣算法：完整推导与注释代码](Design-Patterns.md#strategy)

**遇到的问题：** 同一任务有不同做法，希望换做法时不修改业务主流程。

**例子：** 同一笔 100 元订单，可以不打折、打九折，或者满 100 减 20。收银台继续结账，只替换优惠计算规则。

```text
Checkout.total(原价) → 当前 Discount.apply(原价) → 优惠价
// 选择九折规则得 90 元；选择满减规则得 80 元。
```

**怎样改造：** 从集中判断优惠种类的 if 中提取规则接口，各个优惠类分别实现 apply；调用者选择当前使用哪一种。

**改哪里：** 新增优惠类并更新活动选择处，total 不必增加分支。不是“任何地方都不用改”。

**先别急着用：** 两个稳定的小分支可以保留；小算法也可直接用 Lambda。策略一次选择一种做法，不自动解决优惠叠加规则。

**区分：** 优惠算法的替换偏向策略；订单处于待支付、已支付或已取消状态，因而允许不同操作，偏向状态。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

Checkout 是 Context，Discount 是 Strategy，三个优惠类是 ConcreteStrategy。详解用 unique_ptr 表达收银台拥有当前规则。

![Strategy 标准角色 UML](assert/strategy.svg)

</details>

### 10. Template Method / 模板方法模式 {#template-method}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#template-method)

**遇到的问题：** 多个实现遵循同一流程，只在若干步骤上不同。

**例子：** 茶和咖啡共用烧水、倒杯流程，各自实现冲泡与配料。

**怎样改造：** 基类固定步骤顺序，通过虚函数开放必要的变化点。

```text
prepare → 烧水 → 具体 brew → 倒杯 → 可选配料
```

**先别急着用：** 流程多变时别建立僵硬骨架；它不是 C++ template 语法。

**区分：** 模板方法用继承替换步骤，策略用组合替换做法。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| HotDrink | AbstractClass | 定义流程和扩展点 |
| prepare | Template Method | 组织固定步骤 |
| Tea / Coffee | ConcreteClass | 实现具体步骤 |

![Template Method 标准角色 UML](assert/template-method.svg)

图中的 templateMethod 对应 prepare，primitive operations 对应 brew 等扩展点。调用方向是基类流程主动调用派生实现，不是派生类自行重排完整流程。

</details>

### 11. Visitor / 访问者模式 {#visitor}

**类别：Behavioral / 行为型。** [完整推导与注释代码](Design-Patterns.md#visitor)

**遇到的问题：** 类型种类稳定，但需要经常为这些类型增加不同操作。

**例子：** 兽医检查猫狗，讲解员介绍猫狗；新增服务不用往动物类里塞新业务。

**怎样改造：** 元素 accept 将自身交给访问者，访问者按具体元素类型重载处理。

```text
Animal.accept → Cat/Dog.accept → Visitor.visit(具体类型)
```

**先别急着用：** 新增元素类型会牵动所有访问者；先判断哪一维更常变化。

**区分：** 访问者扩展操作，迭代器组织遍历。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Animal / Cat / Dog | Element / ConcreteElement | 保存元素类型并接待访问者 |
| Visitor / Vet / Guide | Visitor / ConcreteVisitor | 按元素类型执行一组操作 |
| animals | ObjectStructure | 提供待访问的元素集合 |

![Visitor 标准角色 UML](assert/visitor.svg)

图中 accept 与重载 visit 的往返调用，就是本例的两阶段分派。集合只负责枚举对象，不负责根据类型决定具体服务。

</details>

## Structural / 结构型

### 12. Adapter / 适配器模式 {#adapter}

**类别：Structural / 结构型。** [旧打印机接入新软件：完整推导与注释代码](Design-Patterns.md#adapter)

**遇到的问题：** 已有组件能做事，但它的调用接口不符合新软件的要求。

**例子：** 软件只认识 Printer 的 print(string)，旧打印机却提供 printText(const char*)。加一个转接头，不改业务和旧驱动。

```cpp
// 适配器内部的关键动作：转调旧接口并转换参数。
printer_.printText(text.c_str());
```

**怎样改造：** LegacyPrinterAdapter 实现软件需要的 Printer 接口，内部借用旧驱动，把 print 转成 printText。

**改哪里：** 接入另一个接口不兼容的设备时增加相应包装者，业务仍按 Printer 调用。

**先别急着用：** 一次简单调用可直接转换。转接不创造设备缺少的能力；参数、编码、错误和生命周期都要对上。

**区分：** 接口转接是适配器；接口不变、额外加水印或计数，偏向装饰器；合并排版、选纸、打印等多个入口，偏向外观。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

文档程序是 Client，Printer 是 Target，LegacyPrinter 是 Adaptee，LegacyPrinterAdapter 是 Adapter。本例借用设备，设备须在适配器使用期间存活。

![Adapter 标准角色 UML](assert/adapter.svg)

图中历史命名 `Adapter (Target)` 是目标接口，`ConcreteAdapter` 是实际包装者，分别对应 Printer 和 LegacyPrinterAdapter。

</details>

### 13. Bridge / 桥接模式 {#bridge}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#bridge)

**遇到的问题：** 两个维度都在扩展，继承类正在按组合数量膨胀。

**例子：** 同一种静音遥控器既控制电视，也控制收音机。

**怎样改造：** 高层控制保存设备接口，控制功能和设备实现分别扩展。

```text
MuteRemote.mute → Device.setVolume(0) → Tv 或 Radio 实现
```

**先别急着用：** 先确认两个维度真的独立变化；不要为了桥接而建立两套层次。

**区分：** 桥接分开两种变化，适配器连接已有不兼容接口。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Remote / MuteRemote | Abstraction / RefinedAbstraction | 高层控制功能 |
| Device | Implementor | 约定底层设备能力 |
| Tv / Radio | ConcreteImplementor | 实现具体设备操作 |

![Bridge 标准角色 UML](assert/bridge.svg)

图中 Abstraction 引用 Implementor，对应 Remote 的 device_；这里的“抽象”指高层功能，不要求 Remote 本身必须是抽象类。

</details>

### 14. Composite / 组合模式 {#composite}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#composite)

**遇到的问题：** 对象存在部分与整体的树形关系，希望统一调用。

**例子：** 文件和嵌套文件夹都可回答 size，文件夹递归累加。

**怎样改造：** 叶子和容器实现 Component，容器保存 Component 子节点。

```text
root.size → 文件大小 + 子文件夹.size → 递归求和
```

**先别急着用：** 先区分树和共享图；不要强迫叶子实现添加子节点。

**区分：** 组合组织多个孩子，装饰器通常包住一个对象。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Node | Component | 统一读取接口 |
| File | Leaf | 叶子节点 |
| Folder | Composite | 拥有子节点并组合结果 |

![Composite 标准角色 UML](assert/composite.svg)

组合节点的子元素类型必须是 Component，本例就是 vector 中的 Node，而不是只能保存 Folder。unique_ptr 表达严格树形拥有关系。

</details>

### 15. Decorator / 装饰器模式 {#decorator}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#decorator)

**遇到的问题：** 希望给单个对象按需叠加功能，避免枚举所有子类组合。

**例子：** 浓缩咖啡外包一层奶，再包一层糖，最终仍按 Drink 使用。

**怎样改造：** 装饰者实现相同接口并保存被装饰对象，逐层追加行为。

```text
Sugar.cost → Milk.cost → Espresso.cost → 逐层加价
```

**先别急着用：** 注意包装顺序、层数和调试成本，不是所有行为都可交换。

**区分：** 装饰器加职责，代理控制访问，适配器改变接口。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Drink / Espresso | Component / ConcreteComponent | 统一接口与基础饮品 |
| DrinkDecorator | Decorator | 持有另一个 Component |
| Milk / Sugar | ConcreteDecorator | 分别叠加一种功能 |

![Decorator 标准角色 UML](assert/decorator.svg)

图中 Decorator 也实现 Component，并引用另一个 Component，本例既允许包装 Espresso，也允许包装另一层配料。

</details>

### 16. Facade / 外观模式 {#facade}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#facade)

**遇到的问题：** 完成一项常见任务需要懂太多子系统接口和顺序。

**例子：** 家庭影院统一打开投影仪、音响和播放器。

**怎样改造：** 用高层任务入口封装子系统协作步骤。

```text
watchMovie → 投影仪开机 → 音响开机 → 播放器播放
```

**先别急着用：** 外观不等于所有业务的万能类；失败恢复仍需另外设计。

**区分：** 外观简化使用，适配器对齐接口，中介者协调内部交互。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| HomeTheater | Facade | 提供高层任务入口 |
| Projector / Speakers / Player | Subsystem | 各自实现设备能力 |
| main | Client | 调用简化入口 |

![Facade 标准角色 UML](assert/facade.svg)

图中 Facade 依赖多个子系统，对应 watchMovie 的三次调用。本例用值成员管理生命周期，但模式不要求外观一定拥有所有设备。

</details>

### 17. Flyweight / 享元模式 {#flyweight}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#flyweight)

**遇到的问题：** 大量小对象含有重复、可只读共享的数据。

**例子：** 一万棵树各存坐标，同树种共用模型和贴图。

**怎样改造：** 工厂复用内在状态，调用时传入各实例的外部状态。

```text
按树种取共享外观 → 保存各自坐标 → draw 时传入坐标
```

**先别急着用：** 判断共享收益、缓存寿命和完整缓存键；不能共享本应独立变化的状态。

**区分：** 享元共享重复部分，原型复制对象，单例限制唯一实例。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| TreeType | Flyweight / ConcreteFlyweight | 保存共享的树种外观 |
| TreeTypes | FlyweightFactory | 按标识复用外观 |
| Tree 的 x、y | Extrinsic State | 每次使用的非共享位置 |

![Flyweight 标准角色 UML](assert/flyweight.svg)

图中工厂管理享元，客户端传入外部状态。本例不额外拆共享外观的抽象基类，也不需要未共享享元角色。

</details>

### 18. Proxy / 代理模式 {#proxy}

**类别：Structural / 结构型。** [完整推导与注释代码](Design-Patterns.md#proxy)

**遇到的问题：** 希望控制某对象何时、以何种方式被访问。

**例子：** 相册先显示页面，点击图片时代理才加载大图。

**怎样改造：** 代理实现相同接口，按需创建或检查真实对象，再转发调用。

```text
构造代理不加载 → 首次 show 创建真实图片 → 后续 show 复用
```

**先别急着用：** 延迟不是免除成本；首次失败、并发和释放策略仍需处理。

**区分：** 代理控制访问，装饰器加功能，适配器改变协议。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Image | Subject | 客户端看到的统一协议 |
| RealImage | RealSubject | 真正加载并显示 |
| ImageProxy | Proxy | 控制真实对象的创建与访问 |

![Proxy 标准角色 UML](assert/proxy.svg)

图中 Proxy 和 RealSubject 实现同一 Subject，代理再连接真实对象，本例以 unique_ptr 表达创建后的独占管理。

</details>

## Creational / 创建型

### 19. Abstract Factory / 抽象工厂模式 {#abstract-factory}

**类别：Creational / 创建型。** [完整推导与注释代码](Design-Patterns.md#abstract-factory)

**遇到的问题：** 多种相关产品需要作为兼容的一整套切换。

**例子：** 现代工厂配现代椅子和沙发，复古工厂配复古系列。

**怎样改造：** 业务只认识工厂和抽象产品，具体工厂负责同族搭配。

```text
选择风格工厂 → createChair + createSofa → 使用配套家具
```

**先别急着用：** 新增产品种类会牵动所有工厂；接口不自动保证实现正确搭配。

**区分：** 抽象工厂切换产品族，工厂方法定制创建步骤，建造者分步组装。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| FurnitureFactory | AbstractFactory | 定义整族产品的创建协议 |
| ModernFactory / VintageFactory | ConcreteFactory | 创建一个风格系列 |
| Chair / Sofa | AbstractProduct A / B | 两种产品等级 |
| 具体家具类 | ConcreteProduct | 某风格中的某种产品 |

![Abstract Factory 标准角色 UML](assert/abstract-factory.svg)

图中产品 A/B 对应椅子/沙发，具体工厂对应风格。选择一个具体工厂保证本例返回同系列，但接口本身不会阻止错误实现混搭产品。

</details>

### 20. Builder / 建造者模式 {#builder}

**类别：Creational / 创建型。** [完整推导与注释代码](Design-Patterns.md#builder)

**遇到的问题：** 复杂对象需要分步构建，且有多种表示或配置。

**例子：** 同一周末安排流程生成穷游或度假计划。

**怎样改造：** Director 排步骤，Builder 实现步骤并管理中间状态，最后交付结果。

```text
reset → 交通 → 住宿 → 活动 → 检查并交付 Trip
```

**先别急着用：** 少量字段直接构造即可；链式 setter 不自动等于 GoF 建造者。

**区分：** 建造者分步做一个结果，抽象工厂创建一族产品。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Planner | Director | 组织构建步骤 |
| TripBuilder | Builder | 规定步骤并保存中间状态 |
| BudgetBuilder / LuxuryBuilder | ConcreteBuilder | 填写具体内容 |
| Trip | Product | 交付的完整结果 |

![Builder 标准角色 UML](assert/builder.svg)

Director 使用 Builder，但不要求拥有它；本例以引用借用构建者。不同结果既可以是不同表示，也可以像本例一样是同一结果类型的不同配置。

</details>

### 21. Factory Method / 工厂方法模式 {#factory-method}

**类别：Creational / 创建型。** [完整推导与注释代码](Design-Patterns.md#factory-method)

**遇到的问题：** 公共流程要复用，但其中的产品创建应由扩展者定制。

**例子：** 披萨店、面馆共用 serve，各自覆盖 createMeal。

**怎样改造：** 创建者流程调用虚工厂方法，具体创建者返回具体产品。

```text
Restaurant.serve → 派生 createMeal → Meal.eat
```

**先别急着用：** 不必把所有创建函数都做成类层次；保证创建结果符合接口契约。

**区分：** 工厂方法定制一个创建步骤，简单工厂集中判断，抽象工厂切换产品族。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Restaurant | Creator | 提供公共流程并声明工厂方法 |
| PizzaShop / NoodleShop | ConcreteCreator | 实现具体创建决定 |
| Meal / Pizza / Noodles | Product / ConcreteProduct | 被公共流程使用的产品 |

![Factory Method 标准角色 UML](assert/factory-method.svg)

图中 Creator 不只负责构造，还会使用创建出的 Product；本例 serve 正是那个复用产品接口的公共操作。各工厂实现承诺返回非空产品。

</details>

### 22. Prototype / 原型模式 {#prototype}

**类别：Creational / 创建型。** [完整推导与注释代码](Design-Patterns.md#prototype)

**遇到的问题：** 希望复制已有配置，并在不知道具体派生类型时保留该类型。

**例子：** 复制持长矛的守卫，为副本改名并加盾牌，原怪物不变。

**怎样改造：** 抽象类型提供 clone，各具体类型定义自己的复制语义。

```text
Prototype.clone → 具体类型拷贝 → 独立配置副本
```

**先别急着用：** 明确深拷贝、共享和不可复制资源；别把 clone 当作天然廉价。

**区分：** 原型创建副本，备忘录恢复原对象，享元共享重复数据。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| Monster | Prototype | 约定多态复制接口 |
| Goblin | ConcretePrototype | 决定具体类型的复制方式 |
| main 中的编辑器调用 | Client | 从已有实例创建副本 |

![Prototype 标准角色 UML](assert/prototype.svg)

图中客户端通过 Prototype 发起 clone，对应 prototype.clone()；原型注册表是可选的，本例不需要为了演示再加一层查表。

</details>

### 23. Singleton / 单例模式 {#singleton}

**类别：Creational / 创建型。** [完整推导与注释代码](Design-Patterns.md#singleton)

**遇到的问题：** 业务明确要求受控范围内的唯一实例，且需统一访问入口。

**例子：** 应用的唯一设置对象修改主题后，各处读取同一结果。

**怎样改造：** 私有构造、禁用复制移动，instance 返回局部 static 引用。

```text
首次 instance 构造 → 后续 instance 复用 → 各处借用同一对象
```

**先别急着用：** 初始化线程安全不等于成员访问线程安全；先考虑 main 创建并传引用。

**区分：** 单例限制实例，普通全局对象只提供访问，享元按键共享多份。

<details markdown="1">
<summary>复习：标准角色与 UML</summary>

| 案例中的名字 | 标准角色 | 负责什么 |
| --- | --- | --- |
| AppSettings | Singleton | 限制构造并保存唯一实例 |
| instance | 全局访问入口 | 返回已构造对象的引用 |

![Singleton 标准角色 UML](assert/singleton.svg)

图中的 uniqueInstance 在本例用函数局部 static 表达，而不是手工管理静态裸指针。该变体通常称为 Meyers Singleton。

</details>

## 怎样避免选错模式

类图相似时，回到主要目的：换算法看策略，接口转接看适配器，叠加功能看装饰器，控制访问看代理；需要统一协调时看中介者，只需广播变化时看观察者。

当简单分支或普通函数已经足够清楚时，不必引入额外类。完整的调用过程、代码和边界见 [详细教材](Design-Patterns.md)；来源与图示约定见 [参考与图示说明](Design-Patterns.md#audit-record)。
