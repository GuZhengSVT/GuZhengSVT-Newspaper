# 科技日报：亚马逊开放 Ergo，OpenAI 与 AWS 加码企业智能体

报道时段：12月01日 12:00 — 12月02日 12:00

## 人工智能

### 亚马逊发布1.1万亿参数开放权重模型 Ergo，主打智能体编程与低成本

12月02日 01:45 · 重要 · 可靠性 A · 进展 · 官方陈述

12月1日，亚马逊 Frontier Model Research 在 re:Invent 发布开放权重模型 Amazon Ergo；采用混合专家架构，总参数1.1万亿、每词元激活550亿，支持100万词元上下文，已在 Bedrock 正式可用。权重按 Amazon Ergo 开放权重许可免费提供，可修改、再分发并用于商业产品。

亚马逊称，Ergo 在其报告的7项编程基准中位列美国开放权重模型第一、在全部对比的开放权重模型中居首或次席；在自建留出任务上优于其测试的所有开放权重模型及上一代专有模型。AI SWE 上平均每任务14.3分钟、1.41美元，比 Kimi K3.1 Pro 快50%、成本低约10%；Bedrock 上提供每秒逾400输出词元，定价每百万输入/输出词元1美元/3美元。

上述对比为亚马逊自行测试，整体结论仍待第三方复现；Turbo 模式约2200词元/秒，仅限量预览，价格未公布；该版本仅支持文本输入。

来源：[aboutamazon.com](<https://www.aboutamazon.com/amazon-ergo>) · [huggingface.co](<https://huggingface.co/Amazon-FMR/Ergo>) · [aws.amazon.com](<https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/>)

### OpenAI 与 AWS 扩大合作：GPT-6 Cyber 经 Daybreak 上 Bedrock，最高2500万美元额度

12月02日 00:39 · 重要 · 可靠性 B · 进展 · 官方陈述

12月1日，AWS 与 OpenAI 在 re:Invent 宣布扩大今年早些时候达成的合作：符合条件的企业客户可在 Amazon Bedrock 上通过 Daybreak Red 调用 GPT-6 Cyber，GPT-6 Sol 与 GPT-6 Luna 走 Daybreak Blue；OpenAI 另提供最高2500万美元的 AWS 额度，面向关键服务行业的符合条件客户，每家5万美元，用于测试这些网络安全模型。

双方称，这是云厂商与 AI 实验室首次联合派驻前置工程师，AWS 与 OpenAI 团队进入客户自有环境做部署；AWS Continuum 已与 Daybreak 打通，Codex 中的按需漏洞扫描结果会送入 Continuum 评估。GPT-6.2 Cyber 将随后上线。上述能力与额度均为双方公告口径，公告未附第三方测试或独立客户验证结果。

来源：[aboutamazon.com](<https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai>)

### 谷歌 DeepMind 开放 CellGemma 权重，用模型预测细胞药物反应并在实验室验证

12月02日 01:01 · 重要 · 可靠性 A · 进展 · 官方陈述

12月1日，谷歌 DeepMind 发布开放权重模型 CellGemma，基于 Gemma 4 E4B 架构，在逾5.64亿个细胞状态上训练，用于预测人细胞对小分子药物、细胞因子、CRISPR 扰动和患者肿瘤治疗数据的反应。权重以 Apache 2.0 许可开放，可在单张现代工作站 GPU 上本地运行。

谷歌称，模型为近2万个基因各设专用词元，在其研究的全部32项基准评估中优于群体均值，且是研究中唯一做到这一点的模型。团队与学术伙伴对近2万个人类基因、1.5万种药物做了逾百万次虚拟筛选，筛出的候选药在 GPNMB 低表达的甲状腺癌细胞系中提高了该蛋白表达；先用药物预处理、再加入 GPNMB CAR-T 细胞可清除肿瘤细胞，单用 CAR-T 则不能。

该结果仅为细胞层面的实验室概念验证，论文以预印本形式发布、尚未经同行评审；目前仅在实验室中验证，尚未在人体患者中证实疗效。

来源：[blog.google](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>) · [ithome.com](<https://www.ithome.com/1/035/443.htm>)

## 硬件

### 英伟达 Vera Rubin 在亚马逊 EC2 正式可用，P7 算力提升2.3至2.6倍

12月02日 02:00 · 重要 · 可靠性 A · 进展 · 官方陈述

12月1日，英伟达与 AWS 在 re:Invent 宣布，搭载 Vera Rubin 平台的 Amazon EC2 P7 UltraServers 与 P7 实例正式可用（generally available）。

英伟达称，P7-VeraRubin UltraServer 的 GPU 算力为上一代 P6e-GB300 的2.3倍，显存带宽为2.4倍，面向数万亿参数级混合专家与长上下文推理、大模型微调；P7-Rubin 实例算力为 P6-B300 的2.6倍，显存带宽为2倍，面向约1万亿参数以内模型的推理及强化学习后训练。双方同时称正推进将 Vera CPU 基础设施引入 AWS，并推进 Dynamo、Nemotron 3.5 Super VL 等软件集成。

上述倍数均为厂商对比数据，未附第三方实测。

来源：[blogs.nvidia.com](<https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/>) · [aws.amazon.com](<https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/>)
