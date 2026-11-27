# 直播主题：🌈主题：机器学习断点回归前沿

# 英文主题：Frontiers of Machine Learning Regression Discontinuity

> 直播时间：2025年07月13日

> 来源：数量经济学微信公众号（计量经济学服务中心）
> 
> 数量经济学 &emsp; [计量经济网](https://www.aistata.cn/)  || [AI 工具导航](https://www.aistata.cn/AITools/) || [2017-2026年，10年Stata经典课程](https://www.aistata.cn/)  || [DID专题知识库](https://www.aistata.cn/blogs/DID2023.html)  || [AI 知识库](https://www.aistata.cn/2025AI.html)

> ### [计量经济网](https://www.aistata.cn/)
> 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。

&emsp;





## 🌈❤️最新Stata课程--2017-2026年，数量经济学Stata课程已开设10年，10年Stata经典课程报名中！

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/Stata%E8%AF%BE%E7%A8%8B%E5%AE%A3%E4%BC%A0%E5%9B%BE%E7%89%87.png)

# 2025机器学习断点回归Stata应用--公开课直播回顾

2025年7月13日19:30-20:45，数量经济学进行了一场机器学习断点回归Stata应用的专题公开课直播。

本次直播主要围绕机器学习断点回归Stata应用展开，课程内容如下：

- 断点回归简介
- 精确断点回归与模糊断点回归
- 局部多项式
- 带宽与核函数
- 机器学习在断点回归中应用
- Stata操作与应用

[断点回归两大分析框架及进展、操作应用--2024Stata暑假班--精彩片段](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650758515&idx=1&sn=0196dcc9e2cda5b48584be1b88ce1731&scene=21#wechat_redirect)

[2025--断点回归前沿进展必读论文推荐](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650762269&idx=1&sn=0845eebd61d85df7c5d6890e0391c0fd&scene=21#wechat_redirect)

[2025最新断点回归前沿进展必读的4篇论文推荐（附Deepseek AI文献速读）](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650764160&idx=1&sn=42022bf3ae2c0815cc5b842233dd2ed7&scene=21#wechat_redirect)

# **1、断点回归简介**

断点回归由Thistlewaite and Campbell(1960)首次使用，但直到1990年代末才引起经济学家的重视。Thistlethwaite、Campbell于1960年首次提出使用断点回归设计研究处理效应， 在该文中他们的目的是研究奖学金对于未来学业的影响, 学生是否获得奖学金取决于考试的分数。此后30年, 该方法并未引起学术界的重视，直到1990年以后, 断点回归设计开始被应用于各种领域，并且近年来成为因果分析和政策评估领域最重要的研究方法。

Hahn et al(2001)提供了断点回归在计量经济学理论基础。目前，断点回归在教育经济学、劳动经济学、健康经济学、政治经济学以及区域经济学的应用仍方兴未艾。参见Imbens and Lemieux(2008)，Van Der Klaauw(2008)以及Lee and Lemieux(2010)的文献综述。

在进行断点回归（RD）设计时，一般需要检验参考变量分布连续性检验/检验内生分组

这里检验内生分组，即主要检验配置变量，其实就是RD中个体是否将自行进入断点两侧，决定是否进入实验的，并是否存在某种跳跃性的变化。如果存在内生分组，个体将自行进入实验，导致在断点两侧的分布不均匀，这样分组变量x的密度函数f（x）在x=c处不连续，出现左右极限不相等的情况。

McCrary（2008）提出了一种核密度函数的检验方法（命令是DCdensity，介绍见下述操作），将参考变量划分成不同的区间并计算各区间中的个体数量，如果个体能够操纵参考变量，我们将能观测到断点左右个体数量有较大差别，比如很多个体通过操纵到了断点的右侧，那么，在断点右侧的区间中个体数量可能将大大超过断点左侧区间中个体的数量，利用带宽选择和曲线拟合方法， 可以检验在断点处c是否存在跳跃 。


> 来源：数量经济学微信公众号（计量经济学服务中心）
>
> 数量经济学 &emsp; [计量经济网](https://www.aistata.cn/)  || [AI 工具导航](https://www.aistata.cn/AITools/) || [2017-2026年，10年Stata经典课程](https://www.aistata.cn/)  || [DID专题知识库](https://www.aistata.cn/blogs/DID2023.html)  || [AI 知识库](https://www.aistata.cn/2025AI.html)

> ### [计量经济网](https://www.aistata.cn/)
>
> 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。



# 引言

数量经济学微信公众号从2023年3月开始公开课至今，已进行过多期免费公开分享（直播分享截图等详见视频号动态等）。

最近一次，于2025年11月–2026年1月推出的系列公开课，从理论知识与实践操作两方面展示当前AI大模型+机器学习与因果推断前沿方法与应用动态，内容丰富且可操作性强，包括但不限于AI+Stata+Python+R 前沿。



2025年11月–2026年1月系列公开课聚焦AI-Stata-Python-R等工具，涵盖AI大模型、交叠DID前沿、面板数据图形实现、机器学习因果推断检验、机器学习学术应用、Python与R因果推断应用等前沿主题！目前已经成功举办，具体安排如下：

- AI大模型在机器学习全流程中应用
- 现代DID专题/高级DID
- Lasso机器学习因果推断检验
- 空间DID专题
- 异质性DID专题
- 交叠DID国内新趋势、新进展
- AI大模型赋能DID学术应用
- Stata-Python-R--因果推断方法的图形实现
- Python机器学习因果推断
- 交叠DID国内新操作、新应用
- 因果推断R应用
- 因果推断中介效应

上述12期公开课，全部集中在周二/周四（每一期相关回顾等，可以查看[数量经济学--公开课](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MjM5NTM4NjU2OA==&action=getalbum&album_id=4325410499996155913&scene=21#wechat_redirect)回顾）。

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190215631.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190245247.png)

2025年11月–2026年1月系列公开课，介绍并引入了很多前沿软件工具。



---


## 🎓 计量经济网

- 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。
- 📚 [计量经济网主页](https://www.aistata.cn) — 计量学术科研服务平台
- 🔧 [AI 工具导航](https://www.aistata.cn/AITools/) — AI 工具集合，助你效率翻倍
- 📈 [高级计量及Stata应用课程](https://www.aistata.cn/AITools/) — 2017-2026年，10年Stata经典课程

---



## 💡 温馨提示

> 更多资源，欢迎关注数量经济学微信公众号、计量经济网

---



## 📧 联系我们

如有疑问或建议，欢迎通过 [计量经济网](https://www.aistata.cn) 与我们取得联系。

---

⭐ 如果对你有帮助，请给本仓库一个 Star！



![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/souyisou.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/qrcode.jpg)






---


## 🎓 计量经济网

- 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。
- 📚 [计量经济网主页](https://www.aistata.cn) — 计量学术科研服务平台
- 🔧 [AI 工具导航](https://www.aistata.cn/AITools/) — AI 工具集合，助你效率翻倍
- 📈 [高级计量及Stata应用课程](https://www.aistata.cn/AITools/) — 2017-2026年，10年Stata经典课程

---



## 💡 温馨提示

> 更多资源，欢迎关注数量经济学微信公众号、计量经济网

---



## 📧 联系我们

如有疑问或建议，欢迎通过 [计量经济网](https://www.aistata.cn) 与我们取得联系。

---

⭐ 如果对你有帮助，请给本仓库一个 Star！
