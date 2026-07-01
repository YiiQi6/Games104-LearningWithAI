---
name: games104-learning-track
description: Global learning roadmap for Games104 + Games101. Maps every course chapter to Assets/ChapterXX folders with detailed knowledge point breakdowns, Unity assignments, and progress tracking. Renders as an HTML dashboard. This skill grows over time — each completed knowledge point updates progress.
platform: claude
---

# Games104 + Games101 学习总路线

## 课程资源

### Games104 — 现代游戏引擎：从入门到实践

| 资源 | 地址 |
|------|------|
| 课程官网 | https://games104.boomingtech.com/ |
| B站视频 | 搜索「GAMES104-现代游戏引擎：从入门到实践」 |
| 课件下载 | 关注微信公众号「GAMES104」，回复【课件】 |
| 课件直链 | https://games-cn.org/games104-slides/ |
| 配套引擎 Piccolo | https://github.com/BoomingTech/Piccolo |
| 知乎专栏 | https://zhuanlan.zhihu.com/p/597024196 |

### Games101 — 现代计算机图形学入门

| 资源 | 地址 |
|------|------|
| 课程官网(UCSB) | https://sites.cs.ucsb.edu/~lingqi/teaching/games101.html |
| GAMES平台 | http://games-cn.org/intro-graphics/ |
| B站视频 | https://www.bilibili.com/video/BV1X7411F744 |
| 课件下载 | http://games-cn.org/graphics-intro-ppt-video/ |
| 作业(8个Project) | http://games-cn.org/forums/topic/allhw/ |

---

## 当前学习进度

> 每次完成知识点或作业后，更新这里的进度数字和下方章节表中的状态。

| 指标 | 数值 |
|------|------|
| 已完成章节 | 0 / 22 |
| 已完成知识点 | 0 |
| 已完成作业 | 0 |
| 当前章节 | Chapter01 (未开始) |
| 当前Games101进度 | 未开始 |

---

## 学习总览

```
第一部分：引擎架构综述
  Chapter01  游戏引擎导论 ─────────────────────── 3个知识点, 1个作业
  Chapter02  引擎架构分层 ─────────────────────── 3个知识点, 1个作业
  Chapter03  构建游戏世界 ─────────────────────── 4个知识点, 2个作业

第二部分：渲染系统 ★核心重点★
  ┌─ Games101补充: 渲染前置基础 ──────────────── 4个补充知识点, 1个作业
  ├─ Chapter04  渲染实践 ─────────────────────── 5个知识点, 2个作业
  ├─ Chapter05  光与材质的数学魔法 ──────────── 5个知识点, 3个作业
  ├─ Chapter06  地形、大气和云的渲染 ────────── 4个知识点, 2个作业
  └─ Chapter07  渲染管线与后处理 ─────────────── 5个知识点, 3个作业

第三部分：动画系统
  Chapter08  动画技术基础 ─────────────────────── 4个知识点, 2个作业
  Chapter09  高级动画技术 ─────────────────────── 3个知识点, 2个作业

第四部分：物理系统
  Chapter10  物理系统基础理论和算法 ──────────── 4个知识点, 2个作业
  Chapter11  物理系统高级应用 ─────────────────── 3个知识点, 2个作业

第五部分：特效与声效
  Chapter12  粒子和声效系统 ───────────────────── 3个知识点, 1个作业

第六部分：工具链
  Chapter13  引擎工具链基础 ───────────────────── 3个知识点, 1个作业
  Chapter14  引擎工具链高级 ───────────────────── 3个知识点, 1个作业

第七部分：GamePlay与AI
  Chapter15  GamePlay玩法系统基础 ────────────── 4个知识点, 2个作业
  Chapter16  基础AI ───────────────────────────── 3个知识点, 2个作业
  Chapter17  高级AI ───────────────────────────── 3个知识点, 1个作业

第八部分：网络架构
  Chapter18  网络游戏架构基础 ────────────────── 3个知识点, 2个作业
  Chapter19  网络游戏进阶架构 ────────────────── 3个知识点, 1个作业

第九部分：现代架构与前沿
  Chapter20  DOP与任务系统 ───────────────────── 3个知识点, 1个作业
  Chapter21  动态全局光照和Lumen ────────────── 4个知识点, 2个作业
  Chapter22  GPU驱动几何管线Nanite ──────────── 3个知识点, 1个作业
```

