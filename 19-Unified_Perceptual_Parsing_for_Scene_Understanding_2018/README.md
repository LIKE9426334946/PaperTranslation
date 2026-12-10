# Paper Information

- 论文名称　Unified Perceptual Parsing for Scene Understanding
- 中文标题　面向场景理解的统一感知解析
- 模型名称　UPerNet（Unified Perceptual Parsing Network）
- 作者　Tete Xiao、Yingcheng Liu、Bolei Zhou、Yuning Jiang、Jian Sun
- 发表年份　2018
- 会议　European Conference on Computer Vision（ECCV 2018），第 418–434 页
- 论文链接　[欧洲计算机视觉协会会议论文页面](https://www.ecva.net/papers/eccv_2018/papers_ECCV/html/Tete_Xiao_Unified_Perceptual_Parsing_ECCV_2018_paper.php)
- 中文翻译说明　依据所附 PDF 翻译，沿用原文章节顺序，保留模型各分支所用的特征层、训练设置、评估指标和实验对照。[阅读中文译文](./Unified_Perceptual_Parsing_for_Scene_Understanding_中文翻译.md)

## Translation Scope

译文覆盖摘要、关键词及第 1 至 5 节，包括 Broden+ 的构建、UPerNet 的网络设计、多任务训练、分割实验，以及从预测中提取场景、物体、部件、材质和纹理之间关系的方法。正文中的行内数学记号均予保留，6 幅图与 4 张表以原编号标记位置，正文对图表的分析照常翻译。

译文略去作者资料、代码仓库地址、引用编号、图表及其题注、致谢和参考文献，未另加公式推导。

## Original Paper

翻译底本为所附的 19-UPerNet.pdf，共 18 页，首页标记为 2018 年 7 月 26 日的 arXiv v1 版。[arXiv 论文页面](https://arxiv.org/abs/1807.10221) · [底本对应的 PDF](https://arxiv.org/pdf/1807.10221v1)

## 术语说明

- 第 2.2 节的 mIoU-bg 指部件分割时计入背景区域上的预测。部件 IoU 先在同一物体类别内部平均，再对物体类别取平均。
- 第 4.1 节沿用原文对“合成”纹理数据源的称呼。DTD 官方将数据集描述为从真实环境中收集的纹理图像。论文在此讨论的是将局部纹理图像与完整自然场景混合训练时的差异。[DTD 数据集说明](https://www.robots.ox.ac.uk/~vgg/data/dtd/)
