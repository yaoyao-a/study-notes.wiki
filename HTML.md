# 认识网页

1. **网站**是指在因特网上根据一定的规则，使用 HTML 等制作的用于展示特定内容相关的网页集合。
2. **网页**是网站中的一“页”，通常是 **HTML 格式的文件**，它要通过浏览器来阅读。

**网页主要由文字、图片、音频、视频和超链接等元素构成。**

**HTML**指的是**超文本标记语言**（**Hyper Text Markup Language**），它是用来描述网页的一种语言。

**HTML 不是一种编程语言，而是一种标记语言** (markup language)，是网页制作所必备的。用于按不同标签声明网页中的内容。

## 文件命名

- 使用小写字母命名文件，不要出现中文字符
- 扩展名标准是.html，当然也可以使用.htm
- 多个单词可以使用`-` 或 `_` 连接，建议使用`-` 字符如`user-create.html`

## 浏览器

**浏览器是网页显示、运行的平台**

常用的浏览器有**IE**、**火狐**（Firefox）、**谷歌**（Chrome）、**Safari**、欧朋（**Opera**）等

查看浏览器市场份额:http://tongji.baidu.com/data/browser

### Google Chrome

第一个是Google Chrome，也就是谷歌浏览器，是目前全球市场份额第一的浏览器。

Google Chrome是一款由Google公司开发的网页浏览器，该浏览器优点是：不易崩溃，速度快，几乎隐身，搜索简单，标签简单，更加安全。

### Internet Explorer

第二个是Internet Explorer，是微软公司推出的一款网页浏览器。也就是我们Windows系统默认的IE浏览器，也是使用最广泛的浏览器。

**IE浏览器的优点：**

- 部分只有IE内核才能打开所有网页;
- IE内核浏览器更安全;
- IE内核占用内存及CPU更少;
- IE最新版比chrome的速度快。

**IE浏览器的缺点：**

- 拓展性几乎没有;
- 容易中病毒，出现一些乱七八糟的东西，而且上网速度较慢。

### Mozilla Firefox

第三个是Mozilla Firefox，中文俗称“火狐”，是一个自由及开放源代码的网页浏览器，该浏览器提供了两种版本，普通版和ESR(Extended Support Release，延长支持)版。

火狐浏览器的优点：风格简单，速度快，安全性高，拓展性强等。

火狐浏览器的缺点：网页错位，媒体功能不强等。

### Safari

第四个是Safari浏览器，是苹果公司研发的网络浏览器。

Safari浏览器：界面也比较的简单，主要由前进/后退/书签/添加书签按钮、地址栏、搜索栏、标签栏、浏览区域所组成。该浏览器已支持Windows平台，但是与运行在macOS上的safari相比，有些功能出现丢失。

### Opera

第五个是Opera浏览器，是挪威Opera Software ASA公司制作的支持多页面标签式浏览的网络浏览器，2016年2月确定被奇虎360和昆仑万维收购。

Opera浏览器虽然不是很常见，但它是浏览器的先驱，探索者，现在各种各样的浏览器很多功能都是效仿Opera，例如鼠标手势的功能就是Opera最先开发的，还有拨号功能，快速填表等。

## 浏览器内核（了解）             

渲染引擎（浏览器内核）：浏览器中专门**对代码进行解析渲染的部分**；浏览器出品的公司不同，内在渲染引擎也是不同的

浏览器内核又可以分成两部分：**渲染引擎**(layout engineer 或者 Rendering Engine)和 **JS 引擎**。
渲染引擎 它负责取得网页的内容（HTML、XML、图像等等）、整理讯息（例如加入 CSS 等），以及计算网页的显示方式，然后会输出至显示器或打印机。浏览器的内核的不同对于网页的语法解释会有不同，所以渲染的效果也不相同。
JS 引擎 则是解析 Javascript 语言，执行 javascript语言来实现网页的动态效果。

最开始渲染引擎和 JS 引擎并没有区分的很明确，后来 JS 引擎越来越独立，内核就倾向于只指渲染引擎。有一个网页标准计划小组制作了一个 ACID 来测试引擎的兼容性和性能。内核的种类很多，如加上没什么人使用的非商业的免费内核，可能会有10多种，但是常见的浏览器内核可以分这四种：**Trident、Gecko、Blink、Webkit。**

注意点：渲染引擎不同，导致解析相同代码的**速度、性能、效果也不同**

### **（1）Trident(IE内核)** 

国内很多的双核浏览器的其中一核便是 Trident，美其名曰 "兼容模式"。

代表： IE、傲游、世界之窗浏览器、Avant、腾讯TT、猎豹安全浏览器、360极速浏览器、百度浏览器等。

Window10 发布后，IE 将其内置浏览器命名为 Edge，Edge 最显著的特点就是新内核 EdgeHTML。

### **（2）Gecko(firefox)** 

Gecko(Firefox 内核)： Mozilla FireFox(火狐浏览器) 采用该内核，Gecko 的特点是代码完全公开，因此，其可开发程度很高，全世界的程序员都可以为其编写代码，增加功能。

### **（3）webkit(Safari)**  

Safari 是苹果公司开发的浏览器，所用浏览器内核的名称是大名鼎鼎的 WebKit。

现在很多人错误地把 webkit 叫做 chrome内核（即使 chrome内核已经是 blink 了），苹果感觉像被别人抢了媳妇，都哭晕再厕所里面了。

代表浏览器：傲游浏览器3、 Apple Safari (Win/Mac/iPhone/iPad)、Symbian手机浏览器、Android 默认浏览器，

### **（4）Blink(chrome/Opera)** 

在 Chromium 项目中研发 Blink 渲染引擎（即浏览器核心），内置于 Chrome 浏览器之中。**Blink 其实是 WebKit 的分支。** 

大部分国产浏览器最新版都采用Blink内核。进行二次开发

### **（5）Presto(Opera)** 

Presto（已经废弃） 是挪威产浏览器 opera 的 "前任" 内核，为何说是 "前任"，因为最新的 opera 浏览器早已将之抛弃从而投入到了谷歌怀抱了。  

移动端浏览器内核主要说的是系统内置浏览器内核。

Android手机而言，使用率最高的就是Webkit内核，大部分国产浏览器宣称的自己的内核，基本上也是属于webkit二次开发。

iOS以及WP7平台上，由于系统原因，系统大部分自带浏览器内核，一般是Safari或者IE内核Trident的

注意点：

渲染引擎不同，导致解析相同代码时的**速度、性能、效果也不同**
谷歌浏览器的渲染引擎速度快、性能高、效果好，所以更吸引用户的喜爱(推荐)

## Web标准（重点）

