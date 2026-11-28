[English](README.en.md) | **中文**

# zifeng

主要写 Swift，做自己每天真正在用的原生工具，偶尔折腾基建。比起堆功能，更在意数据是不是握在本地、离线能不能秒开、指尖那一帧弹簧有没有落稳。

[![Swift](https://img.shields.io/badge/Swift-6.0-27272A?style=flat-square&logo=swift&logoColor=DCE149&labelColor=18181B)](https://swift.org)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-%2B_UIKit-27272A?style=flat-square&logo=apple&logoColor=DCE149&labelColor=18181B)](https://developer.apple.com/xcode/swiftui/)
[![SQLite](https://img.shields.io/badge/SQLite-GRDB-27272A?style=flat-square&logo=sqlite&logoColor=DCE149&labelColor=18181B)](https://github.com/groue/GRDB.swift)
[![iOS](https://img.shields.io/badge/iOS-26%2B-27272A?style=flat-square&logo=apple&logoColor=DCE149&labelColor=18181B)](https://developer.apple.com/ios/)

---

## 正在打磨 · [imink](https://github.com/zifengjiang/imink)

面向《斯普拉遁 3》（Splatoon 3）玩家的 iOS 原生战绩与日程助手，把对战详情、鲑鱼跑打工、实时场地轮换与武器统计收进一个顺手的离线档案库。

> SplatNet 3 只替你留最近几十局；剩下的几千场胜负、打工与配装，理应安静地躺在自己的 SQLite 里，断网也能一秒翻完。

<table>
  <tr>
    <td align="center">

<a href="assets/home.png"><img src="assets/home.png" width="260" alt="imink 主页：实时轮换日程与 500 场记录矩阵" /></a>
<sub>**[主页](assets/home.png)** · 实时轮换日程与 500 场记录矩阵</sub>

</td>
    <td align="center">

<a href="assets/battles.png"><img src="assets/battles.png" width="260" alt="imink 对战列表：班次聚合与涂地比分条" /></a>
<sub>**[对战列表](assets/battles.png)** · 班次战况聚合、涂地比分条与 KDA</sub>

</td>
  </tr>
  <tr>
    <td align="center">

<a href="assets/coop.png"><img src="assets/coop.png" width="260" alt="imink 鲑鱼跑列表：传说段位与波次进度" /></a>
<sub>**[鲑鱼跑列表](assets/coop.png)** · 评价段位升降、波次进度与金蛋统计</sub>

</td>
    <td align="center">

<a href="assets/me.png"><img src="assets/me.png" width="260" alt="imink 我页：身份铭牌与近期主力武器" /></a>
<sub>**[「我」页](assets/me.png)** · 离线身份铭牌、近期胜率趋势与主力武器</sub>

</td>
  </tr>
</table>

### 交互切片：单物体液态玻璃变形底导

<table>
  <tr>
    <td align="center" width="360">

<a href="assets/dock-morph.gif"><img src="assets/dock-morph.gif" width="320" alt="imink 底导单物体变形快筛动效" /></a>
<sub>**[底导原地变形录屏](assets/dock-morph.gif)** · 二次轻触展开快筛，点选后同帧落回底栏</sub>

</td>
    <td valign="middle">
      不弹打断视线的半屏 Sheet——在根列表页再点一次当前 Tab，底部的系统 <code>UITabBar</code> 胶囊会直接向上生长为模式快筛卡。<br /><br />
      底层保留真实 120Hz 液态透镜与按压反馈，过渡期由 <code>UIGlassEffect</code>、反向圆角并集蒙版与 <code>CADisplayLink</code> 驱动逐帧交叉模糊；收起落定的同一帧无感交接回真实系统底栏，全程零离屏快照闪烁。
    </td>
  </tr>
</table>

### 工程细节

- **UIKit 壳 + SwiftUI 内容的分工架构**：90+ 数据与统计视图由 SwiftUI 承载高密度声明式排版；底导壳层、手势仲裁与弹簧形变下沉至原生 UIKit（`UITabBarController` + `UIViewPropertyAnimator`），兼顾迭代速度与系统级跟手度。
- **GRDB / SQLite 本地优先引擎**：全量对战记录、打工波次、玩家铭牌与场地武器统计落盘本地 SQLite，支持按班次预聚合查询、多维复合过滤、软删除回收站与 `.zip` 离线数据包导入导出。
- **自研 SplatNet 3 客户端与韧性同步链**：基于轻量网络层 `InkMoya` 封装持久化 GraphQL 查询与多镜像版本热更新；针对上游 `429` 限流内置 `Retry-After` 持久化冷却守卫与结构化诊断快照，不静默吞错，也不盲目重试续锁。
- **实时日程订阅、灵动岛与多语种字阶**：实时追踪对战与打工轮换订阅，通过 `ActivityKit` 将同步进度投递至灵动岛与锁屏 Live Activity，配合单槽位排队的页内状态胶囊（`IndicatorsKit`）及 10+ 语种游戏字体行高调校。

---

项目源码与说明见 **[zifengjiang/imink](https://github.com/zifengjiang/imink)**。更多小工具与日常实验见下方 **Pinned** 仓库。