---

# 详细章节知识体系

## 前置补充：Games101渲染基础（在学习Ch04之前完成）

> 此补充章节为渲染系统学习打下图形学理论基础。对应 Assets/Chapter04_101Prep/。

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| P1 | 变换与MVP矩阵 | 线性代数复习、二维/三维变换、模型/视图/投影矩阵推导、视口变换 | Unity内置矩阵 `UNITY_MATRIX_MVP`、`UnityObjectToClipPos()`、Transform组件与矩阵的关系 |
| P2 | 光栅化基础 | 屏幕空间、三角形光栅化、采样理论、抗锯齿原理(MSAA/SSAA) | `SV_POSITION`语义、光栅化状态配置、Unity MSAA设置 |
| P3 | 深度缓冲与可见性 | Z-Buffer算法、深度测试、深度写入、Early-Z优化 | `ZWrite`/`ZTest`配置、深度纹理 `_CameraDepthTexture`、`LinearEyeDepth`/`Linear01Depth` |
| P4 | 着色模型基础 | Blinn-Phong反射模型、着色频率(Flat/Gouraud/Phong)、图形管线全流程 | `UnityCG.cginc`内置函数、Surface Shader vs Vertex-Fragment Shader |

**作业**：实现一个Unlit MVP着色器 + 手动构建Z-Buffer的C#脚本

---

## 第一部分：引擎架构综述

### Chapter01：游戏引擎导论 → `Assets/Chapter01/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 1.1 | 引擎历史与分类 | 从Doom到现代商业引擎的发展脉络、自研vs商业引擎vs开源、引擎的边界定义 | Unity架构总览、各模块(Core/Rendering/Physics/Audio等)的职责划分 |
| 1.2 | 引擎功能全景 | 渲染/动画/物理/GamePlay/工具链/网络/音频/AI各子系统简介及其协同关系 | Unity中对应模块概览、Package Manager中各官方包的作用 |
| 1.3 | 游戏引擎与现代游戏开发 | 引擎在游戏工业化中的角色、资产管线、团队分工与引擎使用方式 | Unity项目结构最佳实践、Assets目录规范、Prefab工作流 |

**作业**：搭建Unity项目骨架，创建各子系统空文件夹结构，编写项目README说明各文件夹职责

---

### Chapter02：引擎架构分层 → `Assets/Chapter02/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 2.1 | 5+1层架构 | 平台层→核心层→资源层→功能层→工具层 + 第三方库，各层职责与接口 | Unity的C++核心层+CLR/IL2CPP脚本层的对应关系、Native Plugin接口 |
| 2.2 | 平台抽象层(PAL) | HAL概念、平台差异化处理、文件系统/线程/图形API抽象 | Unity平台宏(`UNITY_EDITOR`/`UNITY_IOS`/`UNITY_ANDROID`)、Build Settings平台切换 |
| 2.3 | 核心系统层 | 内存管理、数学库、数据结构、容器、字符串处理的设计考量和性能取舍 | Unity的 `NativeArray`/`UnsafeUtility`/`Mathematics` 包、Burst编译器 |

**作业**：用C#实现一个模块化的平台检测与信息收集系统，在Unity中按架构层组织代码

---

