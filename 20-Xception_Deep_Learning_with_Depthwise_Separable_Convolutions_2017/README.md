# Paper Information

- 论文名称　Xception: Deep Learning with Depthwise Separable Convolutions
- 中文标题　Xception：基于深度可分离卷积的深度学习
- 作者　François Chollet
- 发表年份　2017
- 会议　IEEE Conference on Computer Vision and Pattern Recognition（CVPR 2017）
- 论文链接　[IEEE Xplore 会议论文页面](https://ieeexplore.ieee.org/document/8099678)
- 中文翻译说明　译文沿用原文章节顺序，区分逐通道卷积、逐点卷积与空间可分离卷积，保留 ImageNet 和 JFT 各自的训练设置和评估方式。[阅读中文译文](./Xception_Deep_Learning_with_Depthwise_Separable_Convolutions_中文翻译.md)

## Translation Scope

译文覆盖摘要和正文第 1 至 6 节，包括 Inception 假设、相关工作、Xception 架构、实验评估、未来研究方向和结论。正文中的行内数学记号、列表和原文脚注均已保留。10 幅图与 3 张表在相应段落按原编号标记，正文对图表和实验结果的分析照常翻译。作者资料、引文编号、图表内容、图表题注和参考文献均已略去。

## Original Paper

翻译底本为所附的 8 页 PDF《20-Xception.pdf》，对应 2017 年 4 月 4 日修订的 arXiv v3。预印本首次发表于 2016 年 10 月，目录采用论文正式发表于 CVPR 的年份 2017。[arXiv 版本记录](https://arxiv.org/abs/1610.02357v3)

## 第 4.7 节的标题与实验位置

原文小标题写的是“逐点卷积后”，该节正文和图 10 考察的位置则在逐通道卷积与逐点卷积之间。译文保留原小标题。阅读实验结果时，比较的是在这两步之间使用 ReLU、使用 ELU 和不加激活函数三种情况。
