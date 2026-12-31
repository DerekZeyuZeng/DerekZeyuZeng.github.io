---
layout: single
title: "When Proof Can Be Delegated"
permalink: /thoughts/when-proof-can-be-delegated/
author_profile: true
---

[All Thoughts]({{ '/thoughts/' | relative_url }})

[中文](#chinese) · [English](#english)

<div lang="zh-CN" markdown="1">

## 当证明可以被委托：论数学的理解价值与数学共同体的异化 {#chinese}

请你先设想一件事。

一台机器在几秒钟内交给你一份证明，证明了你多年未能解决的一个命题。一套独立的，绝对可信的程序已经逐步核对过它，确认其中的所有推理步骤全部正确。并且你有能力跟随证明的写作确认在每一步现有的信息足以正确的完成推理，但你无法理解其中具体构造的目的和动机所在，也不了解为什么他应当被认为是“自然的“。现在请回答：充分理解这份由AI提出的证明是否依旧重要？

一个可以预期的想法是我们不必继续阅读并寻求对这份证明的理解：既然结论是正确的，甚至会的结论的方式是廉价的，那么亲自理解便也只是多余的浪费了精力。我们想认真对待这条理由，并且指出，它若成立，所推出的远多于说出它的人所愿意接受的。这个问题并不新，1976 年四色定理借助计算机完成证明时，数学界已经争论过它；新的只是规模。我们不评估任何具体系统此刻能做什么。下面的论证不依赖任何关于机器能力限度的断言，即使机器能做到人们所想象的一切，它依然成立。

本文的中心可以归结为一句话：数学所主张的价值，是使人获得审查、推广和修正自身推理的能力；这种能力存在于人之中，无法转手，也难以归功于某个人；而数学共同体用来承认贡献的制度，偏好的恰恰是能够转手、能够归功、能够排序的成果。 这一错位长期存在而不显眼，因为在过去，后者大体能够代表前者。AI 生成证明的能力使二者分开，错位于是无法再被回避。

全文的论证按以下顺序展开，前后步骤之间存在逻辑依赖性：

1. 数学是理性对自身推理方式的研究；它的结论都是条件式的（第一至三节）。
2. 因此，亲自理解数学的价值不在于持有结论，而在于一种判断能力：判断结论依赖什么、在何处失效、受到质疑时如何修正。这种能力不能委托（第四节）。
3. 一个以独立判断为前提的社会，必须使这种能力普遍可得；数学是培养它最清晰的场所，因此应属于普遍教育（第五节）。
4. 这种能力及其传播，在性质上分散、缓慢、难以归属；而承认制度依赖可辨认、可归属、可排序的信号。数学共同体的三重偏离，都是这一错位的表现（第六至九节）。
5. 当制度信号成为研究者安排工作的依据，信号便反过来支配目的，即异化；它不需要任何人的恶意（第十节）。
6. AI 使“解出难题”这一信号与“获得理解”这一目的彼此分离；共同体由此必须明确选择它要奖励什么（第十一节）。

我们无意于将今日数学界所面对的问题归咎与任何人。下文中所描述的偏离，多半发生在每个人都真诚珍视数学的情形之中，这正是它值得认真对待的原因。我们关于数学共同体的判断带有诊断性质，其经验细节需要另行考察；我们论证的是它们与数学自身所主张的价值之间的关系。文末，我们会向几类读者提出具体的请求。

### 一、几个词的用法

关于数学与理解的讨论，常因用词含混而各说各话。下面几个词在全文中只按这里的意思使用。

第一层抽象：人从对自然与社会现象的观察中形成解释性理论的过程。它的研究对象是现象，例如行星的运行、疾病的传播、价格的涨落。

数学：第一层抽象之上的一切更高层次的抽象活动及其理论成果，其研究对象是结构与推理本身。这是为本文论证而作的界定，不是对“数学”一词全部用法的规定。它的分界在研究对象，不在抽象程度：一门高度抽象的物理理论，只要研究的仍是现象，就属于第一层；一个具体的计算，只要追问的是某一推理在何种条件下成立，就属于数学。

结论与根据：一个结论是一个被断言的命题；它的根据，是使它得以成立的条件，以及从条件到结论的推理。一份证明同时呈现结论和根据，但持有一份证明并不等于把握其根据。

理解：说某人理解一个结论，是指他至少能做到三件事：(a) 指出它依赖哪些条件；(b) 判断当条件改变时，它是否仍然成立，或者应当怎样修改；(c) 在它受到质疑时，给出回应，或者据理修正它。这是一个能力意义上的定义，有程度之分，不要求当事人能够独立地发现这个结论。我们不声称它穷尽了“理解”一词的全部含义，只声称它是下面论证所需要的那部分。

委托：把一项认知任务交给他人或机器完成，自己采纳其结果。委托在多大程度上合理，取决于委托者能否判断受托者是否可靠。

代理指标：一个可观察的信号，人们用它来估计某个难以直接观察的目的是否达成。例如，用“解决了某个公认难题”来估计“推进了理解”。代理指标有用的前提是，它与目的在通常情况下同时变化。

数学共同体：从事数学研究与教学的人，以及塑造他们工作条件的机构，包括院系、期刊、学会、资助与评奖机构，还有以数学成绩进行选拔的教育制度。当我们说共同体“偏离”了某种价值，指的是这些机构所奖励的东西与它所宣称的价值不一致，而不是说其中的个人背弃了这种价值。

### 二、数学：对推理的推理

第一层理论被使用时，人们会发现，不同对象可以有共同的结构，为一类问题建立的推理可以原样用于另一类问题。弹簧的振动、单摆的小幅摆动与电路中电荷的振荡，是三种物理上全然不同的现象，却满足同一个方程；对这个方程推出的结论，因此同时适用于三者。又如，为判断高次方程能否用根式求解，人们研究方程诸根的置换，从中抽出了“群”的结构；这一结构后来出现在晶体对称性的分类与粒子物理之中，而这些领域与解方程本无关系。

数学开始于这样一个转向：结构与推理本身成为研究对象，问题从“事物是怎样的”变成“这个论证依赖哪些条件？在什么样的改变之下，它仍然成立？”平行公设的历史是这一转向的典型。在欧几里得的体系中，第五公设比其余公设复杂得多，两千年间屡有人试图从其余公理推出它，均告失败。十九世纪，波尔约与罗巴切夫斯基各自发展出以另一条陈述替代它的几何；其后，贝尔特拉米、克莱因、庞加莱给出模型，证明只要欧几里得几何是一致的，这种新几何也是一致的，因此第五公设不可能从其余公理推出。这一结果没有增加任何关于空间的观察，它所增加的，是关于一个论证依赖什么的知识。

数学与第一层抽象之间的关系是双向的。数学最初从解释世界的实践中取得材料：微积分成形于对运动和切线的研究，傅里叶分析起源于对热传导的计算。而已经形成的数学，又不断呈现出新的现象与联系，成为进一步抽象的对象：康托尔对三角级数唯一性的研究把他引向点集，再引向无穷集合的理论，后者完全出于数学内部的问题，却成了现代数学的通用语言。因此，数学作为整体根植于人类认识世界的活动，而其中的分支可以完全出于数学内部的问题而产生。这一描述对数学对象以何种方式存在不作表态；它只排除两种说法：每个分支都必须有经验的来历，或者数学整体可以与认识世界的活动无关。

人们常说，数学是人类理性思考所达到的最高抽象层次。这句话容易被读成一种等级宣称，仿佛数学比其他知识更高贵。我们取它的另一种、更可辩护的读法：“最高”指的是对象的层次，而非价值的高低。在数学里，理性以自己形成和运用理论的方式为对象，而这一研究本身又可以再成为研究对象，因此不存在一个更高的、数学够不到的层次。二十世纪的元数学使这一点变得清楚：Hilbert 的证明论把“什么是可证明的”变成数学对象；哥德尔证明，任何公理可以被有效列出、足以表达初等算术的一致形式系统，都存在它无法证明的算术真命题。理性以这种方式认识到自身的界限，这一认识本身就是反思性抽象的成就。

这一节为后文提供的前提只有一条：数学的核心产物不是一批被断言的命题，而是关于“什么依赖什么”的知识。

### 三、条件性：为什么正确的结论还不够

在这幅图景中，归纳与演绎的作用可以说得很确切。归纳使人辨认出可能通用的结构，它给出的是猜测，可能出错。演绎使人确定，在给定条件下能推出哪些结论，它给出的是保证，但这个保证有条件：条件成立，则结论成立。因此，一切数学结论在逻辑形式上都是条件式的，即便其条件常常被省略不写。

由此可见，任何一次把数学用于世界的过程，都包含两个性质不同的步骤：

1. 推导：确认在条件 P 下可以推出结论 Q；
2. 适用判断：确认在所关心的对象上，条件 P 确实成立（或近似成立，而且 Q 对这种近似不敏感）。

“三角形内角和等于 180°”在平行公设成立时为真；物理空间是否满足这个前提，几何本身无法回答。在广义相对论里，空间的几何随物质分布而弯曲，大尺度上的三角形内角和可以偏离 180°。一个假设诸事件彼此独立的风险模型在危机中失效，错误通常不在推导，而在于对“独立”这一条件的适用判断。物理学家维格纳曾把数学在自然科学中的成功称为“不合理的有效性”。条件性的视角并不消解这种惊奇，却说明了成功与失败的落点：被应用的总是附有条件的结论，应用的成败取决于条件在对象领域中是否成立。

这两个步骤与机器的关系并不对称。推导可以逐步检查；形式化证明检验器已经能够机械地确认一份形式化证明的每一步都合乎规则。适用判断则不同，它至少要求两样东西：对对象领域的了解，以及知道结论具体依赖哪些条件。后者正是上一节所说的数学的核心产物。

即便在数学内部，同样的不对称也存在。设想最好的情形：一份机器生成的证明通过了形式化检验。检验器所确认的是，“某个形式化陈述在某套形式公理下可以推出”。至于这个形式化陈述是否准确表达了人们原本想问的问题，定义有没有写偏，边界情形有没有被悄悄排除，结论对人们关心的对象意味着什么，这些都在检验器的职责之外，只能由能够理解这份证明的人来判断。我们把这一点概括为：形式化可以担保推导，不能担保适用；可以担保正确，不能担保它回答的是我们想问的问题。

于是，开头的问题可以收紧为：当推导可以被廉价地供给和检验，留在人这里、而且不能被供给的，是什么？

### 四、理解为什么不能交给别人

先承认反方理由中正确的部分。现代知识建立在分工与信任之上。哲学家哈德维格（John Hardwig）1985 年指出，在许多领域里，相信他人的证词不仅不可避免，而且常常就是理性的做法，因为没有人能亲自核实自己所依赖的全部知识。数学自身也不例外：有限单群分类定理的证明分散在数百篇论文中，篇幅以万页计，几乎没有人逐步核对过全部，许多工作仍然以它为基础。所以我们不主张每个人都应当亲自证明他所使用的每一个定理，也不认为依赖他人是一种缺陷。

需要分清的是三项不同的任务：

1. 采纳一个结论；
2. 判断这种采纳是否有根据，即受托者是否可靠、结论是否适用于手头的问题；
3. 在根据受到质疑时，重新审视并修正自己的结论。

第一项可以委托。第二、三项可以部分委托，却不能完全委托，理由如下。假设我把“判断某个来源是否可靠”也交给另一个来源，那么我必须判断这第二个来源是否可靠。如此追溯下去，这条链总要在某处终止于我自己的判断；否则，我的采纳就没有任何根据，只是一次碰巧没有出错的盲从。因此，委托可以减少我需要亲自判断的地方，但不能使这种判断完全消失。

这个结论还需要补上一步：仅仅“必须由我判断”还不够，判断还要有质量可言。判断一个来源是否可靠，至少需要知道一个好的根据大致是什么样子，知道什么样的缺口是致命的、什么只是表述上的省略，知道一个结论在哪里容易失效。这种知识从哪里来？我们的经验性主张是：它主要来自亲自给出过根据、亲自被质疑过的经历。一个从未经历过“这一步为什么成立”的人，面对一份证明或一个专家意见，只剩下服从权威和凭印象信任两种选择。这一点可以在教育中被检验，我们乐于看到它受到检验。

回到第一节对“理解”的定义，可以看出：理解所包含的三种能力，即指出依赖条件、判断条件改变后的后果、回应质疑，恰好就是上面第二、三项任务所需的能力。这就是本文的核心命题：亲自理解数学的价值，在于由此获得审查、推广和修正自身推理的能力；结论可以转手，这种能力不能。 柏拉图在《美诺》中说过一个相近的意思：真意见固然有用，却不肯久留，直到被对原因的推理拴住，才成为知识。被拴住与否，差别不在命题本身，而在持有者面对质疑时能做什么。

现在可以准确地说出，开头那条理由推出了什么。它的形式是：“如果一个判断的正确结果可以由他人或机器提供，那么亲自理解其根据就没有意义。”这个前提没有提到数学，它适用于一切可以委托的判断：医疗、法律、财务，以及对公共事务的判断。接受它，就等于接受：只要有可靠的供给者，人可以放弃上面第二、三项任务。而我们刚才论证了，这两项任务不能被完全放弃，否则一切采纳都失去了根据。所以，这条理由要么是错的，要么证明得太多：它在否定数学理解价值的同时，也否定了一切独立判断的价值。康德在回答“什么是启蒙”时描述过这种状态：有一本书替我理解，有一位牧师替我凭良知判断，有一位医生替我决定饮食，我便无须亲自费心；他称之为不成熟。今天，书、牧师和医生的位置可以换成各种系统。问题不在依赖本身，而在于依赖是否仍然处在依赖者自己的审查之下。

### 五、从个人的能力到普遍教育

上一节的结论是关于个人的。从它到“数学应当属于普遍教育”，还需要两个前提，我们把它们明确写出来。

前提一（规范性的）：一个社会若要求其成员独立地作出判断，例如权衡证据、评估专家意见、对公共事务表态，就有义务使作出这种判断所需的能力普遍可得，而不只是让少数人拥有。否则，“独立判断”对多数人而言只是一个空洞的要求。这个前提是规范性的，我们不打算在这里为它全面辩护；我们只指出，凡是珍视独立判断的社会，在其他场合实际上都已接受了它。

前提二（关于数学的）：在所有可以培养这种能力的领域中，数学是根据最完整地摆在桌面上的一个。在一个几何证明面前，学生不需要相信教师的资历：每一步要么成立，要么不成立，任何人都可以指出哪一步有问题，而且这一指认可以被所有人核对。历史、科学和伦理的讨论同样能培养独立判断，但它们的根据部分取决于经验证据和价值判断，难以在课堂上被每个学生完整地核对。这并不意味着数学是唯一的途径，只意味着它是最清晰的一条：在数学里，学生最容易亲身体验“我自己看出来了，而且我能说服别人”是什么样子。

由前提一、前提二和上一节的核心命题，可以推出：一个珍视独立判断的社会，有理由把数学纳入普遍教育；而这种教育的目的，是让每个人都有机会学习如何形成判断、说明根据，并在根据受到质疑时重新审视自己的结论。 注意这个结论的范围：它支持的是一种特定的数学教育，并不支持一切以数学为名的教育。

柏拉图在《美诺》中留下了这种教育的一个原型。苏格拉底在地上画一个正方形，问一个从未学过几何的奴隶男孩：怎样得到面积加倍的正方形？男孩先说把边长加倍，在被引导着看到面积变成了四倍之后，又试了另一个长度，仍然不对，最后承认自己不知道；随后，在追问中，他看出应当以原正方形的对角线为边。无论如何看待柏拉图借此要论证的回忆说，男孩所经历的过程都是真实的：猜测，被反驳，困惑，修正，亲自看出。拉卡托斯（Imre Lakatos）在 <em>Proofs and Refutations</em> 中以多面体的欧拉公式为例指出，数学自身的发展同样如此：猜想、证明、反例、对命题或概念的修正，循环往复。普遍的数学教育，就是让每个人都经历一次这样的过程。

由此还可以得出一个推论，它对后文很重要：如果数学教育主要训练的是在限定时间内复现步骤，它就没有提供上述结论所要求的东西。 这种训练也许有别的用途，但它不能借普遍教育的理由来为自己辩护。

### 六、可辨认性：三重偏离的共同根源

前五节确立了数学所主张的价值：使人获得理解，即审查、推广和修正推理的能力，并使这种能力在人与人之间传递。现在要问：一个以此为价值的共同体，应当承认什么样的贡献？它实际上承认的又是什么？

先看这一价值本身的三个性质。

1. 分布性：理解存在于具体的人之中，而不是存在于论文里。一项工作带来的理解，散布在所有因它而理解了某件事的人身上。
2. 迟滞性：一项工作带来了多少理解，往往要在许多年后，当别人借助它做成了别的事时，才显现出来。
3. 难以归属：一个人的理解通常来自许多人的工作，包括教师、教材作者、提出关键概念的人、举出反例的人，很难说清其中哪一份归功于谁。

再看任何承认制度都需要的东西。招聘、晋升、评奖、资助和升学选拔，都要在有限的时间内，对具体的个人作出比较。它们因此需要这样的信号：在决策时可辨认，能够归属于个人，并且可以排序。

两组性质几乎逐项相反。于是，承认制度不得不使用代理指标：选取与理解相关、但比理解更容易辨认、归属和排序的信号来代替它。这本身并不是错误；任何制度都离不开代理指标。代理指标的使用要合理，需要满足一个条件，即第一节所说的：在制度实际使用它的范围内，它与目的通常同时变化。 当这个条件不成立，而制度仍然依据代理指标分配机会，我们就说制度偏离了它所主张的价值。

本文所说的三重偏离，就是这一普遍机制在三个地方的表现。下表列出它们的对应关系，后面三节逐一展开。

| 偏离 | 被奖励的信号 | 它原本要代表的价值 | 二者在何处分离 |
| --- | --- | --- | --- |
| 一、把人排序 | 个人在限时测验中的数学表现 | 人人可以获得的理解能力 | 当信号被当作人的总体位阶，并用于分配与数学无关的机会 |
| 二、无人承认的中介 | 可归属于个人的研究产出 | 理解在人与人之间的传播 | 教学、阐释与传播使他人理解，却不产生可归属的成果 |
| 三、解题取代理解 | 公认难题的解决 | 理论与联系带来的新理解 | 解题可以不带来可传递的理解；理解也可以不以解题的形式出现 |

这个框架有一个好处：它不需要假设任何人怀有恶意或傲慢，只需要假设人会对自己所处制度的激励作出合理的反应。它也给出了一个检验标准：要判断某种做法是否属于偏离，只需问它奖励的信号在当下是否仍然与理解同时变化。

### 七、偏离之一：把人排序

数学的普遍性，说的是一个思想可以超出它产生的领域，为经验不同的人所理解和运用。抽象的意义正在于此：一个结构被抽离出来，就是为了不再依赖产生它的那些特殊情形。由此，数学的内容具有原则上的开放性：任何人只要愿意循着步骤去理解，就能理解它。

然而，一部分数学家把从事抽象工作的能力，看作个人智力优越的凭据。这里有一个推理上的滑动，值得把它写出来：

- 前提：某人在数学活动中表现出色。
- 隐含的中间步骤：数学表现是一般智力的可靠标志，而一般智力决定人的总体价值或位阶。
- 结论：此人在总体上优于他人。

中间步骤至少包含两个独立的断言，二者都未经论证，第二个更与本文第五节的前提相冲突：如果独立判断的能力应当人人可得，那么它就不能同时被用来把人分为高下两等。更直接的问题是，这一推理混淆了内容的普遍性与能力的排他性。一个思想向所有人开放，并不意味着产出它的能力是少数人的标志；即便是后者，它也只说明在一种活动中的分工与所长。况且，任何数学家所使用的抽象，绝大部分是前人造好的，个人天才的叙事本身就不符合数学的实际工作方式。

这种混淆有很长的谱系。在柏拉图那里，两种倾向并存：《美诺》中的奴隶男孩表明数学思考向所有人开放；而在《理想国》第七卷的教育方案中，算术与几何既是使灵魂转向理智的训练，又是检验并挑选适合学习辩证法、进而担任统治者的人的手段。数学在这里既是通向理性的阶梯，又是划分人的栅栏。

今天的教育制度广泛借助数学成绩筛选学生，使这一张力获得了制度形态，并形成一个自我强化的循环：数学成绩越被用来排序，“数学好”就越容易被读作“聪明”；被这种排序选出来的人，越容易相信这一读法；社会对数学才能的崇拜，又反过来巩固了排序本身。按照第六节的标准，偏离发生在这里：作为一项特定活动中的表现指标，数学成绩可以是合理的代理；一旦它被当作人的总体位阶，并用于分配与数学无关的机会，它就不再与它原本要代表的东西同时变化了。

这一偏离还有一个认识上的代价，它直接违背了第五节的推论。当数学成绩主要用来排序，教学便倾向于可以快速评分的程序性题型，学生学到的是在限定时间内复现步骤，而不是追问根据。许多人由此得出“我不是学数学的料”的结论；他们退出的不只是一门课，而是形成和检验判断的那种经验。

为避免歧义，我们说明这一节不主张什么：不否认人在数学上的禀赋有差异；不否认某些岗位需要选拔数学能力；不主张降低严格性。严格是对论证的要求，而不是对人的筛选。我们质疑的仅仅是两件事：把一种活动中的表现差异读作人的总体位阶；以及让这种表现成为通向其他机会的总闸门。

### 八、偏离之二：无人承认的中介

数学内容在原则上的开放性，并不会自动变成事实上的可得性。一个思想要从一个领域走到另一个领域、从一代人走到下一代人，必须有人把它转化成对方能够进入的形式，并一遍遍地讲清楚：在课堂上，在教材里，在综述中，在公众面前。我们把这些工作统称为中介。按第五节的论证，普遍教育是数学价值得以实现的条件；中介则是普遍性从原则走到事实的唯一途径。因此，中介不是数学的附属事务，而是数学所主张的价值本身的一部分。

但按第六节的分析，中介恰恰是最难被承认制度看见的那类贡献：它的成果是别人的理解，具有最充分的分布性；它的效果要在学生多年后的工作中才显现，具有最充分的迟滞性；它所促成的成果以别人的名字发表，最难归属。于是可以预期，也确实可以观察到：在许多地方，教学法不属于数学博士训练的正式内容；一部好教材、一场面向公众的讲座，在评价中的分量往往远不如一篇论文。数学界承担着公共教育与知识传播的责任，却未能为长期从事这些工作的人提供相称的训练、时间与职业认可，这些工作因此过度依赖少数人在研究任务之外的额外投入。

这一偏离有两个后果，都可以从上面的分析中推出。

第一个后果：机会取决于位置。 许多研究方法与判断，例如什么问题值得做、一个证明的实质在哪里、何时可以信任一个直觉，主要通过个人师承传递。哲学家波兰尼（Michael Polanyi）把这类知识称为“默会知识”：我们知道的多于我们能说出的。我们不认为这类知识可以完全写成文字，但它的相当一部分可以被说出来，只是没有人被鼓励去做这件事，因为做了也不会得到承认。结果，能否进入特定的学术圈子，实际上影响了一个人能学到什么。普遍性在原则上向所有人开放，在事实上却取决于谁坐在谁的身边。

第二个后果：重要性缺少外部检验。 当中介工作不受重视，数学家也就很少需要在缺乏共同专业背景的听众面前，说明自己的工作为什么重要。而这种说明是对理解的一种检验，它迫使人区分哪些是工作的实质、哪些只是行内的习惯，哪些问题的重要性来自数学本身、哪些只来自圈子的风气。缺少这种检验，“重要性”便由一个彼此熟悉的圈子来裁定，这个圈子的判断不曾受到外部的追问。

瑟斯顿在 1994 年的文章中提出过一个标准，大意是：我们所做的工作，是否使人们能够更清楚、更有效地理解和思考数学。按照这个标准，中介不是对研究的“服务”，而是研究目的的直接实现；把它当作服务，在认识上是一种误判。

### 九、偏离之三：解题取代理解

第三重偏离要从一份著名的清单说起。1900 年，Hilbert 在巴黎国际数学家大会上作了以二十三个问题闻名的演讲。同一篇演讲里有两个主张。其一是统一的愿景：他不愿看到数学分裂成彼此隔绝的分支，认为数学是一个其生命力取决于各部分联系的整体，并期待数学家在研究重要问题的过程中发现分支之间的联系。其二是可解的信念：每一个明确提出的数学问题都能得到解决，数学中没有“不可知”。

我们的论点不是说 Hilbert 的清单损害了数学，它对二十世纪数学的推动是公认的；也不是说解决难题没有价值。我们的论点是：问题清单作为一种形式，使上述两个主张在承认制度中变得不对等，而这种不对等的效应，与第一个主张所表达的愿景相反。

理由在于形式本身。问题清单把开放的探索切分成可以命名、计数和归功的单位。用第六节的三个标准来比较四种贡献：

| 贡献 | 何时可辨认 | 能否归属于个人 | 能否排序 |
| --- | --- | --- | --- |
| 解决一个公认难题 | 解决之时，终点明确 | 通常可以 | 可以，按问题的声望 |
| 建立一套理论 | 多年之后，看它被如何使用 | 往往是集体的，难以归属 | 难 |
| 揭示领域间的联系 | 一旦被接受，便显得理所当然 | 可以，但其价值常被低估 | 难 |
| 传授一个思想 | 体现在他人后来的工作中 | 几乎不能 | 几乎不能 |

解决一个获得公认声望的问题，在三个标准上都占优。因此，它成了比建立理论、揭示联系或传授思想更容易辨认，也更容易归功于个人的成就。此后的各种问题清单，乃至附有奖金的“千年大奖问题”，都延续并加强了这一形式：清单告诉人们什么值得做，奖金告诉人们做成之后能得到什么。

需要承认，问题传统也产生过 Hilbert 所期望的结果。为证明韦伊猜想而发展的上同调理论，为证明费马大定理而展开的椭圆曲线模性工作，都远远超出了它们最初所服务的问题，改变了代数几何与数论。但这些例子恰好支持我们的区分：长久改变数学的，是为解决问题而发展出的理论与联系；问题本身是这些理论诞生的契机，而不是它们的价值所在。公共叙事与职业评价却常常把这一切压缩成解题者的名字。

按第六节的标准，偏离出现在“解题”与“理解”分离之处，而这种分离有两个方向。一个方向是，有理解而没有解题：一项工作建立了理论或揭示了联系，却没有解决任何有名的问题，因而难以被承认。另一个方向是，有解题而没有可传递的理解：一个难题被解决了，但解法没有提供任何可以被他人吸收、用于别处的东西。在 AI 出现之前，第二个方向并不常见，因为解决真正困难的问题，通常需要人发明新的概念。下一节和第十一节将说明，这两个方向分别对应异化和 AI 带来的新局面。

### 十、异化：代理指标何时开始支配目的

至此，三重偏离都已被描述为代理指标与目的之间的分离。但分离本身还不是最严重的问题，代理指标总会在某些情形下失准。问题在于，当代理指标被用来分配机会，它就会改变人们的行为，而行为的改变又会进一步加大分离。这一节说明这个过程。

我们在这里按如下意义使用异化一词：一种由人建立、用来服务某个目的的手段，变成了人们安排行动的依据，以致这个目的反而退居次要，甚至被遗忘。在数学共同体中，承认制度原本是为了辨认哪些工作推进了理解；当研究者不得不依据承认制度的信号来决定把时间和精力投向何处，问题被选择的理由，就从“它能带来理解”变成了“它的成果能被辨认”。尺度开始支配它本应衡量的目的。

麦金泰尔（Alasdair MacIntyre）对实践的内在利益与外在利益的区分，可以使这一点更准确。内在利益只能在从事某种实践的过程中获得，在数学中就是洞见与理解的深化；外在利益，如声望、职位、奖金，则可以经由多种途径取得。他举过一个例子：一个孩子起初为了糖果才肯下棋，只要糖果是唯一的理由，她就有理由在不被发现时作弊；直到她在棋局本身中找到了乐趣，作弊才失去意义。实践离不开机构，而机构必然经营外在利益，因此总有侵蚀实践的危险。

这一过程不需要任何人的恶意，可以用一个简单的推理说明。设想一位真诚热爱数学的年轻研究者面临两种选择：一是攻一个公认的难题，成功的概率低，但成功了便一目了然；二是花几年时间把两个领域间模糊的联系理清，写成他人能够学会的语言，价值可能更大，却难以归属于他。如果他的下一份职位取决于评审者在决策时看得见什么，那么在其他条件相同时，选择前者是合理的，选择后者则需要承担额外的风险。当所有研究者都处于同样的处境，个人的合理选择加总起来，就是整个学科的工作重心向可辨认的成果倾斜，而被系统地冷落的，正是 Hilbert 所期望的那类工作。这是一种结构性的失败，而不是道德上的失败。它与常被概括为古德哈特定律的现象同构：一项指标一旦成为目标，就不再是好的指标。

异化还有一个后果，使它难以从内部被察觉。一个学科越依赖自己的承认制度来说明自身的价值，就越难检验这套制度是否仍然忠实于它要辨认的东西，因为检验所需要的标准，正是由这套制度提供的。在平常的日子里，代理指标与目的之间的距离不会显露出来；它需要一次外部冲击，才会暴露。

### 十一、AI：代理与目的的分离

AI 大规模生成证明的能力，就是这样一次外部冲击。它没有制造上面描述的偏离，而是撤去了遮蔽这些偏离的条件。

“解决了多少难题”之所以能长期充当数学价值的代理指标，是因为第六节所说的条件大体成立：在人类数学家那里，解决一个真正困难的问题，通常需要发明新的概念与方法，而这些概念与方法随后被他人学习、吸收，成为公共的理解。解题与理解因此通常同时变化，二者的区分在日常评价中显得多余。上一节结尾指出的第二个方向，即“有解题而没有可传递的理解”，在那时只是少见的例外。

当机器也能满足“解出难题”的标准，而它的解法不必然产生人能够吸收的东西，这一条件就不再成立了：解题的数量可以增长，理解却未必随之增长。按第六节的标准，这时继续以解题为主要信号，就构成了明确的偏离。一个长期以攻克难题的数量向社会说明自身价值的学科，于是不得不正面回答一个它在日常评价中很少认真对待的问题：一项工作究竟使谁获得了何种新的理解？

由此可以区分两种前景。在第一种前景中，机器生成的证明越来越多地超出人能跟随的范围，定理在增加，理解却没有，数学的产出越来越多地成为无人理解的知识，这是 Tymoczko 在 1979 年讨论四色定理时的担忧的放大版。在第二种前景中，机器成为人理解的工具：提供例子与反例，检索被遗忘的文献，核对冗长的计算，列出一个猜想依赖的引理，使人能够更快地走得更远。两种前景在技术上都是可能的。哪一种成为现实，并不由机器单独决定，而在很大程度上取决于共同体奖励什么：形式化验证使正确性不再稀缺之后，稀缺的是理解；一个继续只奖励“证明了”的制度，会把共同体推向第一种前景，一个奖励“使人理解了”的制度，才会为第二种前景创造条件。

“理解”是否太模糊，无法作为评价的对象？第一节已经给出了一个可操作的定义，由此可以提出几个具体的问题：这项工作是否说明了结论为何成立，而不只是确认它成立？是否让他人得以解决原先无从入手的问题？是否揭示了原本分离的领域之间的联系？是否使这些思想可以被不具备同样背景的人学到？这些问题并非新的发明，它们早已隐含在审稿意见、奖项评语与同行议论之中，例如“这篇论文改变了我们思考某个问题的方式”。需要做的，是把它们从非正式的评价提升为正式评价的一部分。

但这里必须避免一个显而易见的陷阱：用一个新的指标来替代解题数量。按第十节的分析，任何指标一旦成为目标，都会重演同样的过程。因此我们主张，上面这些问题应当保持为需要论证的判断，而不是可以计数的指标：要求提名者与评审者用文字说明，一项工作使谁、在什么意义上理解了什么，并让这些说明本身接受同行的审查。这样的判断仍然可能出错，但它的错误是可以被争论、被纠正的，而一个计数的错误往往不会被人注意。

### 十二、反驳与回应

一个论证的强度，取决于它对最有力的反驳作何回应。我们预见到以下几种，并指出每一种针对的是论证中的哪一步。

反驳一（针对第四节）：理解是奢侈品。 科学与工程需要的是正确的结论，时间有限，分工是理性的。回应：我们已经接受了分工，不要求任何人理解他所使用的每一个结论。第四节论证的是一个更弱的命题：判断采纳是否有根据的能力，不能完全委托。当结论由机器大量供应，这种能力的需求增加而不是减少，因为需要被判断的东西更多了。普遍的数学教育并不是要让每个人都成为审查者，而是让社会对审查者的信任成为有根据的信任。即使机器将来能把每个证明讲解得清清楚楚，这一点也不会改变：讲解可以被供给，但只有被一个能够追问它的人读到，讲解才会转化为理解。

反驳二（针对第七节）：用数学来筛选，既有效率又相对客观。 回应：我们不否认数学表现可以用来选拔需要数学能力的岗位，那是在信号与目的同时变化的范围内使用代理指标。我们反对的是把它用作通向一切机会的总闸门。这种用法的效率，是以第五节所说的那种教育为代价换来的：一门主要用于排序的课程，其教学会被排序的需要所塑造。还要指出，限时测验所测的只是数学能力的一部分；把它当作总闸门，也会把以其他节奏和方式思考的人排除在数学之外，这对数学本身是损失。

反驳三（针对第九节）：著名问题是数学进步的引擎。 回应：第九节已经说明，我们不主张取消问题，也承认问题传统产生过最好的成果。问题是路标，不是目的地。我们要求的只是：使问题所催生的理论与联系，在评价中获得与解题本身至少同等的位置；使一位建造了理论却没有解出任何著名问题的人，不必为了职业而把自己的工作包装成别的样子。

反驳四（针对第十一节）：“理解”太模糊，“是否解决”才客观。 回应：“已解决”的客观性是有限的。哪些问题值得被称为重要，本身就是一个关于它们将带来何种理解的判断；Hilbert 挑选这二十三个问题，所依据的正是他对它们能推动什么的判断。一份看似客观的问题清单，是凝固了的关于理解的判断。回避这种判断，并不能消除它，只会使它以未经检验的方式继续起作用。此外，第一节给出了理解的可操作定义，第十一节给出了把它纳入评价而不把它变成指标的方式。

反驳五（针对全文）：这不过是数学家在为自己的职业辩护。 回应：这个怀疑是正当的，值得回答。第四、五节的论证依赖的前提是独立判断的价值，而不是数学家的职业利益；第七至十一节的结论首先要求改变的，正是数学界现有的承认方式，包括许多数学家从中受益的那一部分。如果你认为其中某一步确实出于行业的自利，请指出是哪一步，这正是本文所说的、亲自检验一个论证的方式。

### 十三、我们的请求

如果以上论证成立，改革就必须同时落实在两个层面上。只改变价值判断而不改变工作的组织方式，改革会停留在口号上：人们称赞教学与传播，却继续用不给时间、不给职位的方式惩罚做这些事的人。只改变组织方式而不改变价值判断，往往只是用新的指标替换旧的指标，而按第十节的分析，新指标同样会反过来支配目的。我们的目标可以用一句话表述：使建立理论、沟通领域、传授思想与开展公共教育的人，能够因这些贡献获得持续的支持；也使每个学生都有充分的机会，亲自经历形成和检验数学判断的过程。

下面的请求按第六节的三重偏离组织，每一条都针对一处代理指标与目的的分离。

针对把人排序（第七节），对教育者和考试设计者： 请避免让数学成绩成为划分学生等级的单一尺度，至少不要让它成为通向与数学无关之机会的总闸门。请设计这样的教学与评价：学生被要求提出猜想、检验反例、说明理由，并在受到质疑时修正自己，而不只是在限定时间内复现步骤。请让每一个学生，而不只是少数被认定有天赋的学生，都有机会经历这个过程；并为教师提供相称的训练和时间，因为一个只被要求赶进度的教师，无法带领学生做这件事。

针对无人承认的中介（第八节），对院系、学会、期刊和资助机构： 请为长期从事教学、阐释与公共教育的人提供稳定的职位、训练和职业认可，使这些工作不必依赖个人在研究之外的额外投入。请把高质量的综述、教材与公共讲述算作研究成果的一种，而不只是副产品。请鼓励把主要靠师承传递的判断尽可能写下来、讲出来，向圈子之外开放；并鼓励研究者定期向不具备共同背景的听众说明自己的工作为什么重要，把这当作对自身理解的检验。

针对解题取代理解（第九节），对研究者和负责评价的人： 在招聘、晋升、评奖和经费评审中，请把建立理论、揭示联系、使他人能够学会，当作需要论证、也值得奖励的贡献。请让提名与推荐材料用文字回答：这项工作使谁、在什么意义上理解了什么？当“解决了一个著名问题”成为材料中最醒目的一行时，请再追问一句：它之所以重要，是因为带来了什么理解。

针对 AI 带来的分离（第十一节），对使用 AI 的研究者： 当机器参与了证明，请同时提供人能够读懂的说明，指出它依赖什么、形式化的陈述与原本想问的问题是否一致；请把形式化陈述的核对与解释看作工作本身，而不是机器完成之后的杂务。

对每一个学过数学的人， 尤其是那些曾被告知自己“不是学数学的料”的人：你当时被拒绝的，也许只是一种计分方式，而不是你形成判断、要求理由的能力。请继续向任何对你说“结论是对的，不必问为什么”的人要求一个理由；也请要求数学家把他们的理由说给你听。这既是我们对你的请求，也是我们对自己的要求。

### 结语

回到开头的思想实验。机器交给你的那份证明，是否成为你的数学的一部分，取决于你能否说出它依赖什么，能否判断条件改变时它是否仍然成立，能否在它受到质疑时回应或修正它。这三件事不能由机器替你完成，正如它们不能由任何权威替你完成。

第一层抽象，是理性对世界的理解；数学，是理性对自身推理方式的理解。一个以后者为志业的共同体，它的承认制度若只看见能够转手、能够归功、能够排序的东西，就会系统地忽略它自己所主张的价值。AI 并没有制造这一错位，只是让它再也无法被忽视。我们相信，这个共同体有能力做出选择：不是因为机器逼迫了它，而是因为使人理解，本来就是它存在的理由。

### 致谢

我要对UIUC数学系的郝帅同学表示感谢。本文中很很大一部分思想，特别是文中对数学的定义，来自于我与UIUC郝帅同学的交流讨论，并且绝大部分定义的表述由郝帅同学给出，我在文中使用进行了一定程度的符合我个人理解的转述和改写。与郝帅同学的家流通要对发展后续对数学界的观点有这极大的帮助。

### 参考

- Plato, <em>Meno</em>（奴隶男孩一节及 97e–98a）；<em>Republic</em>, Book VII.
- Kant, “Beantwortung der Frage: Was ist Aufklärung?” (1784).
- Hilbert, “Mathematische Probleme” (1900).
- Wittgenstein, <em>Remarks on the Foundations of Mathematics</em> (1956).
- Wigner, “The Unreasonable Effectiveness of Mathematics in the Natural Sciences” (1960).
- Tymoczko, “The Four-Color Problem and Its Philosophical Significance”, <em>Journal of Philosophy</em> 76 (1979).
- Hardwig, “Epistemic Dependence”, <em>Journal of Philosophy</em> 82 (1985).
- Thurston, “On Proof and Progress in Mathematics”, <em>Bulletin of the AMS</em> 30 (1994).
- Lakatos, <em>Proofs and Refutations</em> (1976).
- Polanyi, <em>The Tacit Dimension</em> (1966).
- MacIntyre, <em>After Virtue</em> (1981).

</div>

---

<div lang="en" markdown="1">

## When Proof Can Be Delegated: On the Value of Understanding in Mathematics and the Alienation of the Mathematical Community {#english}

> <strong>Abstract.</strong> If machines can produce and verify proofs, why understand them oneself? Mathematics studies reasoning itself, and its conclusions are conditional: to understand one is to know what it depends on, where it fails, and how to revise it when challenged. Conclusions can change hands; such understanding cannot, since every chain of trust ends in one’s own judgment. Denying its value would discredit all independent judgment, and a society that relies on such judgment should teach mathematics to everyone. Yet understanding is diffuse, slow to surface, and hard to credit, so the mathematical community rewards legible, attributable, rankable proxies. Three deviations follow: ranking people by mathematical performance, neglecting teaching and exposition, and letting solved problems stand in for understanding. Once proxies steer careers, they govern the goal they measure: a structural, not moral, alienation. AI, by separating solving from understanding, exposes the mismatch; the community must now reward understanding through argued judgments rather than new metrics.

**AI Disclosure:** The English version of this essay was translated from the Chinese original by ChatGPT (OpenAI).

Begin by imagining the following.

A machine hands you, within seconds, a proof of a proposition you have been unable to settle for years. An independent program has checked it step by step and confirmed that not a single step is wrong. You can follow it line by line to the end, yet you cannot say why it goes the way it does. Now answer this: do you still have any reason to spend several weeks coming to understand this proof?

Many would answer no, and the reason seems natural: since the conclusion is correct and came so cheaply, understanding it oneself has become superfluous. We want to take this reason seriously, and to show that, if it holds, it implies far more than those who give it would be willing to accept. The question is not new: mathematicians already argued over it in 1976, when the four-color theorem was proved with the help of a computer. What is new is the scale. We do not assess what any particular system can do today. The argument that follows rests on no claim about the limits of what machines can do; it holds even if machines can do everything people imagine.

What we have to say can be put in a single sentence: <strong>the value mathematics professes is that it gives people the capacity to examine, generalize, and revise their own reasoning; this capacity resides in persons, cannot change hands, and is hard to credit to any one individual; yet the institutions through which the mathematical community recognizes contributions favor precisely those results that can change hands, be credited, and be ranked.</strong> This mismatch has long existed without being conspicuous, because in the past the latter could, by and large, stand in for the former. AI’s ability to generate proofs pulls the two apart, and the mismatch can no longer be avoided.

The argument proceeds in the following order, each step depending on the one before:

1. Mathematics is reason’s study of its own ways of reasoning; its conclusions are all conditional (Sections 1–3).
2. Hence the value of understanding mathematics for oneself lies not in possessing conclusions but in a capacity for judgment: judging what a conclusion depends on, where it fails, and how to revise it when it is challenged. This capacity cannot be delegated (Section 4).
3. A society premised on independent judgment must make this capacity universally available; mathematics is the clearest place to cultivate it, and so it belongs in universal education (Section 5).
4. This capacity and its transmission are by nature diffuse, slow, and hard to attribute, whereas systems of recognition depend on signals that are legible, attributable, and rankable. The three deviations of the mathematical community are all expressions of this mismatch (Sections 6–9).
5. When institutional signals become the basis on which researchers organize their work, the signals in turn come to govern the goal. This is alienation, and it requires no one’s malice (Section 10).
6. AI separates the signal, “solving hard problems,” from the goal, “gaining understanding”; the community must therefore choose explicitly what it wants to reward (Section 11).

We are not accusing anyone. The deviations described below mostly occur where everyone involved sincerely values mathematics, which is exactly why they deserve to be taken seriously. Our judgments about the mathematical community are diagnostic in nature, and their empirical details call for separate study; what we argue is how they relate to the value that mathematics itself professes. At the end, we make specific requests of several groups of readers.

### 1. How We Use a Few Terms

Discussions of mathematics and understanding often talk past each other because their terms are used loosely. Throughout this essay, the terms below are used only in the senses given here.

<strong>First-level abstraction</strong>: the process by which people form explanatory theories from observing natural and social phenomena. Its objects of study are phenomena, such as the motion of the planets, the spread of disease, or the rise and fall of prices.

<strong>Mathematics</strong>: all activity of abstraction at levels above first-level abstraction, together with its theoretical products; its objects of study are structure and reasoning themselves. This is a delimitation made for the purposes of our argument, not a rule for every use of the word “mathematics.” The boundary lies in the object of study, not in the degree of abstraction: a highly abstract physical theory belongs to the first level so long as what it studies is still phenomena, and a concrete calculation belongs to mathematics so long as what it asks is under what conditions a given piece of reasoning holds.

<strong>Conclusion and grounds</strong>: a conclusion is an asserted proposition; its grounds are the conditions under which it holds, together with the reasoning that leads from those conditions to the conclusion. A proof presents both the conclusion and its grounds, but possessing a proof is not the same as grasping its grounds.

<strong>Understanding</strong>: to say that someone understands a conclusion is to say that they can do at least three things: (a) identify the conditions it depends on; (b) judge whether it still holds when those conditions change, or how it should be modified; (c) respond when it is challenged, or revise it on good grounds. This is a definition in terms of capacities. It admits of degrees, and it does not require that the person be able to discover the conclusion independently. We do not claim that it exhausts every meaning of the word “understanding,” only that it is the part the argument below requires.

<strong>Delegation</strong>: handing a cognitive task to another person or to a machine and adopting the result oneself. How far delegation is reasonable depends on whether the one who delegates can judge whether the delegate is reliable.

<strong>Proxy</strong>: an observable signal used to estimate whether a goal that is hard to observe directly has been achieved; for example, using “solved a recognized hard problem” to estimate “advanced understanding.” A proxy is useful only on the condition that, under ordinary circumstances, it moves together with the goal.

<strong>The mathematical community</strong>: the people who do mathematical research and teaching, together with the institutions that shape the conditions of their work: departments, journals, professional societies, funding and prize bodies, and the educational systems that select students by mathematical performance. When we say that the community has “deviated” from a value, we mean that what these institutions reward is inconsistent with the value the community professes, not that the individuals within it have abandoned that value.

### 2. Mathematics: Reasoning About Reasoning

As first-level theories are put to use, people find that different objects can share a common structure, and that reasoning built for one class of problems can be carried over unchanged to another. The vibration of a spring, the small swings of a pendulum, and the oscillation of charge in an electrical circuit are three physically quite different phenomena, yet they satisfy the same equation; conclusions derived from that equation therefore apply to all three at once. Similarly, in order to decide whether equations of higher degree can be solved by radicals, mathematicians studied the permutations of an equation’s roots and abstracted from them the structure of a “group.” This structure later appeared in the classification of crystal symmetries and in particle physics, fields that originally had nothing to do with solving equations.

Mathematics begins with a turn of this kind: structure and reasoning themselves become objects of study, and the question shifts from “What are things like?” to “What conditions does this argument depend on? Under what changes does it still hold?” The history of the parallel postulate is the classic example of this turn. In Euclid’s system, the fifth postulate is far more complicated than the others, and for two thousand years people repeatedly tried to derive it from the remaining axioms, always without success. In the nineteenth century, Bolyai and Lobachevsky each independently developed a geometry in which it is replaced by a different statement. Later, Beltrami, Klein, and Poincaré gave models showing that if Euclidean geometry is consistent, so is the new geometry, and hence that the fifth postulate cannot be derived from the other axioms. This result added no observation whatsoever about space. What it added was knowledge of what an argument depends on.

The relationship between mathematics and first-level abstraction runs in both directions. Mathematics first draws its material from the practice of explaining the world: calculus took shape in the study of motion and tangents, and Fourier analysis originated in calculations of heat conduction. Mathematics, once formed, in turn keeps presenting new phenomena and connections that become objects of further abstraction. Cantor’s work on the uniqueness of trigonometric series led him to point sets and then to the theory of infinite sets, which arose entirely from problems internal to mathematics and yet became the common language of modern mathematics. Mathematics as a whole is therefore rooted in humanity’s effort to know the world, while particular branches can arise entirely from problems internal to mathematics. This description takes no position on the manner in which mathematical objects exist. It rules out only two claims: that every branch must have an empirical origin, and that mathematics as a whole could be unrelated to the effort to know the world.

It is often said that mathematics is the highest level of abstraction that human rational thought has reached. This is easily read as a claim of rank, as if mathematics were nobler than other knowledge. We adopt a different and more defensible reading: “highest” refers to the level of the object, not to a ranking of value. In mathematics, reason takes as its object its own ways of forming and using theories, and this study can in turn become an object of study, so there is no higher level that mathematics cannot reach. Twentieth-century metamathematics made this clear. Hilbert’s proof theory turned “what is provable” into a mathematical object, and Gödel proved that every consistent formal system whose axioms can be effectively listed, and which is strong enough to express elementary arithmetic, has true arithmetical statements that it cannot prove. In this way reason came to recognize its own limits, and that recognition is itself an achievement of reflective abstraction.

This section supplies only one premise for what follows: <strong>the core product of mathematics is not a collection of asserted propositions, but knowledge of what depends on what.</strong>

### 3. Conditionality: Why Correct Conclusions Are Not Enough

In this picture, the roles of induction and deduction can be stated precisely. Induction lets us recognize structures that may hold generally; what it yields is conjecture, which may be wrong. Deduction lets us determine which conclusions follow from given conditions; what it yields is a guarantee, but a conditional one: if the conditions hold, the conclusion holds. Every mathematical conclusion is therefore conditional in its logical form, even though its conditions often go unstated.

It follows that every application of mathematics to the world involves two steps of different kinds:

1. <strong>Derivation</strong>: establishing that conclusion Q follows under conditions P;
2. <strong>Judgment of applicability</strong>: establishing that conditions P actually hold for the objects in question (or hold approximately, with Q insensitive to the approximation).

“The angles of a triangle sum to 180°” is true when the parallel postulate holds; whether physical space satisfies that premise is a question geometry itself cannot answer. In general relativity, the geometry of space curves with the distribution of matter, and on large scales the angles of a triangle can sum to something other than 180°. When a risk model that assumes events are independent of one another fails in a crisis, the error usually lies not in the derivation but in the judgment that the condition of “independence” applies. The physicist Eugene Wigner once called the success of mathematics in the natural sciences its “unreasonable effectiveness.” The perspective of conditionality does not dissolve this wonder, but it does show where success and failure fall: what gets applied is always a conclusion with conditions attached, and whether an application succeeds depends on whether those conditions hold in the domain in question.

These two steps do not stand in the same relation to machines. Derivation can be checked step by step: formal proof checkers can already confirm mechanically that every step of a formalized proof follows the rules. The judgment of applicability is different. It requires at least two things: familiarity with the domain in question, and knowledge of exactly which conditions the conclusion depends on. The latter is precisely what the previous section called the core product of mathematics.

The same asymmetry exists even within mathematics. Take the best case: a machine-generated proof passes formal verification. What the checker confirms is that “a certain formal statement can be derived from a certain set of formal axioms.” Whether that formal statement accurately expresses the question people originally meant to ask, whether a definition has been written slightly off, whether edge cases have been quietly excluded, what the conclusion means for the objects people care about: all of this lies outside the checker’s remit and can be judged only by people who are able to understand the proof. We sum this up as follows: <strong>formalization can vouch for the derivation, but not for the application; it can vouch for correctness, but not that the result answers the question we meant to ask.</strong>

The opening question can thus be sharpened: when derivations can be cheaply supplied and checked, what remains with us that cannot be supplied?

### 4. Why Understanding Cannot Be Left to Someone Else

Let us first grant what is right in the opposing view. Modern knowledge rests on the division of labor and on trust. As the philosopher John Hardwig pointed out in 1985, in many fields believing the testimony of others is not only unavoidable but often the rational thing to do, since no one can personally verify all the knowledge they rely on. Mathematics itself is no exception. The proof of the classification of finite simple groups is spread across hundreds of papers running to tens of thousands of pages; almost no one has checked all of it step by step, and much work still builds on it. So we do not claim that everyone should personally prove every theorem they use, nor do we regard relying on others as a defect.

What needs to be distinguished are three different tasks:

1. <strong>Adopting</strong> a conclusion;
2. <strong>Judging</strong> whether that adoption is warranted, that is, whether the delegate is reliable and whether the conclusion applies to the problem at hand;
3. When the grounds are challenged, <strong>re-examining</strong> and revising one’s own conclusion.

The first can be delegated. The second and third can be delegated in part, but not completely, for the following reason. Suppose I also hand the task of “judging whether a given source is reliable” to another source. Then I must judge whether this second source is reliable. Traced back in this way, the chain must end somewhere in my own judgment; otherwise my adoption has no grounds at all and is merely blind deference that happened not to go wrong. Therefore, <strong>delegation can reduce the places where I must judge for myself, but it cannot make such judgment disappear altogether.</strong>

This conclusion needs one more step. It is not enough that the judgment must be mine; it must also be a judgment of some quality. To judge whether a source is reliable, one needs at least to know roughly what good grounds look like, which gaps are fatal and which are mere omissions in presentation, and where a conclusion is likely to fail. Where does such knowledge come from? Our empirical claim is that it comes mainly from the experience of having given grounds oneself and of having been challenged oneself. Someone who has never gone through “why does this step hold?” is left, when facing a proof or an expert opinion, with only two options: deferring to authority or trusting on impression. This claim can be tested in education, and we would be glad to see it tested.

Returning to the definition of “understanding” in Section 1, we can see that the three capacities it comprises, namely identifying the conditions a conclusion depends on, judging the consequences when those conditions change, and responding to challenges, are exactly the capacities that the second and third tasks above require. This is the central thesis of this essay: <strong>the value of understanding mathematics for oneself lies in the capacity it confers to examine, generalize, and revise one’s own reasoning; conclusions can change hands, but this capacity cannot.</strong> Plato makes a similar point in the <em>Meno</em>: true opinions are useful, but they will not stay put until they are tied down by reasoning about their cause, and only then do they become knowledge. Whether an opinion is tied down makes no difference to the proposition itself; the difference lies in what its holder can do when it is challenged.

We can now say precisely what the reason given at the outset implies. Its form is: “If the correct result of a judgment can be supplied by others or by machines, then understanding its grounds oneself is pointless.” This premise does not mention mathematics. It applies to every judgment that can be delegated: medical, legal, and financial judgments, and judgments about public affairs. To accept it is to accept that, as long as a reliable supplier exists, one may give up the second and third tasks above. But we have just argued that these two tasks cannot be given up entirely, or else every act of adoption loses its grounds. So <strong>this reason is either wrong or proves too much</strong>: in denying the value of understanding mathematics, it also denies the value of all independent judgment. Kant, answering the question “What is Enlightenment?”, described this condition: if I have a book that understands for me, a pastor who has a conscience for me, and a physician who decides my diet for me, then I need not trouble myself at all; he called this immaturity. Today the places of the book, the pastor, and the physician can be taken by all kinds of systems. The problem is not dependence itself, but whether dependence remains subject to the scrutiny of the one who depends.

### 5. From Individual Capacity to Universal Education

The conclusion of the previous section concerns individuals. To get from it to “mathematics should belong to universal education” requires two further premises, which we state explicitly.

<strong>Premise 1 (normative)</strong>: if a society requires its members to make judgments independently, such as weighing evidence, assessing expert opinion, or taking positions on public affairs, it is obliged to make the capacities needed for such judgments universally available, rather than leaving them to a few. Otherwise “independent judgment” is, for most people, an empty demand. This premise is normative, and we do not intend to defend it fully here; we note only that every society that values independent judgment has in fact already accepted it elsewhere.

<strong>Premise 2 (about mathematics)</strong>: of all the fields in which this capacity can be cultivated, mathematics is the one in which the grounds are laid on the table most completely. Faced with a geometric proof, a student need not trust the teacher’s credentials: each step either holds or does not, anyone can point out which step is faulty, and that identification can be checked by everyone. Discussions of history, science, and ethics can also cultivate independent judgment, but their grounds depend partly on empirical evidence and value judgments, which are hard for every student to check fully in a classroom. This does not mean that mathematics is the only route, only that it is the clearest one: in mathematics, students can most easily experience firsthand what it is like to say, “I saw it for myself, and I can convince others.”

From Premise 1, Premise 2, and the central thesis of the previous section, it follows that <strong>a society that values independent judgment has reason to make mathematics part of universal education, and the aim of that education is to give everyone the chance to learn how to form judgments, state their grounds, and re-examine their conclusions when those grounds are challenged.</strong> Note the scope of this conclusion: it supports a particular kind of mathematics education, not every education that goes by the name of mathematics.

Plato’s <em>Meno</em> leaves us a prototype of this kind of education. Socrates draws a square on the ground and asks a slave boy who has never studied geometry how to obtain a square of twice the area. The boy first says to double the side; after being led to see that the area has become four times as large, he tries another length, which is still wrong, and finally admits that he does not know. Then, under further questioning, he sees that the side should be the diagonal of the original square. Whatever one makes of the doctrine of recollection that Plato uses the episode to argue for, the process the boy goes through is real: guessing, being refuted, being perplexed, revising, and seeing for himself. In <em>Proofs and Refutations</em>, Imre Lakatos uses Euler’s formula for polyhedra to show that the development of mathematics itself proceeds in the same way: conjecture, proof, counterexample, and revision of the statement or of the concepts, over and over again. Universal mathematics education means letting everyone go through such a process at least once.

A corollary also follows, and it matters for what comes later: <strong>if mathematics education mainly trains students to reproduce procedures within a time limit, it does not provide what the conclusion above calls for.</strong> Such training may have other uses, but it cannot justify itself by appeal to the case for universal education.

### 6. Legibility: The Common Root of the Three Deviations

The first five sections have established the value mathematics professes: enabling people to gain understanding, that is, the capacity to examine, generalize, and revise reasoning, and passing that capacity on from person to person. Now we must ask: what kinds of contribution should a community that holds this value recognize? And what does it actually recognize?

Consider first three properties of this value itself.

1. <strong>Distributed</strong>: understanding exists in particular people, not in papers. The understanding a piece of work brings is spread across everyone who has come to understand something because of it.
2. <strong>Delayed</strong>: how much understanding a piece of work has brought often becomes apparent only many years later, when others have used it to accomplish something else.
3. <strong>Hard to attribute</strong>: a person’s understanding usually comes from the work of many people, including teachers, textbook authors, those who introduced key concepts, and those who produced counterexamples, and it is hard to say which share is owed to whom.

Next, consider what any system of recognition needs. Hiring, promotion, prizes, funding, and admissions all have to compare particular individuals within a limited time. They therefore need signals that are <strong>legible</strong> at the moment of decision, <strong>attributable to individuals</strong>, and <strong>rankable</strong>.

The two sets of properties are opposed almost item by item. Systems of recognition therefore have to use proxies: signals that are correlated with understanding but easier to read, attribute, and rank, chosen to stand in for it. This in itself is not a mistake; no institution can do without proxies. For a proxy to be used reasonably, one condition must be met, the one stated in Section 1: <strong>within the range in which the institution actually uses it, the proxy usually moves together with the goal.</strong> When this condition fails and the institution still allocates opportunities by the proxy, we say that the institution has deviated from the value it professes.

The three deviations this essay discusses are this general mechanism at work in three places. The table below sets out how they correspond; the next three sections take them up one by one.

| Deviation | Signal rewarded | Value it was meant to represent | Where the two come apart |
| --- | --- | --- | --- |
| One: ranking people | Individual mathematical performance on timed tests | A capacity for understanding open to everyone | When the signal is read as a person’s overall rank and used to allocate opportunities unrelated to mathematics |
| Two: unrecognized mediation | Research output attributable to individuals | The spread of understanding from person to person | Teaching, exposition, and dissemination help others understand but yield no attributable results |
| Three: problem-solving in place of understanding | Solutions to recognized hard problems | New understanding brought by theories and connections | A solution may bring no transmissible understanding; understanding may also arrive without taking the form of a solution |

This framework has one advantage: it does not need to assume that anyone harbors malice or arrogance, only that people respond reasonably to the incentives of the institutions they work within. It also provides a test: to decide whether a given practice is a deviation, one need only ask whether the signal it rewards still moves together with understanding under present conditions.

### 7. Deviation One: Ranking People

The universality of mathematics means that an idea can travel beyond the domain in which it arose and be understood and used by people with different experiences. This is precisely the point of abstraction: a structure is abstracted so that it no longer depends on the particular cases that gave rise to it. The content of mathematics is therefore open in principle: anyone willing to follow the steps toward understanding it can understand it.

Yet some mathematicians regard the ability to do abstract work as evidence of personal intellectual superiority. There is a slip in reasoning here that is worth writing out:

- Premise: someone performs outstandingly in mathematical activity.
- Implicit intermediate step: mathematical performance is a reliable sign of general intelligence, and general intelligence determines a person’s overall worth or rank.
- Conclusion: this person is, overall, superior to others.

The intermediate step contains at least two independent assertions, neither of which has been argued for, and the second also conflicts with the premise of Section 5: if the capacity for independent judgment should be available to everyone, it cannot at the same time be used to divide people into superior and inferior. The more direct problem is that this reasoning confuses <strong>the universality of content</strong> with <strong>the exclusivity of ability</strong>. That an idea is open to everyone does not mean that the ability to produce it is the mark of a few; and even if it were, that would indicate only a division of labor and a particular strength within one activity. Moreover, the great majority of the abstractions any mathematician uses were built by predecessors; the narrative of individual genius does not itself fit how mathematics actually works.

This confusion has a long lineage. In Plato, the two tendencies coexist. The slave boy in the <em>Meno</em> shows that mathematical thinking is open to all; but in the educational program of Book VII of the <em>Republic</em>, arithmetic and geometry are both a training that turns the soul toward the intelligible and a means of testing and selecting those fit to study dialectic and, in time, to rule. Mathematics here is at once a ladder toward reason and a fence that divides people.

Today’s educational systems make wide use of mathematics scores to screen students, giving this tension an institutional form and producing a self-reinforcing cycle: the more mathematics scores are used for ranking, the more readily “good at math” is read as “smart”; those whom the ranking selects are all the more inclined to believe this reading; and society’s veneration of mathematical talent in turn entrenches the ranking itself. By the standard of Section 6, this is where the deviation occurs. As an indicator of performance in one specific activity, a mathematics score can be a reasonable proxy; once it is treated as a person’s overall rank and used to allocate opportunities unrelated to mathematics, it no longer moves together with what it was meant to represent.

This deviation also carries an epistemic cost, one that directly contravenes the corollary of Section 5. When mathematics scores are used mainly for ranking, teaching drifts toward procedural problem types that can be graded quickly, and students learn to reproduce procedures within a time limit rather than to ask for grounds. Many conclude from this that they are “not a math person.” What they withdraw from is not just a course but the very experience of forming and testing judgments.

To avoid ambiguity, let us state what this section does <strong>not</strong> claim. It does not deny that people differ in mathematical aptitude; it does not deny that some positions require selecting for mathematical ability; and it does not advocate lowering standards of rigor. Rigor is a demand placed on arguments, not a filter applied to people. We question only two things: reading differences in performance in one activity as a person’s overall rank, and making that performance the gatekeeper for other opportunities.

### 8. Deviation Two: Unrecognized Mediation

The openness in principle of mathematical content does not automatically turn into accessibility in fact. For an idea to travel from one field to another, or from one generation to the next, someone must translate it into a form the other side can enter and explain it clearly again and again: in the classroom, in textbooks, in survey articles, before the public. We call all of this work <strong>mediation</strong>. By the argument of Section 5, universal education is a condition for realizing the value of mathematics; mediation is the only path by which universality moves from principle to fact. Mediation is therefore not an ancillary affair of mathematics but part of the very value mathematics professes.

Yet by the analysis of Section 6, mediation is precisely the kind of contribution that systems of recognition find hardest to see. Its product is other people’s understanding, so it is distributed to the fullest degree; its effects appear only in students’ work years later, so it is delayed to the fullest degree; and the results it makes possible are published under other people’s names, so it is the hardest of all to attribute. One would therefore expect, and can indeed observe, that in many places pedagogy is not part of the formal content of doctoral training in mathematics, and that a good textbook or a public lecture often counts for far less in evaluations than a research paper. The mathematical profession bears responsibility for public education and the dissemination of knowledge, yet it has failed to give those who do this work over the long term commensurate training, time, and professional recognition, so the work depends excessively on the extra effort a few people make beyond their research duties.

This deviation has two consequences, both of which follow from the analysis above.

<strong>The first consequence: opportunity depends on position.</strong> Many research methods and judgments, such as which problems are worth pursuing, where the substance of a proof lies, and when an intuition can be trusted, are passed on mainly through personal apprenticeship. The philosopher Michael Polanyi called this kind of knowledge “tacit knowledge”: we can know more than we can tell. We do not think such knowledge can be written down completely, but a considerable part of it can be put into words; it is just that no one is encouraged to do so, because doing it earns no recognition. As a result, whether one can get into particular academic circles in effect shapes what one can learn. Universality is open to everyone in principle, but in practice it depends on who sits next to whom.

<strong>The second consequence: importance goes untested from outside.</strong> When mediation is undervalued, mathematicians rarely have to explain why their work matters to audiences who lack a shared professional background. Yet such explanation is a test of understanding: it forces one to distinguish the substance of the work from the mere habits of the trade, and problems whose importance comes from mathematics itself from those whose importance comes only from the fashions of a circle. Without this test, “importance” is adjudicated by a circle of people who know one another well, a circle whose judgments have never faced questioning from outside.

In a 1994 article, Thurston proposed a standard that amounts to this: does the work we do enable people to understand and think about mathematics more clearly and effectively? By that standard, mediation is not a “service” to research but a direct realization of the purpose of research; to treat it as a service is an epistemic misjudgment.

### 9. Deviation Three: Problem-Solving in Place of Understanding

The third deviation begins with a famous list. In 1900, at the International Congress of Mathematicians in Paris, Hilbert gave the lecture made famous by its twenty-three problems. The same lecture contains two claims. The first is a vision of unity: he did not want to see mathematics split into isolated branches, regarded it as a whole whose vitality depends on the connections among its parts, and expected mathematicians to discover connections between branches in the course of working on important problems. The second is a belief in solvability: every clearly posed mathematical problem can be solved, and in mathematics nothing is unknowable (there is no <em>ignorabimus</em>).

Our thesis is <strong>not</strong> that Hilbert’s list harmed mathematics; its stimulus to twentieth-century mathematics is universally acknowledged. <strong>Nor</strong> is it that solving hard problems has no value. Our thesis is that the problem list, as a form, made these two claims unequal within systems of recognition, and that the effect of this inequality runs counter to the vision expressed in the first claim.

The reason lies in the form itself. A problem list cuts open-ended exploration into units that can be named, counted, and credited. Compare four kinds of contribution using the three criteria of Section 6:

| Contribution | When it becomes legible | Attributable to an individual? | Rankable? |
| --- | --- | --- | --- |
| Solving a recognized hard problem | When it is solved; the endpoint is clear | Usually | Yes, by the problem’s prestige |
| Building a theory | Years later, judged by how it is used | Often collective; hard to attribute | Hard |
| Revealing connections between fields | Once accepted, it seems obvious | Yes, but its value is often underestimated | Hard |
| Passing on an idea | In other people’s later work | Almost never | Almost never |

Solving a problem of recognized prestige comes out ahead on all three criteria. It has therefore become an achievement more legible, and more readily credited to an individual, than building a theory, revealing a connection, or passing on an idea. The many problem lists that followed, up to the Millennium Prize Problems with their prize money, have continued and reinforced this form: the list tells people what is worth doing, and the prize tells them what they will get once it is done.

It must be acknowledged that the problem tradition has also produced the results Hilbert hoped for. The cohomology theories developed to prove the Weil conjectures, and the work on the modularity of elliptic curves undertaken to prove Fermat’s Last Theorem, went far beyond the problems they originally served and transformed algebraic geometry and number theory. But these examples support our distinction: what lastingly changed mathematics were the theories and connections developed in order to solve the problems; the problems themselves were the occasion for these theories, not the source of their value. Yet public narratives and professional evaluation often compress all of this into the name of the person who solved the problem.

By the standard of Section 6, the deviation appears where “solving” and “understanding” come apart, and they can come apart in two directions. In one direction there is <strong>understanding without a solution</strong>: a piece of work builds a theory or reveals a connection but solves no famous problem, and so struggles to be recognized. In the other there is <strong>a solution without transmissible understanding</strong>: a hard problem is solved, but the solution offers nothing that others can absorb and use elsewhere. Before AI, the second direction was uncommon, because solving a truly difficult problem usually required people to invent new concepts. The next section and Section 11 will show that these two directions correspond, respectively, to alienation and to the new situation brought about by AI.

### 10. Alienation: When the Proxy Begins to Govern the Goal

So far, all three deviations have been described as gaps between a proxy and its goal. But the gap itself is not yet the most serious problem; proxies will always miss in some cases. The problem is that when a proxy is used to allocate opportunities, it changes people’s behavior, and the change in behavior widens the gap further. This section explains that process.

We use the word <strong>alienation</strong> here in the following sense: a means that people set up to serve some goal becomes the basis on which they organize their actions, so that the goal itself recedes into the background or is even forgotten. In the mathematical community, systems of recognition were originally meant to identify which work advanced understanding. When researchers have to rely on the signals of these systems to decide where to direct their time and energy, the reason a problem gets chosen shifts from “it can bring understanding” to “its results can be recognized.” The measure begins to govern the goal it was supposed to measure.

Alasdair MacIntyre’s distinction between goods internal and external to a practice can make this more precise. Internal goods can be obtained only in the course of engaging in a particular practice; in mathematics, they are the deepening of insight and understanding. External goods, such as prestige, position, and prize money, can be obtained by many routes. He gives an example: a child at first agrees to play chess only for the sake of candy, and as long as candy is her only reason, she has every reason to cheat whenever she can get away with it; only when she finds enjoyment in the game itself does cheating lose its point. Practices cannot do without institutions, and institutions necessarily deal in external goods, so there is always a danger that they will corrode the practice.

This process requires no one’s malice, as a simple line of reasoning shows. Imagine a young researcher who sincerely loves mathematics and faces two options. One is to attack a recognized hard problem: the chance of success is low, but success would be plain for all to see. The other is to spend several years clarifying a murky connection between two fields and writing it up in a language others can learn; its value may be greater, but it is hard to attribute to him. If his next position depends on what reviewers can see at the moment of decision, then, other things being equal, choosing the first is reasonable, while choosing the second means taking on extra risk. When all researchers are in the same situation, their individually reasonable choices add up to a shift in the whole discipline’s center of gravity toward legible results, and what is systematically neglected is precisely the kind of work Hilbert hoped for. This is a structural failure, not a moral one. It has the same structure as the phenomenon often summed up as Goodhart’s law: when a measure becomes a target, it ceases to be a good measure.

Alienation has one further consequence, which makes it hard to detect from within. The more a discipline relies on its own system of recognition to account for its value, the harder it becomes to test whether that system is still faithful to what it is meant to identify, because the standards needed for the test are supplied by the system itself. In ordinary times, the distance between proxy and goal does not show; it takes an external shock to expose it.

### 11. AI: The Separation of Proxy and Goal

AI’s capacity to generate proofs at scale is just such an external shock. It did not create the deviations described above; it removed the conditions that concealed them.

“How many hard problems have been solved” could long serve as a proxy for the value of mathematics because the condition described in Section 6 largely held: for human mathematicians, solving a truly difficult problem usually required inventing new concepts and methods, which others then learned and absorbed until they became shared understanding. Solving and understanding therefore usually moved together, and the distinction between them seemed superfluous in everyday evaluation. The second direction identified at the end of Section 9, “a solution without transmissible understanding,” was at that time a rare exception.

Once machines can also meet the standard of “solving a hard problem,” and their solutions do not necessarily produce anything people can absorb, that condition no longer holds: the number of solved problems can grow without understanding growing along with it. By the standard of Section 6, continuing to treat problem-solving as the main signal then constitutes a clear deviation. A discipline that has long justified its value to society by the number of hard problems it has conquered must therefore face squarely a question it has seldom taken seriously in everyday evaluation: <strong>who, exactly, has gained what new understanding from a given piece of work?</strong>

Two prospects can be distinguished here. In the first, machine-generated proofs increasingly exceed what people can follow; theorems multiply but understanding does not, and more and more of the output of mathematics becomes knowledge that no one understands. This is an amplified version of the worry Tymoczko raised in 1979 when discussing the four-color theorem. In the second, machines become tools for human understanding: supplying examples and counterexamples, retrieving forgotten literature, checking lengthy calculations, and listing the lemmas a conjecture depends on, so that people can go further, faster. Both prospects are technically possible. Which one becomes reality is not decided by the machines alone; it depends largely on what the community rewards. Once formal verification makes correctness no longer scarce, what is scarce is understanding. A system that keeps rewarding only “proved it” will push the community toward the first prospect; only a system that rewards “made people understand” will create the conditions for the second.

Is “understanding” too vague to be an object of evaluation? Section 1 has already given an operational definition, and from it several concrete questions follow. Does the work explain why a conclusion holds, rather than merely confirm that it does? Does it enable others to solve problems they previously had no way into? Does it reveal connections between fields that were previously separate? Does it make these ideas learnable by people who lack the same background? These questions are not new inventions. They have long been implicit in referee reports, prize citations, and conversations among colleagues, as in “this paper changed the way we think about the problem.” What needs to be done is to raise them from informal assessment into part of formal evaluation.

But one obvious trap must be avoided here: replacing the count of solved problems with a new metric. By the analysis of Section 10, any metric, once it becomes a target, will replay the same process. We therefore propose that the questions above remain judgments that must be argued for, not metrics that can be counted: nominators and reviewers should be required to explain in writing who has come to understand what, and in what sense, because of a piece of work, and these explanations should themselves be open to peer scrutiny. Such judgments can still be wrong, but their errors can be argued over and corrected, whereas an error in a count often goes unnoticed.

### 12. Objections and Replies

The strength of an argument depends on how it answers the strongest objections. We anticipate the following ones and indicate which step of the argument each targets.

<strong>Objection 1 (against Section 4): understanding is a luxury.</strong> Science and engineering need correct conclusions, time is limited, and the division of labor is rational. Reply: we have already accepted the division of labor and do not ask anyone to understand every conclusion they use. Section 4 argues for a weaker claim: the capacity to judge whether adopting a conclusion is warranted cannot be fully delegated. When machines supply conclusions in bulk, the demand for this capacity rises rather than falls, because there is more to be judged. Universal mathematics education is not meant to make everyone a reviewer; it is meant to make society’s trust in reviewers a trust with grounds. Even if machines could someday explain every proof with perfect clarity, this would not change: explanations can be supplied, but an explanation becomes understanding only when it is read by someone able to interrogate it.

<strong>Objection 2 (against Section 7): screening by mathematics is efficient and relatively objective.</strong> Reply: we do not deny that mathematical performance can be used to select people for positions that require mathematical ability; that is using a proxy within the range where signal and goal move together. What we oppose is using it as the gatekeeper for every opportunity. The efficiency of that use is bought at the cost of the kind of education described in Section 5: a course used mainly for ranking will have its teaching shaped by the needs of ranking. Note, too, that timed tests measure only part of mathematical ability; using them as the universal gatekeeper also shuts out of mathematics people who think at other paces and in other ways, which is a loss to mathematics itself.

<strong>Objection 3 (against Section 9): famous problems are the engine of mathematical progress.</strong> Reply: as Section 9 made clear, we do not propose doing away with problems, and we acknowledge that the problem tradition has produced some of the best results. Problems are signposts, not destinations. All we ask is that the theories and connections problems give rise to receive at least as much weight in evaluation as the solutions themselves, and that someone who has built a theory without solving any famous problem need not dress up their work as something else for the sake of a career.

<strong>Objection 4 (against Section 11): “understanding” is too vague; only “solved or not” is objective.</strong> Reply: the objectivity of “solved” is limited. Which problems deserve to be called important is itself a judgment about what understanding they will bring; Hilbert chose his twenty-three problems precisely on the basis of his judgment of what they could advance. A seemingly objective problem list is a frozen judgment about understanding. Avoiding such judgments does not eliminate them; it only lets them keep operating unexamined. Moreover, Section 1 gave an operational definition of understanding, and Section 11 offered a way to bring it into evaluation without turning it into a metric.

<strong>Objection 5 (against the whole essay): this is just mathematicians defending their own profession.</strong> Reply: the suspicion is legitimate and deserves an answer. The argument of Sections 4 and 5 rests on the value of independent judgment, not on the professional interests of mathematicians; and what the conclusions of Sections 7 through 11 demand be changed first is precisely the profession’s existing ways of granting recognition, including the parts from which many mathematicians benefit. If you believe some step really does stem from professional self-interest, please point out which one. That is exactly what this essay means by testing an argument for yourself.

### 13. Our Requests

If the argument above holds, reform must take hold at two levels at once. Change value judgments without changing how work is organized, and reform stays at the level of slogans: people praise teaching and dissemination while continuing to penalize those who do them by giving them neither time nor positions. Change how work is organized without changing value judgments, and the result is often just a new metric in place of the old one; by the analysis of Section 10, the new metric will likewise come to govern the goal. Our aim can be stated in one sentence: <strong>to ensure that those who build theories, connect fields, pass on ideas, and carry out public education receive sustained support for these contributions, and that every student has ample opportunity to go through, firsthand, the process of forming and testing mathematical judgments.</strong>

The requests below are organized around the three deviations of Section 6; each addresses one place where a proxy has come apart from its goal.

<strong>On ranking people (Section 7), to educators and designers of examinations:</strong> Please avoid letting mathematics scores become the single yardstick by which students are sorted into tiers, and at the very least do not let them become the gatekeeper for opportunities unrelated to mathematics. Please design teaching and assessment in which students are asked to propose conjectures, test counterexamples, explain their reasoning, and revise their views when challenged, rather than merely reproduce procedures within a time limit. Please give every student, not just the few deemed gifted, the chance to go through this process; and give teachers commensurate training and time, because a teacher who is only asked to keep pace with the syllabus cannot lead students through it.

<strong>On unrecognized mediation (Section 8), to departments, professional societies, journals, and funding bodies:</strong> Please provide stable positions, training, and professional recognition for those who devote themselves over the long term to teaching, exposition, and public education, so that this work need not depend on individuals’ extra effort beyond their research. Please count high-quality surveys, textbooks, and public expositions as a form of research output, not merely as by-products. Please encourage people to write down and speak about, as far as possible, the judgments that are passed on mainly through apprenticeship, opening them up beyond the circle; and encourage researchers to explain regularly to audiences without a shared background why their work matters, treating this as a test of their own understanding.

<strong>On problem-solving in place of understanding (Section 9), to researchers and those responsible for evaluation:</strong> In hiring, promotion, prizes, and grant review, please treat building theories, revealing connections, and enabling others to learn as contributions that must be argued for and that deserve reward. Please have nomination and recommendation materials answer in writing: who has come to understand what, and in what sense, because of this work? When “solved a famous problem” is the most prominent line in a dossier, please ask one more question: what understanding did it bring that makes it important?

<strong>On the separation brought by AI (Section 11), to researchers who use AI:</strong> When a machine has taken part in a proof, please also provide an explanation that people can read, stating what the proof depends on and whether the formal statement matches the question originally asked. Please regard checking and explaining the formal statement as part of the work itself, not as a chore to be done after the machine has finished.

<strong>To everyone who has studied mathematics,</strong> especially those who were once told they were “not a math person”: what turned you away then may have been only one way of keeping score, not any lack in your capacity to form judgments and ask for reasons. Please keep asking for a reason from anyone who tells you, “The conclusion is correct; there’s no need to ask why.” And please ask mathematicians to explain their reasons to you. This is our request of you, and it is also a demand we make of ourselves.

### Conclusion

Let us return to the thought experiment we began with. Whether the proof the machine handed you becomes part of your mathematics depends on whether you can say what it depends on, judge whether it still holds when its conditions change, and respond to or revise it when it is challenged. No machine can do these three things for you, just as no authority can do them for you.

First-level abstraction is reason’s understanding of the world; mathematics is reason’s understanding of its own ways of reasoning. A community devoted to the latter will systematically neglect the very value it professes if its system of recognition sees only what can change hands, be credited, and be ranked. AI did not create this mismatch; it has only made it impossible to ignore. We believe this community is capable of making a choice: not because the machines have forced it to, but because bringing people to understanding has always been its reason for being.

### References and Further Reading

- Plato, <em>Meno</em> (the slave-boy passage and 97e–98a); <em>Republic</em>, Book VII.
- Kant, “Beantwortung der Frage: Was ist Aufklärung?” (1784).
- Hilbert, “Mathematische Probleme” (1900).
- Wittgenstein, <em>Remarks on the Foundations of Mathematics</em> (1956).
- Wigner, “The Unreasonable Effectiveness of Mathematics in the Natural Sciences” (1960).
- Tymoczko, “The Four-Color Problem and Its Philosophical Significance”, <em>Journal of Philosophy</em> 76 (1979).
- Hardwig, “Epistemic Dependence”, <em>Journal of Philosophy</em> 82 (1985).
- Thurston, “On Proof and Progress in Mathematics”, <em>Bulletin of the AMS</em> 30 (1994).
- Lakatos, <em>Proofs and Refutations</em> (1976).
- Polanyi, <em>The Tacit Dimension</em> (1966).
- MacIntyre, <em>After Virtue</em> (1981).

</div>
