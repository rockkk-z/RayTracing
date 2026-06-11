# Whitted-Style 光线追踪渲染系统

| 姓名 | 学号 | 专业 |
| --- | --- | --- |
| 周泓庆 | 202411998264 | 计算机科学与技术 |

基于 **Taichi GPU** 实现的实时 Whitted-Style Ray Tracing 渲染系统。

本项目完成了：

* 漫反射（Diffuse）
* 镜面反射（Mirror Reflection）
* 玻璃折射（Refraction）
* 全反射（Total Internal Reflection）
* 硬阴影（Hard Shadow）
* 棋盘格纹理（Checkerboard）
* MSAA 抗锯齿
* GPU 迭代式光线追踪
* UI 实时交互控制

实现了一个完整的小型 GPU 实时光线追踪器。

![Demo演示](assets/demo.gif)

---

# 实验目标

* 理解 Ray Casting 与 Ray Tracing 的区别
* 掌握 Whitted-Style 光线追踪流程
* 理解反射与折射原理
* 学习 GPU 环境中的迭代式光线追踪
* 实现硬阴影与镜面反射
* 实现玻璃折射与全反射
* 实现 MSAA 抗锯齿
* 学习 Taichi GPU 实时渲染

---

# 实验原理

## 1. Whitted-Style Ray Tracing

Whitted 风格光线追踪流程：

1. 摄像机发射主光线（Primary Ray）
2. 与场景进行求交
3. 根据材质类型决定后续行为

包括：

* 阴影射线（Shadow Ray）
* 反射射线（Reflection Ray）
* 折射射线（Refraction Ray）

从而实现更加真实的光照效果。

---

## 2. 镜面反射

根据反射定律：

$$
R = I - 2(I \cdot N)N
$$

其中：

* (I)：入射方向
* (N)：法线方向
* (R)：反射方向

代码实现：

```python
@ti.func
def reflect(I, N):
    return I - 2.0 * I.dot(N) * N
```

---

## 3. 玻璃折射（选做）

根据斯涅尔定律：

$$
\eta_i \sin\theta_i = \eta_t \sin\theta_t
$$

向量形式：

$$
T = \eta I + (\eta cos\theta_i - \sqrt{k})N
$$

其中：

$$
k = 1 - \eta^2(1-cos^2\theta_i)
$$

当：

$$
k < 0
$$

则发生：

* 全反射（Total Internal Reflection）

本实验玻璃折射率：

```python
IOR_GLASS = 1.5
```

---

## 4. 硬阴影（Hard Shadow）

在交点处向光源发射阴影射线：

```python
shadow_dir = normalize(light_pos - hit_point)
```

若光源前存在遮挡物：

```python
if shadow_t < light_distance:
    in_shadow = True
```

则当前点仅保留环境光。

---

## 5. Shadow Acne 修复

由于浮点误差：

* 新射线会与自身表面再次相交
* 产生大量黑点

解决方法：

```python
p + N * 1e-4
```

沿法线方向增加极小偏移量。

---

## 6. GPU 迭代式光线追踪

传统 CPU 光线追踪采用递归：

```python
trace(reflection_ray)
```

但 GPU 不擅长递归。

因此本实验采用：

```python
for bounce in range(max_bounces)
```

实现：

* 迭代式光线弹射
* 更适合 GPU 并行计算

---

## 7. MSAA 抗锯齿（选做）

普通渲染：

* 每像素仅采样一次
* 边缘会出现明显锯齿

MSAA：

* 每像素随机采样多次
* 对颜色求平均

实现：

```python
u = (i + ti.random())
v = (j + ti.random())
```

实现更加平滑的边缘。

---

# 场景构建

## 几何体

### 地板 Plane

* 位置：y = -1.0
* 材质：漫反射
* 棋盘格纹理

---

### 左侧玻璃球

* 中心：(-1.2, 0, 0)
* 半径：1.0
* 材质：玻璃折射

---

### 右侧镜面球

* 中心：(1.2, 0, 0)
* 半径：1.0
* 材质：镜面反射

---

## 摄像机与光源

### 摄像机

```python
(0, 1, 5)
```

---

### 点光源

默认位置：

```python
(2, 4, 3)
```

光源颜色：

```python
(1, 1, 1)
```

---

# UI 交互

通过：

```python
ti.ui.Window
```

实现实时参数调节。

| 参数          | 功能       | 范围     |
| ----------- | -------- | ------ |
| Light X     | 光源 X 坐标  | -5 ~ 5 |
| Light Y     | 光源 Y 坐标  | 1 ~ 8  |
| Light Z     | 光源 Z 坐标  | -5 ~ 5 |
| Max Bounces | 最大弹射次数   | 1 ~ 5  |
| Samples     | MSAA 采样数 | 1 ~ 16 |

---

# 选做内容

# 1. 玻璃折射（Refraction）

## 实现方法

引入折射函数：

```python
refract(I, N, IOR_GLASS)
```

实现：

* 玻璃透明效果
* 背景扭曲
* 全反射

---

## 效果

相比普通漫反射球：

* 可以透视背景
* 棋盘格会发生弯曲
* 出现玻璃材质真实感

---

# 2. 全反射（Total Internal Reflection）

当：

```python
k < 0
```

时发生全反射。

代码：

```python
if tir:
    rd = reflect(rd, N)
```

---

## 效果

玻璃边缘会出现：

* 内部镜面反射
* 高亮边缘
* 更真实的玻璃效果

---

# 3. MSAA 抗锯齿

## 实现方法

每像素随机采样多次：

```python
for sample in range(samples_per_pixel)
```

最终颜色取平均值：

```python
pixel_color /= samples_per_pixel
```

---

## 效果对比

### 未开启 MSAA

* 球体边缘存在明显锯齿
* 阴影边缘不平滑

![未开启MSAA](assets/1.gif)

---

### 开启 MSAA

* 边缘更加圆润
* 阴影更加自然
* 画面质量明显提升

![开启MSAA](assets/2.gif)

---

# 实验结果

运行后可以观察到：

* 镜面反射
* 玻璃折射
* 全反射
* 硬阴影
* 棋盘格纹理
* MSAA 平滑边缘
* 多次反射形成镜中世界
* 光源移动导致阴影实时变化

![Demo演示](assets/demo.gif)

---

# 代码结构说明

```text
.
├── main.py
├── README.md
├── requirements.txt
└── assets
    ├── 1.png
    ├── 2.png
    └── demo.gif
```

主要模块：

| 模块                 | 功能       |
| ------------------ | -------- |
| intersect_sphere() | 球体求交     |
| intersect_plane()  | 平面求交     |
| scene_intersect()  | 场景求交     |
| reflect()          | 反射计算     |
| refract()          | 折射计算（选做） |
| render()           | 主渲染逻辑    |

---

# 运行方式

## 1. 安装依赖

```bash
pip install taichi
```

或者：

```bash
pip install -r requirements.txt
```

---

## 2. 运行程序

```bash
python main.py
```

---

# 实验总结

本实验基于 Taichi GPU 实现了一个完整的 Whitted-Style 光线追踪器。

实现内容包括：

* 漫反射
* 镜面反射
* 玻璃折射
* 全反射
* 硬阴影
* Shadow Acne 修复
* GPU 迭代式光线追踪
* MSAA 抗锯齿
* 实时 UI 交互

通过实验，加深了对以下内容的理解：

1. 光线追踪基本原理
2. 反射与折射计算
3. GPU 并行渲染思想
4. 光照模型与阴影实现
5. 实时渲染优化方法

最终程序已经具备一个基础 GPU 实时光线追踪器的核心功能。

---