**Web标准**是由W3C组织和其他标准化组织制定的**一系列标准的集合**。W3C(万维网联盟）是国际最著名的标准化组织。

**为什么需要web标准？**

不同浏览器的渲染引擎不同，对于相同代码解析的效果会存在差异
如果用户想看一个网页，结果用不同浏览器打开效果不同，用户体验极差!

**Web标准：**让不同的浏览器按照相同的标准显示结果，**让展示的效果统一!**

## Web 标准的好处

> *1*、让Web的发展前景更广阔 
> *2*、内容能被更广泛的设备访问
> *3*、更容易被搜寻引擎搜索
> *4*、降低网站流量费用
> *5*、使网站更易于维护
> *6*、提高页面浏览速度

> 一、Web标准化可以增强浏览器的兼容性
> 二、Web标准化可以提高开发团队代码的规范性
> 三、Web标准化对SEO的作用
> 四、web标准实践中需要注意的问题
>
> 1、高效率的开发与简单维护
> 2、信息跨平台的可用性
> 3、降低服务成本
> 4、便于改版
> 5、加快网页解析速度
> 6、与未来兼容
> 7、更好的用户体验

##  Web 标准的构成

 Web标准不是某一个标准，而是由W3C和其他标准化组织制定的一系列标准的集合。

主要包括==**结构（Structure）**、**表现（Presentation）**和**行为（Behavior）**==三个方面。

结构标准：结构用于对**网页元素和内容**进行整理和分类，主要指的是**HTML**。 
表现标准：表现用于设置网页元素的版式、颜色、大小等**页面样式**，主要指的是**CSS**。
行为标准：行为是指网页模型的定义及与**页面交互**的编写，主要指的是**JavaScript**

> 理想状态我们的源码： .HTML    .css   .js 

我觉得一名Web前端应该好好理解Web标准到底是什么，为什么要在我们实际实践中遵循Web标准。

什么是Web标准。百度百科的解释是：

> WEB标准不是某一个标准，而是一系列标准的集合。网页主要由三部分组成：结构（Structure）、表现（Presentation）和行为（Behavior）。对应的标准也分三方面：结构化标准语言主要包括XHTML和XML，表现标准语言主要包括CSS，行为标准主要包括对象模型（如W3C DOM）、ECMAScript等。

其他网站也有很多解释，这里不作过多赘述。我觉得我们遵循Web标准的目的不是为了标准而标准，不是因为它是这么要求的我们才去这么做。一名优秀的Web前端，应该是==Write less，do more。就是用更少的代码，做更多的事。==所以我觉得我们遵循Web标准的目的应该是让我们的代码效率更高更好，只有本着这个态度去理解Web标准才能体会其深入的内涵。

web标准简单来说可以分为结构、表现和行为。其中结构主要是有HTML标签组成。或许通俗点说，在页面body里面我们写入的标签都是为了页面的结构。表现即指css样式表，通过css可以是页面的结构标签更具美感。行为是指页面和用户具有一定的交互，同时页面结构或者表现发生变化，主要是有js组成。

web标准一般是将该三部分独立分开，使其更具有模块化。但一般产生行为时，就会有结构或者表现的变化，也使这三者的界限并不那么清晰。

W3C对web标准提出了规范化的要求，也就是在实际编程中的一些代码规范：包含如下几点

**1.对于结构要求：**（标签规范可以提高搜索引擎对页面的抓取效率，对SEO很有帮助）

- 标签字母要小写
- 标签要闭合
- 标签不允许随意嵌套

**2.对于css和js来说**

- 尽量使用外链css样式表和js脚本。是结构、表现和行为分为三块，符合规范。同时提高页面渲染速度，提高用户的体验。
- 样式尽量少用行间样式表，使结构与表现分离，标签的id和class等属性命名要做到见文知义，标签越少，加载越快，用户体验提高，代码维护简单，便于改版
- 不需要变动页面内容，便可提供打印版本而不需要复制内容，提高网站易用性。

下面谈谈我个人对web标准的理解：

我觉得我们遵循web标准不代表是约束，也不是因为它是标准我们才这么来写代码。而是我觉得首先作为一名合格的Web前端，就应该要对自己所写的代码负责，而不是胡乱写一通，到头来弄得自己看不懂别人也看不懂。而作为一名优秀的Web前端，写代码不单是实现功能，对其他方面也要有所考虑。考虑这个功能是否有更好更简单的方法来实现，考虑以后是否方便维护，考虑是否更容易被搜寻引擎准确的索引......简单来讲就是**本着提高代码效率的态度来写代码**，只有本着这样的态度我们才能更加深入理解Web标准的内涵。

# HTML 初识

HTML（英文Hyper Text Markup Language的缩写）**中文译为“超文本标签语言”。是用来描述网页的一种语言。**

所谓超文本，因为它可以加入图片、声音、动画、多媒体等内容，不仅如此，它还可以从一个文件跳转到另一个文件，与世界各地主机的文件连接。

```html
<h1> 我是一个大标题 </h1>
```

   注意：   体会 文本    标签    语言   几个词语

- HTML 指的是超文本标记语言 (**H**yper **T**ext **M**arkup **L**anguage)
- HTML 不是一种编程语言，而是一种标记语言 (markup language)
- 标记语言是一套标记标签 (markup tag)

总结： HTML 作用就是用标记标签来描述网页，把网页内容在浏览器中展示出来。 用文字来描述网页标签

## HTML骨架格式

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>

</body>
</html>
```

**HTML标签**：根标签

作用所有HTML中标签的一个根节点。 最大的标签   根标签、可以通过添加**lang**属性到HTML开始标签中来实现为站点设定语言。

**head标签**：文档的头部

文档的头部描述了文档的各种属性和信息，包括文档的标题、在 Web 中的位置以及和其他文档的关系等。绝大多数文档头部包含的数据都不会真正作为内容显示给读者。

注意在head标签中我们必须要设置的标签是**title**

**title标签**：文档的标题

作用：让页面拥有一个属于自己的标题。

**body标签**：文档的主体  以后我们的页面内容 基本都是放到body里面的

body 元素包含文档的所有内容（比如文本、超链接、图像、表格和列表等等。）

## HTML标签分类

  在HTML页面中，带有“< >”符号的元素被称为HTML标签，如上面提到的 &lt;HTML&gt;、&lt;head&gt;、&lt;body&gt;都是HTML骨架结构标签。所谓标签就是放在“< >” 标签符中表示某个功能的编码命令，也称为HTML标签或 HTML元素

1.双标签

~~~html
<标签名> 内容 </标签名>
~~~

该语法中“<标签名>”表示该标签的作用开始，一般称为“开始标签（start tag）”，“</标签名>” 表示该标签的作用结束，一般称为“结束标签（end tag）”。和开始标签相比，结束标签只是在前面加了一个关闭符“/”。

> ~~~html
> 比如 <body>我是文字 </body>
> ~~~

2.单标签

~~~html
<标签名 />
~~~

  单标签也称空标签，是指用一个标签符号即可完整地描述某个功能的标签。

> ~~~html
> 比如  <br />
> ~~~

建议统一采用<元素名>写法即可，不需要再加后面的斜杠/

## HTML标签关系

标签的相互关系就分为两种：

1.嵌套关系

```html
<head>  
    <title> </title>  
</head>
```

2.并列关系

```html
<head></head>
<body></body>
```

倡议： 如果两个标签之间的关系是嵌套关系，子元素最好缩进一个tab键的身位。如果是并列关系，最好上下对齐。

## 文档类型<!DOCTYPE>

~~~html
<!DOCTYPE html> 
~~~

这句话就是告诉我们使用哪个html版本？  我们使用的是 html 5 的版本。  html有很多版本，那我们应该告诉用户和浏览器我们使用的版本号。

**&lt;!DOCTYPE&gt; 标签位于文档的最前面，用于向浏览器说明当前文档使用哪种 HTML 或 XHTML 标准规范，必需在开头处使用<!DOCTYPE>标签为所有的XHTML文档指定XHTML版本和类型，只有这样浏览器才能按指定文档类型进行解析。**

注意：  一些老网站可能用的还是老版本的文档类型比如 XHTML之类的，但是**HTML5的文档类型兼容很好(向下兼容的原则)，所以可以放心的使用HTML5的文档类型。**

## lang语言种类

```html
<html lang="zh-CN">
```

用来定义当前文档显示的语言

1. **en定义语言为英语**
2. **zh-CN定义语言为中文**

简单来说,定义为en就是英文网页，定义为zh-CN 就是中文网页
其实对于文档显示来说，定义成en的文档也可以显示中文，定义成zh-CN的文档也可以显示英文

这个属性对浏览器和搜索引擎（百度、谷歌等）还是有作用的

## head标签

文档说明部分，对搜索引擎提供信息或加载CSS、JS等

## 字符集

```html
<meta charset="UTF-8" />
```

**utf-8**是目前最常用的字符集编码方式，常用的字符集编码方式还有gbk和gb2312。

**gb2312** 简单中文  包括6763个汉字

**BIG5**   繁体中文 港澳台等用

**GBK**包含全部中文字符    是GB2312的扩展，加入对繁体字的支持，兼容GB2312

UTF-8则包含全世界所有国家需要用到的字符

记住一点，以后我们统统使用UTF-8 字符集, 这样就避免出现字符集不统一而引起乱码的情况了。

## Meta标签

Meta标记用于定义文件信息，对网页文件进行说明，便于搜索引擎查找。放置<head></head>之间

- `name` 指定了meta 元素的类型； 说明该元素包含了什么类型的信息。
- `content` 指定了实际的元数据内容。

**设置关键字：**

```html
<meta name=”word” Content=”value”>多个关键字内容之间可以用“，”分隔
```

**设置描述：**

```html
<meta name="description" Content="value">
```

**设置作者：**

```html
<meta name="author" Content="作者名">
```

**设置字符集：**

```html
<meta charset="UTF-8" />
```

**设置页面定时跳转：**

```yacas
metahttp-equiv=”refresh"content="2;URL=http://www.qq.cn/”
```

## link标签

link元素的rel属性不能省略,用来指定文档与链接资源的关系
一般rel若确定 ,相应的type也会默认确定,所以可以省略type

**link标签的第一种用法: 设置dns预解析**

域名预解析:可以有效的提高后续访问网站的效率。

```css
<!--<link re1="dns-prefetch" href="http://mimg.127.net">-->
```

**link标签的第二种用法: 引入网站icon图标**

```css
<!--<link rel="shortcut icon" href= "http://www.126.com/favicon.ico" type="image/x-icon"/>-->
```

**link标签的第三种用法: 引入css样式**

rel="stylesheet"表明这是文档的样式表，而href包含了样式表文件的路径

```css
<!--<link rel="stylesheet" href-"css/bg.css">-->
```

## URL协议

URL协议: Uniform Resource Locator**(统一资源定位符)**用于表示资源在网络上的地址，每个部分以`/`进行分隔。
协议规定格式: **scheme://host.domain:port/path/filename**
**scheme** -定义**因特网服务的类型**。

**host-**定义**域主机**(http的默认主机是www)

**domain-**定义**因特网域名**，比如w3school.com.cn

**:port-**定义主机上的**端口号**(http的默认端口号是80)

一台拥有IP地址的主机可以提供许多服务,比如Web服务、FTP服务、 SMTP服务等
主机通过"IP地址 +端口号”来区分不同的服务,端口号类似于营业厅的窗口	
**端口号的范围从0到65535 , HTTP默认端口号是80 , FTP默认端口号是21**

**path-**定义服务器上的**路径**(如果省略，则文档必须位于网站的根目录中)

**filename -**定义文档/资源的名称

### 常见协议

http、https、file、mailto、 ftp、 迅雷协议等..

**http**

超文本传输协议,访问的是远程的网络资源,格式是http://

```yacas
https://www.houdunren.com/edu/front/lesson/298.html
```

**http协议是在网络开发中最常用的协议**
**https协议相当于是http协议的安全版**

**file**

访问的是本地计算机上的资源,格式是file:// (不用加主机地址)

**mailto**

访问的是电子邮件地址，格式是mailto

```yacas
mailto:2300071698@qq.com
```

**ftp**

访问发是共享的文件资源，格式是ftp://

```yacas
ftp://ftp.houdunren.com/download/php.pdf
```

**ed2k**

通过支持ed2k (专用下载链接)协议的P2P软件访问该资源(代表软件:电驴) , 格式是ed2k://
**thunder**

通过支持thunder (专用下载链接)协议的P2P软件访问该资源(代表软件:迅雷) , 格式是thunder://

### URL编码

URL编码: urI中的非ASCII码， 转为%ascii码。

为什么要有URL编码呢?
如果我写的一个中文的网页要在阿拉伯国家的电脑上进行显示。
中文字符在阿拉伯国家的电脑上会正常显示吗?
Url在线编码的工具: http://tool chinaz. com/Tools/URLEncode. aspx

## HTML标签的语义化

白话： 所谓标签语义化，就是指标签的含义。

选择标签的时候尽量让每一个标签都有正确的语义

## 为什么要有语义化标签

1. 方便代码的阅读和维护

2. 同时让浏览器或是网络爬虫可以很好地解析，从而更好分析其中的内容 

3. 使用语义化标签会具有更好地搜索引擎优化 


核心：合适的地方给一个最为合理的标签。

语义是否良好： 当我们去掉CSS之后，网页结构依然组织有序，并且有良好的可读性。

白话，一眼看去，就知道那个是重点，结构是什么，知道每块的内容是干啥的。

遵循的原则：先确定语义的HTML ，再选合适的CSS。

好处:

1. 在没有CSS的情况下,页面也能呈现出很好的内容结构。
2. 有利于SEO , 让搜索引擎爬虫更好的理解网页。
3. 方便其他设备解析(如屏幕阅读器、盲人阅读器等)。
4. 便于团队开发与维护。

总结：使用最合适的标签去做最合适的事情

# HTML常用标签

 首先 HTML和CSS是两种完全不同的语言，我们学的是结构，就只写HTML标签，认识标签就可以了。 不会再给结构标签指定样式了。

 HTML标签有很多，这里我们学习最为常用的，后面有些较少用的，我们可以查下手册就可以了。 

## 排版标签

排版标签主要和css搭配使用，显示网页结构的标签，是网页布局最常用的标签。

### 标题标签 (熟记)

标题使用 `h1 ~ h6` 来定义，用于突出显示文档内容。

```html
<h1>、<h2>、<h3>、<h4>、<h5>和<h6>
```

> 标题标签语义：  作为标题使用，并且依据重要性递减

其基本语法格式如下：

```html
<hn>   标题文本   </hn>
```

> 注意：  h1 标签因为重要，尽量少用，不要动不动就向你扔了一个h1。 一般h1 都是给logo使用，或者页面中最重要标题信息。
>
> H2以后的这些标签可以在一一个页面中有多个，但是不要滥用，滥用会导致网页的SEO受影响，搜索引擎会认为我们作弊。
> HI到H6标签不是用于字体大小的样式设置。
>
> - 从 h1到h6对搜索引擎来说权重会越来越小
> - 页面中最好只有一个h1标签
> - 标题最好不要嵌套如 h1内部包含 h2

### 段落标签( 熟记)

 在网页中要把文字有条理地显示出来，离不开段落标签，就如同我们平常写文章一样，整个网页也可以分为若干个段落，而段落的标签就是

~~~html
<p>  文本内容  </p>
~~~

是HTML文档中最常见的标签，默认情况下，文本在一个段落中会根据浏览器窗口的大小自动换行。

**特点：段落之间存在间隙、独占一行**

### 水平线标签(认识)

在网页中常常看到一些水平线将段落与段落之间隔开，使得文档结构清晰，层次分明。这些水平线可以通过插入图片实现，也可以简单地通过标签来完成，<hr />就是创建横跨网页水平线的标签。其基本语法格式如下：

```html
<hr />是单标签
```

 在网页中显示默认样式的水平线。

### 换行标签(熟记)

在HTML中，一个段落中的文字会从左到右依次排列，直到浏览器窗口的右端，然后自动换行。如果希望某段文本强制换行显示，就需要使用换行标签

```html
<br />
```

这时如果还像在word中直接敲回车键换行就不起作用了。

```html
<wbr />		软换行
```

提示:如果单词太长,或者您担心浏览器会在错误的位置换行,那么您可以使用wbr元素来添加Word Break
Opportunity (单词换行时机)。

## div span标签(重点)

div  span    是没有语义的     是我们网页布局主要的2个盒子     css+div

div 就是  division  的缩写   分割， 分区的意思  一般作为其他元素的父容器，把其他元素包住，代表一个整体，**一行只显示一个（独占一行）**

span, 跨度，跨距；范围    默认和普通文本没有区别

主要作用是对普通文本进行归类，**一行可以显示多个**

语法格式：

~~~html
<div> 这是头部 </div>    
<span>今日价格</span>
~~~

## 有语义的布局标签

header网页头部、nav网页导航、footer网页底部、aside网页侧边栏、section网页区块、article网页文章，以上标签显示特点和div一致，但是比div多了不同的语义

## 文本格式化标签(熟记)

在网页中，有时需要为文字设置**粗体、斜体或下划线**效果，这时就需要用到HTML中的文本格式化标签，使文字以特殊的方式显示。

**语义：突出重要性的强调语境，比普通文字更重要。**

**b  u  i  s   只有使用 没有 强调的意思**       

**strong加粗  ins下划线  em斜体  del删除线（表示的语义更强烈）**

**strong和em的区别：**

写法和展示效果是有区别的，一个**加粗**、一个**斜体**

**strong的强调性更强，em的强调性稍弱。**

**sup 上标	sub 下标**

## 不常用语义标签（了解）

```yacas
<var>定义变量。
<code>定义计算机代码。
<pre>定义预格式文本。原样显示文本内容包括空白、换行等。
<abbr>定义缩写。
<q>行内引用
<cite>定义引用、引证。
<blockquote>定义长的（块）引用。
<address>定义地址。
<dfn>定义一个定义项目。
<var>:用于标记具体变量名。
<kbd>:用于标记输入电脑的键盘或其他类型输入。
<samp>用于标记计算机程序的输出。
<small>用于设置描述、声明等文本。
<mark>用于突出显示文本内容，类似我们生活中使用的马克笔。
```


## 标签属性

使用HTML制作网页时，如果想让HTML标签提供更多的信息，可以使用HTML标签的属性加以设置。其基本语法格式如下：

```html
<标签名 属性1="属性值1" 属性2="属性值2" …> 内容 </标签名>
```

在上面的语法中，

1.标签可以拥有多个属性，必须写在开始标签中，位于标签名后面。

2.属性之间不分先后顺序，标签名与属性、属性与属性之间均以空格分开。

3.任何标签的属性都有默认值，省略该属性则取默认值。

采取  键值对 的格式   key="value"  的格式  

比如:  

```html
<hr width="400" />
```

属性  是 宽度  值    是 400 

提倡：   尽量不使用 样式属性。 

## 图像标签img (重点)

img标签需要展示对应的效果，需要借助标签的属性进行设置。其基本语法格式如下：

```html
<img src="图像URL" alt="当图片不显示时，会显示alt属性的文本" title="图片的标题" width="图片的宽度" height="图片的高度"/>
```

该语法中**src属性用于指定图像文件的路径和文件名，**他是img标签的必需属性。

### 常用图片格式

- 网络带宽成本很高，图片处理在保证用户体验好的前提下，**文件尺寸也要尽可能小**
- 图片属性静态文件，不要放在WEB服务器上，而放在云储存服务器上并使用CDN加速
- **以JPEG类型优先使用，文件尺寸更小**
- **小图片使用PNG，清晰度更高，**因为文件尺寸小，文件也不会太大
- **网页图标建议使用css字体**构建如 [iconfont](https://www.iconfont.cn/) 或 [fontawesome](https://fontawesome.com/icons?d=gallery)

**web中常用的图片格式有：**

**PNG格式**

PNG包括PNG-8和真色彩PNG (PNG-24和PNG-32) 。相对于GIF，PNG最大的优势是**体积更小**，支持alpha**透明**(全透明，半透明，全不透明)，并且颜色过渡更平滑，但PNG不支持动画。同时需要注意的是IE6是可以支持PNG-8的，但在处理PNG-24的透明时会显示为灰色。通常，图片保存为PNG-8会在同等质量下获得比GIF更小的体积，而半透明的图片只能使用PNG-24。

**总结：无损压缩格式，适合图标、验证码等。有些小图标建议使用css字体构建。	支持透明**

**JPG格式**

JPEG格式是网络上比较流行的一种格式，其文件扩展名为jpg或.jpeg。JPEG是一种**有损压缩格式**，其文件体积非常小，非常有利于网络传输，但由于是有损压缩，所以将一幅图像转换为JPEG格式后图像质量会降低。**一般用于广告，大的宣传图片，照片等。不支持透明**

**GIF格式**

GIF最突出的地方就是他**支持动画**，同时GIF也是一种**无损的图像格式**，也就是说修改图片之后，图片质量几乎没有损失。再加上GIF**支持透明**(全透明或全不透明)，因此很适合在互联网上使用。但GIF只能处理**256种颜色**。在网页制作中，GIF格式常常用于Logo、小图标及其他色彩相对单一的图像。

**总结:小、兼容性好、支持透明、色彩太多不行。**

### 像素

像素( px )是图像显示的最小单位
每个像素都能表示一种颜色
计算机显示出来的图像都是由一堆像素组成的

## 路径(重点、难点)

dos中的cd命令

cd命令格式: cd 路径
**“./”表示当前目录**
**cd ../返回上一级菜单(../表示上一级)**
**cd../../返回相对于当前目录的上两级菜单**
cd C:\Users\malunmac\ 直接到c盘的一个具体位置， 这就是绝对路径。
相对路径: / .. ..
绝对路径: C:\Users\

实际工作中，通常新建一个文件夹专门用于存放图像文件，这时再插入图像，就需要采用“路径”的方式来指定图像文件的位置。

**目录文件夹**：就是普通文件夹，里面只不过存放了我们做页面所需要的相关素材，比如html文件、图片等。

**根目录**：打开目录文件夹的第一层就是根目录

**路径可以分为： 绝对路径和相对路径**

### 绝对路径

绝对路径以Web站点根目录为参考基础的目录路径。之所以称为绝对，意指当所有网页引用同一个文件时，所使用的路径都是一样的

绝对路径包含`主机+服务器地址+目录+文件名`的完整路径“E:\xiaomi\images\logo.png”，或完整的网络地址

例如“http://www.itcast.cn/images/logo.gif”。

特点：从根路径下面开始找

缺点：一旦位置发生改变，那么就有可能出现文件（图片）找不到的情况

### 相对路径

**以引用文件之网页所在位置**为参考基础，而建立出的目录路径。因此，当保存于不同目录的网页引用同一个文件时，所使用的路径将不相同，故称之为相对路径。简单来说，**图片相对于HTML页面的位置**

**相对路径是指相对当前目录的地址**

```yacas
# 同级目录直接写:目标文件名字!
2.html
# 下级目录直接写:文件夹名/目标文件名字!
block/user.html
# 上级目录:直接下: ./目标文件名字!
../3.html
# 根目录中的文件
/bootstrap.html
```

1. 图像文件和HTML文件位于**同一文件夹：只需输入图像文件的名称即可，**

   如&lt;img src="logo.gif" /&gt;。

2. 图像文件位于HTML文件的下一级文件夹：输入文件夹名和文件名，之间用“/”隔开

   如&lt;img src="img/img01/logo.gif" /&gt;。

3. 图像文件位于HTML文件的**上一级文件夹：在文件名之前加入“../”** ，如果是上两级，则需要使用 “../ ../”，以此类推，如&lt;img src="../logo.gif" /&gt;

**对于网页来说,不管什么操作系统( Windows、Mac、 Linux) , 路径分隔符都是/ ,而不是\ **

## 注释

使用注释对一段html代码进行说明，方便自己或同事在未来清楚的明白代码意图。

为代码添加的具有解释性、描述性的信息，主要用来**帮助开发人员理解代码**
**浏览器执行代码时会忽略所有的注释**

注释的快捷键：
在VS Code中: **ctrl + /**

shift+alt+a 生成一个空的注释

```html
<!-- 这是一个标题 START -->
<h1>注释</h1>
<!-- 这是一个标题 END -->
```

## 链接标签(重点)

在HTML中创建超链接非常简单，只需用标签环绕需要被链接的对象即可，其基本语法格式如下：

```html
<a href="跳转目标" target="目标窗口的弹出方式" tabindex="-1">文本或图像</a>
```

显示特点：

- a标签默认文字有下划线
- a标签从未点击过，默认文字显示蓝色
- a标签点击过之后，文字显示为紫色（清楚浏览器历史记录可恢复蓝色）

**href**	跳转地址

**target**	目标窗口的弹出方式

- **_blank**	在新窗口打开

- **_self**	在自身窗口打开（默认）

- **_parent**	在上一级窗口打开，框架会经常使用

- **_top**	在浏览器的整个窗口打开，忽略任何框架

某个frame的name值，在某个frame中打开URL

**title**	链接提示文本

**tabindex**	可以调整tab选中元素的顺序

注意：

1.外部链接 需要添加 http:// www.baidu.com

2.内部链接 直接链接内部页面名称即可 比如 < a href="index.html"> 首页 </a >

3.如果当时没有确定链接目标时，通常将链接标签的href属性值定义为“#”(即href="#")，表示该链接暂时为一个空链接。

4.不仅可以创建文本超链接，在网页中各种网页元素，如图像、表格、音频、视频等都可添加超链接。

### 内部链接：

当前文档与目标文档在同一站点内

```html
<a href=目标文档位置及全称>
```

### 外部链接：

当前文档与目标文档不在同一站点内

```html
<a href=URL(网址)>
```

### E-mail链接：

并允许访问者向指定的地址发送邮件。

```html
<a href="mailto:1328370126@qq.com">给我发送邮件</a>
```

### 局部链接（锚点）

跳转到同一网页或其他文档中的指定位置。

**#+id属性	#+name属性**

创建锚点：

```html
<h2 id="锚点名称">显示内容</h2>或
<a name="锚点名称"></a>
```

链接锚点：

```html
<a href="#锚点名称">显示内容</a>
```

也可以跳转到不同页面的锚点

```html
<a href="article.html#comment-1">跳转到评论区</a>
```

### 拨打电话

点击以下链接后，手机会询问用户是否拨打电话。

```html
<a href="tel:99999999999">联系客服</a>
```

### 下载文件

默认情况下使用链接可以下载浏览器无法处理的文件，如果下载图片需要后台语言告之浏览器`mime`类型

```html
<a href="https://www.hdcms.com/HDCMS-201905072207.zip">下载HDCMS</a>
```

### 空链接：

就是没有目标端点的链接。建议写两个##，防止网页跳转到顶部

```html
<a href="#">显示内容</a>
```

### 脚本（伪）链接:

 是一种特殊的链接，当单击设置脚本链接的文本或图像时，可以运行相应的JavaScript语句

常用的脚本链接:

```html
例: <a href=javascrpit:alert('hello world')”)>弹出弹窗</a>`
<a href=onclick="alert('hello world')”)>弹出弹窗</a>`
```

关闭窗口:输入javascript:window.close();

打开窗口:输入javascript:window.open(‘文件名’);

### base 标签	基本的

```html
<base target="_blank">
```

base 可以设置整体链接的打开状态   

base 写到  <head> </head>  之间

把所有的连接 都默认添加 target="_blank"

##  实体字符（掌握）

HTML的空格合并现象

如果在html代码中同时并列出现多个空格、换行、缩进等，最终浏览器只会解析出一个空格

```yacas
空格	&nbsp;
版权号	&copy;
注册商标	&reg;
“	&quot;
'	&apos;
&	&amp;
<	&lt;
>	&gt;
```

## 注释标签

在HTML中还有一种特殊的标签——注释标签。如果需要在HTML文档中添加一些便于阅读和理解但又不需要显示在页面中的注释文字，就需要使用注释标签。其基本语法格式如下：

```html
    <!-- 注释语句 -->   ctrl + /       或者 ctrl +shift + / 
