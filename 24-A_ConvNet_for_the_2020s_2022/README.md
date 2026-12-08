# Paper Information

- 论文名称　A ConvNet for the 2020s
- 中文标题　面向 2020 年代的卷积网络
- 模型名称　ConvNeXt
- 作者　Zhuang Liu、Hanzi Mao、Chao-Yuan Wu、Christoph Feichtenhofer、Trevor Darrell、Saining Xie
- 发表年份　2022
- 会议　IEEE/CVF Conference on Computer Vision and Pattern Recognition（CVPR 2022），第 11976–11986 页
- 论文链接　[CVF 会议论文页面](https://openaccess.thecvf.com/content/CVPR2022/html/Liu_A_ConvNet_for_the_2020s_CVPR_2022_paper.html)
- 中文翻译说明　依据所附会议版 PDF 翻译，按原文顺序保留了从 ResNet 到 ConvNeXt 的逐步改造实验，以及分类、检测与分割的评估结果。[阅读中文译文](./A_ConvNet_for_the_2020s_中文翻译.md)

## Translation Scope

译文包含摘要和第 1 至 6 节。保留了各步消融实验的前后对照、五种 ConvNeXt 变体的通道数和块数列表，以及正文使用的行内数学记号。4 幅图与 4 张表按原编号标记位置，正文中对它们的讨论保留。

作者资料、代码地址、文献引用编号、图表及其题注、致谢、资助信息和参考文献均略去。原文指向补充材料的交叉引用保留，附录内容未收录。

## Original Paper

翻译底本为所附的 24-ConvNeXt.pdf，共 11 页。正文引用的附录 A、B、C 及架构对照表 9 见单独发布的补充材料。[会议版 PDF](https://openaccess.thecvf.com/content/CVPR2022/papers/Liu_A_ConvNet_for_the_2020s_CVPR_2022_paper.pdf) · [官方补充材料](https://openaccess.thecvf.com/content/CVPR2022/supplemental/Liu_A_ConvNet_for_CVPR_2022_supplemental.pdf)

## 实验数值说明

第 2 节逐步改造 ResNet-50，每一步的准确率取三个随机种子的平均值，最终报告 82.0%。第 3.1 节讨论主实验时，表 1 列出的 ConvNeXt-T 准确率为 82.1%，比 Swin-T 的 81.3% 高 0.8 个百分点。译文在各节保留对应实验的数值。
