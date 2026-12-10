# 零基础精讲 Meta 分析（R 语言实战）· 42 页 60fps 交互动画课件

基于经典开源教材 [*Doing Meta-Analysis in R: A Hands-On Guide*](https://doing-meta.guide/)（Mathias Harrer, Pim Cuijpers, Toshi A. Furukawa, David D. Ebert, 2021）全部 **4 篇、17 章及附录 A** 制作的单文件 60fps 交互式教学演示文稿。

## 在线放映与交互操作

开启 GitHub Pages 后，任何人可直接通过浏览器访问在线演示文稿（推荐 Chrome / Safari / Edge）：

| 快捷键 / 操作 | 功能说明 |
| :--- | :--- |
| `→` / `Space` / 点击空白处 | 推进下一步动画或下一页 |
| `←` / `Backspace` | 返回上一步或上一页 |
| `N` | 显示 / 隐藏每页讲者口播备注 |
| `R` | 重播当前页 60fps 统计动画 |
| `G` | 打开全部 42 页课程目录网格 |
| `F` | 全屏沉浸式放映 |

## 全书 17 章覆盖结构

- **第一篇 · 入门准备（P01–P08）**：Meta 分析统计收敛模拟、循证金字塔、PICO、PRISMA 粒子流、RStudio 真实四象限交互界面与核心包部署
- **第二篇 · 核心实战（P09–P30）**：效应量标准化、log(OR) 动态坐标变换、Why Pool 概率分布融合、逆方差加权实时滑块、固定 vs. 随机效应生成模型、Knapp-Hartung、`{meta}` 语法与 `summary(m)` 精读、异质性与预测区间、离群值张力与 Baujat/GOSH、出版级森林图（JAMA vs. RevMan5 实图切换）、亚组大小圈聚类、Meta 回归与发表偏倚（漏斗图、剪补法、P-curve）
- **第三篇 · 进阶模型（P31–P36）**：多水平嵌套 Meta 分析、MASEM 结构方程路径、网状 Meta 分析（NMA）与贝叶斯先验-后验实时分布
- **第四篇 · 实用工具与附录（P37–P42）**：统计检验力曲线、`{robvis}` 交通灯矩阵、PRISMA 2020 与 Quarto 动态渲染、`{esc}` 效应量换算、全书核心心法与附录 A 问答卡片

## 一键部署到 GitHub Pages

```bash
git remote add origin https://github.com/<你的用户名>/doing-meta-in-r-slides.git
git push -u origin main
```

随后进入仓库 **Settings → Pages → Build and deployment**，选择 **Deploy from a branch** → `main` / `/ (root)` → 点击 **Save**，约 1 分钟后即可通过 `https://<你的用户名>.github.io/doing-meta-in-r-slides/` 面向所有人公开访问。