```

注释内容不会显示在浏览器窗口中，但是作为HTML文档内容的一部分，也会被下载到用户的计算机上，查看源代码时就可以看到。

## 列表标签

什么是列表？

把…制成表,以表显示

容器里面装载着文字或图表的一种形式，叫列表。

列表最大的特点就是  整齐 、整洁、 有序

场景：在网页中按照行展示关联性的内容，如：新闻列表、排行榜、账单等

特点：按照行的方式，整齐显示内容

种类：无序列表、有序列表、自定义列表

### 无序列表 ul （重点）

无序列表的各个列表项之间没有顺序级别之分，是并列的。如：新闻列表。

```html
<ul>
  <li>列表项1</li>
  <li>列表项2</li>
  <li>列表项3</li>
  ......
</ul>
```

- 列表的每一项前默认显示圆点标识
- ul标签中只允许包含li标签
- li标签可以包含任意内容

### 有序列表 ol （了解）

有序列表即为有排列顺序的列表，其各个列表项按照一定顺序排列定义，如：排行榜。

```html
<ol>
  <li>列表项1</li>
  <li>列表项2</li>
  <li>列表项3</li>
  ......
</ol>
```

所有特性基本与ul 一致。但是实际工作中，较少用 ol

### 自定义列表（理解）

定义列表常用于对术语或名词进行解释和描述，定义列表的列表项前没有任何项目符号。基本语法如下：

```html
<dl>
  <dt>名词1</dt>
  <dd>名词1解释1</dd>
  <dd>名词1解释2</dd>
  ...
  <dt>名词2</dt>
  <dd>名词2解释1</dd>
  <dd>名词2解释2</dd>
  ...
