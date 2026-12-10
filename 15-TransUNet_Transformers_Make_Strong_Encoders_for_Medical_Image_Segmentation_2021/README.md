# Paper Information

- 论文名称　TransUNet: Transformers Make Strong Encoders for Medical Image Segmentation
- 中文标题　TransUNet：用 Transformer 构建高性能医学图像分割编码器
- 作者　Jieneng Chen、Yongyi Lu、Qihang Yu、Xiangde Luo、Ehsan Adeli、Yan Wang、Le Lu、Alan L. Yuille、Yuyin Zhou
- 发表年份　2021
- 发表形式　arXiv 预印本，v1 提交于 2021 年 2 月 8 日
- 论文链接　[arXiv 版本记录与摘要](https://arxiv.org/abs/2102.04306v1)
- 中文翻译说明　依据所附 PDF 翻译，沿用原文章节顺序、数学符号和模型名称。[阅读中文译文](./TransUNet_Transformers_Make_Strong_Encoders_for_Medical_Image_Segmentation_中文翻译.md)

## Translation Scope

译文包含摘要及第 1 至 5 节，涵盖混合编码器、级联上采样器、跳跃连接，以及 Synapse 腹部 CT 和 ACDC 心脏磁共振数据集上的实验与消融分析。保留了 3 个编号公式、正文中的张量形状和 2 条数据集脚注。3 幅图与 5 张表以原编号标记位置，正文对图表的分析保留。

作者资料、代码仓库地址、文献引用编号、图表及其题注、致谢、资助信息和参考文献均略去。公式保留原式，未另加推导。

## Original Paper

翻译底本为所附的 15-TransUNet.pdf，共 13 页，与 2021 年 2 月 8 日发布的 arXiv v1 对应。[该版本原文 PDF](https://arxiv.org/pdf/2102.04306v1)

## 原文核对说明

- 第 4.1 节的 Synapse 器官清单重复列出了脾脏。译文依表 1 列出八个不同器官，左右肾分别计数。原文体素分辨率的前两个区间各自起止值相同，译文按原式保留。
- 第 4.3 节用百分号表示 DSC 的差值。例如，ViT-None 到 ViT-CUP 的平均 DSC 从 61.50% 升至 67.86%，译作“提高 6.36 个百分点”。HD 的改善表示距离缩短，单位为毫米。
- 第 4.4 节列举模型配置时将层数与隐藏维度的名称对调。根据作者公开的模型配置，Base 使用 12 层 Transformer，隐藏维度为 768，Large 使用 24 层，隐藏维度为 1024。译文采用这一对应关系。
