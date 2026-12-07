小红书笔记数据集：Rednote Xiaohongshu Notes

1. 基本信息
数据集名称：FreshCrawl / rednote-xiaohongshu-notes
中文名称：小红书笔记公开数据集
平台：小红书（Xiaohongshu）
发布平台：Hugging Face
数据规模：10,427篇笔记
内容垂类：8个
数据文件大小：11.9 MB
数据格式：CSV
数据采集时间：2026年9月3日
笔记发布时间跨度：2020—2026年
数据类型：一次性静态数据快照

2. 数据下载
数据集地址：https://huggingface.co/datasets/FreshCrawl/rednote-xiaohongshu-notes
数据文件：rednote_notes.csv
数据格式：CSV
数据获取方式：Hugging Face公开下载

3. 主要变量与字段
变量名称        变量含义
note_id        笔记ID
vertical       内容垂类
title          笔记标题
post_text      笔记正文
published_at   发布时间
ip_province    发布者所在省份（平台展示信息）
liked_count    点赞数量
collected_count收藏数量
comments_count 评论数量
shared_count   分享数量
author_hash    匿名化创作者标识

4. 数据结构与特点
内容文本完整，可以开展笔记标题、正文及主题特征分析。
包含点赞、收藏、评论、分享四类用户互动指标，可以研究不同类型的用户参与行为。
提供匿名化创作者标识，可以关联同一创作者发布的多篇笔记。
包含发布时间和省份信息，可以研究内容特征、时间因素、地区差异与用户互动之间的关系。

5. 研究方向
小红书内容营销与用户参与行为
笔记内容特征与用户互动
内容类型与消费者关注行为
社交媒体种草与用户参与
创作者特征与内容传播效果
地区差异与社交媒体内容偏好
点赞、收藏、评论和分享行为的差异

6. 研究变量设计建议
（1）被解释变量
点赞数量（liked_count）
收藏数量（collected_count）
评论数量（comments_count）
分享数量（shared_count）
（2）核心解释变量
笔记标题特征
正文长度
内容垂类（vertical）
文本情感倾向
内容主题
发布时间特征
（3）控制变量
笔记发布时间
创作者历史笔记数量（需根据数据进一步构造）
创作者固定效应（author_hash）
（4）异质性分析
不同内容垂类之间的差异
不同地区之间的差异
不同用户互动类型之间的差异

7. 数据使用注意事项
本数据集为一次性静态快照，不是持续追踪数据。
笔记发布时间跨度为2020—2026年，互动指标记录的是采集时点的数据。
不同发布时间的笔记，其累计互动量存在时间差异，实证分析需要考虑笔记发布时长。
author_hash为匿名化创作者标识，不代表真实用户身份。
数据卡标注为 research-and-educational-use（研究与教育用途），不是标准CC0或CC-BY许可。
原始笔记文本涉及第三方内容权益，不应未经许可公开转载或重新分发。

8. 数据使用记录
已找到原始数据集
已下载CSV文件
已整理数据集基本信息
检查数据字段与缺失值
统计各内容垂类样本量
检查创作者重复观测情况
导入Stata进行描述性统计
开展实证研究

9. 数据来源引用
FreshCrawl. rednote-xiaohongshu-notes. Hugging Face Datasets.
https://huggingface.co/datasets/FreshCrawl/rednote-xiaohongshu-notes