</dl>
```

- dd前会默认显示缩进效果
- dl标签中只允许包含dt/dd标签
- dt/dd标签可以包含任意内容

### 列表常用属性

列表相关的常见CSS属性有4个: **list-style-type**、 list-style-image、list-style-position、list-style
它们都可以继承,所以设置给**ol、ul**元素,默认也会应用到**li元素**

**list-style-type :**设置li元素前面标记的样式

disc(实心圆)、circle (空心圆)、square (实心方块)
decimal (阿拉伯数字)、lower-roman (小写罗马数字)、upper-roman (大写罗马数字)
lower-alpha (小写英文字母)、upper-alpha (大写英文字母)
**none** (什么也没有)

**list-style-image :**设置某张图片为li元素前面的标记,会覆盖list-style-type的设置

**list-style-position :**设置li元素前面标记的位置,可以取**outside（外部）、inside（内部）**2个值

**list-style :**是list-style-type、list-style-image、list-style-position的缩写属性

一般最常用的还是设置为none，去掉li元素前面的默认标记**list-style:none;**

**符号位置**

控制符号显示在内容外面还是内部

## 表格 table(会使用)

存在即是合理的。表格的现在还是较为常用的一种标签，但不是用来布局，常见处理、显示表格式数据。

### 创建表格

在HTML网页中，要想创建表格，就需要使用表格相关的标签。创建表格的基本语法格式如下：

```html
<table>
  <tr>
    <td>单元格内的文字</td>
    ...
  </tr>
  ...
</table>
```

在上面的语法中包含三对HTML标签，分别为 &lt;table&gt;</table&gt;、&lt;tr&gt;</tr&gt;、&lt;td&gt;</td&gt;，他们是创建表格的基本标签，缺一不可，下面对他们进行具体地解释

```yacas
1. table用于定义一个表格。
2. tr用于定义表格中的一行，必须嵌套在 table标签中，在table中包含几对tr，就有几行表格。
3. td/td：用于定义表格中的单元格，必须嵌套在<tr></tr>标签中，一对 <tr></tr>中包含几对<td></td>，就表示该行中有多少列（或多少个单元格）。
```

注意：

```yacas
1. <tr></tr>中只能嵌套<td></td>
2. <td></td>标签，他就像一个容器，可以容纳所有的元素
```

#### 表头标签

表头一般位于表格的第一行或第一列，其文本加粗居中，即为设置了表头的表格。设置表头非常简单，**只需用表头标签&lt;th&gt;</th&gt;替代相应的单元格标签&lt;td&gt;</td&gt;即可。**

#### 表格标题

**表格的标题： caption**

**定义和用法**

caption 元素定义表格标题。

```html
<table>
   <caption>我是表格标题</caption>