### Chapter03：构建游戏世界 → `Assets/Chapter03/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 3.1 | GameObject与Component | 组合优于继承的组件模式、对象生命周期管理、父子层级关系 | `GameObject`/`MonoBehaviour` 的正确使用、`Awake`/`Start`/`Update`执行顺序、`OnEnable`/`OnDisable` |
| 3.2 | Tick与主循环 | 游戏循环结构、Fixed/Update/Late Update时序、时间管理(deltaTime/scaledTime) | `Time.deltaTime`/`Time.fixedDeltaTime`/`Time.timeScale`、`Update` vs `FixedUpdate` vs `LateUpdate` |
| 3.3 | 事件系统 | 观察者模式、事件总线、消息队列、延迟事件与优先级 | `UnityEvent`/`C# event`/`delegate`的使用场景选择、`SendMessage`的性能问题与替代方案 |
| 3.4 | 场景管理 | 场景图数据结构、四叉树/BVH/八叉树空间划分、场景加载卸载 | Unity的多场景编辑、`SceneManager.LoadScene`的同步/异步加载、`Addressables` |

**作业1**：实现一个简单的组件化GameObject系统（纯C#），支持AddComponent/GetComponent/SendMessage  
**作业2**：基于Unity事件系统实现一个场景内的事件总线，支持消息的发送、订阅和取消

---

## 第二部分：渲染系统

### Chapter04：游戏引擎中的渲染实践 → `Assets/Chapter04/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 4.1 | GPU硬件架构 | 渲染管线概览(IA/VS/RS/PS/OM)、GPU核心结构(SM/Warp)、带宽与延迟、缓存层级 | Unity Profiler中GPU分析、Frame Debugger逐Draw Call调试 |
| 4.2 | Mesh/Material/Shader体系 | 网格顶点数据结构、顶点缓冲区(VBO/IBO)、材质参数块、Shader变体 | Unity的Mesh/MeshFilter/MeshRenderer体系、`MaterialPropertyBlock`、Shader Variant Collection |
| 4.3 | 可见性裁剪 | 视锥体裁剪、BVH/PVS/遮挡剔除、GPU Driven Culling | Unity的Frustum Culling/Occlusion Culling设置、LOD Group组件 |
| 4.4 | 纹理压缩 | DXT/ETC/ASTC压缩格式、Mipmap、纹理图集(Atlas)、Virtual Texture | Unity Texture Import设置(Compression/Crunch/Mip Maps)、`Texture2DArray` |
| 4.5 | Cluster-Based Mesh Pipeline | 将网格划分Cluster进行GPU端处理、对复杂场景的解耦优势 | Unity SRP中的BatchRendererGroup、GPU Instancing、`DrawMeshInstanced` |

**作业1**：用Frame Debugger分析一个场景的完整渲染流程，记录每个Draw Call的来源和用途  
**作业2**：实现GPU Instancing绘制大量物体，对比与普通渲染的性能差异

---

### Chapter05：渲染中光和材质的数学魔法 → `Assets/Chapter05/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 5.1 | PBR理论基础 | 微表面模型、Cook-Torrance BRDF、能量守恒、金属/粗糙工作流 | Unity Standard Shader/URP Lit Shader的参数映射、`UnityStandardBRDF.cginc` |
| 5.2 | 传统光照模型 | Blinn-Phong推导、漫反射/高光/环境分量、多光源处理 | 手写Blinn-Phong Shader、`UnityWorldSpaceLightDir()`/`UnityWorldSpaceViewDir()` |
| 5.3 | 阴影系统 | Shadow Map原理、Cascade Shadow Map(CSM)、PCF/PCSS软阴影 | URP Shadow Settings、`SHADOW_CASTER` Pass、`_MainLightShadowmapTexture`、Shadowmask |
| 5.4 | Lightmap与Light Probe | 烘焙全局光照、球谐函数(SH)编码光照、Light Probe插值 | Unity Lightmap设置、Light Probe Group、`LightmapData`、`LightProbes.GetInterpolatedProbe()` |
| 5.5 | IBL(基于图像的光照) | 环境贴图、漫反射/镜面反射IBL、Split Sum近似、Prefiltered Mipmap | Reflection Probe、`UNITY_SAMPLE_TEXCUBE_LOD`、Skybox材质与Cubemap |

