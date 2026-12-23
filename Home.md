# 墨子 DIY 套件上手指南

[English](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [故障排查](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5) · [文档索引](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E4%B8%89%E4%BB%93%E6%96%87%E6%A1%A3%E7%B4%A2%E5%BC%95)

拿到墨子 DIY 套件后，从[清点套件与准备打印件](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-%E6%B8%85%E7%82%B9%E5%A5%97%E4%BB%B6%E4%B8%8E%E5%87%86%E5%A4%87%E6%89%93%E5%8D%B0%E4%BB%B6)开始。**先把 19 个舵机逐个编号，再装到对应关节。** 装配、预检和校准完成后，可直接在工作台选择内置行走策略。

> 接线前关机，拔下电池包和所有 USB 线。整机舵机通电时，始终支撑机身，备好独立断电装置。`Esc` 只能卸力，不能代替硬件急停。

## 从开箱到使用

| 步骤 | 操作 | 完成后检查 |
| --- | --- | --- |
| 01 | [清点套件与准备打印件](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/01-%E6%B8%85%E7%82%B9%E5%A5%97%E4%BB%B6%E4%B8%8E%E5%87%86%E5%A4%87%E6%89%93%E5%8D%B0%E4%BB%B6) | 核对主板、舵机、线束和结构件。 |
| 02 | [烧录系统镜像](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/02-%E7%83%A7%E5%BD%95%E7%B3%BB%E7%BB%9F%E9%95%9C%E5%83%8F) | 让主板完成刷写，断电并拔下跳线。 |
| 03 | [联网与打开工作台](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/03-%E8%81%94%E7%BD%91%E4%B8%8E%E6%89%93%E5%BC%80%E5%B7%A5%E4%BD%9C%E5%8F%B0) | 在同一网段打开控制页。 |
| 04 | [逐个设置舵机编号](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/04-%E9%80%90%E4%B8%AA%E8%AE%BE%E7%BD%AE%E8%88%B5%E6%9C%BA%E7%BC%96%E5%8F%B7) | 一次只接一个，确认全部 19 个编号。 |
| 05 | [装配与接线](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/05-%E8%A3%85%E9%85%8D%E4%B8%8E%E6%8E%A5%E7%BA%BF) | 将舵机装到对应关节，断电完成五路接线。 |
| 06 | [整机首次上电与预检](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-%E6%95%B4%E6%9C%BA%E9%A6%96%E6%AC%A1%E4%B8%8A%E7%94%B5%E4%B8%8E%E9%A2%84%E6%A3%80) | 双脚离地，检查 19 个舵机、惯性传感器和主控预检结果。 |
| 07 | [传感器与关节校准](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/07-%E4%BC%A0%E6%84%9F%E5%99%A8%E4%B8%8E%E5%85%B3%E8%8A%82%E6%A0%A1%E5%87%86) | 完成惯性传感器标定、关节标零、增益回读和方向测试。 |
| 08 | [首次站立与行走](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-%E9%A6%96%E6%AC%A1%E7%AB%99%E7%AB%8B%E4%B8%8E%E8%A1%8C%E8%B5%B0) | 进入默认姿态，使用内置步态，练习停止移动。 |
| 09 | [关机与充电](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/09-%E5%85%B3%E6%9C%BA%E4%B8%8E%E5%85%85%E7%94%B5) | 托稳机身后卸力，关机并确认充电口。 |

## 操作与排查

- [动作播放与停止](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%8A%A8%E4%BD%9C%E6%92%AD%E6%94%BE%E4%B8%8E%E5%81%9C%E6%AD%A2)
- [常见问题与故障排查](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E6%95%85%E9%9A%9C%E6%8E%92%E6%9F%A5)
- [导出与分析诊断数据](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%AF%BC%E5%87%BA%E4%B8%8E%E5%88%86%E6%9E%90%E8%AF%8A%E6%96%AD%E6%95%B0%E6%8D%AE)

## 进阶与参考

- [仿真与强化学习](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E4%BB%BF%E7%9C%9F%E4%B8%8E%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0)
- [策略验证与部署](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E7%AD%96%E7%95%A5%E9%AA%8C%E8%AF%81%E4%B8%8E%E9%83%A8%E7%BD%B2)
- [运行时开发](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E8%BF%90%E8%A1%8C%E6%97%B6%E5%BC%80%E5%8F%91)
- [三仓文档索引](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E4%B8%89%E4%BB%93%E6%96%87%E6%A1%A3%E7%B4%A2%E5%BC%95)

**原始文档：** [硬件文档](https://github.com/ZhibanpandaRobot/mozi_hardware/blob/e9f4ae9e656307cf7b057fc1c0fb362fbca6c5a3/docs/zh/%E7%B4%A2%E5%BC%95.md) · [首次使用](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E9%A6%96%E6%AC%A1%E4%BD%BF%E7%94%A8.md) · [实机策略部署](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E9%83%A8%E7%BD%B2.md) · [安全策略](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)
