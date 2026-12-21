![Dyoufour · 四川大学 · 大模型后训练与多模态学习](assets/profile.svg)

[English](README.en.md)　·　[MSC-DTI](https://github.com/Dyoufour/MSC-DTI)　·　[核心代码](https://github.com/Dyoufour/MSC-DTI/tree/main/msc_dti)

我于2023年入学四川大学计算机科学与技术专业 ，预计2027年毕业。后续我将前往中国科学技术大学，在 **李厚强** 老师的指导下继续学业。在入学前我还有近9个月时间，希望找到一段实习积累实践经验。

当标签只描述最终结果时，模型怎样学到局部信息？在数学推理中，我关注解答中的每个 token。在药物预测中，我关注分子片段与蛋白质残基之间的联系。

## 研究项目

### 数学推理中的 GRPO 与在线策略蒸馏

只看答案对错，很难判断哪些推理步骤值得强化。我让教师模型分别参考完整解答、部分推理过程和最终答案，评估学生模型生成的推理轨迹。当三种视角的预测分歧较大时，降低相应 token 的蒸馏权重，再结合 GRPO 的组内相对优势更新策略。

基于 Qwen3 的对照实验中，模型在 **MATH 验证集上的准确率较 GRPO 基线提升 2.7%**。

### [MSC-DTI](https://github.com/Dyoufour/MSC-DTI) · 药物–靶点相互作用与作用机制预测

我在池化前引入双向交叉注意力，让分子片段和蛋白质残基分别从对方提取信息。两个方向共享查询、键、值和输出投影，相比使用两套独立投影，**减少约 236 万个参数**。

我主持了这项省级大学生创新训练项目，并以**第一发明人**身份获得国家发明专利授权。

[门控融合](https://github.com/Dyoufour/MSC-DTI/blob/main/msc_dti/fusion.py) · [交叉注意力](https://github.com/Dyoufour/MSC-DTI/blob/main/msc_dti/interaction.py) · [实验记录](https://github.com/Dyoufour/MSC-DTI/blob/main/results/README.md) · [运行示例](https://github.com/Dyoufour/MSC-DTI/blob/main/demo.py)

## 技术与荣誉

- **编程与训练**　C / C++、Python、PyTorch、多卡分布式训练、对照与消融实验
- **国家奖学金**　2025 年、2026 年
- **全国大学生数学建模竞赛**　四川赛区二等奖，2025 年