</table>
```

caption 标签必须紧随 table 标签之后。您只能对每个表格定义一个标题。通常这个标题会被居中于表格之上。

#### 表格结构（了解）

在使用表格进行布局时，可以将表格划分为头部、主体和页脚（页脚有兼容性问题）使语义更加清晰，具体如下所示：

```yacas
<thead></thead>：用于定义表格的头部。
必须位于<table></table> 标签中，一般包含网页的logo和导航等头部信息。
<tbody></tbody>：用于定义表格的主体。
位于<table></table>标签中，一般包含网页中除头部和底部之外的其他内容。
<tfood></tfood>：用于定义表格的底部。
位于<table></table>标签中，一般包含网页中底部的内容。
```

注：表格结构标签内部用于包裹tr标签
表格的结构标签可以省略
在一个table中，tbody是可以出现多次的，但是**thead、tfood只能出现一次。**

### table的常用属性

**align**	left、center、 right
规定表格相对周围元素的对齐方式。
**border**	1或”"
规定表格单元是否有边框，默认为"，表示没有边框
**cellpadding**	像素值
规定单元边沿与其**内容**之间的间距，默认1像素。
**cellspacing**	像素值
规定**单元格之间的间距**，默认2像素。
**width/height**	像素值或百分比
规定表格的宽度/高度。
**border-spacing**	
用于设置单元格之间的水平、垂直间距
table{ border-spacing: 10px 20px; }
2个值分别是cell之间的水平、垂直间距
如果只设置1个值，同时代表水平、垂直间距
**border-collapse**
**用于设置表格的细线边框**
table{ **border-collapse:collapse;** }  collapse 单词是合并的意思	表示边框合并在一起。

#### tr的常用属性

**valign**	单元格的垂直对齐方式

top（顶部）、middle（中间）、bottom（底部）、baseline（基线）

**align**	单元格的水平对齐方式

left、center、 right

#### th、td的常用属性

**width**	单元格的宽度

**height**	单元格的高度

**valign**	单元格的垂直对齐方式

top（顶部）、middle（中间）、bottom（底部）、baseline（基线）

**align**	单元格的水平对齐方式

left、center、 right

#### 合并单元格(难点)

将**水平或垂直**多个单元格**合并成一个单元格**

**跨行**合并（垂直合并成一个）：**rowspan**    

**跨列**合并（水平合并成一个）：**colspan**

公式：删除的个数 = 合并的个数 - 1   

合并的顺序 先上 先左 

**合并单元格步骤：**

1. 明确合并哪几个单元格

2. 通过左上原则，确定保留谁删除谁

   上下合并→只保留最上的，删除其他

   左右合并→只保留最左的，删除其他

3. 给保留的单元格设置：跨行合并(rowspan)或者跨列合并(colspan)

注：**只有同一个结构标签中的单元格才能合并**，不能跨结构标签合并(不能跨: thead、tbody、tfoot)

### 总结表格

1. 表格提供了HTML 中定义表格式数据的方法。
2. 表格中由行中的单元格组成。
3. 表格中没有列元素，列的个数取决于行的单元格个数。
4. 表格不要纠结于外观，那是CSS 的作用。


## 表单标签(掌握)

在HTML中，一个完整的表单通常由**表单域、表单控件（也称为表单元素）**和**提示信息**3个部分构成。

**表单域：**  

表单域是一个包含表单元素的区域。
在HTML标签中，<form>标签用于定义表单域，以实现用户信息的收集和传递。

**<form>会把它范围内的表单元素信息提交给服务器.**

他相当于一个容器，用来容纳所有的表单控件和提示信息，可以通过他定义处理表单数据所用程序的url地址，以及数据提交到服务器的方法。如果不定义表单域，表单中的数据就无法传送到后台服务器。

```html
<form action="url地址” method="提交方式" name="表单域名称">
各种表单元素控件
</form>
```

常用属性:
action	url地址
用指定接收并处理表单数据的服务器程序的url地址。

method	get/post
用于设置表单数据的提交方式，其取值为get或post。

name	名称
用于指定表单的名称，以区分同一个页面中的多个表单域。

**表单控件（表单元素）：**

​       包含了具体的表单功能项，如单行文本输入框、密码输入框、复选框、提交按钮、重置按钮等。

**提示信息：**

​        一个表单中通常还需要包含一些说明性的文字，提示用户进行填写和操作。

### input 控件(重点)

在英文单词中, input是输入的意思,而在表单元素中**<input>标签用于收集用户信息。**

```HTML
<input type="text">		文本框
<input type="password">	密码框
placeholder="占位符"
<input type="radio" checked>	单选按钮
name属性对于单选框有分组功能，有相同name属性值的单选框为一组，一组中只能同时有一个被选中
<input type="checkbox">	复选框
checked默认选中
<input type="file" multiple>	文件上传
multiple多文件选择
<input type="submit">	提交按钮
<input type="button">	点击按钮
<input type="reset">	重置按钮
submit、button、reset需要配合form标签使用
form使用方法：用form标签把表单标签一起包裹起来
<input type="hidden">	隐藏字段
<input type="image">	图片按钮
```

注：type属性值不要拼错或者多加空格，否则相当于设置了默认值状态：text（文本框）

#### input常用属性

在上面的语法中，&lt;input /&gt;标签为单标签，type属性为其最基本的属性，其取值有多种，用于指定不同的控件类型。除了type属性之外，&lt;input /&gt;标签还可以定义很多其他的属性。

***value***属性：用户输入的内容/初始值，提交之后会发送给后端服务器

**name**属性：定义input元素的名称，提交之后可以告诉后端发送过去的数据是什么含义

**后端接收到数据的格式是：name的属性值=value的属性值**

**checked**属性：标识单选或多选按钮是否被选中。

**readonly和*disabled***  属性不需要值。

***readonly*** 属性规定输入字段为只读（不能修改）：

***disabled*** 属性规定输入字段是禁用的。

被禁用的元素是不可用和不可点击的。

被禁用的元素不会被提交。

***size*** 属性规定输入字段的尺寸（以字符计）：

***maxlength*** 属性规定输入字段允许的最大长度：

name 和value是每个表单元素都有的属性值主要给后台人员使用.

name 表单元素的名字，**要求单选按钮和复选框要有相同的name值**

###  label标签(理解)

**label** 标签为 input 元素定义标注**（标签）**，常用于绑定内容与表单标签的关系。

作用：用于绑定一个表单元素, 当点击label标签的时候, 被绑定的表单元素就会获得输入焦点（光标），用来增加用户体验

如何绑定元素呢？
for 属性规定 label 与哪个表单元素绑定。
label标签的**for属性**应当与相关元素的**id属性相同。**

```html
<!--1.使用label标签把内容(如:文本)包裹起来
2.在表单标签上添加id属性
3.在label标签的for属性中设置对应的id属性值-->
<label for="male">Male</label>
<input type="radio" name="sex" id="male" value="male">
<!--1．直接使用label标签把内容(如:文本)和表单标签一起包裹起来，让包裹的表单标签获得焦点
2.需要把label标签的for属性删除即可-->
<label>
<input type="radio" name="sex" id="male" value="male">
</label>
```

### textarea控件(文本域)

如果需要输入大量的信息，就需要用到&lt;textarea&gt;&lt;/textarea&gt;标签。通过textarea控件可以轻松地创建多行文本输入框，该控件常见于留言板，评论。

其基本语法格式如下：

```html
<textarea cols="每行中的字符数" rows="显示的行数">右下角可以拖拽改变大小</textarea>
<!--实际开发中都是用css来改变大小-->
```

#### textarea常用属性

**cols** :	规定了文本域内可见宽度
**rows** : 	规定了文本域内可见行数
缩放的CSS设置
**禁止缩放:	resize: none;**
水平缩放:	resize: horizontal;
垂直缩放: 	resize: vertical;
水平垂直缩放: 	resize: both;

### select下拉菜单

使用select控件定义下拉菜单的基本语法格式如下

```html
<select multiple="multiple" size="2">
  <optgroup lable="水果"></optgroup>
  <option value="0">苹果</option>
  <optgroup lable="蔬菜"></optgroup>
  <option value="1">黄瓜</option>
  ...
</select>
```

注意：

1. &lt;select&gt;</select&gt;中至少应包含一对&lt;option></option&gt;。

2. 在option 中定义**selected =" selected "**时，当前项即为默认选中项。

3. **multiple属性规定可同时选择多个选项。**

   在不同操作系统中，选择多个选项的差异：

   -  windows：按住 **Ctrl** 按钮来选择多个选项
   -  Mac：按住 **command** 按钮来选择多个选项

4. optgroup定义选项分组

5. size：显示多少项

### DATALIST

input表单的输入值选项列表

```html
<form action="" method="post">
  <input type="text" list="lesson">
  <datalist id="lesson">
    <option value="PHP">后台管理语言</option>
    <option value="CSS">美化网站页面</option>
    <option value="MYSQL">掌握数据库使用</option>
  </datalist>
</form>
```

### button按钮

按钮有两种实现的方式

1. input实现

   <input type="button">

2. button实现

   <button type="button">

   **注意：button type属性默认值是submit**

### form表单域

表单域是一个**包含表单元素的区域**

在HTML中，**form**标签被用于定义表单域，即创建一个表单，以实现用户信息的收集和传递，**form会把它范围内的表单元素信息提交给服务器。**

创建表单的基本语法格式如下：

```html
<form action="url地址" method="提交方式" name="表单名称">
	各种表单元素控件