**作业1**：从零实现Blinn-Phong Shader(含多光源+阴影)，对比与Unity Standard Shader的差异  
**作业2**：实现一个IBL Shader(漫反射部分用SH，镜面反射部分采样Cubemap Mip)  
**作业3**：搭建光照探针场景，验证动态物体在不同位置的间接光照变化

---

### Chapter06：地形、大气和云的渲染 → `Assets/Chapter06/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 6.1 | 地形系统(Heightfield) | 高度场数据结构、四叉树LOD、裂缝(T-Junction)修复、Heightmap存储 | Unity Terrain组件内部结构、TerrainData、`Terrain.SampleHeight()` |
| 6.2 | 地形材质 | Texture Splatting、Triplanar Mapping、Virtual Texture(MegaTexture)原理 | Unity TerrainLayer、Splatmap、`DrawMeshInstancedIndirect`+ComputeBuffer |
| 6.3 | 大气散射 | Rayleigh/Mie散射方程、预计算大气散射(LUT)、天空球渲染 | 从零实现大气散射Shader(Unity中Ray Marching天空球)、Skybox材质编写 |
| 6.4 | 体积云渲染 | 体积渲染基础、Ray Marching云、Worley/Perlin噪声建模云形态 | Unity中实现体积云Shader(全屏后处理或粒子系统)、Cloud Shadow投影 |

