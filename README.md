# robot-maker

robot-maker 是一个分阶段的机器人动手学习项目。从组装、接线和编程开始，通过实测数据理解机器人如何感知和控制运动。

## 第一阶段：搭建两轮小车

使用 Arduino Uno R3 兼容板和 MiniQ 两轮底盘，动手完成五次实验。从单轮驱动与测速开始，逐步实现闭环调速、双轮直行、按距离和角度行驶，最后完成循迹。建议每次实验安排约两小时。

## 目录

- `README.md`：项目介绍和上手入口。
- `phase1-car/`：第一阶段的小车项目。
- `phase1-car/docs/`：实验方案和搭建资料。采购清单、准备步骤和验收标准见[第一阶段实验方案](phase1-car/docs/phase1-car-lab-plan.md)。
- [已完成的采购清单](phase1-car/docs/purchased-items.md)记录已购器材的型号、规格和数量。
- [其他库存器件](phase1-car/docs/existing-parts.md)单独记录从现有物品中找到的模块、辨认依据和待确认的型号。
- `AGENTS.md`：搭建、验证和贡献规则。见[仓库指南](AGENTS.md)。

## 开始动手

1. 打开[第一阶段实验方案](phase1-car/docs/phase1-car-lab-plan.md)，按采购清单核对硬件和工具。
2. 安装 Arduino IDE，选择对应的开发板和端口，上传自带的 `Blink` 示例，确认电脑能向主控上传程序。
3. 按实验方案从单轮实验开始。完成每次实验的验收后，保存接线图或照片、实测数据和下一步改进计划。