</form>
```

1. **传统的表单提交**
   将所有的input包裹到一个form中，form设置action(服务器的地址)，input/button类型是submit，点击submit,自动将所有的数据服务器
   弊端一：会进行页面的跳转(意味着服务器必须提前将一个页面写好，并且将写好的页面返回给前端，前端真接展示这个页面)服务器提前将页面写好：服务端渲染
   弊端二：不方便进行表单数据的验证
2. **前后端分离**
   通过JavaScript获取到所有表单的内容
   通过正则表达式进行表单的验证
   发送jax请求，将数据传递给服务器
   验证成功后，服务器会返回结果，需要前端解析这个数据，并且决定显示什么内容(前端渲染和前端路由)

#### form常用属性

1. **Action**
   在表单收集到信息后，需要将信息传递给服务器进行处理，action属性用于指定接收并处理表单数据的服务器程序的url地址。

2. **method**
   用于设置表单数据的提交方式，其取值为

   **get（默认）**

   在请求URL后面以**?**的形式跟上发给服务器的参数,多个参数之间用**&**隔开,比如
   http://ww.test.com/login?phone=123&password=234&lsex=1
   由于浏览器和服务器对URL长度有限制,因此在URL后面附带的参数是有限制的,通常不能超过1KB

   **post**

   发送给服务器的参数全部放在请求体中
   理论上，post传递的数量没有限制（具体还得看服务器的处理能力）

3. **name**
   用于指定表单的名称，以区分同一个页面中的多个表单。

4. **value**

   提交数据到服务器的值（后台程序PHP使用）

5. **target**

   在什么地方打开URL（参考a元素的target）

6. **enctype**

   规定在将表单数据发送到服务器之前如何对其进行编码。**数据传输类型**
   取值有3种
   application/x-www-form-urlencoded ：默认的编码方式
   multipart/form-data：**文件上传时必须为这个值,并且method必须是post**
   text/plain：普通文本传输

7. **accept-charset** :规定表单提交时使用的字符编码(默认值**UNKNOWN** ,和文档相同的编码)

8. **accept**

   在文件上传中使用 accept 属性，本例中的输入字段可以接受 GIF 和 JPEG 两种图像：

   ```html
   <form>
     <input type="file" name="pic" id="pic" accept="image/gif, image/jpeg" />
   </form>
   ```

   
   如果不限制图像的格式，可以写为：accept="image/*"。
   
   **accept 属性只能与 <input type="file"> 配合使用。**它规定能够通过文件上传进行提交的文件类型。
   
   **提示：**请避免使用该属性。应该在服务器端验证文件上传。

**注意：  每个表单都应该有自己表单域。**

### fieldset组合表单

<fieldset>将表单内容的一部分打包，生成一组相关表单的字段。	**表单元素组**
<legend>标签为feldset元素定义标题。

## 内联框架（已废弃）

iframe标签，元素会创建包含另外一个文档
的内联框架(即行内框架)

```html
<iframe name="frame1" src="http://www.baidu.com"width="800"height="500" frameborder="1"></iframe>
<a href="http://www.baidu.com" target="frame1">
```

可以设置高度和宽度(height,width )
去掉边框: frameborder设置为0;
scrolling：规定是否在iframe中显示滚动条
src：规定在iframe中引入的URL
srcdoc：规定在iframe中显示的页面内容
iframe的name属性配合超级链接的target属性，让iframe框架页面跳转	尽量不用

应用场景:数据传输、共享代码,局部刷新、第三方介入等。

## Emmet 语法

1.1 快速生成HTML结构语法

1. 生成标签 直接输入标签名 按tab键即可 比如 div 然后tab 键， 就可以生成 <div></div>
2. 如果想要生成多个相同标签 加上 * 就可以了 比如 div*3 就可以快速生成3个div
3. 如果有父子级关系的标签，可以用 > 比如 ul > li就可以了
4. 如果有兄弟关系的标签，用 + 就可以了 比如 div+p
5. 如果生成带有类名或者id名字的， 直接写 .demo 或者 #two tab 键就可以了
6. 如果生成的div 类名是有顺序的， 可以用 自增符号 $
7. 如果想要在生成的标签内部写内容可以用 { } 表示

1.2 快速生成CSS样式语法

CSS 基本采取简写形式即可. 

1. 比如 w200 按tab 可以 生成 width: 200px; 
2. 比如 lh26px 按tab 可以生成 line-height: 26px;

1.3 快速格式化代码

Vscode 快速格式化代码: shift+alt+f 

**也可以设置 当我们 保存页面的时候自动格式化代码:** 

1）文件 ------.>【首选项】---------->【设置】； 

2）搜索emmet.include; 

3）在settings.json下的【工作区设置】中添加以下语句： 

"editor.formatOnType": true, 

"editor.formatOnSave": true

# 查文档

经常查阅文档是一个非常好的学习习惯。

W3C :  http://www.w3school.com.cn/

MDN: https://developer.mozilla.org/zh-CN/

# XHTML

**XHTML 是以 XML 格式编写的 HTML。**

## 什么是 XHTML

- XHTML 指的是可扩展超文本标记语言
- XHTML 与 HTML 4.01 几乎是相同的
- XHTML 是更严格更纯净的 HTML 版本
- XHTML 是以 XML 应用的方式定义的 HTML
- XHTML 是2001年1月发布的 W3C 推荐标准
- XHTML 得到所有主流浏览器的支持

### 文档结构

- XHTML DOCTYPE 是*强制性的*
- <html> 中的 XML namespace 属性是*强制性的*
- <html>、<head>、<title> 以及 <body> 也是*强制性的*

### 元素语法

- XHTML 元素必须*正确嵌套*
- XHTML 元素必须始终*关闭*
- XHTML 元素必须*小写*
- XHTML 文档必须有*一个根元素*

### 属性语法

- XHTML 属性必须使用*小写*
- XHTML 属性值必须用*引号包围*
- XHTML 属性最小化也是*禁止的*

## <DOCTYPE&gt;是强制性的

XHTML 文档必须进行 XHTML 文档类型声明（XHTML DOCTYPE declaration）。

<html>、<head>、<title> 以及 <body> 元素也必须存在，并且必须使用 <html> 中的 xmlns 属性为文档规定 xml 命名空间。

## 如何从 HTML 转换到 XHTML

1. 向每张页面的第一行添加 XHTML <!DOCTYPE>
2. 向每张页面的 html 元素添加 xmlns 属性
3. 把所有元素名改为小写
4. 关闭所有空元素
5. 把所有属性名改为小写
6. 为所有属性值加引号

## HTML和XHTML的区别

DOCTYPE文档及编码
元素大小写
属性布尔值
属性引号
图片的alt属性
单标签写法
双标签闭合

# HTML5

## HTML5的新特性

HTML5的新增特性主要是针对于以前的不足，增加了一些**新的标签、新的表单和新的表单属性等。**
这些新特性都有兼容性问题，基本是IE9+以上版本的浏览器才支持，如果不考虑兼容性问题，可以大量使用这

## 文档类型设定

- document
  - HTML:        sublime 输入  html:4s
  - XHTML:      sublime 输入  html:xt
  - HTML5        sublime 输入  html:5       <!DOCTYPE html>

## 字符设定

```html
<!--	HTML与XHTML中建议这样去写	-->
<meta http-equiv="charset" content="utf-8">：

<!--	HTML5的标签中建议这样去写	-->
<meta charset="utf-8">：
```

## HTML5语法规范

特点：HTML5的语法更简洁和更宽松

HTML5在语法规范上也做了比较大的调整，去除了许多冗余的内容，书写规则更加简洁、清晰。

1. 简洁的文档声明。

```yacas
//HTML5的文档声明
<!--	 <!DOCTYPE html>	-->

//下面是以前的4.01过渡版本的文档声明
<!-- <!DOCTYPE HTML PUBLIC"-//W3C//DTD HTML4.01Transitional//EN""http://www.w3.org/TR/html4/loose.dtd">	-->
```

1. 标签支持大写和小写。

**建议：开发过程中所有标签名小写！**

1. 空标签可以关闭也可以不关闭。

建议：所有的标签都有关闭，空标签也建议关闭。 对自己来说至少要做到统一。比如：空标签要么都关闭要么都不关闭。

```html
 <!--空标签可以不关闭-->
<img src="" >
 <!--空标签也可以关闭-->
 <img src="" />
```

1. 双标签可以省略结束标签。但是建议永远不要省略，因为浏览器在自动给你补齐的时候，可能并不是你想要的。

```htmL
<!--在html5中，这是完全合法的。 只有开始标签没有结束标签-->
<div id=box>
```

1. 属性值双引号(“”)或单引号(”)均可以省略。

建议：不要省略双引号和单引号

```HTML
 <!--属性值的引号可以省略。 但是有一点例外：属性值如果有空格的时候，则引号不能省略，比如多个类名-->
<div id=box></div>
```

1. script、style、link标签的type属性可以省略。

```HTML
<!--属性 type="text/css" 可以省略-->
 <style></style>

 <!-- type="text/javascript" 可以省略-->
 <script></script>

 <!-- type="text/css" 可以省略-->
 <link rel="stylesheet" href=""/>
```

1. 更简单方法指定字符编码

```HTML
<!--HTML5指定页面字符编码的方式-->
 <meta charset="UTF-8">

<!--以前的版本指定页面字符编码的方式-->
 <meta http-equiv="Content-Type" content="text/html; charset=utf-8" /> 
```

1. html、head、body可以完全省略。

**建议永远不要省略！**

而且省略后有些浏览器中可能会崩溃

## 新增的元素和废除的元素

**新增的结构元素**
section、article、 aside、 header、 hgroup、 footer、 nav、 figure

**新增的其他元素**
video、audio、 embed、mark、 progress、 meter、 time、 ruby、 rt、 rp、wbr
canvas、command、details、 datalist、 datagrid、 keygen、 output、 source
menu

**新增的input元素的类型**
email、url、 number、 range、 Date Pickers

**废除的元素**
能使用CSS替代的元素: basefont、 big、 center、 font、 S、tt、 u等
不再使用frame框架
只有部分浏览器支持的元素
其他被废除的元素

## 新增的属性和废除的属性

**新增的属性**
表单相关的属性
链接相关的属性
其他属性

**废除的属性**

...... 

**全局属性**
contentEditable属性
designMode属性
hidden属性
spellcheck属性
tabindex属性

## 新增的主体结构元素

article元素、section元素、nav元素、aside元素、time元素与微格式、pubdate属性

### main元素（一次）

**主内容。**主内容中还可以有各种子内容区段，可用article、section和 div表示。

### article元素

article元素代表文档、页面或应用程序中**独立的**、完整的、可以独自被外部引用的**内容**。它可以是一篇博客或者报刊中的文章，一篇论坛帖子、 一段用户评论或独立的插件，或其他任何独立的内容。
**article元素是可以嵌套使用的**
**article元素可以用来表示插件**

### section元素

section元素用于对网站或应用程序中页面上的内容进行**分块**。一个section元素通常由内容及其标题组成。但section元素并非一个普通的容器元素;当一个容器需要被直接定义样式或通过脚本定义行为时，推荐使用div而非section元素。

```yacas
<article>元素与<section>元素很容易混淆。
```


在考虑何时使用 section 的时候， 记住定义中“具有相似主题的一组内容”这一条是 很有帮助的。 这也是 section 区别于 div 的另一个原因。

section 和 article 的区别在于， section 在本质上组织性和结构性更强，而 article 代表的是自包含的容器。

**对内容进行标记时，并非总能分出对和错，只是大多数时候有正确的选择。而其他时候，就只能依靠个人对最适合描述内容的 HTML 元素的感觉了。**

在考虑是否使用 section 的时候，一定要仔细思考，不过也不必每次都对是否用对感到担心。有时，些许主观并不会影响页面正常工作。

### nav元素

nav元素是一个可以用作页面导航的连接组，其中的导航元素链接到其他页面或当前页面的其他部分。并不是所有的连接组都要被放进nav元素，只需要将主要的、基本的链接组放进nav元素即可。
nav元素应用场景:
传统导航条、侧边栏导航、页内导航、翻页操作

### aside元素

aside元素用来表示**当前页面或文章的附属信息部分，**它可以包含与当前页面或主要内容相关的引用、**侧边栏**、广告、导航条，以及其他类似的有区别于主要内容的部分。

### time元素格式

time标签定义公历的时间（24 小时制）或日期，时间和时区偏移是可选的。

该元素能够以机器可读的方式对日期和时间进行编码，这样，举例说，用户代理能够把生日提醒或排定的事件添加到用户日程表中，搜索引擎也能够生成更智能的搜索结果。

#### pubdate属性

指示time元素中的日期 / 时间是文档（或最近的前辈 article元素）的发布日期

## 新增的非主体结构元素

### header元素（一次）

header元素是一种具有引导和导航作用的结构元素，通常用来放置整个页面或页面内的一个内容区块的标题，但是也可以包含其他内容，例如数据表格、搜索表单或相关的logo图片。

### footer元素（一次）

footer元素可以作为其上层父级内容区块或是一个根区块的脚注。footer通常包括其相关区块的脚注信息，如作者、相关阅读链接及版权信息等。

### hgroup元素

hgroup元素是将标题及其子标题进行分组的元素。hgroup元素通常会将h1~h6元素进行分组，譬如一个内容区块的标题及其子元素算一组。

### address元素

address元素用来在文档中呈现联系信息，包括文档作者或文档维护者的名字、他们的网站链接、电子邮箱、真实地址、电话号码等。address应该不只用来呈现电子邮箱或真实地址，还用来展示跟文档相关的联系人的所有联系信息。

注意:
这些语义化标准主要 是针对**搜索引擎**的
这些新标签页面中可以使用**多次**
在IE9中,需要把这些元素转换为**块级元素**
其实,我们移动端更喜欢使用这些标签

## 多媒体标签

- embed：标签定义嵌入的内容
- object：定义一个嵌入的对象
- audio：播放音频
- video：播放视频

### 多媒体 embed

embed可以用来插入各种多媒体，格式可以是 Midi、Wav、AIFF、AU、MP3等等。url为音频或视频文件及其路径，可以是相对路径或绝对路径。

```html
<embed src="http://player.youku.com/player.php/sid/XMTI4MzM2MDIwOA==/v.swf" allowFullScreen="true" quality="high" width="480" height="400" align="middle" allowScriptAccess="always" type="application/x-shockwave-flash"></embed>
```

### 多媒体object

object 标签用于包含对象，比如图像、音频、视频、Java applets、ActiveX、PDF 以及 Flash。

object元素需要配合param元素一起完成（较少使用）

### 多媒体视频 video

Adobe与苹果公司对 FLASH都不支持或消极状态，这时HTML提供对视频格式的支持，除了使用html提供的标签来播放视频外，也有很多免费或付费的插件，如[video.js](https://videojs.com/) 、[阿里云播放器](https://help.aliyun.com/document_detail/57314.html) 等等。

语法

```html
<video src="文件地址" controls="controls"></video>
```

目前，video元素支持三种视频格式：MP4、WebM、Ogg**（全部支持MP4格式）**

**autoplay**	自动播放（谷歌浏览器需要添加muted来解决自动播放问题）

preload	如果出现该属性，则视频在页面加载时进行加载，并预备播放。如果使用 "autoplay"，则忽略该属性。
如果视频观看度低可以设置为 `preload="none"` 不加载视频数据减少带宽。
如果设置为 `preload=metadata`值将加载视频尺寸或关键针数据，目的也是减少带宽占用。
设置为`preload="auto"` 时表示将自动加载视频数据

**controls**	是否显示默认播放控件

**loop**	循环播放

width	设置播放窗口宽度

height	设置播放窗口的高度

**src**	视频URL地址

**poster**	加载等待的画面图片

**muted**	静音播放

### 多媒体音频 audio

HTML对声音格式文件也提供了很好的支持。

目前，audio元素支持三种视频格式：**MP3**、Wav、Ogg**（全部支持MP3格式）**

语法

```HTML
<audio src="文件地址" controls="controls"></audio>
```

**autoplay**	自动播放

**controls**	是否显示默认播放控件

**loop**	循环播放    如果这个属性不写 默认播放一次        loop  或者  loop = “loop”    表示无限循环

**muted**	静音播放

**src**	要播放音频的URL

由于版权等原因，不同的浏览器可支持播放的格式是不一样的

### 多浏览器支持的方案

**source元素指定多个播放格式与编码：**
source元素可以为同一个媒体数据指定多个播放格式与编码方式，以确保浏览器可以从中选择一种自己支持的播放格式进行播放。选择**顺序自上而下，直到选择到所支持的格式为止。**
使用方法：

```HTML
<video>
 <source src="video.m4v" type="video/mp4" />
 <source src="video.webm" type="video/webm" />
 <source src="video.ogv" type="video/ogg" />
 <source src="video.mp4" />
