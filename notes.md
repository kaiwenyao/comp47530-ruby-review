---
layout: default
title: COMP47530 · Exploring Ruby 期末速成复习
permalink: /notes/
---

> [→ 打开交互复习版](../)

# COMP47530 · Exploring Ruby (Mixed Delivery) · 期末速成复习

**零基础路线**　8 站 / 120 道英文单选练习 / 7 组手算 / 5 份课堂卷 + 3 份题型示例（2018/19–2025/26 共 8 份期末卷解析见交互页）

[怎么考](#exam)　[四天路线](#days)　[逐站学习](#learn)　[选择题](#mcq)　[手算题](#calc)　[往届题](#past)　[答案区](#key)　[考前速查](#last)

<a id="exam"></a>
## 一、先认卷面，再分时间

先在纸上做一件事。每读一行 Ruby，写下谁收到了哪个方法、屏幕上出现什么、这一行最后交回什么。答编程题时，再把题干里的每个动词划掉一次，防止有方法没调用、有输出没返回。

2025–26 讲义 Hdout.Ruby2025-26 p.1、Hdout.RubyOutline.2025 p.2 给出考场笔试、两小时、占 100%，周练用于反馈。所附资料中未见 2026–27 学年（即本学年）的考核通知、准确开考时间或标准答案。按最新的 2025/26 期末卷练时间（与 2024 题型示例同为 6 选 4、每题 30 分钟），现场以卷首为准。选择题是为自测编写的练习，不能据此推断期末有选择题。

2018/19–2025/26 · 8 份期末卷（交互页「往届题」有逐题解析）｜2025/26、2024/25（含 Resit B）为 6 选且只答 4，每题 25%，各 30 分钟；2018/19、2019/20、2021/22、2022/23、2023/24 为 7 选 5，每题 20%，各 24 分钟。均为 120 分钟、禁计算器。

2024 · RubyExamQs.2024 pp.2–5｜6 选且只答 4，每题 25%，各 30 分钟。多写且没有划掉时取最先写的四题。建议每题 3 分钟列要求、22 分钟写、5 分钟验例子。

2022 · 2022.ExamQs.RUBY1 pp.2–5｜7 选 5，各 20%、24 分钟。与 2024 的题型示例重复，不能算两次独立命中。

2015–16 · Week 12 pp.64–67｜COMP41100 旧封面为 2 小时，7 选 5，第一部分 Q1 必答，第二、三部分各选 2，等分、禁计算器。p.65 标 Q1，页内又写 3，按样例处理。

2016–17 · COMP41100 与 2017–18 · COMP47530｜共 5 份 Class Exam，每卷 45 分钟，全答，禁计算器。下文 CE1 表示课堂测验一。每卷合计 100 分，不能把课堂分值当期末分值。

| 考点（按整道题的主任务统计） | 课堂卷数 | 年份简写 · 卷 / 题 |
| --- | --- | --- |
| IRB 求值组 | 3 / 5 | 16 CE1 Q7、17 CE1 Q5、17 CE2 Q5 |
| 三文件与输入 | 2 / 5 | 16 CE1 Q1、17 CE1 Q2 |
| 四范式 / block 解释 | 各 2 / 5 | 16 CE1 Q3、17 CE1 Q3 / 16 CE1 Q5、17 CE2 Q4 |
| 访问控制 / 方法查找 | 各 2 / 5 | 16 CE2 Q2、17 CE2 Q2 / 16 CE2 Q3、17 CE1 Q4 |
| Symbol 复数 | 2 / 5 | 16 CE2 Q4、17 CE1 Q1 |
| Fibonacci / CSV | 各 2 / 5 | 16 CE3 Q3、17 CE2 Q3 / 16 CE3 Q4、17 CE2 Q1 |
| MVC / OOP 四概念 | 各 1 / 5 | 16 CE3 Q1 / Q2 |

### 英文题干怎么拆

| 题干原词 | 你要交什么 |
| --- | --- |
| What does … evaluate to? | 写返回值或首个错误。若有 print、puts、p，再写屏幕输出。 |
| Define / implement | 写完整定义，包括参数、方法体和 end。再写一行实际调用。 |
| Return / print out | return 让调用者收到值。print out 则要真的显示，常用 puts。 |
| Iterate through / search through | 按题意逐个访问。若题目说 print their names，就要打印每一位。 |
| Any arbitrary length | 不能写死数组大小或总人数，用 each、map 或 size 处理。 |
| At least / apart from | 至少达到这个数量。apart from initialize 意味着构造方法不算在内。 |
| Either … or … but not both | 交一种解法即可。若题目分别点名两个方法，就要分别实现。 |
| Illustrate / give reasons | 给出能观察结果的例子。要求三个理由就列三条不同的收益。 |

**如何取舍**　站 1–7 是必掌握的答题工具和题型示例。站 8 的 MVC 能提分。可少花时间的是安装截屏、版本路径、讲师演示站点的每个页面、部署服务商品牌。理由是这五份课堂卷及三份示例没有把这些细节列成独立大题；不等于本次排除。

<a id="days"></a>
## 二、四天路线（可按剩余时间调整）

| 日程 | 学习、选择题和周练 | 手写题 | 过关标准 |
| --- | --- | --- | --- |
| 第 1 天 | 站 1、2 · M1、M2 全部 · 周练 P2、P3 | 16 CE1 Q1、2、4、5、7 | 遮住答案能区分输出与返回，默写三文件和带块方法，各组至少 12/15。睡前重做当天错题。 |
| 第 2 天 | 站 3、4 · M3、M4 全部 · 周练 P4、P6 | 2024 编程，16 CE2 Q1–3 | 半小时写完五对象并运行思维测试，能按接收者画两条查找链。睡前重做当天错题。 |
| 第 3 天 | 站 5、6 · M5、M6 全部 · 周练 P5、P7 | 17 CE1 Q1、17 CE2 Q1、3、5 | 不看笔记手算十小项至少八项正确，CSV 换行数仍能算，递归能停。睡前重做当天错题。 |
| 第 4 天 | 上午站 7、8 · M7、M8 全部 · 周练 P8–P10 看思路；下午错题本 + 速查 | 16 CE1 Q3、16 CE3 Q1–2、2024 概念 2；下午 120 分钟自组卷：2024 求值加 17 CE2 Q5 为一组，另做 FamilyMember、OOP、Gems | 用英文各写四个 OOP 概念、两个 Gem 和 MVC 三个理由，逐项带例。自组卷每组限 30 分钟，检查题号、输入、返回、边界，再换数据重写失败题。 |

若只有两天，第一天做站 1–4 并默写 FamilyMember，第二天做站 5–8 和限时题。只有一晚就先做 17 CE2 Q5、2024 编程、概念 1、概念 2，再补 CSV。一天可拆成读例子、合书写代码、用反例改错三轮。建议达标线仅用于自检。

页码按 PDF 的实际页序，L 对应 RubyLect 文件名中的周次，L12 是 RubyWeek12n，P 是同周 Practical，I 是 RubyLect.2014.Issues。L1、L2 黑白版为拼版，按彩版找页。已覆盖 L1–12、I、P2–10、安装与首周资料、样例代码和考试包。P4 文件内写 Week 4 Practical 3。L11 和 L12 没有独立周练 PDF。资料中的安装路径、旧 Rails 命令和个别错字别照抄。Lect2.(Aytl).mov 是约 18 秒短片，部分帧解码报错，未据其音轨判断考点。各站是按答题任务合并的章节。

验证口径为 Ruby 3.1.2（与 RubyInstallation2023 一致）。注意 Ruby 3.1 已于 2025 年 3 月停止维护，现行版本为 2025 年 12 月发布的 Ruby 4.0 系列。若本机是 3.4 及以上，报错信息里的反引号改成单引号，措辞也有变化（如 undefined method 'new' for class Float），Hash 的 inspect 写成 {a: 1}、{1 => 2}。错误类型和返回值不变，答题写错误类型即可。题目各自独立，假设没有预先赋值。短代码中的分号可换成换行。课程原题按题号保留或节录，答案均为推导。

<a id="learn"></a>
## 三、从看懂到能手写

<a id="s1"></a>
### 第 1 站　读懂一行 Ruby · Evaluation & I/O

**必掌握　/　第 1 天**　L1 pp.17–23, 28–33 · L2 pp.11–25 · L3 pp.4–10, 47–54 · L4 pp.4–9, 39–42, 53 · P2

看到 evaluate、assume you are using irb 或 prompt。求值组在 3 份课堂卷出现，三文件题两次。先会读值，才能看懂后面的代码。

检查引号与名字 → 找接收者 → 按顺序调用 → 分列输出和返回

**先把一行读成一句话**　从左往右读 "Ruby".include?("by")。左边的 "Ruby" 是被问的人，点号后面的 include? 是你要问的问题，括号里的 "by" 是要找的内容。连起来就是“Ruby 里面有没有连续的 by？”最后两个字符正好是 by，所以答案是 true。没写 print、puts 或 p 时，脚本不会主动把这个 true 印在屏幕上。

**先读标点**　把 "Ruby".downcase 看成跟左边那段文字说“请交回小写版”。引号里是 String，裸写 ruby 会找变量或方法。5 是 Integer，5.0 是 Float，"5" 还是文字。旧课件 Fixnum 在本版写 Integer。+ 也可作方法，如 2.+(3)。单独一个 + 缺操作数。

**名字像便签**　a = 3 是把便签贴到对象上，== 才问值是否相等。@name 跟着某个实例，@@count 在类层次中共享，$name 是全局变量。Math::PI 去 Math 里拿常量。未定义的 PI 先报 NameError，给已知对象发不存在的方法通常是 NoMethodError。

**屏幕和返回值分两列**　print 写字不自动换行，puts 通常按行写，二者返回 nil。p x 用 inspect 显示 x，单参数时返回 x 本身。irb 的 => 属于回显，ruby top.rb 不会帮你打印最后一行。用 ruby -v 看版本，irb 试表达式，ruby 文件名.rb 跑脚本。

**输入怎么变成数**　gets 读到的是带行尾的字符串，chomp 去掉记录分隔符，不删普通字母。to_i 转整数，to_f 转小数。两个整数相除向下取整，求平均要在除法前转。没有输入时 gets 可为 nil。ARGV[0] 是第一个命令行参数。

**从三个文件下手**　def 名字(形参) 到 end 定义方法，调用才执行，最后一个表达式是默认返回值。先写两个工具文件，再在 top.rb 顶部 require_relative 并在底部调用入口。加载不到文件是 LoadError。题干要 return 时别只 puts。

#### 易混概念对照

| 代码 | 屏幕显示 | 表达式返回 |
| --- | --- | --- |
| print "hi" | hi，末尾不换行 | nil |
| puts "hi" | hi，末尾换行 | nil |
| p "hi" | "hi"，带引号并换行 | "hi"（String） |
| "hi".upcase | 无 | "HI"（String） |

#### E1 · 例题，先遮住下一段推一遍

```ruby
def ticket(raw)
  age = raw.chomp.to_i
  puts age
  age + 1
end
ticket("20\n")
```

**逐步拆解**　把 "20\n" 交给 raw。chomp 得 "20"，to_i 得 20，puts 在屏幕写 20 并换行。最后一行 20 + 1 交回 21，方法没有打印 21。

**易丢分**　把数字字符串直接相加会拼接。看到 .class 问类型，看到 evaluate 写值，若有副作用就加输出。

| English | 中文读法 |
| --- | --- |
| irb | 交互式 Ruby，逐句回显结果 |
| object / class | 对象 / 说明对象种类的类 |
| receiver | 点号左侧，收到请求的对象 |
| argument | 调用时传进去的实际值 |
| local variable | 局部变量，如 age |
| constant | 常量名以大写字母开头，如 Math |
| predicate | 惯用问号结尾的判断方法 |
| require_relative | 从当前源文件所在目录找依赖 |
| ARGV | 命令行参数数组 |

**过关**　不用电脑，分别写出 print、puts、p 的输出和返回。再做 16 CE1 Q7。　[练这章 15 题](#m1)

<a id="s2"></a>
### 第 2 站　数组、代码块与返回值 · Array · Block · Iterator

**必掌握　/　第 1 天**　L3 pp.29–44 · L4 pp.25–37 · L5 pp.21–24 · L9 pp.51–66 · I pp.3–6, 73–80

看到 arbitrary length、each、collect、select、yield 或 inject。16 CE1 Q2、4、5 及 17 CE2 Q4、5 都能用。

圈数组外层 → 看方法名 → 代入块参数 → 核对最终容器

**外层有几个盒子**　数组像一排储物格，里面还能放整排小格。length 只数最外层。a[0] 是第一个，a[-1] 是最后一个。a << [x] 将整个数组塞进一个格子，a.concat([x]) 把里面的 x 接到末尾。两者都改 a，a + [x] 建新数组。

**第一次看到花括号怎么办**　把 [1, 2, 3].map { |x| x * 2 } 念成“请从这三个格子中依次取数，把当前数暂时叫作 x，算出两倍，再把每次算出的结果收好”。第一轮 x 是 1，下一轮才变成 2。竖线里的名字可以换成 item，只要块里面也跟着改。

**流水线的三种工位**　each 像逐件盖章，块里算了新值也没人收。map 像每件都换包装，交回等长新数组。select 像安检，通过的原件留下。Ruby 只有 false 和 nil 算假，0、空串、空数组都算真。map 里只写 puts 会收集一排 nil。

**怎么读竖线**　xs.each { |x| puts x } 每次把一个元素放进临时名字 x。多行可写 do |x| 到 end。do 只是开块，仍要写 each。两层 each 时，外层每动一次，内层都走一遍。

**把动作交给调用者**　yield x 像留一个空位让别人填操作，块完成后结果交回这里。缺块会报 LocalJumpError，可先 block_given?。def f(&b) 把块收为 Proc，b.call(x) 再调用。lambda 会检查参数数量，闭包能读到定义位置的外部变量。

**手算累积**　inject(0) 从 0 开始，后面每次把块结果写回左栏。没给初值就取首元素，空数组此时返回 nil。若块内用 <<，首元素本身可能被改变。

#### 易混概念对照

| 对 [1,2,3] 做什么 | 每轮的块结果 | 整个调用的返回值 |
| --- | --- | --- |
| each { \|x\| x * 2 } | 2、4、6 | [1, 2, 3] |
| map { \|x\| x * 2 } | 2、4、6 | [2, 4, 6] |
| select { \|x\| x.odd? } | true、false、true | [1, 3] |
| inject(0) { \|s,x\| s+x } | 1、3、6 | 6 |

#### E2 · 例题，先遮住下一段推一遍

```ruby
def transform(xs)
  xs.map { |x| yield x }
end
transform([2, 4]) { |n| n + 1 }
```

**逐步拆解**　第一次 x 是 2，yield 让 n 接到 2，块回 3。第二次回 5，map 收成 [3, 5]。换成 each，仍会算两次，但方法交回 [2, 4]。

**易丢分**　没给块的 [1,2].each 返回 Enumerator。题目指定用 each 生成新数组，要先建 out = []、块内追加、退出后单写 out。

| English | 中文读法 |
| --- | --- |
| Array | 有顺序的元素列表，下标从 0 开始 |
| block | 随调用附送的一段操作 |
| iterator | 逐个提供元素的方法 |
| each | 逐项做，正常返回原数组 |
| collect / map | 收集每次块返回的新值 |
| select | 筛选通过测试的原元素 |
| inject / reduce | 上一轮结果传给下一轮 |
| yield | 把控制和参数交给调用方的块 |
| splat | *args 收集位置参数 |
| lambda / closure | 可调用的函数对象 / 记住外部绑定的闭包 |

**过关**　手算 17 CE2 Q5 i、ii、vi、vii。把相同序列分别过 each、map、select。　[练这章 15 题](#m2)

<a id="s3"></a>
### 第 3 站　从题干写出类 · Class · Instance · State

**必掌握　/　第 2 天**　L3 pp.12–32 · L4 pp.10–17, 39–42 · L5 pp.4–20, 26 · L6 pp.49–55, 59–66 · P3–4

看到 define a class、properties、instances 或 to_s。2024 编程样例要求五个对象，16 CE1 Q6 还要非平凡方法。

名词建类 → 属性存状态 → 动词写方法 → 创建并遍历实例

**先圈名词**　Class 像一张空白借书卡的格式。Book.new("Ruby") 创建一张真实的卡，调用 initialize 填入初值。title 是这次传来的纸条，@title 才能在下次调用继续读。每本书各有一份。

**怎样从空白卷开始写**　先写 class 和对应的 end。向里面缩进一层，写 initialize 和它自己的 end。方法内部再缩进一层，先把参数存成 @ 开头的字段。最后退回类外创建实例。Ruby 主要靠 end 标记代码结束，缩进让你检查有没有漏写。

**谁能看谁能改**　attr_reader :title 让外面能写 book.title，attr_writer 才允许 book.title = ...。不用访问器也能在内部写 @title。方法里的 title = x 通常只是局部赋值，想调写入器用 self.title = x。

**看点号左边**　def borrow 写给单本书，Book.new(...).borrow。def self.build 写给类，Book.build。课件 Album.make_album 是工厂方法，内部仍可调用 new。to_s 应交回字符串，让 puts book 决定怎么显示。L5 示例中直接 puts 的版本会返回 nil。

**判断与分支**　if 条件、elsif 条件、else、end 只走首个成立分支。case role 接 when :parent 等，匹配后不会继续掉到下一支，无需 break。unless busy 表示不忙才做。&& 要两边成立，|| 至少一边，! 取反。用括号明确组合。

**从家庭迁移到图书馆**　人名、性别和亲属关系分开存，用两个属性决定角色。借书时先检查可借，再写入借阅者，更新读者持书及馆藏状态。也可只保留一份借阅记录，按它推导可借列表，避免两份数据不同步。

#### 易混概念对照

| 题干里的词 | 写法 | 检查点 |
| --- | --- | --- |
| class | class Book | 常量名开头大写 |
| property | attr_reader :title | 给外界一个读方法 |
| initial value | @title = title | 保存在这个实例里 |
| instance | b = Book.new("Ruby") | b 和 Book 是不同接收者 |
| behaviour | b.borrow | 调用后检查状态是否改变 |

#### E3 · 例题，先遮住下一段推一遍

```ruby
class Book
  attr_reader :title
  def initialize(title)
    @title = title
    @out = false
  end
  def borrow
    return false if @out
    @out = true
  end
  def to_s
    "#{@title} / #{@out}"
  end
end
b = Book.new("Ruby")
[b.borrow, b.borrow, b.to_s]
```

**逐步拆解**　第一次 @out 是 false，执行赋值并返回 true。第二次提前返回 false。最后插值读到 true，整个结果为 [true, false, "Ruby / true"]。

**易丢分**　new 交回实例，即使 initialize 最后一行是布尔值。属性名拼错可能只读到 nil。? 是命名习惯，Ruby 不会替你验证类型。

| English | 中文读法 |
| --- | --- |
| property / attribute | 属性，如书名 |
| instance | 按类创建出的具体对象 |
| initialize | 为新对象设置初值 |
| instance variable | @ 开头的对象状态 |
| attr_reader | 生成读取方法 |
| attr_writer | 生成赋值方法 |
| attr_accessor | 读写都生成 |
| instance method | 调在某个对象上 |
| class method | 调在类对象上 |
| to_s | 返回面向人的字符串 |

**过关**　把 Book 改成 FamilyMember，合书列出 fm1 至 fm5，检查两种写块方式都输出姓名与状态。　[练这章 15 题](#m3)

<a id="s4"></a>
### 第 4 站　继承、混入与访问权限 · Inheritance · Method lookup

**必掌握　/　第 2 天**　L6 pp.3–31, 33–46, 49–56 · L7 pp.6–7, 18–28 · I pp.42–72 · P6–7

看到 subclass、mixin、method_missing 或 public/private/protected。访问控制在两份卷上分别占 30、35 分，必须写不同调用结果。

定位接收者 → 沿祖先链找定义 → 检查可见性 → 调用或处理失败

**先区分两种关系**　Dog < Animal 表示狗是一种动物。include Swimmer 表示增加游泳能力，鸭和人都可以用。Ruby 类只有一个直接父类，可混入多个模块。普通 module 不能像普通类那样 new。Album 里 include Pred 让 album.isa? 可用，不能写 Album < Pred。

**到底继承什么**　父类的方法会在子类实例上运行。它访问的是当前对象的 @name，不会从父对象复制一份值。子类自己定义 initialize 后记得 super(name)。裸 super 转交当前参数，super() 明确不传位置参数。

**查找题画两条线**　普通 obj.f 从对象的单例方法开始，再到本类、后 include 的模块、先 include 的模块、父类及其模块，沿祖先链向上。这里只讨论普通 include。C.f 的接收者是 C 这个对象，查 C 的单例类及父类的单例类，再到 Class、Module、Object 等。不会去调用给 C.new 写的 def f。可用 C.ancestors 与 C.singleton_class.ancestors 核实 L6 p.40 的简写。

**权限题要画调用位置**　public 外部直接调。private 在类内通常用裸方法名，Ruby 3.1 还允许字面 self；不能拿任意同类对象当接收者。protected 可在同一继承家族的适当实例方法内向同类对象调用，适合比较分数。外部直接调后两者通常得到 NoMethodError。

**最后找不到怎么办**　查找失败会调用 method_missing，默认实现通常抛 NoMethodError。可以覆盖这个钩子，处理不认识的名字时应交给 super。显式接收者的方法不存在与裸写未定义名字要分开答。

#### 易混概念对照

| 调用现场 | public | protected | private |
| --- | --- | --- | --- |
| 类外 a.score | 允许 | 拒绝 | 拒绝 |
| 实例方法里裸调 score | 允许 | 允许 | 允许 |
| 实例方法里调同类同伴 other.score | 允许 | 允许 | 拒绝 |
| 字面 self.score（Ruby 3.1） | 允许 | 允许 | 允许 |

#### E4 · 例题，先遮住下一段推一遍

```ruby
module Label
  def tag
    "label"
  end
end
class Game
  def tag
    "game"
  end
end
class Match < Game
  include Label
  def tag
    super + "!"
  end
end
Match.new.tag
```

**逐步拆解**　先中 Match#tag。super 从它之后继续，在 Label 命中，取回 "label"，拼上 "!" 得 "label!"。Game 里的定义这次没有用到。

**易丢分**　class A < B 右边必须是类。定义模块方法 def self.label 再 include 并不会给实例一个 label。

| English | 中文读法 |
| --- | --- |
| superclass / subclass | 父类 / 子类 |
| module | 可承载方法和常量的模块 |
| mixin | 把模块能力混进类 |
| include / extend | 加给实例 / 加给接收对象 |
| override | 子类重新定义同名方法 |
| super | 继续找同名的上层实现 |
| singleton method | 只属于某个对象的方法 |
| method_missing | 找不到可调用方法时的钩子 |
| public / protected / private | 公开 / 受保护 / 私有 |

**过关**　画出 Match 的前三个查找位置，再默写 16 CE2 Q2 的三个调用现场。　[练这章 15 题](#m4)

<a id="s5"></a>
### 第 5 站　字符串、符号与正则 · String · Symbol · Regexp

**必掌握　/　第 3 天**　L4 pp.19–29 · L5 pp.21–24, 31–33 · L7 pp.3–16, 29–33 · I pp.12–22, 35–41

看到 ends in、sub、gsub、characters 或比较符。复数题在 16 CE2 Q4 和 17 CE1 Q1 分别占 30、35 分。

看输入类型 → 转成文字 → 匹配并替换 → 还原题目类型

**名字和内容分开**　:alpha 像档案标签，"alpha" 像可改的一行文字。先 s.to_s 取文字，改好用 to_sym 交回。双引号会执行 #{...} 插值，普通单引号保留这段文字。chomp 默认只处理行尾记录分隔符，chop 才会连普通末字母也剪掉。

**画匹配范围**　/a/ 匹配任一 a，/a\z/ 只认整串最后一个。/\A[aeiou]/i 看首字母且忽略大小写。^ 和 $ 对应行边界，多行字符串时与 \A 和 \z 有差别。=~ 返回首次匹配位置或 nil，match? 直接给布尔。索引 0 在 Ruby 中为真。

**换一个还是全换**　"banana".sub(/a/,"X") 只换第一个。gsub 扫所有不重叠匹配。如果锚在唯一末尾，两者在这道后缀题结果相同。非叹号形式返回字符串，要接住；sub! 原地改，没有匹配时返回 nil。

**相等还是同一件东西**　两张同内容的纸，== 可以为真，equal? 仍可能为假。1 == 1.0 成立，1.eql?(1.0) 为假。字符串 <=> 从左比到首个不同字符，空格也参与。自定义类 include Comparable 并实现 <=>，例如按歌曲长度比较。

**从句子拆词**　默认 split 合并连续空白并去掉两端空白。join 由你给分隔符。uniq 保留原顺序的首次值，uniq! 已经没有重复时返回 nil。

#### 易混概念对照

| 写法 | 找什么 | 易错点 |
| --- | --- | --- |
| /a/ | 任意位置的 a | 可能改到词中间 |
| /a\z/ | 整串末尾的 a | 替换串须保留原 a |
| /\A[aeiou]/i | 开头元音 | 末尾的 i 表示忽略大小写 |
| =~ 与 match? | 位置或 nil 与布尔值 | 位置 0 在 Ruby 中为真 |

#### E5 · 例题，先遮住下一段推一遍

```ruby
[:papa, :ski, :toy].map do |s|
  s.to_s.sub(/a\z/, "ae").sub(/i\z/, "is").to_sym
end
```

**逐步拆解**　先看 papa。内部第一个 a 不动，只把末尾 a 换成 ae。ski 走第二条，toy 两次都没匹配。结果 [:papae, :skis, :toy]。

**易丢分**　原题 number_off 对原数组计数，别拿已经加后缀的版本。旧卷印作大写 I，例子 :phi 指向小写 i。

| English | 中文读法 |
| --- | --- |
| String | 可处理的文字 |
| Symbol | 不可变的名字标签，如 :name |
| Regexp | 正则表达式对象 |
| sub / gsub | 换首个 / 换所有匹配 |
| split / join | 拆成数组 / 连成字符串 |
| uniq | 保留首次出现的元素 |
| Comparable | 根据比较方法提供排序关系 |
| equal? | 是否同一对象 |
| eql? | 常用于哈希键相等判定 |
| &lt;=> | 比较的负、零、正或不可比较 |

**过关**　手写不使用正则、使用正则、原长度三种方法。用 :papa、:phi 和 :sky 分别测。　[练这章 15 题](#m5)

<a id="s6"></a>
### 第 6 站　表格、哈希与递推 · CSV · Hash · Fibonacci

**必掌握　/　第 3 天**　L3 pp.45–46 · L4 pp.43–54 · L5 pp.27–41 · L6 pp.47–56, 68–72 · I pp.7–11, 23–34 · P5 · 16 CE3 Q3–4

看到 mean age、sum of heights、any arbitrary number 或 next 10。CSV 和 Fibonacci 各见于两份卷。递推主要来自课堂卷。

标出初始状态 → 逐行更新 → 记录计数和单位 → 交回所需结果

**先看题目要哪三项**　把表格想成点名册，要名字清单、平均年龄、身高总和。require 'csv' 后 CSV.read(path, headers: true) 把首行当列名。row["age"] 通常还是字符串。CSV.foreach 可以边走边处理。别用 split(",") 破坏带逗号的引号字段。

**写四个格子**　names 从 [] 开始，年龄和、身高和、人数从 0 开始。每行名单追加，年龄转 Integer，身高转 Float。平均 = 年龄和.to_f / 人数。空表人数为 0，先约定平均为 nil。身高按题面十进制数相加，单位没有给出。答案展示时再处理浮点尾差。

**Hash 像按学号取档案**　h = {}，h[:age] = 21，h[:age] 取值。:age 与 "age" 是两把不同的钥匙。默认缺键得 nil，fetch 可以给默认值或报 KeyError。计数可用 Hash.new(0)，分组列表宜用 Hash.new { |h,k| h[k] = [] } 让每个键独立。

**一个键到底指向什么**　例如 h = {name: "Lin", age: 21}。左边的 name: 是 :name 这个符号键，查 h[:name] 会得到 "Lin"。如果写成 h["name"]，默认得到 nil。CSV 的表头一般是字符串，刚好相反。看到题目先圈出键两侧有没有引号。

**把 iTunes 题拆开**　Reader 先把 songs.csv 各行变成 Song，再按 song_id 查 owners。两侧 ID 要同类型，缺项要报告。按 album 名称分组，把每组曲名 map 成 tracks，时长累加，建 Album。对象引用能直接调方法，名字只是一串字。读取失败可 rescue 特定异常，ensure 做清理。

**递推不是背答案**　从 [0,1] 开始，下一项等于最后两项之和。题目写 next n 就追加 n 次，总长 n+2。循环每次用 a << (a[-2] + a[-1])。递归用剩余次数作刻度，0 时交回数组，下一层少一次。大输入优先迭代，避免调用栈过深。

#### 易混概念对照

| 题面信号 | 起始状态 | 每轮要写什么 |
| --- | --- | --- |
| mean age | 总年龄 0、人数 0 | 加年龄，人数加一，最后除 |
| sum of heights | 总身高 0.0 | 每行转小数再相加 |
| next n Fibonacci numbers | 数组包含两颗种子 | 相加末两项并追加，剩余次数减一 |
| song ID | 空 Hash | 按键保存，关联前确认 ID 存在 |

#### E6 · 例题，先遮住下一段推一遍

```ruby
rows = [{"age"=>"19"}, {"age"=>"22"}]
ages = rows.map { |r| r["age"].to_i }
ages.sum.to_f / ages.length
```

**逐步拆解**　先按字符串键取 "19"、"22"，转成 [19,22]，总计 41。41.0 / 2 得 20.5。若先做整数除法再转小数，丢掉的半岁补不回来。

**易丢分**　题目指定 class with several methods，别只交三句脚本。17 CE2 Q3 只许一种解法，16 CE3 Q3 要求两种。

| English | 中文读法 |
| --- | --- |
| CSV | 逗号分隔值文件 |
| headers | 表头，标识每一列 |
| row | 一条记录 |
| Hash / key / value | 按键取值的表 / 键 / 值 |
| mean / sum | 平均值 / 总和 |
| iteration | 循环推进 |
| recursion | 让方法调用自己 |
| base case | 不再继续调用的终止条件 |
| rescue / ensure | 处理异常 / 离开时做收尾 |

**过关**　对着空表、单行表和四行原题逐行写状态。再从剩余次数 0 反推递归终点。　[练这章 15 题](#m6)

<a id="s7"></a>
### 第 7 站　用英文讲清 OOP 与 Gems · Paradigms · Gems · Six Degrees

**必掌握　/　第 4 天**　L2 pp.6–8 · L7 pp.34–74 · L8 pp.3–30, 32–62 · L9 pp.3–22, 32–43 · P7–8

看到 short paragraph、illustrate、functionality 或 any four。2024 概念示例两题都在这里。先背能举例的定义，再看搜索细节。

先给定义 → 说清机制 → 落到一个对象或调用 → 写结果或好处

**四范式和四特征是两道题**　问 paradigms 就像问写菜谱的风格。imperative 列步骤，declarative 说想要哪类菜，functional 把食材依次交给函数，OOP 把状态和行为放进对象。Ruby 能混用多种风格。大纲另提 reflective，表示程序可查看自身，如 obj.methods。L2 p.7 讲前三种，p.8 与 L9 p.8 补 OOP。

**抽象与封装**　抽象决定借书系统需要书名、编号，忽略纸张纹路。封装决定谁有权改状态，例如只让 borrow 执行合法变更。模块化则把 Reader 与 Song 分开，让 CSV 格式变化只改读取层。

**多态与鸭子类型**　多态关注同一个 play 调用，在 Song 和 Video 上出现不同表现。鸭子类型关注调用者只需要对方会 play，无须共同继承。respond_to?(:play) 可做初步检查，不保证参数或语义正确。继承则用已有类扩展子类。

**两种 Gem 怎么写够分量**　gem install 安装包，require 加载代码，Gemfile 列依赖，Bundler 解析它们。Nokogiri 把 HTML 变成可查询的树，css 选多个节点，at_css 取首个，text 取文字。ActiveRecord 把表映射到 Ruby 类，让你按条件查记录并沿关联访问对象。各写输入、调用、输出和用途。

**六度关系的层数**　演员找电影，电影再找共同演员。先查起点所有电影，直接同演在 L8 p.24 记 L0；再查这些合作者的电影记 L1。普通演员图的边数比此编号多一。队列按层推进，已见集合防循环，缓存页面减少重复读取。若两端都可扩展，可从两边按层搜。页面结构不一会漏片，限定电影栏并核验链接。

#### 易混概念对照

| 容易混淆的术语 | 看哪个问题 | 借书例子 |
| --- | --- | --- |
| Abstraction | 需要记哪些信息？ | 书名、编号、是否在架 |
| Encapsulation | 谁能改这些信息？ | 通过借书方法更新状态 |
| Modularity | 哪些职责能各自修改？ | 分开读入和借阅 |
| Polymorphism | 同一个动作有哪些实现？ | 纸书和电子书各自实现 borrow |
| Duck typing | 调用者需要对方会什么？ | 只需要它能响应 borrow |

#### E7 · 例题，先遮住下一段推一遍

```ruby
class Bell
  def play
    "ding"
  end
end
def listen(item)
  item.play
end
listen(Bell.new)
```

**逐步拆解**　listen 没有检查 item.class。给它一个 Bell 实例，play 返回 "ding"。换一个也实现 play 的类，调用者无需改动。

**易丢分**　题目列出可选四项时，先从所给清单选。16 CE3 Q2 的清单没有 encapsulation。别把 gem install 当作 Ruby 代码写进方法。

| English | 中文读法 |
| --- | --- |
| imperative | 命令式，逐步改变状态 |
| declarative | 声明式，描述所求 |
| functional | 函数式，用求值组合结果 |
| Object-Oriented Programming (OOP) | 面向对象，组织状态和行为 |
| data abstraction | 抽象出必要信息 |
| encapsulation | 封装并控制访问 |
| polymorphism | 多态，同消息不同行为 |
| modularity | 模块化拆分职责 |
| duck typing | 根据能响应的行为使用对象 |
| Gem | 可安装的 Ruby 软件包 |
| Nokogiri | 解析 HTML / XML 的库 |
| breadth-first search | 广度优先搜索，逐层扩展 |

**过关**　不看中文说出四段英文，每段一句定义加一个例子。随后写出两个 Gem 的输入和返回。　[练这章 15 题](#m7)

<a id="s8"></a>
### 第 8 站　Rails 请求如何走完一圈 · MVC · ActiveRecord · REST

**能提分　/　第 4 天**　L9 pp.32–49 · L10 pp.5–12, 40–80, 84–110, 115–125 · L11 pp.4–21, 42–102 · L12 pp.7–61 · P9–10

看到 Model-View-Controller、three reasons 或 database associations。16 CE3 Q1 为 20 分。先会写 MVC，再补迁移与脚手架。

浏览器发请求 → 路由选动作 → 控制器调模型 → 视图生成响应

**借书请求串起来**　读者打开 /books，routes.rb 根据 HTTP 动词和路径选择 BooksController#index。控制器像前台，读 params，向 Book 模型要书单，用 @books 传给页面。View 把结果渲染成 HTML，浏览器收到响应。查书规则属于模型，排版属于视图，协调先后属于控制器。

**为什么值得拆**　同一份书单能用于网页和另一个视图。改样式无需改借阅规则。规则可以独立测试，前端和后端也方便分工。考场写三条不同理由，各落地一个修改情景。

**一对多先画外键**　User has_many :books，Book belongs_to :user，books 表放 user_id。User.find(id) 找一条，user.books 找关联集合。new 只造对象，save 尝试保存，create 组合两步。访问表单和提交表单分开处理，避免 L10 p.119 那样打开页面就插空行。

**区分结构和内容**　migration 像装修图纸，db:migrate 应用尚未运行的版本。改旧文件再执行一般不会自动重跑，追加新迁移。db:rollback 回退最近一次迁移，schema.rb 记录结构，db:seed 从 seeds.rb 填记录。课件用 rake 命令。console 可交互看模型。

**模板和资源**　&lt;% ... %> 执行，&lt;%= ... %> 还会输出。layout 提供外壳，yield 放页面内容，helper 复用 link_to 等展示逻辑。REST 常把 GET 用于读取、POST 创建、PATCH 更新、DELETE 删除。scaffold 生成基本 CRUD 骨架。YAML 可存 database.yml 和 fixtures。部署只需认出把应用交给服务器运行的目的。

#### 易混概念对照

| 出现的位置 | 负责什么 | 常见误判 |
| --- | --- | --- |
| config/routes.rb | 把请求送给对应动作 | 这里不保存业务记录 |
| app/controllers | 接收参数并协调处理 | 不要把整张页面写进动作 |
| app/models | 业务规则与持久化 | 不用在这里拼页面 |
| app/views | 展示数据 | 读取列表不应触发创建 |
| db/migrate 与 db/seeds.rb | 更新结构与填入初始数据 | 旧迁移一般不会自动重跑 |

#### E8 · 例题，先遮住下一段推一遍

```ruby
class BooksController < ApplicationController
  def index
    @books = Book.all
  end
end
# index.html.erb
# <% @books.each do |book| %>
#   <%= book.title %>
# <% end %>
```

**逐步拆解**　这是 Rails 环境片段。GET /books 进入 index，Book.all 提供集合，模板循环，只有带等号的标签把标题写出来。

**易丢分**　把 controller 写成数据库、把 view 写成查询层、把 seed 写成建表都会混淆职责。

| English | 中文读法 |
| --- | --- |
| Model | 表达业务数据与规则 |
| View | 将数据呈现给用户 |
| Controller | 接收请求并协调处理 |
| route / action | 请求映射 / 控制器动作 |
| ERb | 在模板内嵌 Ruby |
| ActiveRecord | 对象与数据库表之间的映射层 |
| association | 模型间关联 |
| migration | 有版本的结构变更 |
| seed | 填入初始数据 |
| helper | 可复用的显示逻辑 |
| scaffolding | 生成常用资源代码框架 |
| REST | Representational State Transfer，围绕资源组织交互 |
| YAML | 课件用于配置和数据表示的文本格式 |

**过关**　画一张借阅请求图，口述 route、action、model、view，再写三条可独立得分的理由。　[练这章 15 题](#m8)

<a id="mcq"></a>
## 四、英文单选练习 · 先答题

全部为配套仿题，每题选一项。各题独立，Ruby 3.1。记录题号和选择，做完一组再翻到答案区。

<a id="m1"></a>
### M1　读懂一行 Ruby

**M1.01**　What does the following evaluate to in Ruby 3.1?

```ruby
34.00.class
```

A. `Numeric`  
B. `String`  
C. `Integer`  
D. `Float`

**M1.02**　What does the following evaluate to in Ruby 3.1?

```ruby
"5" + "6"
```

A. `TypeError`  
B. `56`  
C. `11`  
D. `"56"`

**M1.03**　What does the following evaluate to in Ruby 3.1?

```ruby
7 / 2
```

A. `4`  
B. `3.0`  
C. `3`  
D. `3.5`

**M1.04**　What does the following evaluate to in Ruby 3.1?

```ruby
" 21\n".chomp
```

A. `"21"`  
B. `" 2"`  
C. `" 21"`  
D. `21`

**M1.05**　What does the following evaluate to in Ruby 3.1?

```ruby
print "hi"
```

A. `"hi"`  
B. `true`  
C. `nil`  
D. `"hi\n"`

**M1.06**　What does the following evaluate to in Ruby 3.1?

```ruby
p :ruby
```

A. `":ruby"`  
B. `nil`  
C. `"ruby"`  
D. `:ruby`

**M1.07**　What does the following evaluate to in Ruby 3.1?

```ruby
Math::PI.class
```

A. `NameError`  
B. `Integer`  
C. `Math`  
D. `Float`

**M1.08**　What does the following evaluate to in Ruby 3.1?

```ruby
PI
```

A. `nil`  
B. `SyntaxError`  
C. `3.14159`  
D. `NameError`

**M1.09**　What does the following evaluate to in Ruby 3.1?

```ruby
"hi".include("h")
```

A. `true`  
B. `false`  
C. `SyntaxError`  
D. `NoMethodError`

**M1.10**　What does the following evaluate to in Ruby 3.1?

```ruby
0 ? "yes" : "no"
```

A. `"yes"`  
B. `"no"`  
C. `0`  
D. `nil`

**M1.11**　What does the following evaluate to in Ruby 3.1?

```ruby
def price(x); x + 1; puts x; end; price(4)
```

A. `5`  
B. `"4"`  
C. `4`  
D. `nil`

**M1.12**　Which call loads a sibling file relative to top.rb?

A. `include "bottom1"`  
B. `require_relative "bottom1"`  
C. `require "bottom1"`  
D. `gem install bottom1`

**M1.13**　Which expression reads the first command-line argument?

A. `ARGV[1]`  
B. `ARGV[0]`  
C. `$0`  
D. `gets`

**M1.14**　Which command checks the Ruby interpreter version?

A. `ruby top.rb`  
B. `gem list`  
C. `irb`  
D. `ruby -v`

**M1.15**　Which input expression converts a line containing 27 to an Integer?

A. `gets.to_f`  
B. `gets.length`  
C. `gets.chomp.to_i`  
D. `gets.chomp`

[核对 M1 全部解析](#a1)

<a id="m2"></a>
### M2　数组、代码块与返回值

**M2.01**　What does the following evaluate to in Ruby 3.1?

```ruby
[1,2].each { |x| x + 5 }
```

A. `[6, 7]`  
B. `[1, 2]`  
C. `nil`  
D. `7`

**M2.02**　What does the following evaluate to in Ruby 3.1?

```ruby
[1,2].collect { |x| x.even? }
```

A. `true`  
B. `[false, true]`  
C. `[1, 2]`  
D. `[2]`

**M2.03**　What does the following evaluate to in Ruby 3.1?

```ruby
[0,1,2].select { |x| x }
```

A. `[0, 1, 2]`  
B. `[true, true, true]`  
C. `[1, 2]`  
D. `[]`

**M2.04**　What does the following evaluate to in Ruby 3.1?

```ruby
[:a,:b].each.class
```

A. `Array`  
B. `LocalJumpError`  
C. `Proc`  
D. `Enumerator`

**M2.05**　What does the following evaluate to in Ruby 3.1?

```ruby
[[1,2],[3,[4]]].length
```

A. `2`  
B. `4`  
C. `3`  
D. `1`

**M2.06**　What does the following evaluate to in Ruby 3.1?

```ruby
[1] << [2,3]
```

A. `[1, [2, 3]]`  
B. `[2, 3]`  
C. `[[1], [2, 3]]`  
D. `[1, 2, 3]`

**M2.07**　What does the following evaluate to in Ruby 3.1?

```ruby
[1].concat([2,[3]])
```

A. `[1, 2, 3]`  
B. `[1, [2, [3]]]`  
C. `[1]`  
D. `[1, 2, [3]]`

**M2.08**　What does the following evaluate to in Ruby 3.1?

```ruby
[2,3,4].inject(1) { |a,b| a * b }
```

A. `9`  
B. `24`  
C. `12`  
D. `[2, 6, 24]`

**M2.09**　What does the following evaluate to in Ruby 3.1?

```ruby
[].inject { |a,b| a + b }
```

A. `0`  
B. `nil`  
C. `ArgumentError`  
D. `[]`

**M2.10**　What does the following evaluate to in Ruby 3.1?

```ruby
def twice(x); yield(yield(x)); end; twice(3) { |n| n + 2 }
```

A. `7`  
B. `6`  
C. `5`  
D. `12`

**M2.11**　What does the following evaluate to in Ruby 3.1?

```ruby
def run; yield 1; end; run
```

A. `LocalJumpError`  
B. `NoMethodError`  
C. `nil`  
D. `1`

**M2.12**　What does the following evaluate to in Ruby 3.1?

```ruby
def count(*items); items.length; end; count([1,2],3)
```

A. `ArgumentError`  
B. `1`  
C. `3`  
D. `2`

**M2.13**　What does the following evaluate to in Ruby 3.1?

```ruby
x = 4; f = ->(n) { n + x }; x = 5; f.call(1)
```

A. `NameError`  
B. `6`  
C. `5`  
D. `1`

**M2.14**　What does the following evaluate to in Ruby 3.1?

```ruby
[1,2].map { |x| puts x }
```

A. `[nil, nil]`  
B. `nil`  
C. `[1, 2]`  
D. `[]`

**M2.15**　Which construct captures a supplied block as a Proc parameter?

A. `def work(&b)`  
B. `def work(*b)`  
C. `def work(**b)`  
D. `def work(b)`

[核对 M2 全部解析](#a2)

<a id="m3"></a>
### M3　从题干写出类

**M3.01**　What does the following evaluate to in Ruby 3.1?

```ruby
class Box; def initialize; @n = 8; end; end; Box.new.class
```

A. `Box`  
B. `Integer`  
C. `NilClass`  
D. `Class`

**M3.02**　What does the following evaluate to in Ruby 3.1?

```ruby
class Bag; attr_reader :n; end; Bag.new.n
```

A. `NoMethodError`  
B. `NameError`  
C. `nil`  
D. `0`

**M3.03**　What does the following evaluate to in Ruby 3.1?

```ruby
class Bag; attr_reader :n; end; Bag.new.n = 4
```

A. `SyntaxError`  
B. `4`  
C. `nil`  
D. `NoMethodError`

**M3.04**　What does the following evaluate to in Ruby 3.1?

```ruby
class Cup; def self.kind; :cup; end; end; Cup.kind
```

A. `:cup`  
B. `Cup`  
C. `"cup"`  
D. `NoMethodError`

**M3.05**　What does the following evaluate to in Ruby 3.1?

```ruby
class Cup; def size; 2; end; end; Cup.size
```

A. `2`  
B. `nil`  
C. `NoMethodError`  
D. `SyntaxError`

**M3.06**　What does the following evaluate to in Ruby 3.1?

```ruby
class Card; attr_accessor :n; end; a=Card.new; b=Card.new; a.n=3; b.n
```

A. `3`  
B. `NoMethodError`  
C. `nil`  
D. `0`

**M3.07**　What does the following evaluate to in Ruby 3.1?

```ruby
case :b; when :b then 1; when :b then 2; else 3; end
```

A. `3`  
B. `[1, 2]`  
C. `1`  
D. `2`

**M3.08**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; def ready?; "ok"; end; end; A.new.ready?
```

A. `SyntaxError`  
B. `true`  
C. `false`  
D. `"ok"`

**M3.09**　Which line stores the argument name for later instance calls?

A. `@name = name`  
B. `name == @name`  
C. `@@name = name`  
D. `name = name`

**M3.10**　Which declaration generates both title and title=?

A. `attr_reader :title`  
B. `attr_writer :title`  
C. `def title; end`  
D. `attr_accessor :title`

**M3.11**　Which body satisfies the usual to_s contract for a book with a String title?

A. `[@title]`  
B. `puts @title`  
C. `"Book #{@title}"`  
D. `@title.length`

**M3.12**　Which expression creates five distinct Book instances with a no-argument constructor?

A. `[Book.new] * 5`  
B. `Array.new(5, Book.new)`  
C. `Array.new(5) { Book.new }`  
D. `Book.new(5)`

**M3.13**　Which keyword starts a negative conditional?

A. `unless`  
B. `until`  
C. `elsif`  
D. `when`

**M3.14**　Which design handles a member who has both parents and children?

A. `Make child? the inverse of parent?`  
B. `Test both relationships independently`  
C. `Use age alone`  
D. `Use marriage alone`

**M3.15**　Which action should happen before updating a loan?

A. `Print the old title only`  
B. `Check availability`  
C. `Create a new library`  
D. `Delete the book`

[核对 M3 全部解析](#a3)

<a id="m4"></a>
### M4　继承、混入与访问权限

**M4.01**　What does the following evaluate to in Ruby 3.1?

```ruby
module M; def f; :m; end; end; class A; include M; end; A.new.f
```

A. `:m`  
B. `:a`  
C. `nil`  
D. `NoMethodError`

**M4.02**　What does the following evaluate to in Ruby 3.1?

```ruby
module M; def f; :m; end; end; class A; extend M; end; A.f
```

A. `:m`  
B. `A`  
C. `NoMethodError`  
D. `M`

**M4.03**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; end; class B < A; end; B.new.instance_of?(A)
```

A. `nil`  
B. `false`  
C. `true`  
D. `TypeError`

**M4.04**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; end; class B < A; end; B.new.is_a?(A)
```

A. `NoMethodError`  
B. `false`  
C. `A`  
D. `true`

**M4.05**　What does the following evaluate to in Ruby 3.1?

```ruby
module M; end; class A < M; end
```

A. `TypeError`  
B. `A`  
C. `nil`  
D. `SyntaxError`

**M4.06**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; def x; 1; end; end; class B < A; def x; super + 2; end; end; B.new.x
```

A. `SystemStackError`  
B. `3`  
C. `2`  
D. `1`

**M4.07**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; private; def f; 1; end; end; A.new.f
```

A. `NoMethodError`  
B. `1`  
C. `nil`  
D. `SyntaxError`

**M4.08**　What does the following evaluate to in Ruby 3.1?

```ruby
class A; def test; self.f; end; private; def f; 7; end; end; A.new.test
```

A. `nil`  
B. `true`  
C. `7`  
D. `NoMethodError`

**M4.09**　Which ancestor is checked first for a normal instance call with no singleton method or prepend?

A. `The oldest included module`  
B. `Its superclass`  
C. `Kernel`  
D. `The receiver's class`

**M4.10**　A class includes X and then Y separately. Both define f. Which wins if the class has no f?

A. `X`  
B. `Neither module`  
C. `Y`  
D. `Both methods`

**M4.11**　Which call forwards no positional arguments to the next implementation?

A. `super(nil)`  
B. `super`  
C. `super()`  
D. `self.super`

**M4.12**　Which visibility permits a comparison method to call a peer's internal score while rejecting ordinary outside calls?

A. `local`  
B. `private`  
C. `protected`  
D. `public`

**M4.13**　Which hook normally handles an unresolved method call?

A. `const_missing`  
B. `method_missing`  
C. `initialize`  
D. `to_s`

**M4.14**　Where does lookup for Album.build start?

A. `Album's singleton class`  
B. `An Album instance`  
C. `The first included instance module`  
D. `The last album created`

**M4.15**　What is inherited when a subclass reuses its parent's reader?

A. `A second direct superclass`  
B. `A global variable`  
C. `A copy of every parent object's fields`  
D. `Behaviour that reads the current receiver`

[核对 M4 全部解析](#a4)

<a id="m5"></a>
### M5　字符串、符号与正则

**M5.01**　What does the following evaluate to in Ruby 3.1?

```ruby
:alpha.to_s.class
```

A. `String`  
B. `Class`  
C. `Symbol`  
D. `Array`

**M5.02**　What does the following evaluate to in Ruby 3.1?

```ruby
"phi".sub(/i\z/, "is").to_sym
```

A. `:phiis`  
B. `:phs`  
C. `:phis`  
D. `"phis"`

**M5.03**　What does the following evaluate to in Ruby 3.1?

```ruby
"banana".sub(/a/, "X")
```

A. `"banana"`  
B. `"bXnana"`  
C. `"bananX"`  
D. `"bXnXnX"`

**M5.04**　What does the following evaluate to in Ruby 3.1?

```ruby
"banana".gsub(/a\z/, "X")
```

A. `"bXnana"`  
B. `"bananX"`  
C. `"bXnXnX"`  
D. `nil`

**M5.05**　What does the following evaluate to in Ruby 3.1?

```ruby
"abc".sub!(/z/, "x")
```

A. `"abc"`  
B. `false`  
C. `nil`  
D. `"abx"`

**M5.06**　What does the following evaluate to in Ruby 3.1?

```ruby
"Apple" =~ /\A[aeiou]/i
```

A. `true`  
B. `1`  
C. `nil`  
D. `0`

**M5.07**　What does the following evaluate to in Ruby 3.1?

```ruby
"a  b c".split
```

A. `"abc"`  
B. `["a  b c"]`  
C. `["a", "b", "c"]`  
D. `["a", "", "b", "c"]`

**M5.08**　What does the following evaluate to in Ruby 3.1?

```ruby
[:a,:b].join("-")
```

A. `"ab-"`  
B. `"a-b"`  
C. `":a-:b"`  
D. `["a", "b"]`

**M5.09**　What does the following evaluate to in Ruby 3.1?

```ruby
[3,1,3,2,1].uniq
```

A. `[1, 2, 3]`  
B. `[2]`  
C. `[3, 1]`  
D. `[3, 1, 2]`

**M5.10**　What does the following evaluate to in Ruby 3.1?

```ruby
"a b" <=> "ab"
```

A. `1`  
B. `-1`  
C. `0`  
D. `false`

**M5.11**　What does the following evaluate to in Ruby 3.1?

```ruby
1.eql?(1.0)
```

A. `0`  
B. `false`  
C. `TypeError`  
D. `true`

**M5.12**　What does the following evaluate to in Ruby 3.1?

```ruby
"tea".dup.equal?("tea")
```

A. `nil`  
B. `false`  
C. `"tea"`  
D. `true`

**M5.13**　What does the following evaluate to in Ruby 3.1?

```ruby
"Ruby".downcase[1]
```

A. `"U"`  
B. `"r"`  
C. `117`  
D. `"u"`

**M5.14**　What does the following evaluate to in Ruby 3.1?

```ruby
Regexp.new("cat").class
```

A. `String`  
B. `MatchData`  
C. `Array`  
D. `Regexp`

**M5.15**　Which operator should a Song implement for Comparable ordering?

A. `<=>`  
B. `<<`  
C. `=~`  
D. `=>`

[核对 M5 全部解析](#a5)

<a id="m6"></a>
### M6　表格、哈希与递推

**M6.01**　What does the following evaluate to in Ruby 3.1?

```ruby
{age: 21}["age"]
```

A. `21`  
B. `KeyError`  
C. `"21"`  
D. `nil`

**M6.02**　What does the following evaluate to in Ruby 3.1?

```ruby
h = Hash.new(0); h[:x] += 1; h[:x]
```

A. `KeyError`  
B. `0`  
C. `1`  
D. `nil`

**M6.03**　What does the following evaluate to in Ruby 3.1?

```ruby
h = {}; h.fetch(:id)
```

A. `nil`  
B. `:id`  
C. `KeyError`  
D. `0`

**M6.04**　What does the following evaluate to in Ruby 3.1?

```ruby
h=Hash.new([]); h[:a] << 1; h[:b]
```

A. `1`  
B. `[1]`  
C. `[]`  
D. `nil`

**M6.05**　What does the following evaluate to in Ruby 3.1?

```ruby
["19","22"].map(&:to_i).sum / 2
```

A. `21`  
B. `20`  
C. `"1922"`  
D. `20.5`

**M6.06**　What does the following evaluate to in Ruby 3.1?

```ruby
[0,1].tap { |a| 3.times { a << (a[-1] + a[-2]) } }
```

A. `[1, 2, 3]`  
B. `[0, 1, 1, 2, 3]`  
C. `[0, 1, 1]`  
D. `[0, 1, 2, 3, 5]`

**M6.07**　Which CSV option uses the first row as field names?

A. `skip_blanks: true`  
B. `headers: false`  
C. `headers: true`  
D. `col_sep: ";"`

**M6.08**　Which conversion keeps the fractional part of a decimal height string?

A. `to_i`  
B. `length`  
C. `to_f`  
D. `to_sym`

**M6.09**　Which denominator works for an arbitrary number of valid student rows?

A. `Always four`  
B. `The number of data rows`  
C. `The number of columns`  
D. `The number of lines including the header`

**M6.10**　What is the base case for fib2(a, remaining) when a already contains the seeds?

A. `Stop only when a is empty`  
B. `Return a when remaining is zero`  
C. `Call fib2 with the same remaining count`  
D. `Return zero instead of a`

**M6.11**　Which update advances a Fibonacci array by one term?

A. `a[-1] = a[-2] + a[-1]`  
B. `a << [a[-2],a[-1]]`  
C. `a << a.length`  
D. `a << (a[-2] + a[-1])`

**M6.12**　Which structure supports owner lookup by a non-contiguous song ID?

A. `A Hash keyed by song ID`  
B. `An unlabelled total`  
C. `A single last owner`  
D. `A sorted list of durations alone`

**M6.13**　How should a Reader handle a missing song ID in the ownership data?

A. `Validate the reference and report the mismatch`  
B. `Sort the names only`  
C. `Treat a missing ID as a valid object`  
D. `Use the first song`

**M6.14**　Which clause normally runs for cleanup even when an exception propagates?

A. `else`  
B. `raise`  
C. `ensure`  
D. `rescue KeyError`

**M6.15**　Which operation starts one Album per distinct album title in the simplified model?

A. `Group songs by album title`  
B. `Make one album per track`  
C. `Group songs by duration`  
D. `Keep only the first song globally`

[核对 M6 全部解析](#a6)

<a id="m7"></a>
### M7　用英文讲清 OOP 与 Gems

**M7.01**　Which paradigm describes computation through explicit state-changing steps?

A. `Declarative`  
B. `Imperative`  
C. `Duck typing`  
D. `Purely functional`

**M7.02**　Which style specifies the desired relation without prescribing control flow?

A. `Imperative`  
B. `Inheritance`  
C. `Declarative`  
D. `Encapsulation`

**M7.03**　Which feature best illustrates functional programming in Ruby?

A. `Composing transformations without mutation`  
B. `Reassigning global state repeatedly`  
C. `Declaring a private writer`  
D. `Adding a database column`

**M7.04**　Which design illustrates data abstraction?

A. `Logging every internal detail`  
B. `Installing a package`  
C. `Representing only the book details needed for lending`  
D. `Sorting all book names`

**M7.05**　Which choice protects an invariant through encapsulation?

A. `Expose every variable for unrestricted writing`  
B. `Rename a file`  
C. `Require loans to pass through a checked borrow method`  
D. `Print all variables`

**M7.06**　Different objects answer play in different ways. Which property is illustrated?

A. `Identity`  
B. `Polymorphism`  
C. `Routing`  
D. `CSV parsing`

**M7.07**　What is the main test in duck typing?

A. `Whether the required behaviour is available`  
B. `Exact class equality`  
C. `Having the same object_id`  
D. `Sharing a direct superclass`

**M7.08**　Which change improves modularity in the iTunes program?

A. `Copy one parser into every class`  
B. `Store everything in one global variable`  
C. `Separate CSV reading from playback`  
D. `Merge all methods into one long method`

**M7.09**　Which expression checks a public capability by name?

A. `obj.respond_to?(:play)`  
B. `obj.instance_of?(Song)`  
C. `obj.equal?(:play)`  
D. `obj.to_s`

**M7.10**　What does a Gem package normally provide?

A. `A single database row`  
B. `Only a class name`  
C. `A running web request`  
D. `Versioned reusable Ruby software`

**M7.11**　Which file normally declares an application's Ruby gem dependencies?

A. `seeds.rb`  
B. `Gemfile`  
C. `routes.rb`  
D. `schema.rb`

**M7.12**　Which Nokogiri operation selects all matching anchor elements in a parsed page?

A. `doc.css("a")`  
B. `doc.class`  
C. `doc.at_css("a")`  
D. `doc.text`

**M7.13**　Why expand the Six Degrees search breadth first?

A. `To find a shallowest connection in an unweighted graph`  
B. `To follow one branch to exhaustion`  
C. `To guarantee perfect HTML extraction`  
D. `To sort actors alphabetically`

**M7.14**　Which level denotes a direct co-star in Lecture 8?

A. `L2`  
B. `No level`  
C. `L1`  
D. `L0`

**M7.15**　What is the role of a visited set?

A. `Store only the final answer`  
B. `Parse HTML tags`  
C. `Assign alphabetical ranks`  
D. `Avoid expanding the same actor repeatedly`

[核对 M7 全部解析](#a7)

<a id="m8"></a>
### M8　Rails 请求如何走完一圈

**M8.01**　Which MVC component represents domain data and rules?

A. `Controller`  
B. `Model`  
C. `Layout`  
D. `View`

**M8.02**　Which component normally renders a book list as HTML?

A. `View`  
B. `Router`  
C. `Migration`  
D. `Model`

**M8.03**　What should a controller action normally coordinate?

A. `Install Ruby`  
B. `Handle input and request model data for a response`  
C. `Define all table migrations`  
D. `Style every page`

**M8.04**　Which file maps request paths and verbs to controller actions?

A. `db/schema.rb`  
B. `config/routes.rb`  
C. `db/seeds.rb`  
D. `Gemfile`

**M8.05**　Which ERb tag outputs the book title?

A. `book.title`  
B. `<% book.title %>`  
C. `<%# book.title %>`  
D. `<%= book.title %>`

**M8.06**　Which association belongs on User if one user can borrow many books?

A. `has_one :book`  
B. `belongs_to :book`  
C. `include Book`  
D. `has_many :books`

**M8.07**　In the simple User–Book association, where is user_id stored?

A. `In the page layout`  
B. `In each borrowed book row`  
C. `In the routes file`  
D. `Only in the users table as a list of book names`

**M8.08**　Which operation builds a record without saving it immediately?

A. `Book.find(id)`  
B. `book.save`  
C. `Book.create`  
D. `Book.new`

**M8.09**　What does db:migrate normally run?

A. `Pending migrations`  
B. `The seed file only`  
C. `Only the view templates`  
D. `Every migration again`

**M8.10**　How should a shared, already applied schema be extended with a column?

A. `Create and run a new migration`  
B. `Change only a view`  
C. `Edit the old migration and expect an automatic rerun`  
D. `Add an entry to routes.rb`

**M8.11**　Which task loads initial records from seeds.rb?

A. `db:migrate`  
B. `routes`  
C. `db:rollback`  
D. `db:seed`

**M8.12**　Which helper normally builds a clickable link?

A. `require_relative`  
B. `create_table`  
C. `link_to`  
D. `belongs_to`

**M8.13**　Which HTTP verb normally requests a list without creating a row?

A. `GET`  
B. `DELETE`  
C. `PATCH`  
D. `POST`

**M8.14**　What does Rails scaffolding provide?

A. `A replacement for the database`  
B. `A guarantee of correct business rules`  
C. `A Ruby interpreter`  
D. `A starting implementation for resource operations`

**M8.15**　Which format is used in the lecture's database.yml example?

A. `YAML`  
B. `CSV`  
C. `HTML`  
D. `ERb only`

[核对 M8 全部解析](#a8)

<a id="calc"></a>
## 五、手算练习 · 与网页默认输入一致

全部为练习题。按行填中间状态，最后写返回值或输出。对应曾考过的编程或求值任务，未见独立计算题分区。

### T1　IRB 求值

选择原题组，或逐行输入双引号字符串、整数、小数、PI、+、简单数组、print 字符串、p 符号、字符串.chomp。仅模拟这些形式及收录的原题，非任意 Ruby 解释器。

```text
"Ruby"
12.0
print "hello"
PI
```

### T2　姓名与年龄

首行姓名、第二行年龄（0–130 整数）。不计换行，首字母按英语元音，年龄 40 单列。课堂题没有给具体输入，载入时使用示范值。

```text
Eve
40
```

### T3　逐项加常数

首行输入 JSON 整数数组，第二行是整数增量。用 each 将新值追加到 out。

```text
[1,-2,7]
3
```

### T4　数组与字符串

原题可逐行保留或删减。手动变式支持 JSON 数组后加 .length、.uniq、.inject{|a,b| a << b}（首项须为数组）、.collect{|item|item[1].to_i.to_f}（第二位是数字）、.concat(数组) 或 << 数组。

```text
[[1],2,[3]].inject{|a,b| a << b}
```

### T5　符号与后缀

用逗号分隔简单英文符号，可带冒号。小写 a 加 e，i 加 s，其他不变，长度按原词。

```text
papa, ski, toy
```

### T6　CSV 逐行统计

表头含 name、age、height。每行一人，允许双引号和引号内逗号。年龄 0–130 整数，身高按十进制数相加，最多 4 位小数，不换算单位。平均最多显示 10 位小数并列出算式，空表平均记 nil。

```text
name,age,height
Ada,19,5.2
Bo,22,6.1
```

### T7　Fibonacci 递推

首行填两个逗号分隔的非负整数，第二行填追加次数 0–50。种子不算在追加次数里。表中最后一列也是递归传给下一层的次数。

```text
0,1
4
```

<a id="past"></a>
## 六、往届题 · 按年份和原题号

CE 为课堂原卷。另列的题型示例只有展示的题目，不补造缺失题号。英文由 PDF 转写，合并断行与空白，求值题逐项独立。

### 2015–16 · 题型示例　RubyWeek12n.2015.pdf

#### Q1（页内 3） · 示例未单列分值　[查看解析](#p0-0)

```text
What do the following evaluate to in Ruby?
a. "hello there big boy"
b. 56
c. 34.00
d. 0.222222354454365
e. ["a", "b", "c"]
f. +
g. PI
```

#### 编程（无题号） · 示例未单列分值　[查看解析](#p0-1)

Define a class for FamilyMember that has at least 5 properties (e.g., name, sex, status, age) and then create 5 instances of that class, each of which should be assigned to the following variables: fm1, fm2, fm3, fm4, fm5. Define two methods – parent? and child? that will test whether an instance of this class is a parent or a child and what type of parent or child (father, mother, son daughter, dog). The method should make use of two or more properties in doing this test. Define an array of these family members and search through it using each, to print out their names, and status. Define an array of these family members and search through it using do, to print out their names, and status.

#### 概念 1 · 示例未单列分值　[查看解析](#p0-2)

Write a short paragraph on any four of the key properties that are asserted to be characteristic of the Object-Oriented Programming paradigm, using appropriate examples.

#### 概念 2 · 示例未单列分值　[查看解析](#p0-3)

What are Ruby Gems? Write an essay on the functionality of two Gems with which you are familiar, illustrating your answer with examples.

### 2016–17 · CE1　x41100.CE1.16 copy.pdf

#### Q1 · 30 分　[查看解析](#p1-0)

Create a suite of methods that are distributed over, at least, three different files. The top-level file – top.rb – should call methods in the two other files: bottom1.rb and bottom2.rb. The combined program should prompt a user for their name and their age, when the file is run and produce several outputs.

The top.rb file should contain, at least, three methods. The other two files shoiuld contain, at least, two methods.

The suite of methods should perform a number of operations on the user inputted name (treated as a string) and age (treated as a number). These methods should count the number of characters in the string and also check to see if its first character is a vowel; it should produce an output reporting this information.

Other methods should check to see if the age is greater than (but not equal to) 40; if the age is greater than 40 is should produce the string “This guy is ancient !”, if the age is less than 40 it should output the string “This guy is only a child…”.

Finally, some other methods should multiply the value for the number of characters in the name string by the age given and produce the answer as an output.

#### Q2 · 10 分　[查看解析](#p1-1)

Write a method that uses each, to iterate through an array of numbers (of any arbitrary length) adding 20 to each one, returning the results of these operations. So:

add_20_to_it([3, 4, 5, 6]) => [23, 24, 25, 26]

#### Q3 · 10 分　[查看解析](#p1-2)

Write an explanatory paragraph about the four main programming paradigms. Which one or ones does Ruby belong to?

#### Q4 · 10 分　[查看解析](#p1-3)

Define a method that uses yield. Illustrate what this method does with different inputs. [nb. Do not duplicate methods from the lecture notes]

#### Q5 · 10 分　[查看解析](#p1-4)

What is a block? Illustrate your answer by defining a method using a block. Why are blocks useful?

#### Q6 · 20 分　[查看解析](#p1-5)

Define two classes, each of which should contain three methods (apart from the initialize method) for Car and University, with each object having, at least, 5 attributes. One of the defined methods should be a print method called to_s. The other two methods should not be trivial ones, they should do something substantial with the object’s attributes.

#### Q7 · 10 分　[查看解析](#p1-6)

```text
What do the following evaluate to in Ruby (assume you are using irb)?
i. print "mr hamster"
ii. a = "flop"; p a.to_sym
iii. ["1","2", 3].instance_of?(String)
iv. ["a","b,"c"].instance_of(Array)
v. class NoClass end; p NoClass.new
vi. [1,2,3].each
vii. baDDarT.downcase
viii. [[2,3],[[[3]],[4,5]]].length
ix. Float.new
x. "fooblinggg".chomp
```

### 2016–17 · CE2　x41100.CE2.16 copy.pdf

#### Q1 · 30 分　[查看解析](#p2-0)

Define a class called TeamGame (with three attributes) and a subclass of it called RugbyGame (with five attributes, one of which is name). Also, define a module called Labeller with a method called label, that adds the string " is a sort of game" to the value of the name attribute of any game object on which it is invoked.

Create three methods for both of the classes, such that the RugbyGame sub-class inherits, at least, one method from its superclass, TeamGame.

Create a mixin that uses the Labeller module in both of these classes so that any object instance of RugbyGame will have its name-attribute value modified when invoked with the label method. What is a mixin and why does Ruby use them?

#### Q2 · 30 分　[查看解析](#p2-1)

In Ruby methods can be public, private or protected. Explain the exact meaning of these terms in Ruby. Illustrate your answer with an example of each; that is, define a sample method within a class and show what happens when it is called in different ways.

#### Q3 · 10 分　[查看解析](#p2-2)

Describe what Ruby does during method lookup, when an object calls a method (be it an instance or class method), how it searches for the method’s definition and the conditions under which it eventually returns a method_missing error.

#### Q4 · 30 分　[查看解析](#p2-3)

Write an iterative method (using each, collect or select) – called pluralise – that will take an array of symbols (of any arbitrary length), such as:

[:alpha, :beta, :kappa, :phi]

that will add “e” to the symbol if it ends in an “a” and “s” to the end of the symbol if it ends in an “I”. So, for the above array, the method should return the modified array:

[:alphae, :betae, :kappae, :phis]

Now, define a method – called pluralise_sub – that does the same thing using sub or gsub.

Now define a method – called number_off – that will return the array as an array showing the number of characters in each symbol-element of the array; for example, when dealing with the above original array it should return:

[5, 4, 5, 3]

### 2016–17 · CE3　x41100.CE3.16 copy.pdf

#### Q1 · 20 分　[查看解析](#p3-0)

Ruby on Rails makes use of the Model-View-Controller architecture pattern to organize the development of web-based applications. What are models, views and controllers? Write a short explanatory paragraph on each. Give three reasons why it might be a good idea to divide up web- based applications in this way.

#### Q2 · 20 分　[查看解析](#p3-1)

Write a short explanatory paragraph on any four of the following, using appropriate examples: polymorphism, data abstraction, duck typing, modularity, inheritance in OOP.

#### Q3 · 30 分　[查看解析](#p3-2)

Consider a function that takes the following array: [0, 1] and generates the next 10 Fibonacci numbers in the sequence to output the following: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89] Now define two methods that each generate this sequence: (i) one called fib1 that uses iteration and (ii) one called fib2 that uses recursion.

#### Q4 · 30 分　[查看解析](#p3-3)

Define a class with several methods that reads in the following

students.csv file:

"name","surname","age","height","footsize"

"jim","oshea",21,"6.2",45

"mary","twiggins",20,"5.2",32

"barry","unxtious",25,"5.9",40

"todd","arkingtonworth",19,"4.2",30

and then returns the following three outputs from it: (i) an array of the

first names of the people in the file, (ii) a value that is the mean age of

the people listed in the file, (iii) a value that is the sum of the heights of

the people. Note, the solution should be one that works for a .csv file

with any arbitrary number of entries in it.

### 2017–18 · CE1　41100.CE1.17 copy.pdf

#### Q1 · 35 分　[查看解析](#p4-0)

Write an iterative method (using each, collect or select) – called pluralise – that will take an array of symbols (of any arbitrary length), such as:

[:alpha, :beta, :kappa, :phi]

that will add “e” to the symbol if it ends in an “a” and “s” to the end of the symbol if it ends in an “i”. So, for the above array, the method should return the modified array:

[:alphae, :betae, :kappae, :phis]

Now, define a method – called pluralise_sub – that does the same thing using sub or gsub.

Now define a method – called number_off – that will return the array as an array showing the number of characters in each symbol-element of the array; for example, when dealing with the above original array it should return:

[5, 4, 5, 3]

#### Q2 · 35 分　[查看解析](#p4-1)

Create a suite of methods that are distributed over, at least, three different files. The top-level file – top.rb – should call methods in the two other files: bottom1.rb and bottom2.rb. The combined program should prompt a user for their name and their age, when the file is run and produce several outputs. The top.rb file should contain, at least, three methods. The other two files shoiuld contain, at least, two methods. The suite of methods should perform a number of operations on the user inputted name (treated as a string) and age (treated as a number). These methods should count the number of characters in the string and also check to see if its first character is a vowel; it should produce an output reporting this information. Other methods should check to see if the age is greater than (but not equal to) 40; if the age is greater than 40 is should produce the string “This guy is ancient !”, if the age is less than 40 it should output the string “This guy is only a child…”. Finally, some other methods should multiply the value for the number of characters in the name string by the age given and produce the answer as an output.

#### Q3 · 10 分　[查看解析](#p4-2)

Write an explanatory paragraph about the four main programming paradigms. Which paradigm or paradigms does Ruby belong to?

#### Q4 · 10 分　[查看解析](#p4-3)

Describe what Ruby does during method lookup, when an object calls a method (be it an instance or class method), how it searches for the method’s definition and the conditions under which it eventually returns a method_missing error.

#### Q5 · 10 分　[查看解析](#p4-4)

```text
What do the following evaluate to in Ruby (assume you are using irb)?
i. print "dobbo dobba"
ii. a = "flub"; p a.to_sym
iii. ["a","b", c].instance_of?(String)
iv. ["1","2,"3"].instance_of(Array)
v. class NoClass end; p NoClass.new
vi. [:foo, :bar, :beh].each
vii. saDDarT.downcase
viii. [[2,3],[[[3]],[4,5]]].length
ix. Float.new
x. "blabbooooo".chomp
```

### 2017–18 · CE2　41100.CE2.17 copy.pdf

#### Q1 · 35 分　[查看解析](#p5-0)

Define a class with several methods that reads in the following

students.csv file:

"name","surname","age","height","footsize"

"jim","oshea",21,"6.2",45

"mary","twiggins",20,"5.2",32

"barry","unxtious",25,"5.9",40

"todd","arkingtonworth",19,"4.2",30

and then returns the following three outputs from it: (i) an array of the

first names of the people in the file, (ii) a value that is the mean age of

the people listed in the file, (iii) a value that is the sum of the heights of

the people. Note, the solution should be one that works for a .csv file

with any arbitrary number of entries in it.

#### Q2 · 35 分　[查看解析](#p5-1)

In Ruby methods can be public, private or protected. Explain the exact meaning of these terms in Ruby. Illustrate your answer with an example of each; that is, define some sample methods within a class and show what happens when they are called in different ways.

#### Q3 · 10 分　[查看解析](#p5-2)

Consider a function that takes the following array: [0, 1] and generates the next 10 Fibonacci numbers in the sequence to output the following: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89] Now, define a method that generates this sequence using iteration or recursion, but not both.

#### Q4 · 10 分　[查看解析](#p5-3)

What is a block? Illustrate your answer by defining a method using a block. Why are blocks useful?

#### Q5 · 10 分　[查看解析](#p5-4)

```text
What do the following evaluate to in Ruby (assume you are using irb)?
i. [[1, 2], 3, 4, 5, [6]].inject{|a, b| a << b}
ii. ["a1","b2","c3"].collect{|item|item[1].to_i.to_f}
iii. [[2,3],[3],[4,5]].length
iv. [1,2,3,4,4,2,3,6,2,1,145,4,3,2].uniq
v. "fooington".concat("barrington")
vi. ["foowich"].concat(["barwith"])
vii. ["foowich"] << ["barwith"]
viii. "then I looked upon the plain".split
ix. "f a t a l" <=> "fatal"
x. Regexp.new("ggg")
```

### 2022 · 题型示例　2022.ExamQs.RUBY1.pdf

#### 求值 3 · 示例未单列分值　[查看解析](#p6-0)

```text
What do the following evaluate to in Ruby?
a. "hello there big boy"
b. 56
c. 34.00
d. 0.222222354454365
e. ["a", "b", "c"]
f. +
g. PI
```

#### 编程（无题号） · 示例未单列分值　[查看解析](#p6-1)

Define a class for FamilyMember that has at least 5 properties (e.g., name, sex, status, age) and then create 5 instances of that class, each of which should be assigned to the following variables: fm1, fm2, fm3, fm4, fm5. Define two methods – parent? and child? that will test whether an instance of this class is a parent or a child and what type of parent or child (father, mother, son daughter, dog). The method should make use of two or more properties in doing this test. Define an array of these family members and search through it using each, to print out their names, and status. Define an array of these family members and search through it using do, to print out their names, and status.

#### 概念 1 · 示例未单列分值　[查看解析](#p6-2)

Write a short paragraph on any four of the key properties that are asserted to be characteristic of the Object-Oriented Programming paradigm, using appropriate examples.

#### 概念 2 · 示例未单列分值　[查看解析](#p6-3)

What are Ruby Gems? Write an essay on the functionality of two Gems with which you are familiar, illustrating your answer with examples.

### 2024 · 题型示例　RubyExamQs.2024.pdf

#### 求值 3 · 示例未单列分值　[查看解析](#p7-0)

```text
What do the following evaluate to in Ruby?
a. "hello there big boy"
b. 56
c. 34.00
d. 0.222222354454365
e. ["a", "b", "c"]
f. +
g. PI
```

#### 编程（无题号） · 示例未单列分值　[查看解析](#p7-1)

Define a class for FamilyMember that has at least 5 properties (e.g., name, sex, status, age) and then create 5 instances of that class, each of which should be assigned to the following variables: fm1, fm2, fm3, fm4, fm5. Define two methods – parent? and child? that will test whether an instance of this class is a parent or a child and what type of parent or child (father, mother, son daughter, dog). The method should make use of two or more properties in doing this test. Define an array of these family members and search through it using each, to print out their names, and status. Define an array of these family members and search through it using do, to print out their names, and status.

#### 概念 1 · 示例未单列分值　[查看解析](#p7-2)

Write a short paragraph on any four of the key properties that are asserted to be characteristic of the Object-Oriented Programming paradigm, using appropriate examples.

#### 概念 2 · 示例未单列分值　[查看解析](#p7-3)

What are Ruby Gems? Write an essay on the functionality of two Gems with which you are familiar, illustrating your answer with examples.

<a id="key"></a>
## 七、选择题答案与逐项辨析

<a id="a1"></a>
### M1　读懂一行 Ruby

1.D　2.D　3.C　4.C　5.C　6.D　7.D　8.D　9.D　10.A　11.D　12.B　13.B　14.D　15.C

**M1.01　D**　小数的类是什么？

- A ×　这是上层类
- B ×　没有引号
- C ×　末尾为零也不改变字面量类型
- D ✓　小数点使它成为浮点数

**M1.02　D**　两段文字相加得到什么？

- A ×　两边都是字符串，类型相容
- B ×　拼接结果仍有引号
- C ×　要先转成整数
- D ✓　字符串加法按顺序拼接

**M1.03　C**　两个整数相除。

- A ×　没有四舍五入
- B ×　结果仍是整数
- C ✓　整数除法向下取整
- D ×　要让至少一边是浮点数

**M1.04　C**　清理行尾后保留什么？

- A ×　前导空格不会被删
- B ×　不会再剪掉数字
- C ✓　只去掉换行
- D ×　没调 to_i

**M1.05　C**　看返回值，别把屏幕内容当答案。

- A ×　这是传入的文本
- B ×　成功输出不返回布尔值
- C ✓　print 显示 hi 后返回 nil
- D ×　print 也不自动加换行

**M1.06　D**　p 的单参数返回值是什么？

- A ×　显示形式并未变成新字符串
- B ×　混淆了 puts
- C ×　没有 to_s
- D ✓　显示 inspect 后原样返回符号

**M1.07　D**　限定常量属于什么类型？

- A ×　已经写出限定名
- B ×　圆周率有小数
- C ×　这是命名空间
- D ✓　Math 中定义了浮点常量

**M1.08　D**　独立环境里直接求 PI。

- A ×　未知常量不会静默给空值
- B ×　名字合法，查找失败
- C ×　没有引用 Math 模块
- D ✓　没有定义顶层 PI

**M1.09　D**　缺少问号会怎样？

- A ×　这是改正方法名后的答案
- B ×　没有调用到判断方法
- C ×　语法合法，运行时找不到方法
- D ✓　String 提供 include?

**M1.10　A**　三元条件中的零选哪一边？

- A ✓　只有 false 和 nil 为假
- B ×　零在 Ruby 中为真
- C ×　表达式返回选中分支
- D ×　这里给了两个分支

**M1.11　D**　方法把什么交还给调用者？

- A ×　首句计算值被丢弃
- B ×　屏幕文本不是返回对象
- C ×　这是输出的值
- D ✓　末句 puts 打印 4 并返回 nil

**M1.12　B**　如何相对入口文件加载同目录代码？

- A ×　include 需要模块
- B ✓　从调用文件目录定位
- C ×　普通查找路径未必有该目录
- D ×　这是安装包的终端用法

**M1.13　B**　取第一个命令行参数。

- A ×　这是第二项
- B ✓　下标从零开始
- C ×　表示脚本名
- D ×　从输入流读取

**M1.14　D**　查看解释器版本。

- A ×　运行脚本
- B ×　列出安装包
- C ×　进入交互环境
- D ✓　显示当前解释器版本

**M1.15　C**　怎样把年龄行读成整数？

- A ×　产生浮点数
- B ×　得到行长
- C ✓　先清理再转整数
- D ×　仍是文字

[回到题组](#m1)

<a id="a2"></a>
### M2　数组、代码块与返回值

1.B　2.B　3.A　4.D　5.A　6.A　7.D　8.B　9.B　10.A　11.A　12.D　13.B　14.A　15.A

**M2.01　B**　逐个加五，整个表达式交回什么？

- A ×　这是 map 的效果
- B ✓　each 正常返回原数组
- C ×　块里也没有 puts
- D ×　末次块值不会替代数组

**M2.02　B**　收集偶数判断的结果。

- A ×　只看了最后一次
- B ✓　collect 收集每次判断值
- C ×　这是 each
- D ×　这是 select

**M2.03　A**　直接用元素作筛选条件。

- A ✓　零也为真
- B ×　select 留下原元素
- C ×　误删了零
- D ×　三次都通过

**M2.04　D**　不传块时是什么类？

- A ×　传普通块才返回原数组
- B ×　each 有无块处理
- C ×　没有把块捕获为对象
- D ✓　等待以后迭代

**M2.05　A**　最外面几个元素？

- A ✓　两个小数组各占一格
- B ×　这是展开后计数
- C ×　只展开了其中一层
- D ×　外层容器本身不算一格

**M2.06　A**　追加一个数组会怎样？

- A ✓　整个右边算一项
- B ×　返回接收数组
- C ×　原有 1 不会多包一层
- D ×　这是 concat

**M2.07　D**　连接时展开几层？

- A ×　没有递归 flatten
- B ×　这是 <<
- C ×　concat 会改接收者
- D ✓　取右数组直接元素

**M2.08　B**　从 1 开始累乘。

- A ×　这是元素求和
- B ✓　1×2×3×4
- C ×　漏了 2
- D ×　只返回最终累计值

**M2.09　B**　没有起点也没有元素。

- A ×　未给初值 0
- B ✓　没有可用的首项
- C ×　允许省略起点
- D ×　没有执行 map

**M2.10　A**　按嵌套顺序交给块两次。

- A ✓　先 3 加 2，再 5 加 2
- B ×　方法名不能代替实现
- C ×　少执行一轮
- D ×　把加二看成乘二

**M2.11　A**　不带块调用 yield。

- A ✓　没有可交给的块
- B ×　run 已定义
- C ×　没有自动的空块
- D ×　参数不能直接当返回

**M2.12　D**　星号收集到多少个位置参数？

- A ×　星号允许变长
- B ×　没有忽略整数
- C ×　没有拆开首参数
- D ✓　一个数组和一个整数

**M2.13　B**　闭包看到哪个外部值？

- A ×　闭包保留了绑定
- B ✓　调用时读取更新过的 x
- C ×　没有冻结定义时的 4
- D ×　外部变量参与运算

**M2.14　A**　逐个输出后 map 收到什么？

- A ✓　两次 puts 都交回 nil
- B ×　map 会包装成数组
- C ×　输出值不等于块值
- D ×　nil 也占位置

**M2.15　A**　如何把块接成能调用的对象？

- A ✓　&b 捕获块
- B ×　星号收位置参数
- C ×　双星号收关键字参数
- D ×　这是普通必填参数

[回到题组](#m2)

<a id="a3"></a>
### M3　从题干写出类

1.A　2.C　3.D　4.A　5.C　6.C　7.C　8.D　9.A　10.D　11.C　12.C　13.A　14.B　15.B

**M3.01　A**　构造器的赋值影响 new 的类型吗？

- A ✓　new 交回新对象
- B ×　8 是内部字段值
- C ×　没有返回空对象
- D ×　Box 本身才是类对象

**M3.02　C**　尚未写入实例变量时读取会怎样？

- A ×　reader 已生成
- B ×　未设的实例变量可读
- C ✓　读方法存在，字段未初始化
- D ×　不自动补整数

**M3.03　D**　只读属性能否从外面写入？

- A ×　语法合法
- B ×　需要 writer
- C ×　写方法缺失会报错
- D ✓　找不到 n=

**M3.04　A**　类方法调用给出什么？

- A ✓　self 在类体中指 Cup
- B ×　方法没有返回 self
- C ×　返回的是符号
- D ×　接收者正确

**M3.05　C**　用类调用实例方法。

- A ×　Cup.new.size 才会得到它
- B ×　缺失调用默认抛错
- C ✓　size 定义给实例
- D ×　方法定义合法

**M3.06　C**　两个对象的字段互相影响吗？

- A ×　实例变量并不共享
- B ×　读方法存在
- C ✓　只给 a 写过值
- D ×　没指定默认数字

**M3.07　C**　重复匹配会执行哪支？

- A ×　else 只在都不匹配时运行
- B ×　case 不收集各支结果
- C ✓　首个命中即结束
- D ×　不会继续寻找最后匹配

**M3.08　D**　问号会强制返回类型吗？

- A ×　问号可放在方法名末尾
- B ×　不会强制转布尔
- C ×　没有做判断
- D ✓　问号是命名约定

**M3.09　A**　如何让下一次调用还能读到传入的名字？

- A ✓　写入当前对象
- B ×　只是比较
- C ×　会在类层次共享
- D ×　只涉及局部变量

**M3.10　D**　哪个声明同时生成读写方法？

- A ×　只有读
- B ×　只有写
- C ×　仅定义空读方法
- D ✓　一次生成两个

**M3.11　C**　to_s 怎样交回书名文字？

- A ×　返回数组
- B ×　返回 nil
- C ✓　插值产生字符串
- D ×　返回整数

**M3.12　C**　如何创建五个不同实例？

- A ×　复制的是引用
- B ×　同一引用重复
- C ✓　块运行五次
- D ×　只调用一次且参数不符

**M3.13　A**　哪个关键字表示条件不成立才执行？

- A ✓　逻辑上相当于 if !条件
- B ×　这是循环
- C ×　增加另一个判断
- D ×　属于 case 分支

**M3.14　B**　一个人可以既是子女又是父母，如何建模？

- A ×　会强制两种角色互斥
- B ✓　两个记录可同时非空
- C ×　年龄不能证明关系
- D ×　婚姻不能证明有子女

**M3.15　B**　修改借阅状态前先做什么？

- A ×　展示信息不会检查状态
- B ✓　避免重复借出
- C ×　改变了操作对象
- D ×　会损失馆藏信息

[回到题组](#m3)

<a id="a4"></a>
### M4　继承、混入与访问权限

1.A　2.A　3.B　4.D　5.A　6.B　7.A　8.C　9.D　10.C　11.C　12.C　13.B　14.A　15.D

**M4.01　A**　混入后谁可以调用？

- A ✓　模块实例方法进入祖先链
- B ×　类名不会产生返回值
- C ×　块体有明确值
- D ×　已 include

**M4.02　A**　在类体 extend 后求值。

- A ✓　能力加到类对象 A
- B ×　最后表达式是调用 f
- C ×　混淆了 include
- D ×　f 返回符号

**M4.03　B**　直接类型是否恰好为 A？

- A ×　谓词给布尔结果
- B ✓　直接类型是 B
- C ×　is_a? 才沿祖先链查
- D ×　A 是合法类

**M4.04　D**　对象算不算父类的一种？

- A ×　对象提供该谓词
- B ×　混淆 instance_of?
- C ×　返回判断值
- D ✓　祖先链包含 A

**M4.05　A**　把普通模块放在继承符右边。

- A ✓　父类要求 Class
- B ×　无法这样创建子类
- C ×　定义失败
- D ×　语法允许常量，运行时类型错误

**M4.06　B**　子类覆盖后继续向上调。

- A ×　super 不会重调当前实现
- B ✓　父方法给 1 然后加 2
- C ×　父方法值参与相加
- D ×　还需执行子类加法

**M4.07　A**　从外部直接调私有方法。

- A ✓　可见性拒绝调用
- B ×　外部无权直接调
- C ×　不会跳过调用
- D ×　语法合法

**M4.08　C**　Ruby 3.1 里字面 self 调私有方法。

- A ×　f 返回数字
- B ×　没有布尔判断
- C ✓　允许字面 self
- D ×　外部直接调 f 才失败

**M4.09　D**　无单例方法和前置模块时先查哪里？

- A ×　本类及后混入者更靠前
- B ×　还没检查本类
- C ×　通常更靠后
- D ✓　本类定义优先

**M4.10　C**　先后单独混入 X 和 Y 时谁先命中？

- A ×　查找并非按书写顺序
- B ×　混入会提供实例方法
- C ✓　后混入在前
- D ×　命中一个就停

**M4.11　C**　明确不转交位置参数。

- A ×　传了一个空值
- B ×　裸写转发原参数
- C ✓　空括号明确传零个
- D ×　不是继续向上查找的语法

**M4.12　C**　允许内部比较同类对象而限制外部调用。

- A ×　这是变量作用域概念
- B ×　不能用任意同伴作接收者
- C ✓　合适的同类上下文可显式调同伴
- D ×　外部仍可直接调

**M4.13　B**　查完整条链还没有方法怎么办？

- A ×　处理未找到的常量
- B ✓　默认实现通常抛 NoMethodError
- C ×　负责对象初始化
- D ×　负责文字表示

**M4.14　A**　类方法从哪里开始查？

- A ✓　Album 本身是接收者
- B ×　未创建实例
- C ×　普通 include 面向实例
- D ×　实例顺序不相关

**M4.15　D**　复用父类读方法时继承了什么？

- A ×　Ruby 只有一个直接父类
- B ×　读方法无须全局变量
- C ×　没有自动复制对象
- D ✓　方法作用在子类对象自身

[回到题组](#m4)

<a id="a5"></a>
### M5　字符串、符号与正则

1.A　2.C　3.B　4.B　5.C　6.D　7.C　8.B　9.D　10.B　11.B　12.B　13.D　14.D　15.A

**M5.01　A**　把符号转文字后是什么类型？

- A ✓　to_s 产生文字
- B ×　问的是值的类
- C ×　这是转换前
- D ×　没有拆词

**M5.02　C**　改末尾再转回标签。

- A ×　替换会消耗原 i
- B ×　替换串保留 i
- C ✓　i 换 is 再转符号
- D ×　漏掉 to_sym

**M5.03　B**　只换一次的结果。

- A ×　返回的是改好的副本
- B ✓　第一个 a 被换掉
- C ×　没有限定末尾
- D ×　这是 gsub

**M5.04　B**　全局替换带末尾条件。

- A ×　首个 a 不在末尾
- B ✓　末尾只有一个匹配位置
- C ×　忽略了锚点
- D ×　这里确实有匹配

**M5.05　C**　原地替换却没找到匹配。

- A ×　非破坏性 sub 才返回原内容副本
- B ×　无改变的标志是 nil
- C ✓　未发生替换时 sub! 返回 nil
- D ×　没有 z

**M5.06　D**　开头元音的匹配结果。

- A ×　这是 match? 的语义
- B ×　没有从一开始编号
- C ×　大写 A 也通过
- D ✓　忽略大小写，索引从零开始

**M5.07　C**　按默认空白拆分。

- A ×　结果是数组
- B ×　有空白分隔
- C ✓　连续空白合并
- D ×　不会留中间空词

**M5.08　B**　拼接后是什么？

- A ×　分隔符只放中间
- B ✓　按符号文字并插入分隔符
- C ×　符号转文字不带冒号
- D ×　join 返回文字

**M5.09　D**　去重后次序怎样？

- A ×　没有排序
- B ×　并非只留出现一次的元素
- C ×　不会丢掉 2
- D ✓　保留第一次出现顺序

**M5.10　B**　空格如何影响比较？

- A ×　长度没有先决定方向
- B ✓　第二位空格排在 b 前
- C ×　空格没有被忽略
- D ×　比较返回数字

**M5.11　B**　类型不同的数字严格比较。

- A ×　不是三路比较
- B ✓　Integer 的 eql? 区分浮点
- C ×　可以比较
- D ×　== 才会数值相等

**M5.12　B**　复制后的文本对象是同一个吗？

- A ×　身份比较给布尔结果
- B ✓　dup 创建独立对象
- C ×　谓词不返回文本
- D ×　内容相同只说明 ==

**M5.13　D**　转小写后取下标 1。

- A ×　已转小写
- B ×　那是下标 0
- C ×　此版本返回字符字符串
- D ✓　第二个字符为 u

**M5.14　D**　构造的模式属于什么类？

- A ×　这是参数类型
- B ×　尚未匹配
- C ×　并未拆分
- D ✓　构造器返回模式对象

**M5.15　A**　歌曲排序给 Comparable 提供什么？

- A ✓　定义三路比较
- B ×　追加或移位
- C ×　用于模式匹配
- D ×　常见于哈希关联

[回到题组](#m5)

<a id="a6"></a>
### M6　表格、哈希与递推

1.D　2.C　3.C　4.B　5.B　6.B　7.C　8.C　9.B　10.B　11.D　12.A　13.A　14.C　15.A

**M6.01　D**　用字符串取符号键。

- A ×　应取 :age
- B ×　普通方括号默认不抛错
- C ×　也没有类型转换
- D ✓　默认哈希缺少该字符串键

**M6.02　C**　计数哈希第一次自增。

- A ×　读取允许缺键
- B ×　忽略了赋值
- C ✓　从默认 0 加 1 并写入
- D ×　指定了默认值

**M6.03　C**　fetch 没有默认值又缺键。

- A ×　混淆了 []
- B ×　键不自动成为值
- C ✓　该方法显式报告缺键
- D ×　没有给默认值

**M6.04　B**　多个缺键共享默认数组。

- A ×　默认对象是数组
- B ✓　改的是同一个默认数组
- C ×　没有给每个键单独建数组
- D ×　有指定默认值

**M6.05　B**　年龄求和后直接整除。

- A ×　没有四舍五入
- B ✓　41 除以 2 向下取整
- C ×　先转了整数
- D ×　要先转成浮点

**M6.06　B**　从种子开始追加三次，tap 返回原对象。

- A ×　漏掉种子
- B ✓　依次加 1、2、3
- C ×　把追加次数当总长度
- D ×　第一轮算错

**M6.07　C**　首行当列名用哪个设置？

- A ×　控制空白行
- B ×　首行也会当数据
- C ✓　读出按列名访问的记录
- D ×　修改列分隔符

**M6.08　C**　身高小数如何保留？

- A ×　会截断小数
- B ×　得到字符数
- C ✓　转为浮点数
- D ×　变为标签

**M6.09　B**　有效记录数量任意，分母怎么选？

- A ×　只对示例行数合适
- B ✓　一名学生贡献一次
- C ×　那是属性数
- D ×　会把表头算作一个人

**M6.10　B**　已有种子，何时结束递归？

- A ×　种子非空且还会增长
- B ✓　已完成全部追加
- C ×　永远无法靠计数停止
- D ×　题目要完整数组

**M6.11　D**　如何追加一个新项？

- A ×　覆盖了旧项
- B ×　追加的是嵌套数组
- C ×　长度不是递推值
- D ✓　相加末两项并追加

**M6.12　A**　如何按不连续歌曲编号直接查持有人？

- A ✓　键对应记录
- B ×　无法找回每首歌
- C ×　前面记录会丢失
- D ×　时长不唯一

**M6.13　A**　归属表出现未知编号。

- A ✓　可定位错误行并避免错配
- B ×　排序不能补齐关联
- C ×　后续可能对 nil 调方法
- D ×　把人关联错了

**M6.14　C**　即使异常继续传递，哪部分适合收尾？

- A ×　异常时不会走成功分支
- B ×　用来抛出异常
- C ✓　离开时执行清理
- D ×　只匹配特定异常

**M6.15　A**　简化模型中按专辑名建组。

- A ✓　同名专辑的歌曲归一组
- B ×　拆散了专辑
- C ×　不同时长也可属于同一张
- D ×　其余专辑都会消失

[回到题组](#m6)

<a id="a7"></a>
### M7　用英文讲清 OOP 与 Gems

1.B　2.C　3.A　4.C　5.C　6.B　7.A　8.C　9.A　10.D　11.B　12.A　13.A　14.D　15.D

**M7.01　B**　按步骤改变状态是什么范式？

- A ×　强调想要的结果
- B ✓　突出执行步骤和赋值
- C ×　关注可响应行为
- D ×　强调避免可变状态

**M7.02　C**　只说所求关系的风格。

- A ×　写明怎么逐步做
- B ×　是复用机制
- C ✓　描述目标约束
- D ×　关心访问边界

**M7.03　A**　最能说明函数式风格的例子。

- A ✓　用表达式组合出结果
- B ×　强调外部可变状态
- C ×　这是访问控制
- D ×　这是结构变更

**M7.04　C**　哪种做法体现抽象？

- A ×　没有提炼信息
- B ×　属于环境准备
- C ✓　选择与问题有关的信息
- D ×　这是算法操作

**M7.05　C**　如何封装借阅约束？

- A ×　调用者能绕过规则
- B ×　不改变访问策略
- C ✓　统一入口先校验
- D ×　展示不限制修改

**M7.06　B**　同一消息有不同实现。

- A ×　关心是否同一对象
- B ✓　同一接口表现各异
- C ×　处理请求分派
- D ×　只负责解析文件

**M7.07　A**　鸭子类型最关心什么？

- A ✓　能否完成所需调用
- B ×　限制得太死
- C ×　会要求同一对象
- D ×　无此必要

**M7.08　C**　怎样让音乐程序更模块化？

- A ×　增加重复
- B ×　耦合更紧
- C ✓　每部分负责一种变化
- D ×　更难独立替换

**M7.09　A**　怎样初步检查能否公开调用 play？

- A ✓　查询可响应的方法
- B ×　只查直接类型
- C ×　比较身份
- D ×　转换成文本

**M7.10　D**　Gem 的用途是什么？

- A ×　这是记录
- B ×　包可以包含多个文件和类
- C ×　这是运行中的事件
- D ✓　可安装且可声明依赖

**M7.11　B**　项目依赖通常列在哪？

- A ×　准备初始数据
- B ✓　由 Bundler 读取
- C ×　管理路由
- D ×　记录表结构

**M7.12　A**　解析页面后取全部链接节点。

- A ✓　按选择器收集匹配节点
- B ×　返回类型
- C ×　至多取首个
- D ×　取整体文字

**M7.13　A**　为什么要逐层搜索？

- A ✓　先排除更短路径
- B ×　这是深度优先思路
- C ×　搜索无法纠正缺失链接
- D ×　与层次距离无关

**M7.14　D**　按第八周的编号直接同演算哪层？

- A ×　又深入一层
- B ×　同演正是首层测试
- C ×　课件这层要再经过一位演员
- D ✓　起点的电影就能查到

**M7.15　D**　已访问集合有什么用？

- A ×　中间状态也需要去重
- B ×　解析由页面库完成
- C ×　该集合不负责排序
- D ✓　防止循环和重复工作

[回到题组](#m7)

<a id="a8"></a>
### M8　Rails 请求如何走完一圈

1.B　2.A　3.B　4.B　5.D　6.D　7.B　8.D　9.A　10.A　11.D　12.C　13.A　14.D　15.A

**M8.01　B**　业务数据和规则放哪里？

- A ×　协调请求
- B ✓　承载领域行为和数据
- C ×　页面公共外壳
- D ×　负责呈现

**M8.02　A**　谁把书单显示为 HTML？

- A ✓　模板把数据变成页面
- B ×　选动作
- C ×　修改表结构
- D ×　提供数据与规则

**M8.03　B**　控制器动作的主要任务。

- A ×　属于环境准备
- B ✓　连接请求、模型和响应
- C ×　迁移独立管理
- D ×　显示层处理

**M8.04　B**　路径和 HTTP 动词在哪映射？

- A ×　表结构快照
- B ✓　声明路由
- C ×　初始化数据
- D ×　列依赖

**M8.05　D**　哪个模板标签会插入标题？

- A ×　模板普通文字
- B ×　仅执行
- C ×　注释不执行
- D ✓　等号要求输出值

**M8.06　D**　一位读者能借多本，User 端怎么声明？

- A ×　限制为一本
- B ×　颠倒了方向
- C ×　混入与表关联不同
- D ✓　一方拥有集合

**M8.07　B**　一对多外键放在哪里？

- A ×　模板不保存关联
- B ✓　多方记录指向一方
- C ×　这里不存数据
- D ×　书名不能可靠表示外键

**M8.08　D**　哪一步先造对象而不立刻入库？

- A ×　读取已有记录
- B ×　明确请求持久化
- C ×　会尝试保存
- D ✓　只初始化内存对象

**M8.09　A**　迁移命令通常执行什么？

- A ✓　版本表标记已完成项目
- B ×　另有 seed 任务
- C ×　与模板无关
- D ×　已执行的会跳过

**M8.10　A**　已应用的表结构如何增加一列？

- A ✓　产生可追踪的后续变更
- B ×　无法创建列
- C ×　已运行版本不会自动重做
- D ×　路由不改表

**M8.11　D**　用哪项任务装入初始记录？

- A ×　处理结构变更
- B ×　用于查看请求映射
- C ×　回退迁移
- D ✓　执行填充脚本

**M8.12　C**　哪个方法生成可点击的链接？

- A ×　加载本地文件
- B ×　定义数据表
- C ✓　从文字和目标构造链接
- D ×　声明关联

**M8.13　A**　读取列表通常用哪个动词？

- A ✓　读取资源
- B ×　用于删除
- C ×　常用来局部更新
- D ×　常用来创建

**M8.14　D**　脚手架帮你生成什么？

- A ×　模型仍需存储
- B ×　仍须实现具体规则
- C ×　与语言安装不同
- D ✓　生成基本增删改查框架

**M8.15　A**　数据库配置例子属于什么格式？

- A ✓　用缩进等表示配置结构
- B ×　记录按分隔符分列
- C ×　用于网页标记
- D ×　模板机制不是配置文件的基本格式

[回到题组](#m8)

## 八、手算练习答案

### T1　IRB 求值

| 题 | 表达式 / 步骤 | 所得 | 原因 |
| --- | --- | --- | --- |
| 1 | "Ruby" | "Ruby" | String 字面量 |
| 2 | 12.0 | 12.0 | 浮点数 Float |
| 3 | print "hello" | nil | 输出 "hello"，不自动换行 |
| 4 | PI | NameError | 未定义顶层常量，Math::PI 才是限定引用。印刷省略号视为后续题目省略。 |

**结果**　1. "Ruby"  ·  2. 12.0  ·  3. nil  ·  4. NameError

### T2　姓名与年龄

| 方法 | 代入 | 所得 |
| --- | --- | --- |
| chomp.length | Eve | 3 |
| vowel? | E | true |
| describe | 40 = 40 | Exactly 40 |
| product | 3 × 40 | 120 |

**结果**　3 · true · Exactly 40 · 120

### T3　逐项加常数

| 下标 | 原数 | 加法 | out |
| --- | --- | --- | --- |
| 初始 | — | — | [] |
| 0 | 1 | 1 + (3) | [4] |
| 1 | -2 | -2 + (3) | [4,1] |
| 2 | 7 | 7 + (3) | [4,1,10] |

**结果**　[4,1,10]

### T4　数组与字符串

| 题 | 表达式 / 步骤 | 所得 | 原因 |
| --- | --- | --- | --- |
| 1 | 起点 | [1] | 不传初值，取第一项 |
| 1 | &lt;&lt; 2 | [1,2] | 追加一整个元素 |
| 1 | &lt;&lt; [3] | [1,2,[3]] | 追加一整个元素 |
| 1 | [[1],2,[3]].inject{\|a,b\| a &lt;&lt; b} | [1,2,[3]] | 最后一次的累计数组 |

**结果**　1. [1,2,[3]]

### T5　符号与后缀

| 原符号 | 判断 | 追加 | 新符号 | 原长度 |
| --- | --- | --- | --- | --- |
| :papa | a | e | :papae | 4 |
| :ski | i | s | :skis | 3 |
| :toy | y | 不改 | :toy | 3 |

**结果**　[:papae, :skis, :toy] · 原长度 [4,3,3]

### T6　CSV 逐行统计

| 人数 | 姓名 | 年龄和 | 身高和 | 当前平均年龄 |
| --- | --- | --- | --- | --- |
| 1 | Ada | 0 + 19 = 19 | 0 + 5.2 = 5.2 | 19 / 1 = 19 |
| 2 | Bo | 19 + 22 = 41 | 5.2 + 6.1 = 11.3 | 41 / 2 = 20.5 |

**结果**　["Ada","Bo"] · 平均年龄 20.5 · 身高和 11.3

### T7　Fibonacci 递推

| 轮次 | 倒数第二项 | 末项 | 新项 | 剩余次数 |
| --- | --- | --- | --- | --- |
| 种子 | 0 | 1 | — | 4 |
| 1 | 0 | 1 | 0 + 1 = 1 | 3 |
| 2 | 1 | 1 | 1 + 1 = 2 | 2 |
| 3 | 1 | 2 | 1 + 2 = 3 | 1 |
| 4 | 2 | 3 | 2 + 3 = 5 | 0 |

**结果**　[0, 1, 1, 2, 3, 5] · 共 6 项

## 九、往届题逐题解析

全部为按题面和课件推导的参考解。英文段落可改写用于考场。原卷未附官方评分细则，示例的整体分值规则不分摊到展示的小题。

### 2015–16 · 题型示例

<a id="p0-0"></a>
#### Q1（页内 3） · IRB 求值 · 7 小项　/　站 1

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| a | "hello there big boy" | "hello there big boy" | String，字面量返回自身。 |
| b | 56 | 56 | Integer，旧版材料也会写 Fixnum。 |
| c | 34.00 | 34.0 | Float，显示时多余的零可省。 |
| d | 0.222222354454365 | 0.222222354454365 | Float，按浮点数表示。 |
| e | ["a", "b", "c"] | ["a", "b", "c"] | Array，内部是三个 String。 |
| f | + | SyntaxError | 单独提交缺操作数，IRB 可能等待后续输入。 |
| g | PI | NameError | 未定义顶层常量，Math::PI 才是限定引用。印刷省略号视为后续题目省略。 |

<a id="p0-1"></a>
#### 编程（无题号） · FamilyMember 五个实例　/　站 3

示例要求判定及类型，用 sex 与 generation 组合，外加 species 区分狗。这里限定两代，? 方法交回布尔值，role 给具体称呼。五人顺序得到 father、mother、son、daughter、dog。两个遍历各打印姓名和状态。P3 Q4 另要求全部属性，注意与此处区分。

```ruby
class FamilyMember
  attr_reader :name, :sex, :status, :age, :generation, :species
  def initialize(name, sex, status, age, generation, species = :human)
    @name,@sex,@status = name,sex,status
    @age,@generation,@species = age,generation,species
  end
  def parent?
    @species == :human && @generation == :older
  end
  def child?
    @species == :human && @generation == :younger
  end
  def role
    return :dog if @species == :dog
    return (@sex == :male ? :father : :mother) if parent?
    return (@sex == :male ? :son : :daughter) if child?
    nil
  end
end
fm1 = FamilyMember.new("Lin", :male, :married, 50, :older)
fm2 = FamilyMember.new("Mei", :female, :married, 48, :older)
fm3 = FamilyMember.new("Bo", :male, :single, 21, :younger)
fm4 = FamilyMember.new("An", :female, :underage, 12, :younger)
fm5 = FamilyMember.new("Pip", :male, :pet, 4, :pet, :dog)
family = [fm1,fm2,fm3,fm4,fm5]
family.each { |m| puts "#{m.name} #{m.status}" }
family.each do |m|
  puts "#{m.name} #{m.status}"
end
p family.map(&:role)
```

**English**

I assume a two-generation household. The predicates return booleans and role supplies the specific label. The dog is listed separately.

<a id="p0-2"></a>
#### 概念 1 · OOP 四选答　/　站 7

按题中列表选四个。每段先定义，再给对象及具体行为。下方选四项，如要替换一段，可用继承句 “Inheritance lets a subclass reuse or override behaviour. RugbyGame inherits summary from TeamGame.”

**English**

Polymorphism means that the same message can trigger different behaviour. A Song and a Video can each implement play differently.

Data abstraction represents only the details relevant to a task. A library book can keep its title and loan status while omitting its paper texture.

Duck typing uses an object according to the operations it supports. A player can call play without requiring a particular class.

Modularity divides a program into components with clear responsibilities. A separate CSV reader can change without changing playback.

<a id="p0-3"></a>
#### 概念 2 · 两个 Gem 的功能与例子　/　站 7

先说 Gem 的分发、依赖、安装与加载。用 Nokogiri 解释节点提取，用 ActiveRecord 解释对象映射。后者假定已有数据库连接、Book 模型与表，片段用于说明接口。

```ruby
require "nokogiri"
doc = Nokogiri::HTML('<ul id="cast"><li><a>Ada</a></li></ul>')
names = doc.css("#cast a").map { |a| a.text }

require "active_record"
# Given a configured Book model
titles = Book.where(available: true).map(&:title)
```

**English**

A gem is a packaged, versioned unit of Ruby software. RubyGems can install it and Bundler can coordinate its dependencies. The program loads the library with require.

Nokogiri parses HTML or XML into a tree. For example, a film application can select links inside a cast list and extract their text. Restricting the selector to that list avoids unrelated navigation links. In the example the anchor text is Ada.

ActiveRecord maps tables to Ruby classes and rows to objects. A library can query available books and follow associations such as user.books. The example asks the database for available records and collects their titles. This keeps record access separate from HTML presentation.

### 2016–17 · CE1

<a id="p1-0"></a>
#### Q1 · 输入与三文件　/　站 1

画三栏，入口至少三个方法，另两个文件各给两个。输入去换行，年龄转整数，首字符用忽略大小写的开头匹配。题目没有定义恰好 40 的输出，单独处理并写明假设。例 Ada、41 → 长度 3，首元音 true，大于 40，乘积 3 × 41 = 123。

```ruby
# bottom1.rb
def size_of(name)
  name.length
end
def vowel?(name)
  name.match?(/\A[aeiou]/i)
end

# bottom2.rb
def describe(age)
  return "This guy is ancient !" if age > 40
  return "This guy is only a child…" if age < 40
  "Exactly 40"
end
def product(n, age)
  n * age
end

# top.rb
require_relative "bottom1"
require_relative "bottom2"
def read_name
  print "Name? "
  gets.chomp
end
def read_age
  print "Age? "
  Integer(gets.chomp, 10)
end
def main
  name, age = read_name, read_age
  n = size_of(name)
  puts "length=#{n}, vowel=#{vowel?(name)}"
  puts describe(age)
  puts product(n, age)
end
main
```

**English**

I treat exactly 40 as a separate case because neither strict comparison includes it.

<a id="p1-1"></a>
#### Q2 · each 生成新数组　/　站 2

限定 each，需自己收集返回值。四轮分别把 3+20、4+20、5+20、6+20 追加到 out，结果 [23,24,25,26]。空数组零轮，仍返回 []。

```ruby
def add_20_to_it(xs)
  out = []
  xs.each { |x| out << (x + 20) }
  out
end
p add_20_to_it([3,4,5,6])
```

<a id="p1-2"></a>
#### Q3 · 四种编程范式　/　站 7

题目问范式。结合 L2 pp.7–8 和 L9 pp.7–8 写命令式、声明式、函数式、面向对象。大纲另列反射式，提一句覆盖不同口径。不要答成四个 OOP 特征。

**English**

Imperative programming specifies steps that change state, such as updating a counter in a loop. Declarative programming states what result is required, as in a database query. Functional programming composes functions and favours immutable data, for example mapping a conversion over a list. Object-oriented programming groups state and behaviour in objects, such as a Book that can be borrowed. Ruby is primarily object-oriented and also supports imperative and functional styles. It supports reflection, for example inspecting an object with methods.

<a id="p1-3"></a>
#### Q4 · 自创 yield 方法　/　站 2

先交一个值给块，让块返回新值，方法再使用它。输入 3 先翻倍为 6 再加 1 得 7，输入 10 先减 4 得 6 再加 1 得 7。两次调用使用不同规则。

```ruby
def adjust(x)
  changed = yield x
  changed + 1
end
p adjust(3) { |n| n * 2 }
p adjust(10) { |n| n - 4 }
```

**English**

The method yields its argument to the supplied block and adds one to the block result. The caller chooses the transformation.

<a id="p1-4"></a>
#### Q5 · Block 用途　/　站 2

用一句话定义，指出谁提供块、谁执行块，再说明复用。这里 ask 将 "Ruby" 交给块，块返回 "RUBY"。

```ruby
def ask(word)
  yield word
end
p ask("Ruby") { |s| s.upcase }
```

**English**

A block is a piece of code supplied with a method call. The method can invoke it with yield and use its result. This separates the fixed operation from the behaviour chosen by the caller, so the same method can support different transformations.

<a id="p1-5"></a>
#### Q6 · Car 与 University　/　站 3

逐个类核对五个属性。除初始化，每类有一个 to_s 和两个实际计算或判断。假定油耗单位为升/百公里，学费是每人每期。示例 30 ÷ 6 × 100 = 500 km，余额 200；学校 90 × 5 = 450，还能接收 10 人。

```ruby
class Car
  attr_reader :make, :fuel, :rate, :price, :paid
  def initialize(make, fuel, rate, price, paid)
    @make,@fuel,@rate,@price,@paid = make,fuel,rate,price,paid
  end
  def range_km
    @fuel * 100.0 / @rate if @rate > 0
  end
  def balance
    [@price - @paid, 0].max
  end
  def to_s
    "#{@make}: #{range_km} km, due #{balance}"
  end
end
class University
  attr_reader :name, :city, :students, :limit, :fee
  def initialize(name, city, students, limit, fee)
    @name,@city,@students,@limit,@fee = name,city,students,limit,fee
  end
  def revenue
    @students * @fee
  end
  def admits?(n)
    n >= 0 && @students + n <= @limit
  end
  def to_s
    "#{@name} in #{@city}: #{@students}/#{@limit}"
  end
end
c = Car.new("X",30,6,900,700)
u = University.new("U","Dublin",90,100,5)
puts c, u
p [c.range_km, c.balance, u.revenue, u.admits?(10)]
```

<a id="p1-6"></a>
#### Q7 · IRB 求值 · 10 小项　/　站 1

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| i | print "mr hamster" | nil | 写出 mr hamster，不自动换行。print 的返回值是 nil。 |
| ii | a = "flop"; p a.to_sym | :flop | 先赋字符串，再转符号，p 显示并返回同一个符号。 |
| iii | ["1","2", 3].instance_of?(String) | false | 接收者是外层 Array，内部有文字也不会变成 String。 |
| iv | ["a","b,"c"].instance_of(Array) | SyntaxError | 原印引号不配对，IRB 可能等待续行。按独立代码提交会解析失败。只修引号则缺 ? 导致 NoMethodError，两处都修才是 true。 |
| v | class NoClass end; p NoClass.new | NoClass 实例 | 定义空类 → new → p 显示并交回同一个 #&lt;NoClass:0x…>，地址每次可变。 |
| vi | [1,2,3].each | Enumerator | 没有块，尚未逐个执行。 |
| vii | baDDarT.downcase | NameError | 没有引号，先查找裸名字，找不到就停。 |
| viii | [[2,3],[[[3]],[4,5]]].length | 2 | 划分为 [2,3] 与 [[[3]],[4,5]] 两个顶层格。 |
| ix | Float.new | NoMethodError | Float 没有公开可用的 new，转换可用 Float(5)。 |
| x | "fooblinggg".chomp | "fooblinggg" | 没有行尾换行，所有重复字母都留下。 |

### 2016–17 · CE2

<a id="p2-0"></a>
#### Q1 · TeamGame、RugbyGame 与 Labeller　/　站 4

父类三属性，子类用 super 复用它们并补两个。按题意 label 要改掉 name，用 += 写回。父类 include 后子类已具备该能力，这里也显式写出两次。子类从父类继承 summary 等，自己另外定义三项。

```ruby
module Labeller
  def label
    @name += " is a sort of game"
  end
end
class TeamGame
  include Labeller
  attr_reader :name, :teams, :players
  def initialize(name, teams, players)
    @name,@teams,@players = name,teams,players
  end
  def total
    @teams * @players
  end
  def playable?
    @teams >= 2 && @players > 0
  end
  def summary
    "#{@name}: #{total}"
  end
end
class RugbyGame < TeamGame
  include Labeller
  attr_reader :tries, :minutes
  def initialize(name, teams, players, tries, minutes)
    super(name,teams,players)
    @tries,@minutes = tries,minutes
  end
  def scored?
    @tries > 0
  end
  def half_time
    @minutes / 2.0
  end
  def report
    "#{summary}, tries=#{@tries}"
  end
end
g = RugbyGame.new("Rugby",2,15,3,80)
g.label
puts g.report
```

**English**

A mixin is a module whose instance methods are included in a class. It lets unrelated classes share behaviour without adding a second superclass. RugbyGame inherits summary from TeamGame and can use label to update its own name.

<a id="p2-1"></a>
#### Q2 · public、private、protected　/　站 4

先画内外边界，再看接收者。a.beats?(b) 公开可调，在内部 b.score 合法。bonus 仅内部使用。外部直接 a.score 或 a.bonus 均报 NoMethodError。Ruby 3.1 允许私有方法用字面 self 调用，旧课件的规则用裸调用展示最稳。

```ruby
class Player
  def initialize(n)
    @n = n
  end
  public
  def beats?(other)
    score > other.score
  end
  protected
  def score
    @n + bonus
  end
  private
  def bonus
    @n >= 10 ? 1 : 0
  end
end
a, b = Player.new(10), Player.new(9)
p a.beats?(b)  # 11 > 9
# a.score   # NoMethodError
# a.bonus   # NoMethodError
```

**English**

A public method is part of the external interface. A private method is intended for internal use and cannot be called on an arbitrary peer. A protected method can be called on another member of the defining class family from an appropriate instance context. Here beats? can read the other score, while external callers cannot read it directly.

<a id="p2-2"></a>
#### Q3 · 两种方法查找　/　站 4

先判断点号左边是实例还是类对象。忽略 prepend 时，可用 obj.singleton_class.ancestors 描述完整路线。找到后还要满足可见性。method_missing 是方法名，默认错误名是 NoMethodError。

**English**

For an ordinary instance call Ruby first checks singleton behaviour on the receiver, then its class, included modules in reverse inclusion order and successive superclasses with their modules. A class is also an object. A class method is a singleton method on that object, so lookup follows its singleton-class chain, including superclass singleton classes, then Class and its ancestors. If no callable implementation is found, Ruby invokes method_missing. The default handling normally raises NoMethodError.

<a id="p2-3"></a>
#### Q4 · pluralise / pluralise_sub / number_off　/　站 5

按示例采用小写 i，其他尾字母保留。先转成字符串，末尾 a 添 e，末尾 i 添 s，再转回符号。alpha、beta、kappa、phi 原长依次 5、4、5、3。改完是 [:alphae, :betae, :kappae, :phis]。2016–17 题干大写 I 与示例不一致。

```ruby
def pluralise(xs)
  xs.collect do |sym|
    s = sym.to_s
    if s.end_with?("a")
      s += "e"
    elsif s.end_with?("i")
      s += "s"
    end
    s.to_sym
  end
end
def pluralise_sub(xs)
  xs.map { |s| s.to_s.sub(/a\z/,"ae").sub(/i\z/,"is").to_sym }
end
def number_off(xs)
  xs.map { |s| s.to_s.length }
end
xs = [:alpha,:beta,:kappa,:phi]
p pluralise(xs), pluralise_sub(xs), number_off(xs)
```

**English**

I follow the sample and use lowercase i. Other endings are left unchanged.

### 2016–17 · CE3

<a id="p3-0"></a>
#### Q1 · MVC 与三条理由　/　站 8

分别写模型、视图、控制器，再写三条拆分收益。用同一个书单例子把请求串起来，避免三段定义互相脱节。

**English**

The model represents domain data and enforces business rules. A Book can decide whether it is available. The view renders data for the user, for example an HTML list of titles. The controller handles a request, asks the model for the required records and selects a response. For GET /books the index action obtains books and the view renders them. First, presentation can change without rewriting loan rules. Second, the same model can support several views. Third, the business rules can be tested independently of the page layout.

<a id="p3-1"></a>
#### Q2 · OOP 四选答　/　站 7

按题中列表选四个。每段先定义，再给对象及具体行为。下方选四项，如要替换一段，可用继承句 “Inheritance lets a subclass reuse or override behaviour. RugbyGame inherits summary from TeamGame.”

**English**

Polymorphism means that the same message can trigger different behaviour. A Song and a Video can each implement play differently.

Data abstraction represents only the details relevant to a task. A library book can keep its title and loan status while omitting its paper texture.

Duck typing uses an object according to the operations it supports. A player can call play without requiring a particular class.

Modularity divides a program into components with clear responsibilities. A separate CSV reader can change without changing playback.

<a id="p3-2"></a>
#### Q3 · Fibonacci · 两种都写　/　站 6

本卷要求 fib1 迭代和 fib2 递归。递归每层传入扩展后的数组并把 n 减一。约定 n 为非负整数。初值不计入十次，结果 [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]。

| 轮 | 末两项 | 新项 | 还剩 |
| --- | --- | --- | --- |
| 1 | 0 + 1 | 1 | 9 |
| 2 | 1 + 1 | 2 | 8 |
| 3 | 1 + 2 | 3 | 7 |
| 4 | 2 + 3 | 5 | 6 |
| 5 | 3 + 5 | 8 | 5 |
| 6 | 5 + 8 | 13 | 4 |
| 7 | 8 + 13 | 21 | 3 |
| 8 | 13 + 21 | 34 | 2 |
| 9 | 21 + 34 | 55 | 1 |
| 10 | 34 + 55 | 89 | 0 |

```ruby
def fib1(a, n = 10)
  out = a.dup
  n.times { out << (out[-2] + out[-1]) }
  out
end
p fib1([0,1])

def fib2(a, n = 10)
  return a if n == 0
  fib2(a + [a[-2] + a[-1]], n - 1)
end
p fib2([0,1])
```

<a id="p3-3"></a>
#### Q4 · 任意行 students.csv　/　站 6

跳过表头，逐行取 name、age、height。名单 ["jim","mary","barry","todd"]。总年龄 85，人数 4，平均 85.0 / 4 = 21.25。身高按十进制合计 21.5，无单位换算。空表约定平均 nil，最后才将身高和处理到示例所需精度。

| 人数 | 姓名 | 年龄和 | 身高和 |
| --- | --- | --- | --- |
| 1 | jim | 0 + 21 = 21 | 0 + 6.2 = 6.2 |
| 2 | mary | 21 + 20 = 41 | 6.2 + 5.2 = 11.4 |
| 3 | barry | 41 + 25 = 66 | 11.4 + 5.9 = 17.3 |
| 4 | todd | 66 + 19 = 85 | 17.3 + 4.2 = 21.5 |

```ruby
require "csv"
class Students
  def initialize(path)
    @rows = CSV.read(path, headers: true)
  end
  def names
    @rows.map { |r| r["name"] }
  end
  def mean_age
    return nil if @rows.empty?
    @rows.sum { |r| Integer(r["age"], 10) }.to_f / @rows.size
  end
  def total_height
    @rows.sum(0.0) { |r| Float(r["height"]) }.round(10)
  end
end
s = Students.new("students.csv")
p s.names, s.mean_age, s.total_height
```

### 2017–18 · CE1

<a id="p4-0"></a>
#### Q1 · pluralise / pluralise_sub / number_off　/　站 5

按示例采用小写 i，其他尾字母保留。先转成字符串，末尾 a 添 e，末尾 i 添 s，再转回符号。alpha、beta、kappa、phi 原长依次 5、4、5、3。改完是 [:alphae, :betae, :kappae, :phis]。2016–17 题干大写 I 与示例不一致。

```ruby
def pluralise(xs)
  xs.collect do |sym|
    s = sym.to_s
    if s.end_with?("a")
      s += "e"
    elsif s.end_with?("i")
      s += "s"
    end
    s.to_sym
  end
end
def pluralise_sub(xs)
  xs.map { |s| s.to_s.sub(/a\z/,"ae").sub(/i\z/,"is").to_sym }
end
def number_off(xs)
  xs.map { |s| s.to_s.length }
end
xs = [:alpha,:beta,:kappa,:phi]
p pluralise(xs), pluralise_sub(xs), number_off(xs)
```

**English**

I follow the sample and use lowercase i. Other endings are left unchanged.

<a id="p4-1"></a>
#### Q2 · 输入与三文件　/　站 1

画三栏，入口至少三个方法，另两个文件各给两个。输入去换行，年龄转整数，首字符用忽略大小写的开头匹配。题目没有定义恰好 40 的输出，单独处理并写明假设。例 Ada、41 → 长度 3，首元音 true，大于 40，乘积 3 × 41 = 123。

```ruby
# bottom1.rb
def size_of(name)
  name.length
end
def vowel?(name)
  name.match?(/\A[aeiou]/i)
end

# bottom2.rb
def describe(age)
  return "This guy is ancient !" if age > 40
  return "This guy is only a child…" if age < 40
  "Exactly 40"
end
def product(n, age)
  n * age
end

# top.rb
require_relative "bottom1"
require_relative "bottom2"
def read_name
  print "Name? "
  gets.chomp
end
def read_age
  print "Age? "
  Integer(gets.chomp, 10)
end
def main
  name, age = read_name, read_age
  n = size_of(name)
  puts "length=#{n}, vowel=#{vowel?(name)}"
  puts describe(age)
  puts product(n, age)
end
main
```

**English**

I treat exactly 40 as a separate case because neither strict comparison includes it.

<a id="p4-2"></a>
#### Q3 · 四种编程范式　/　站 7

题目问范式。结合 L2 pp.7–8 和 L9 pp.7–8 写命令式、声明式、函数式、面向对象。大纲另列反射式，提一句覆盖不同口径。不要答成四个 OOP 特征。

**English**

Imperative programming specifies steps that change state, such as updating a counter in a loop. Declarative programming states what result is required, as in a database query. Functional programming composes functions and favours immutable data, for example mapping a conversion over a list. Object-oriented programming groups state and behaviour in objects, such as a Book that can be borrowed. Ruby is primarily object-oriented and also supports imperative and functional styles. It supports reflection, for example inspecting an object with methods.

<a id="p4-3"></a>
#### Q4 · 两种方法查找　/　站 4

先判断点号左边是实例还是类对象。忽略 prepend 时，可用 obj.singleton_class.ancestors 描述完整路线。找到后还要满足可见性。method_missing 是方法名，默认错误名是 NoMethodError。

**English**

For an ordinary instance call Ruby first checks singleton behaviour on the receiver, then its class, included modules in reverse inclusion order and successive superclasses with their modules. A class is also an object. A class method is a singleton method on that object, so lookup follows its singleton-class chain, including superclass singleton classes, then Class and its ancestors. If no callable implementation is found, Ruby invokes method_missing. The default handling normally raises NoMethodError.

<a id="p4-4"></a>
#### Q5 · IRB 求值 · 10 小项　/　站 1

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| i | print "dobbo dobba" | nil | 写出 dobbo dobba，不自动换行。print 的返回值是 nil。 |
| ii | a = "flub"; p a.to_sym | :flub | 先赋字符串，再转符号，p 显示并返回同一个符号。 |
| iii | ["a","b", c].instance_of?(String) | NameError | 构造数组时先查未定义的 c，无法走到判断。若把 c 加引号才会得到 false。 |
| iv | ["1","2,"3"].instance_of(Array) | SyntaxError | 原印引号不配对，IRB 可能等待续行。按独立代码提交会解析失败。只修引号则缺 ? 导致 NoMethodError，两处都修才是 true。 |
| v | class NoClass end; p NoClass.new | NoClass 实例 | 定义空类 → new → p 显示并交回同一个 #&lt;NoClass:0x…>，地址每次可变。 |
| vi | [:foo, :bar, :beh].each | Enumerator | 没有块，尚未逐个执行。 |
| vii | saDDarT.downcase | NameError | 没有引号，先查找裸名字，找不到就停。 |
| viii | [[2,3],[[[3]],[4,5]]].length | 2 | 划分为 [2,3] 与 [[[3]],[4,5]] 两个顶层格。 |
| ix | Float.new | NoMethodError | Float 没有公开可用的 new，转换可用 Float(5)。 |
| x | "blabbooooo".chomp | "blabbooooo" | 没有行尾换行，所有重复字母都留下。 |

### 2017–18 · CE2

<a id="p5-0"></a>
#### Q1 · 任意行 students.csv　/　站 6

跳过表头，逐行取 name、age、height。名单 ["jim","mary","barry","todd"]。总年龄 85，人数 4，平均 85.0 / 4 = 21.25。身高按十进制合计 21.5，无单位换算。空表约定平均 nil，最后才将身高和处理到示例所需精度。

| 人数 | 姓名 | 年龄和 | 身高和 |
| --- | --- | --- | --- |
| 1 | jim | 0 + 21 = 21 | 0 + 6.2 = 6.2 |
| 2 | mary | 21 + 20 = 41 | 6.2 + 5.2 = 11.4 |
| 3 | barry | 41 + 25 = 66 | 11.4 + 5.9 = 17.3 |
| 4 | todd | 66 + 19 = 85 | 17.3 + 4.2 = 21.5 |

```ruby
require "csv"
class Students
  def initialize(path)
    @rows = CSV.read(path, headers: true)
  end
  def names
    @rows.map { |r| r["name"] }
  end
  def mean_age
    return nil if @rows.empty?
    @rows.sum { |r| Integer(r["age"], 10) }.to_f / @rows.size
  end
  def total_height
    @rows.sum(0.0) { |r| Float(r["height"]) }.round(10)
  end
end
s = Students.new("students.csv")
p s.names, s.mean_age, s.total_height
```

<a id="p5-1"></a>
#### Q2 · public、private、protected　/　站 4

先画内外边界，再看接收者。a.beats?(b) 公开可调，在内部 b.score 合法。bonus 仅内部使用。外部直接 a.score 或 a.bonus 均报 NoMethodError。Ruby 3.1 允许私有方法用字面 self 调用，旧课件的规则用裸调用展示最稳。

```ruby
class Player
  def initialize(n)
    @n = n
  end
  public
  def beats?(other)
    score > other.score
  end
  protected
  def score
    @n + bonus
  end
  private
  def bonus
    @n >= 10 ? 1 : 0
  end
end
a, b = Player.new(10), Player.new(9)
p a.beats?(b)  # 11 > 9
# a.score   # NoMethodError
# a.bonus   # NoMethodError
```

**English**

A public method is part of the external interface. A private method is intended for internal use and cannot be called on an arbitrary peer. A protected method can be called on another member of the defining class family from an appropriate instance context. Here beats? can read the other score, while external callers cannot read it directly.

<a id="p5-2"></a>
#### Q3 · Fibonacci · 只交一种　/　站 6

本卷明确 but not both，只交迭代版本。约定 n 为非负整数。初值不计入十次，结果 [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]。

| 轮 | 末两项 | 新项 | 还剩 |
| --- | --- | --- | --- |
| 1 | 0 + 1 | 1 | 9 |
| 2 | 1 + 1 | 2 | 8 |
| 3 | 1 + 2 | 3 | 7 |
| 4 | 2 + 3 | 5 | 6 |
| 5 | 3 + 5 | 8 | 5 |
| 6 | 5 + 8 | 13 | 4 |
| 7 | 8 + 13 | 21 | 3 |
| 8 | 13 + 21 | 34 | 2 |
| 9 | 21 + 34 | 55 | 1 |
| 10 | 34 + 55 | 89 | 0 |

```ruby
def fib1(a, n = 10)
  out = a.dup
  n.times { out << (out[-2] + out[-1]) }
  out
end
p fib1([0,1])
```

<a id="p5-3"></a>
#### Q4 · Block 用途　/　站 2

用一句话定义，指出谁提供块、谁执行块，再说明复用。这里 ask 将 "Ruby" 交给块，块返回 "RUBY"。

```ruby
def ask(word)
  yield word
end
p ask("Ruby") { |s| s.upcase }
```

**English**

A block is a piece of code supplied with a method call. The method can invoke it with yield and use its result. This separates the fixed operation from the behaviour chosen by the caller, so the same method can support different transformations.

<a id="p5-4"></a>
#### Q5 · IRB 求值 · 10 小项　/　站 2

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| i | [[1, 2], 3, 4, 5, [6]].inject{\|a, b\| a &lt;&lt; b} | [1, 2, 3, 4, 5, [6]] | 初值 [1,2]，先后追加 3、4、5，最后 [6] 整体占一格。首个子数组也被原地修改。 |
| ii | ["a1","b2","c3"].collect{\|item\|item[1].to_i.to_f} | [1.0, 2.0, 3.0] | 下标 1 取 "1"、"2"、"3"，转整数再浮点，collect 收集三项。 |
| iii | [[2,3],[3],[4,5]].length | 3 | 三个子数组分别占一个位置。 |
| iv | [1,2,3,4,4,2,3,6,2,1,145,4,3,2].uniq | [1, 2, 3, 4, 6, 145] | 依次首次遇到 1、2、3、4，后面只补 6 和 145。 |
| v | "fooington".concat("barrington") | "fooingtonbarrington" | 接收者为字符串，原地接上第二段，不补空格。 |
| vi | ["foowich"].concat(["barwith"]) | ["foowich", "barwith"] | 把右数组中的一个字符串接进左边。 |
| vii | ["foowich"] &lt;&lt; ["barwith"] | ["foowich", ["barwith"]] | 把右数组整体追加，第二项仍为 Array。 |
| viii | "then I looked upon the plain".split | ["then", "I", "looked", "upon", "the", "plain"] | 按空白切六段，大小写不变。 |
| ix | "f a t a l" &lt;=> "fatal" | -1 | 首字符都是 f，下一位空格小于 a，因此左小。 |
| x | Regexp.new("ggg") | /ggg/ | 用字符串创建 Regexp，尚未执行匹配。 |

### 2022 · 题型示例

<a id="p6-0"></a>
#### 求值 3 · IRB 求值 · 7 小项　/　站 1

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| a | "hello there big boy" | "hello there big boy" | String，字面量返回自身。 |
| b | 56 | 56 | Integer，旧版材料也会写 Fixnum。 |
| c | 34.00 | 34.0 | Float，显示时多余的零可省。 |
| d | 0.222222354454365 | 0.222222354454365 | Float，按浮点数表示。 |
| e | ["a", "b", "c"] | ["a", "b", "c"] | Array，内部是三个 String。 |
| f | + | SyntaxError | 单独提交缺操作数，IRB 可能等待后续输入。 |
| g | PI | NameError | 未定义顶层常量，Math::PI 才是限定引用。印刷省略号视为后续题目省略。 |

<a id="p6-1"></a>
#### 编程（无题号） · FamilyMember 五个实例　/　站 3

示例要求判定及类型，用 sex 与 generation 组合，外加 species 区分狗。这里限定两代，? 方法交回布尔值，role 给具体称呼。五人顺序得到 father、mother、son、daughter、dog。两个遍历各打印姓名和状态。P3 Q4 另要求全部属性，注意与此处区分。

```ruby
class FamilyMember
  attr_reader :name, :sex, :status, :age, :generation, :species
  def initialize(name, sex, status, age, generation, species = :human)
    @name,@sex,@status = name,sex,status
    @age,@generation,@species = age,generation,species
  end
  def parent?
    @species == :human && @generation == :older
  end
  def child?
    @species == :human && @generation == :younger
  end
  def role
    return :dog if @species == :dog
    return (@sex == :male ? :father : :mother) if parent?
    return (@sex == :male ? :son : :daughter) if child?
    nil
  end
end
fm1 = FamilyMember.new("Lin", :male, :married, 50, :older)
fm2 = FamilyMember.new("Mei", :female, :married, 48, :older)
fm3 = FamilyMember.new("Bo", :male, :single, 21, :younger)
fm4 = FamilyMember.new("An", :female, :underage, 12, :younger)
fm5 = FamilyMember.new("Pip", :male, :pet, 4, :pet, :dog)
family = [fm1,fm2,fm3,fm4,fm5]
family.each { |m| puts "#{m.name} #{m.status}" }
family.each do |m|
  puts "#{m.name} #{m.status}"
end
p family.map(&:role)
```

**English**

I assume a two-generation household. The predicates return booleans and role supplies the specific label. The dog is listed separately.

<a id="p6-2"></a>
#### 概念 1 · OOP 四选答　/　站 7

按题中列表选四个。每段先定义，再给对象及具体行为。下方选四项，如要替换一段，可用继承句 “Inheritance lets a subclass reuse or override behaviour. RugbyGame inherits summary from TeamGame.”

**English**

Polymorphism means that the same message can trigger different behaviour. A Song and a Video can each implement play differently.

Data abstraction represents only the details relevant to a task. A library book can keep its title and loan status while omitting its paper texture.

Duck typing uses an object according to the operations it supports. A player can call play without requiring a particular class.

Modularity divides a program into components with clear responsibilities. A separate CSV reader can change without changing playback.

<a id="p6-3"></a>
#### 概念 2 · 两个 Gem 的功能与例子　/　站 7

先说 Gem 的分发、依赖、安装与加载。用 Nokogiri 解释节点提取，用 ActiveRecord 解释对象映射。后者假定已有数据库连接、Book 模型与表，片段用于说明接口。

```ruby
require "nokogiri"
doc = Nokogiri::HTML('<ul id="cast"><li><a>Ada</a></li></ul>')
names = doc.css("#cast a").map { |a| a.text }

require "active_record"
# Given a configured Book model
titles = Book.where(available: true).map(&:title)
```

**English**

A gem is a packaged, versioned unit of Ruby software. RubyGems can install it and Bundler can coordinate its dependencies. The program loads the library with require.

Nokogiri parses HTML or XML into a tree. For example, a film application can select links inside a cast list and extract their text. Restricting the selector to that list avoids unrelated navigation links. In the example the anchor text is Ada.

ActiveRecord maps tables to Ruby classes and rows to objects. A library can query available books and follow associations such as user.books. The example asks the database for available records and collects their titles. This keeps record access separate from HTML presentation.

### 2024 · 题型示例

<a id="p7-0"></a>
#### 求值 3 · IRB 求值 · 7 小项　/　站 1

按独立题处理。结果列写返回值或首个错误，打印副作用写在过程列。弯引号还原为直引号，保留原题错误。

| 项 | 表达式 | 返回或错误 | 过程 |
| --- | --- | --- | --- |
| a | "hello there big boy" | "hello there big boy" | String，字面量返回自身。 |
| b | 56 | 56 | Integer，旧版材料也会写 Fixnum。 |
| c | 34.00 | 34.0 | Float，显示时多余的零可省。 |
| d | 0.222222354454365 | 0.222222354454365 | Float，按浮点数表示。 |
| e | ["a", "b", "c"] | ["a", "b", "c"] | Array，内部是三个 String。 |
| f | + | SyntaxError | 单独提交缺操作数，IRB 可能等待后续输入。 |
| g | PI | NameError | 未定义顶层常量，Math::PI 才是限定引用。印刷省略号视为后续题目省略。 |

<a id="p7-1"></a>
#### 编程（无题号） · FamilyMember 五个实例　/　站 3

示例要求判定及类型，用 sex 与 generation 组合，外加 species 区分狗。这里限定两代，? 方法交回布尔值，role 给具体称呼。五人顺序得到 father、mother、son、daughter、dog。两个遍历各打印姓名和状态。P3 Q4 另要求全部属性，注意与此处区分。

```ruby
class FamilyMember
  attr_reader :name, :sex, :status, :age, :generation, :species
  def initialize(name, sex, status, age, generation, species = :human)
    @name,@sex,@status = name,sex,status
    @age,@generation,@species = age,generation,species
  end
  def parent?
    @species == :human && @generation == :older
  end
  def child?
    @species == :human && @generation == :younger
  end
  def role
    return :dog if @species == :dog
    return (@sex == :male ? :father : :mother) if parent?
    return (@sex == :male ? :son : :daughter) if child?
    nil
  end
end
fm1 = FamilyMember.new("Lin", :male, :married, 50, :older)
fm2 = FamilyMember.new("Mei", :female, :married, 48, :older)
fm3 = FamilyMember.new("Bo", :male, :single, 21, :younger)
fm4 = FamilyMember.new("An", :female, :underage, 12, :younger)
fm5 = FamilyMember.new("Pip", :male, :pet, 4, :pet, :dog)
family = [fm1,fm2,fm3,fm4,fm5]
family.each { |m| puts "#{m.name} #{m.status}" }
family.each do |m|
  puts "#{m.name} #{m.status}"
end
p family.map(&:role)
```

**English**

I assume a two-generation household. The predicates return booleans and role supplies the specific label. The dog is listed separately.

<a id="p7-2"></a>
#### 概念 1 · OOP 四选答　/　站 7

按题中列表选四个。每段先定义，再给对象及具体行为。下方选四项，如要替换一段，可用继承句 “Inheritance lets a subclass reuse or override behaviour. RugbyGame inherits summary from TeamGame.”

**English**

Polymorphism means that the same message can trigger different behaviour. A Song and a Video can each implement play differently.

Data abstraction represents only the details relevant to a task. A library book can keep its title and loan status while omitting its paper texture.

Duck typing uses an object according to the operations it supports. A player can call play without requiring a particular class.

Modularity divides a program into components with clear responsibilities. A separate CSV reader can change without changing playback.

<a id="p7-3"></a>
#### 概念 2 · 两个 Gem 的功能与例子　/　站 7

先说 Gem 的分发、依赖、安装与加载。用 Nokogiri 解释节点提取，用 ActiveRecord 解释对象映射。后者假定已有数据库连接、Book 模型与表，片段用于说明接口。

```ruby
require "nokogiri"
doc = Nokogiri::HTML('<ul id="cast"><li><a>Ada</a></li></ul>')
names = doc.css("#cast a").map { |a| a.text }

require "active_record"
# Given a configured Book model
titles = Book.where(available: true).map(&:title)
```

**English**

A gem is a packaged, versioned unit of Ruby software. RubyGems can install it and Bundler can coordinate its dependencies. The program loads the library with require.

Nokogiri parses HTML or XML into a tree. For example, a film application can select links inside a cast list and extract their text. Restricting the selector to that list avoids unrelated navigation links. In the example the anchor text is Ada.

ActiveRecord maps tables to Ruby classes and rows to objects. A library can query available books and follow associations such as user.books. The example asks the database for available records and collects their titles. This keeps record access separate from HTML presentation.

<a id="last"></a>
## 十、考前一页速查

| 题眼 | 立刻写什么 |
| --- | --- |
| evaluate | 先看语法和名字，再写 stdout 与返回。print / puts → nil，p x → x。裸名字未定义 NameError，已知对象缺方法 NoMethodError。 |
| 类型和判断 | "5" 是 String，5 是 Integer。只有 nil、false 为假。= 赋值，== 比值，equal? 比身份。case 取首个匹配。 |
| 数组和块 | each 做事，map 换值，select 留原件，inject 传累计。&lt;&lt; 塞一个，concat 接一层。无块 each → Enumerator。yield 运行传入的块。 |
| 类题 | class → attr_reader/accessor → initialize → @字段 → 行为 → end → new → 数组遍历。to_s 交回 String，def self.x 给类调用。 |
| 查找 | 对象单例 → 本类 → 后混入优先 → 父类链 → method_missing。类调用走单例类链。private 裸调，protected 可在合适内部跨同类对象。 |
| 文字题 | 符号 → to_s → sub(/a\z/, "ae") → to_sym。首字母 /\A[aeiou]/i。chomp 去记录尾。&lt;=> 看首差。 |
| chomp 和 strip | `chomp` 只去末尾一个换行（`\n` 或 `\r\n`），空格和制表符都留着：`" hi \n".chomp` → `" hi "`。`strip` 去掉两端所有空白（空格、`\t`、换行）→ `"hi"`。`lstrip` 只去左边，`rstrip` 只去右边，`chop` 无条件删最后一个字符。带 `!` 的版本没改动时返回 `nil`，别写 `s = s.strip!`。读输入用 `gets.chomp`；可能多打空格、要拿来比较时用 `strip`：`"yes \n".chomp == "yes"` 为 false，`strip` 后为 true。 |
| 算题 | 平均 = sum.to_f / count，先防零。Fibonacci 从 [0,1] 追加 n 次，总长 n+2。递归先写 n == 0。 |
| 英文短答 | 定义 + 机制 + 例子。OOP 区分抽象、封装、多态、继承、模块化、鸭子类型。Gems 讲 Nokogiri 选节点、ActiveRecord 查对象。 |
| Rails | 请求 → route → controller → model → view → 响应。多方持外键。migrate 结构，seed 数据。 |
| 交卷 | 核对本卷选做规则。圈 any / only / at least / return / print。检查 end、变量名、例子、空数组、等于 40 的分支。 |