**作业1**：实现基于四叉树的简单地形LOD系统(C#+Compute Shader)  
**作业2**：实现大气散射天空球Shader(Rayleigh+Mie)

---

### Chapter07：渲染管线、后处理和其他的一切 → `Assets/Chapter07/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 7.1 | 环境光遮蔽(AO) | SSAO/HBAO/GTAO原理、采样策略、模糊降噪 | URP SSAO Renderer Feature、`_ScreenSpaceOcclusionTexture`、Ray Tracing AO |
| 7.2 | 抗锯齿 | MSAA/FXAA/SMAA/TAA原理、Sub-pixel细节处理、Ghosting问题 | URP Anti-aliasing设置、Camera MSAA、TAA Shader参数调优 |
| 7.3 | 后处理管线 | Bloom、Tone Mapping(ACES/Filmic)、Color Grading、LUT | URP Volume系统、Custom Renderer Feature、全屏Pass Shader编写 |
| 7.4 | 前向vs延迟渲染 | Forward/Forward+/Deferred/Cluster-Based Rendering的优缺点和适用场景 | URP Forward/Forward+/Deferred Renderer切换、Light Limit与性能对比 |
| 7.5 | V-Sync与帧同步 | 垂直同步、双缓冲/三缓冲、撕裂(Tearing)、输入延迟问题 | `QualitySettings.vSyncCount`、`Application.targetFrameRate`、`OnDemandRendering` |

**作业1**：实现一个自定义URP Renderer Feature(如自定义后处理效果)  
**作业2**：在URP中切换Forward/Forward+/Deferred，测试不同光源数量下的性能差异  
**作业3**：从零实现FXAA后处理Shader

---

## 第三部分：动画系统

### Chapter08：动画技术基础 → `Assets/Chapter08/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 8.1 | 骨骼动画原理 | 骨骼层级结构(Skeleton)、蒙皮矩阵、绑定姿势(Bind Pose)、顶点权重的存储与计算 | Unity Avatar系统、`SkinnedMeshRenderer`、`Mesh.boneWeights`和`Mesh.bindposes` |
| 8.2 | 动画数据管线 | 动画Clip数据结构(关键帧/曲线)、采样与插值、压缩算法(常量曲线/线性/样条) | Unity Animation Clip、Animation窗口、曲线编辑、`AnimationUtility`API |
| 8.3 | 蒙皮(Skinning) | Linear Blend Skinning(LBS)、Dual Quaternion Skinning(DQS)、蒙皮在GPU上的实现 | `SkinnedMeshRenderer.quality`、GPU Skinning、`ComputeShader`实现蒙皮 |
| 8.4 | 动画状态机基础 | 状态/过渡/条件/参数、Layer与Mask、动画混合(CrossFade/Blend) | Unity Animator Controller、Animator State Machine、`Animator.CrossFade`/`SetFloat`/`SetBool` |

**作业1**：用ComputeShader实现GPU蒙皮，与CPU蒙皮对比性能  
**作业2**：搭建一个完整的第三人称角色动画状态机(Idle/Walk/Run/Jump到状态)

---

### Chapter09：高级动画技术 → `Assets/Chapter09/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 9.1 | Animation Blend Tree | 1D/2D Blend Tree、Blend Space、参数化混合的原理与插值方法 | Unity Blend Tree设置、`Animator.SetFloat`驱动1D/2D混合、Direct Blend Tree |
| 9.2 | IK(逆向动力学) | CCD算法、FABRIK算法、Jacobian IK、LookAt IK、Foot IK | Unity Animation Rigging包、`TwoBoneIKConstraint`/`MultiAimConstraint`、IK Pass |
| 9.3 | 表情动画 | Morph Target/BlendShape原理、FACS表情编码系统、面部捕捉管线 | Unity BlendShape/`SkinnedMeshRenderer.SetBlendShapeWeight()`、ARKit Face BlendShapes |

**作业1**：实现FABRIK IK算法(C#)，用于多段骨骼链的逆向运动学求解  
**作业2**：搭建表情动画系统(使用BlendShape)，实现表情平滑切换

---

## 第四部分：物理系统

### Chapter10：物理系统基础理论和算法 → `Assets/Chapter10/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 10.1 | 刚体动力学 | 牛顿力学、线速度/角速度、惯性张量、冲量、力与力矩 | Unity的Rigidbody/`AddForce`/`AddTorque`、`Physics.gravity`、`Rigidbody.interpolation` |
| 10.2 | 碰撞检测(宽相) | AABB/OBB包围盒、Bounding Volume Hierarchy(BVH)、空间哈希、Sweep and Prune | Unity的Collider类型(Box/Sphere/Capsule/Mesh)、`Physics.BoxCast`/`Physics.SphereCast` |
| 10.3 | 碰撞检测(窄相) | GJK算法(凸体距离)、EPA算法(穿透深度)、SAT(分离轴定理)、Mesh-Mesh碰撞 | Unity的`Physics.ComputePenetration()`、Convex Mesh Collider限制 |
| 10.4 | 约束求解与碰撞响应 | 接触点生成、冲量求解、摩擦模型、休眠(Sleeping)策略 | Unity Physics Material(摩擦/弹力)、`Rigidbody.Sleep()`、`Physics.sleepThreshold` |

**作业1**：从零实现简单的刚体模拟(C#)：位置/速度/加速度/重力积分  
**作业2**：实现AABB碰撞检测+BVH加速结构，可视化碰撞体和层级

---

### Chapter11：物理系统高级应用 → `Assets/Chapter11/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 11.1 | 弹性体模拟 | 弹簧质点系统(Mass-Spring)、有限元法(FEM)基础、软体变形 | Unity Cloth/`SkinnedMeshRenderer`+物理驱动、粒子约束系统 |
| 11.2 | 流体模拟基础 | SPH(平滑粒子流体动力学)、网格法(Eulerian)、浅水方程 | Unity VFX Graph粒子模拟、Compute Shader实现SPH |
| 11.3 | 角色控制器与布娃娃 | Character Controller(CCT)、布娃娃(Ragdoll)系统、物理与动画混合 | Unity CharacterController组件、`Ragdoll Wizard`、`Animator.avatar`+物理 |

**作业1**：实现弹簧质点布料模拟(C# + ComputeShader)  
**作业2**：搭建Ragdoll角色，实现物理受击倒地效果

---

## 第五部分：特效与声效

### Chapter12：粒子和声效系统 → `Assets/Chapter12/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 12.1 | 粒子系统架构 | 发射器(Emitter)、粒子生命周期、更新模块(速度/大小/颜色)、渲染模块 | Unity Shuriken Particle System、VFX Graph节点化编辑器、`ParticleSystem.MainModule/各种Module` |
| 12.2 | GPU粒子 | GPU端粒子模拟、Transform Feedback/Compute Shader、大批量粒子渲染 | VFX Graph的GPU Event、Compute Shader粒子系统、`Graphics.DrawProcedural` |
| 12.3 | 音频引擎基础 | 音频管线(解码/空间化/混音)、3D音频衰减模型、混响/遮挡/衍射 | Unity AudioSource/AudioListener、`AudioMixer`、Spatial Audio(Spatializer插件) |

**作业**：用VFX Graph创建一套完整的魔法技能特效(发射→飞行→碰撞→消散)

---

## 第六部分：工具链

### Chapter13：引擎工具链基础 → `Assets/Chapter13/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 13.1 | C++反射系统 | RTTI vs 自定义反射、属性(Property)系统、类型工厂注册 | C# Reflection(`System.Reflection`)、`[SerializeField]`自定义Inspector、PropertyDrawer |
| 13.2 | 序列化与反序列化 | 二进制/JSON/XML序列化、版本兼容、Delta序列化、资产引用解析 | Unity `[Serializable]`/`[SerializeField]`、`JsonUtility`、ScriptableObject、YAML场景格式 |
| 13.3 | 数据图表系统 | 数据驱动设计、配置表(Excel→代码)、热更新数据 | Unity的`ScriptableObject`作为数据容器、Google Sheets→Unity工作流、Addressables远程数据 |

**作业**：用ScriptableObject+自定义Editor实现一个数据配置表系统

---

### Chapter14：引擎工具链高级 → `Assets/Chapter14/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 14.1 | 编辑器架构 | MVC/MVVM在编辑器中的应用、命令模式(Undo/Redo)、Dockable面板系统 | Unity Editor Window、`EditorGUILayout`、`Undo.RecordObject`、`SerializeReference` |
| 14.2 | 工具间通信 | IPC(进程间通信)、资产交换格式(FBX/USD/glTF)、DCC工具集成 | Unity AssetPostprocessor、`AssetDatabase`、FBX Import Pipeline、USD SDK集成 |
| 14.3 | 版本兼容与资产迁移 | 资产版本号管理、自动迁移脚本、向后兼容策略 | Unity Asset Pipeline V2、`AssetDatabase.ForceReserializeAssets`、Prefab迁移 |

**作业**：开发一个自定义EditorWindow工具(如场景资源浏览器或批量重命名工具)

---

## 第七部分：GamePlay与AI

### Chapter15：GamePlay玩法系统基础 → `Assets/Chapter15/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 15.1 | 事件系统 | 事件驱动架构、事件总线的线程安全、事件过滤与路由 | C# event/UnityEvent/`EventBus`模式的选择、`Input System`的事件驱动设计 |
| 15.2 | 脚本系统 | Lua/C#脚本嵌入、脚本与引擎的绑定层、热更新机制 | Unity的Mono/IL2CPP、`XLua`/`ILRuntime`热更方案、`MonoBehaviour`生命周期管理 |
| 15.3 | 可视化脚本/蓝图 | 节点图编辑器、状态机可视化、数据流图 | Unity Visual Scripting(Bolt)、`AnimatorController`可视化状态机、Shader Graph |
| 15.4 | 技能/Buff系统 | Gameplay Ability System(GAS)、Attribute/Tag/Effect架构、技能网络同步 | 从零实现GAS-like系统(ScriptableObject技能定义+Attribute组件) |

**作业1**：实现一个事件驱动的技能系统(技能定义→触发→冷却→效果)  
**作业2**：用ScriptableObject搭建Buff/Debuff系统(修改属性/持续时间/叠加规则)

---

### Chapter16：基础AI → `Assets/Chapter16/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 16.1 | 寻路系统 | NavMesh生成原理(Contour/Heightfield/Region)、A*算法、路径平滑(漏斗算法) | Unity NavMesh/NavMeshAgent、`NavMesh.SamplePosition`/`NavMesh.CalculatePath`、NavMesh Link |
| 16.2 | 行为树(BT) | Composite/Decorator/Action/Task/Condition节点、BT的Tick驱动方式、优先级与打断 | Unity Behavior(Behaviour Tree)、从零实现简单BT框架(Node/Selector/Sequence) |
| 16.3 | 感知系统 | 视觉锥、听觉范围、记忆系统、威胁评估 | `Physics.OverlapSphere`实现听觉、`Physics.Raycast`实现视觉检测、AI记忆数据存储 |

**作业1**：实现A*寻路+NavMesh路径跟随Agent  
**作业2**：搭建行为树AI(巡逻→发现玩家→追击→攻击→返回巡逻)

---

### Chapter17：高级AI → `Assets/Chapter17/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 17.1 | ML在游戏AI中的应用 | 强化学习(PPO/DQN)基础、模仿学习、ML-Agent架构 | Unity ML-Agents Toolkit、Training与Inference、`mlagents` Python包 |
| 17.2 | 群体行为 | Boids/Flocking(分离/聚合/对齐)、群体避障、领导跟随 | ComputeShader实现Boids、ECS+Jobs实现大规模群体Agent |
| 17.3 | GOAP(目标导向行动规划) | 世界状态/行动/目标、A*求解行动序列、动态规划vs静态规划 | 从零实现GOAP系统(WorldState/Action/Goal/Planner) |

**作业**：用ML-Agents训练一个会踢足球或躲避障碍的Agent

---

## 第八部分：网络架构

### Chapter18：网络游戏架构基础 → `Assets/Chapter18/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 18.1 | 帧同步(Lockstep) | 确定性逻辑、帧锁定、输入同步、不一致检测与修复 | Unity的FixedUpdate确定性注意事项、帧同步框架搭建 |
| 18.2 | 状态同步 | Server Authoritative、状态快照、插值(Interpolation)、外推(Extrapolation) | Unity Netcode for GameObjects(Netcode/NetworkVariable/RPC)、NetworkTransform |
| 18.3 | 网络延迟处理 | 延迟补偿(Lag Compensation)、客户端预测(Client Prediction)、Server Reconciliation | Netcode的ClientNetworkTransform、NetworkRigidbody、延迟补偿实现 |

**作业1**：实现一个简单的帧同步原型(两台设备跑相同确定性逻辑)  
**作业2**：用Netcode for GameObjects实现一个多人在线小球同步Demo

---

### Chapter19：网络游戏进阶架构 → `Assets/Chapter19/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 19.1 | 预测回滚(Rollback Netcode) | GGPO原理、输入队列、状态回滚与恢复、确定性序列化 | 从零实现简化版Rollback系统(FixedUpdate快照+回滚) |
| 19.2 | 一致性处理 | 浮点确定性(定点数)、随机数种子同步、Checksum校验 | Unity的`Unity.Mathematics.Random`确定性、`FixedPoint`定点数库 |
| 19.3 | 服务器架构 | 房间/大厅/匹配系统、Dedicated Server、Headless Mode、服务发现 | Unity Game Server Hosting/Matchmaker、DGS(专用游戏服务器)、Headless Build |

**作业**：实现带输入回滚的简单格斗游戏原型(使用定点数保证确定性)

---

## 第九部分：现代架构与前沿

### Chapter20：面向数据编程与任务系统 → `Assets/Chapter20/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 20.1 | 面向数据设计(DOD) | AoS→SoA数据转换、Cache友好设计、内存布局优化 | Unity DOTS/ECS、`IComponentData`/`IBaker`、Entity查询与System |
| 20.2 | Job System与并行 | Job依赖图、多线程调度、无锁数据结构、Fence与Barrier | Unity C# Job System(`IJob`/`IJobParallelFor`)、`NativeArray`/`NativeContainer`安全 |
| 20.3 | Burst编译与SIMD | Burst编译器原理、SIMD自动向量化、HPC#子集限制 | `[BurstCompile]`、Burst Inspector分析、与Job System配合使用 |

**作业**：用ECS+Job+Burst实现万单位同屏战斗场景，与GameObject实现对比性能

---

### Chapter21：动态全局光照和Lumen → `Assets/Chapter21/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 21.1 | 实时全局光照回顾 | Radiance/Radiosity方法、Photon Mapping、Light Propagation Volume | Unity Enlighten/Progressive Lightmapper、APV(Adaptive Probe Volumes) |
| 21.2 | Lumen架构(上)：空间表示 | Screen Space Probe、Mesh Distance Field/SDF、Surface Cache、Card Representation | 从零实现屏幕空间探针系统、SDF Mesh表示 |
| 21.3 | Lumen架构(下)：追踪与降噪 | 多层级追踪(Screen Trace→Mesh SDF Trace→Global SDF Trace)、Radiance Caching、时空降噪 | ComputeShader实现简化的Screen Space GI Trace |
| 21.4 | 动态GI的实用方案 | Light Probe实时更新、Reflection Probe混合、预计算与实时GI的混合策略 | Unity APV配置、`LightProbes.needsRetetrahedralization`、GPU Lightmapper |

**作业1**：实现屏幕空间辐射缓存+简化的Screen Trace GI  
**作业2**：搭建APV场景，验证动态照明下Light Probe的实时更新

---

### Chapter22：GPU驱动几何管线与Nanite → `Assets/Chapter22/`

| 编号 | 知识点 | 基础概念 | Unity最佳实践 |
|------|--------|---------|-------------|
| 22.1 | GPU Driven Rendering | Indirect Draw、GPU端剔除、Multi-Draw Indirect、Bindless Resource | `Graphics.DrawMeshInstancedIndirect`、`ComputeBuffer`用作参数缓冲、SRP Batcher原理 |
| 22.2 | Virtualized Geometry | 几何虚拟化概念、Cluster-Based Rendering、Cluster分组Tessellation策略 | Mesh Shader/Meshlet流程、`DrawProcedural`+ComputeShader组合 |
| 22.3 | Visibility Buffer | 与传统GBuffer/G-Buffer的区别、MaterialID编码、Deferred Material Shading | 从零实现VisBuffer管线(ComputeShader光栅化+材质延迟解析) |

**作业**：实现GPU端裁剪+Indirect Draw的大量Mesh渲染系统

---

## HTML进度仪表盘

### 仪表盘文件

项目根目录的 `learning-dashboard.html` 是学习进度的可视化界面。

### 更新规则

每次完成一个知识点的学习或作业后：
1. 更新上方章节表中对应知识点的状态标记
2. 更新「当前学习进度」表中的数字
3. 同步更新 `learning-dashboard.html` 中对应章节的进度数据
4. 在 `Assets/ChapterXX/README.md` 中写入详细总结（代码文件清单、关键实现笔记、遇到的问题与解决方案）

### HTML数据结构

`learning-dashboard.html` 是一个独立的离线HTML页面，包含：
- 总览面板：总体进度条、已完成章节/知识点/作业统计
- 章节卡片列表：每章显示知识点数量和作业数
- 章节详情页：点击章节卡片展开，显示该章所有知识点的基本概念、Unity实践、作业要求和完成状态
- 渲染章节高亮标记：渲染相关章节有特殊标识，显示Games101关联
- 进度持久化：使用localStorage保存各知识点和作业的完成状态

---

## 学习记录

> 每完成一个章节，按以下模板在下方追加总结。同时更新 `Assets/ChapterXX/README.md` 中的详细总结。

### 总结模板

```markdown
### ChapterXX：课程标题 — YYYY-MM-DD 完成

**完成的知识点**：[列出编号]

**核心收获**：(3-5句话，学到了什么)

**实现的作业**：
- 作业1：[描述 + 文件路径]
- 作业2：[描述 + 文件路径]

**Games101关联**（渲染章节填写）：对应LXX-LXX，掌握了[具体概念]

**待深入**：还需要进一步研究的方向

**备注**：任何额外的心得或问题
```

---

## 章节总结

<!-- 每完成一章后，将总结追加在此 -->