</video>
```

各种设备对编码格式的支持情况：
webm(.webm)格式的视频 火狐4.0+、chrome6.0+、opera10.6+
mp4(.m4v)格式的视频 IE9.0+ 、Safari3.1+ 、iso5.0 、Android4.0+
ogg(.ogv)格式的视频 火狐3.5+、chrome3.0+、opera10.5+
mp4(.mp4)格式的视频 IE9.0+ 、Safari3.1+ 、iso3.0 、Android2.3+

### 多媒体标签总结

音频标签和视频标签使用方式基本一致
浏览器支持情况不同
**谷歌/火狐浏览器把音频和视频自动播放禁止了**
我们可以给**视频标签添加muted属性来静音播放视频,音频不可以(可以通过JavaScript解决)**
**视频标签是重点**,我们经常设置自动播放,不使用controls控件,循环和设置大小属

## 表单新增元素与属性

### form属性

在HTML4中，表单内的从属元素必须书写在表单内部，而在HTML5中，可以把他们书写在页面上任何地方，然后为该元素指定一个form属性，属性值为该表单的id,这样就可以声明该元素从属于指定表单了。

**注意：form属性是那些表单元素的属性**，他的值是某一个<form>的 id值

在表单特别复杂的时候比较有用。

```HTML
<form id="testform"> 
	<input type="text">
</form>
<textarea form="testform"></textarea>
```

**formaction属性**

在HTML4中，一个表单内的所有元素只能通过表单的action属性被统一提交到另一个页面，而在HTML 5中可以为所有的提交按钮，增加不同的formaction属性，使单击不同的按钮时可以**将表单提交到不同的页面。**

**formmethod属性**

在HTML4中，一个表单内只能有一个action属性用来对表单内所有元素统一指定提交页面，所以每个表单内页只有一个method属性来统一指定提交方法。 在HTML5 中，可以使用formmethod属性来对每-一个表单元素**分别指定不同的提交方法。**

**formenctype属性**

在HTML4中，表单元素具有一个enctype属性，该属性用于指定在表单发送到服务器之前应该如何对表单内的数据进行编码。

在HTML5中，可以使用formenctype属性对表单元素**分别指定不同的编码方式。**

**formtarget属性**

在HTML4中，表单元素具有一个target属性， 该属性用于指定在何处打开表单提交后所需要加载的页面。
在HTML5中，可以对多个提交按钮分别使用**formtarget属性来指定提交后在何处打开所需加载的页面。**

### 新增的input元素

HTML5 新增了很多输入类型，它们最大的作用就是可以限制用户输入的数据，不需要引入额外的JavaScript 代码。这些新的输入类型最赞的一点，就是在那些不支持新特性的浏 览器中，它们会被降级显示为一个标准的文本输入框。

**在移动端显示的时候，不同的输入类型弹出的虚拟键盘的布局是不一样的。**

1.url类型、email类型、date类型、time类型、datetime类型、 datetime-local类型、month类型、week类型、 **number**类型、 range类型、 **search**类型、 **Tel**类型、color类型

#### **url类型**

要求必须输入一个合法的url。

#### **email类型**

要求输入的内容中是个email，即必须包含@符号。
当提交的信息不符号格式时，浏览器会生成警告信息。

**注意：不同的浏览器警告信息是不同的。**

```HTML
<form action="#">
   <input type="email">
   <p><input type="submit"></p>
</form>
```

#### 时间相关类型

**date、month、week、time、datatime、datetime-local**

把type设置成这几个值，会和设置成color差不多，会弹出一个与日期时间相关的选择器，可以从中选择日期或时间。
在移动端显示效果会好一些。pc端目前只有chrome实现了，firefox和safari还没有实现。

**step**	间隔：date 缺省是1天，week缺省是1周，month缺省是1月

**min**	最小时间

**max**	最大时间

```html
<input type="date" step="5" min="2020-09-22" max="2025-01-15" name="datetime">
```

#### **number类型**

要输入的内容是数字。
这种输入类型默认还提供控制按钮，允许用户简单地点击向上或向下来改变数值。
只能输入数字。(小数点是可以)
也可以添加属性min和max来限制输入的数字的范围。

```HTML
<form action="#">
   <input type="number" min="10" max="30">
   <p><input type="submit"></p>
</form>
```

#### **tel类型**

期望输入一个电话号码。
由于各个地区的电话号码格式都不一样，所以目前几乎所有的浏览器都不会对电话号码做出验证。在移动端会默认调起数字键盘。

#### **search类型**

专为用户输入搜索查询而设计的文本字段。功能上与 `text` 输入相同, 但是可以通过 `user agent` 进行不同样式的设置。

```HTML
<form action=""
" method=" post">
<input type="search" name="houdunren" list=" lesson"/>
<datalist id="lesson">
<option value="MYSQL">数据库管理 </opt ion>
<option value="PHP">高效后 台语言</option>
<option va lue="CSS">美化网页样式</option>
</datalist>
</ form>
```


#### **color类型**

会在支持该特性的浏览器中生成一个颜色选择器，让用户可以选择十六进制的颜色值。

#### **range类型**

会生成一个滑动条滑动条可以手动拖动。

这个滑动条最大的不便是不给用户展示当前的进度。如果非要显示进度只能通过js来完成。

```HTML
<form action="#" method="get">
   <p>30</p>
   <input type="range" name="a" min="0" max="100" value="30" onchange="show(this);">
   <p><input type="submit" value="提交"></p>
 </form>
 <script type="text/javascript">
   var p = document.getElementsByTagName("p")[0];
   function show(ele) {
     p.innerHTML = ele.value;
   }
 </script>
```

### 综合案例

验证的时候必须添加from表单域

```html
<form action="">
  <fieldset>
    <legend>学生档案</legend>
    <label for="userName">姓名:</label>
    <input type="text" name="userName" id="userName" placeholder="请输入用户名"> <br>
    <label for="userPhone">手机号码:</label>
    <input type="tel" name="userPhone" id="userPhone" pattern="^1\d{10}$"><br>
    <label for="email">邮箱地址:</label>
    <input type="email" required name="email" id="email"><br>
    <label for="collage">所属学院:</label>
    <input type="text" name="collage" id="collage" list="cList" placeholder="请选择"><br>
    <datalist id="cList">
      <option value="前端与移动开发学院"></option>
      <option value="java学院"></option>
      <option value="c++学院"></option>
    </datalist><br>
    <label for="score">入学成绩:</label>
    <input type="number" max="100" min="0" value="0" id="score"><br>
   <form action="">
    <fieldset>
    	<legend>学生档案思密达</legend>
    	<label>姓名: <input type="text" placeholder="请输入学生名字"/></label> <br /><br />
    	<label>手机号: <input type="tel" /></label> <br /><br />
    	<label>邮箱: <input type="email" /></label> <br /><br />
    	<label>所属学院:  <input type="text" placeholder="请选择学院" list="xueyuan"/>
    	<datalist id="xueyuan">
    		<option>java学院</option>
    		<option>前端学院</option>
    		<option>php学院</option>
    		<option>设计学院</option>
    	</datalist>
    	<br /><br />
    	<label>出生日期:   <input type="date" /></label> <br /><br />
    	<label>成绩:  <input type="number" /></label> <br /><br />
    	<label>毕业时间:  <input type="date" /></label> <br /><br />
    	<input type="submit" />  <input type="reset" />
    </fieldset>
    </form>
    <label for="inTime">入学日期:</label>
    <input type="date" id="inTime" name="inTime"><br>
    <label for="leaveTime">毕业日期:</label>
    <input type="date" id="leaveTime" name="leaveTime"><br>
    <input type="submit">
  </fieldset>
</form>
```

### 表单验证

```html
<body>
<script>
    function check(){
        var email = document.getElementById("email");
        if(email. value= =""){
            alert("请输入email");
            return faLse;
        }else if(!email. checkValidity()){
           alert ("请输入正确的Email地址");
            return false;
        }
    }
</script>
<form id="testform" onsubmit="check()" novalidate "'true">
	<label for="email">Email</label>
	<input name="email" type ="email" id="email"><br/>
	<input type="submit">
</form>
</body>
```

### 新增的表单属性

#### **placeholder**属性（*）

在用户没有输入任何文字时，显示placeholder的值。就是**占位符**，并且给用户提示要输入什么样的类型的数据。当用户输入数据后，placeholder的值会自动消失

可以通过::伪元素修改placeholder里的字体颜色

```HTML
<form action="#">
   <input type="text" placeholder="请输入你的账号">
   <input type="submit" value="提交">
 </form>
```

#### **autofocus**属性（*）

为文本框、选择框或按钮控件加上autofocus属性，当画面打开时，该控件**自动获得光标焦点**。

在整个页面中不要让多个元素获取焦点，否则有可能会出现混乱，不同的浏览器处理方式不一样，有的是先出现的获取，有的后出现的获取。

#### **autocomplete**属性（*）

很多浏览器默认**提供自动完成功能以帮助用户输入。**以往用户可以在浏览器设置中打开 或关闭这项功能，现在我们还能告知浏览器我们不想在某个表单或表单域上使用自动完成功能。这不仅仅能保护敏感数据（例如银行账户），还可以让你确保用户用心填写表单，手工输入一些值。

autocomplete属性有两个值：**on和 off。**
正常情况，高级浏览器都开启了自动完成功能
把autocomplete的属性值改成off之后，则不会再有自动完成功能，只能挨个手动输入。

需要放在表单内，同时加上name属性同时成功提交

**注意：也可以把这个属性给form标签，则这个form下的所有input都不会再有自动完成功能！**

#### **disabled**属性（*）

在某些情况下，你可能不想让访问者使用表单中的某些部分。例如，你可能希望 在所有必填字段完成之前**禁用**提交按钮。

可以使用disabled属性完成这个功能。

写法：disabled或disabled=”disabled”

```HTML
<form action="#">
   <input type="text">
   <input type="button" value="我是被禁用的按钮" disabled>
 </form>
```

#### **readonly**属性（*）

让一个表单**只读**
只能用于允许用户输入的表单元素。使用readonly后，则这个表单元素就成为只读而无法输入了。

注意：**disabled和readonly**都是让这个元素处于只能看到不能更改的状态，但是他们还是有很大的区别的。

1. 作用范围：disabled可以用在任何的表单元素中。readonly只能用于允许用户输入的表单元素。
2. 对元素的影响：disabled属性阻止对元素的一切操作，例如获取焦点，点击事件等等。 
   readonly属性只是将元素设置为只读，其他操作正常。
3. 表单提交：disabled属性可以让表单元素的值无法被提交。readonly属性则不影响提交问题。

#### **required**属性（*）

表示这个表单元素必须输入（**不能为空**），否则提交失败。

required只写属性名可以不写属性值，如果写属性值就和属性名保持一致就可以了。

required=”rquired”

```HTML
<form action="#">
   <input type="text" placeholder="请输入你的账号" required>
   <input type="submit" value="提交">
 </form>
```


#### optional属性（*）

表示这个表单元素为**非必填**

#### **multiple**属性（*）

可以多选文件提交

#### valid/invalid

有效和无效

#### labels属性

#### control属性

在HTML5中，可以再标签内部放置一个表单元素，并且通过该标签的control属性来访问该表单元素。


#### list属性

在HTML5中，为单行文本框增加了一个list属性 ，该属性的值为某个datalist元素的id。datalist元素也是HTML5中新增的元素，该元素类似于选择框，但是当用户想要设定的值不在选择列表之内时，允许自行输入。datalist元素本身并不显示，而是当文本框获得焦点时以提示输入的方式显示。

#### **novalidate属性**

**关闭表单的自动验证功能。**比如我们添加了required属性，则如果没有输入则不准提交，如果再添加上novalidate属性，则不再进行任何的验证。

注意：novalidate是用在<form>标签中

多了解一点：给提交提交按钮添加属性 formnovalidate 和在 <form>中添加novalidate属性是一样的效果。

#### pattern属性

在HTML5中，对input元素使用pattern属性，并且将属性值设为某个格式的正则表达式，在提交时会针对这些进行检查，检查其内容是否符合给定格式。当输入的内容不符合给定格式时，则不允许提交，同时在浏览器中显示信息提示文字，提示输入的内容必须符合给定格式。（**正则验证**）

如果感觉自带的验证不通过的提示太low，可以自定义不同过时的提示信息。

只需要在响应的表单元素(input)中添加属性title，他的值就是自定义的提示信息

```HTML
<form action="#">
   <input type="tel" pattern="1[3578]\d{9}" placeholder="请输入11手机号码"
   title="你神经病，你家的电话是这个格式啊">
   <input type="submit">
 </form>
```

#### SelectionDirection属性

这对input元素与textarea元素，当用户在这两个元素中用鼠标选取部分文字时，可以使用该属性来获取选取方向。当用户正向选取文字时，改属性值为“forward” ，当用户反向选取文字时，该属性值为“backward”。当用户没有选取任何文字时，该属性值为“forward” 。

#### indeterminate属性

对于复选框checkbox元素来说，过去只是选取与非选取这两种状态。在HTML5中，可以在JavaScript脚本代码中对该元素使用indeterminate属性，以说明复选框处于“尚未明确是否选取”状态。

## 增强的页面元素

### figure元素和figcaption元素

&lt;figure&gt;标签规定独立的流内容（图像、图表、照片、代码等等）。


figure元素的内容应该与主内容相关，同时元素的位置相对于主内容是独立的。如果被删除，则不应对文档流产生影响。

**<figure>主要用来标记图片的。**


以前添加图片列表经常这样写：

```HTML
<li>
<p>这个是个美女图片</P><img src="" />
</li>
```

上面这种写法明显没有语义。使用figure可以增加语义。使用<figure>替换掉<li>

```HTML
<figure>
  <p>这个是美女图片</p>
  <img src="meinv.jpg" />
</figure>

<p>是这个图片的标题，则可以使用<figcaption>来替换
<figure>
  <figcaption>这个是美女图片</figcaption>
  <img src="meinv.jpg" />
</figure>
```

### details元素和summary元素

详情

```html
<script>
    function detail_onclick(detail){
        var p = document. getElementById("p");
        if(detail. open){
            p.style.visibility = "hidden";
        }else{
            p.style.visibility = "visible";
        }
    }
</script>
<details id="dateil" onclick="detail_onclick(this)">
<!--<summary>速度与激情7</summary> 注释掉会显示详细信息-->
<p id="p" styLe="visibility: hidden">你好么， 这是为保罗特意打造的电影</p>
</details>
```

### mark元素

<mark> 标签定义带有记号的文本。

出于引用的目的，对与另一个上下文相关的文本进行**突出显示**

### progress元素和meter元素

它指示某项任务的完成进度。 可以用它表示一个进度条

<progress></progress>

progress主要支持三个可选的属性：max，value和form

- max属性指定任务的总工作量。其值必须大于0.其默认值是1
- value是任务已经完成量。

可以通过js来动态的更改value的值，从而达到显示任务动态的完成情况。

<progress max="100"></progress>

```HTML
 <script type="text/javascript">
   var pro = document.getElementsByTagName("progress")[0];
   var i = 0;
   setTimeout(function step() {
     //更改progress的value的值
     pro.value = i++;
     if(i == 100) return;
     setTimeout(step, 100);
   }, 100)
 </script>
```

meter元素规定范围内的数值量

```html
<meter value="40" min="0" max="100" Low="10" high="90" optimum ="80"></meter>
```

### ol、dl、cite、 small

```html
<!--ol	start="5"从5开始 reversed倒序-->
<ol start="5" reversed>
    <li>列表1</1i>
    <li>列表2</1i>
    <li>列表3</li>
</ol>
<!--dl-->
<dl>
    <dt>Hello</dt>
    <dd>你好就是Hello</dd>
    <dt>博客</dt>
    <dd>你喜欢看博客么</dd>
</dl>
<!--cite元素表示作品的标题	斜体显示-->
<h3>cite元素</h3>
<p>
    我最喜欢的电影史<cite>速度与激情</cite></p>
<!--small元素	标识小字印刷体的元素-->
<small>123</small>
```

## API 之 Range 对象

### Range对象基本概念

一个Range对象代表页面上的一段连续区域。通过Range对象，可以获取或修改网页上的任何区域。

# 补充

## 布尔属性

布尔属性可以没有属性值,写上属性名就代表使用这个属性
常见的布尔属性有disabled、checked、 readonly、 multiple、 autofocus、 selected
如果要给布尔属性设值,值就是属性名本身

## 文字注解与文字方向

**ruby**标签定义ruby**注释**(中文注音或字符) , **rt** 标签定义字符(中文注音或字符)的解释或发音。

**bdo**标签可**覆盖默认文本方向**

```HTML
span{ direction: rtl; unicode-bidi:bidi-override;}
<ruby>
	寒<rt>han</rt>冬
</ruby>
<p>
	<bdo dir="rtl">爱神</bdo>端框架
</p>
<p>
	<span>爱神的箭</span>卡后端框架爱迪生
</p>

```

## 表格扩展

添加单线		border-collapse : collapse 

隐藏空单元	empty-cells : hide

斜线分类		border / rotate

列分组			colgroup / col

## 扩展标签

### map与area

定义一个客户端图像映射。图像映射( image-map )指带有可点击区域的一幅图像。**area元素永远嵌套在map元素内部。**area 元素可定义图像映射中的区域。area元素的href属性定义区域的URL，shape属性来定义区域的形状，coords属性定义热区的坐标。

给特殊图形添加链接，area能添加的热区的形状:矩形、圆形、多边形。

```html
<!--矩形 rect、圆形 cirt、多边形 poly-->
<img src="images/1.jpg" alt="" usemap="#star">
<map name="star">
    <area shape="rect" coords="100 200 250 100" href="http://www.taobao.com" alt="">
</map>
```

 