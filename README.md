<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Imicola — A work in progress. 写代码，保持好奇，在实践中慢慢理解。" />
</p>

<p align="center">
  <a href="https://imicola.cn/work">作品集 / Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/imicola?tab=repositories">仓库 / Repositories</a> &nbsp;·&nbsp;
  <a href="https://github.com/imicola/Questions-and-Impressions">笔记 / Notes</a> &nbsp;·&nbsp;
  <a href="mailto:imicola@outlook.com">联系 / Email</a>
</p>

# 你好，我是 Imicola。

软件工程本科生（2028 届），当前专注 **Go、Kubernetes 控制面研发、Linux 系统诊断与研发型 SRE**，喜欢把系统从“能跑起来”一步步做到“能讲清状态机、并发边界与故障恢复”。

> 把不确定性关进状态机，把结论落在可复现的测试与实测证据里。

## 01 / 当前聚焦

- **Kubernetes 控制面与可靠性工程** — `client-go` / `controller-runtime`、乐观锁 CAS 并发控制、Lease 主备接管、PDB 驱逐保护与最小权限 RBAC。
- **Linux 观测与故障诊断** — `cgroup v2`、宿主机 CPU PSI、`/proc` 指标解析、Prometheus / Nightingale 告警现场留存与离线回放。
- **工程协作与自动化交付** — 存量仓库安全与竞态审计、跨平台 Go CLI/TUI 重构与 GitHub Actions 自动化打包发布。

## 02 / 核心项目

### [Sentinel-Go ↗](https://github.com/imicola/sentinel-go)

Kubernetes 节点池滚动维护控制器（[维护控制器模块 ↗](https://github.com/imicola/sentinel-go/tree/master/module/maintenance-controller)）与配套实验负载。围绕生产集群节点维护中的并发超发、误驱逐、主备切换与崩溃重入风险构建可靠闭环：

- 基于单一版本化 ConfigMap 与 `APIReader` 直读实现节点池并发预算的 `resourceVersion` 乐观锁 CAS（含双协程屏障 `409 Conflict` 红队反例）；
- 实现受控 cordon、Pod UID 前置校验、PDB `429` 持久化冷却门、`UncordonIntent` 崩溃幂等归还，以及 `LeaderElection` Lease 双副本主备接管；
- 按最小权限拆分 ClusterRole 与命名空间级 Role，完成全包 `go test -race` 回归与本地多节点 `kind` 集群端到端实测。

`Go` `Kubernetes` `controller-runtime` `RBAC` `Lease HA` `Prometheus`

### [Witness-Go ↗](https://github.com/imicola/witness-go)

面向 Linux 服务长尾延迟的旁路现场留存与离线回放工具，解决“告警到达时瞬时故障现场已被冲刷”的排障痛点：

- 单一 Owner 协程独占定长环形缓冲、前后窗任务与写盘后置去重状态，独立协程轮询 Nightingale 游标并由关闭屏障收口，全程无锁通过 `-race`；
- 同一时间窗关联容器 `cgroup v2` 节流增量与宿主机 CPU PSI，通过 `(Target, RunID)` 防负增量/计数重置，拆分容器配额限流与宿主资源争用；
- 同目录临时文件原子落盘与 `DisallowUnknownFields` 严格离线重读，并独立实现 `replay.Judge` 同轮 `ScrapedAt` 校验拦截探测器失联引发的假恢复。

`Go` `Linux` `cgroup v2` `PSI` `Nightingale` `Prometheus`

### [Questions & Impressions ↗](https://github.com/imicola/Questions-and-Impressions)

C++ 与算法竞赛解题笔记，记录从算法基础出发一路走向系统工程的起点。

`C++` `Algorithms` `Learning Notes`

## 03 / 开源贡献

### [Glassous/BetterHRBUST ↗](https://github.com/Glassous/BetterHRBUST) · 核心维护者（15 Merged PRs）

参与多端校园教务增强工具的架构演进、安全加固与自动化发布：

- **Go 共享核心与 CLI/TUI 重构**（[#34](https://github.com/Glassous/BetterHRBUST/pull/34) / [#35](https://github.com/Glassous/BetterHRBUST/pull/35)）：抽离共享 `core/` 模块并整合 CLI/TUI 与 Windows 安装包；
- **全仓安全与竞态审计**（[#14](https://github.com/Glassous/BetterHRBUST/pull/14)）：完成 42 项安全与并发问题修复（含本地反代 `Host`/`Origin` 校验防 DNS Rebinding、CI Actions 版本锁定等）；
- **Linux 适配与自动化 Release CD**（[#27](https://github.com/Glassous/BetterHRBUST/pull/27)）：补齐跨平台 CLI 修复、deb/rpm 打包与自动化发布流水线。

### [voyager-crew/voyager ↗](https://github.com/voyager-crew/voyager) · Contributor

- **前端渲染缺陷修复**（[#149](https://github.com/voyager-crew/voyager/pull/149)）：修复切换分屏时文件夹重复渲染问题并合入上游主干。

## 04 / 技术栈与刷题主页

- **主力栈**：Go · Kubernetes · Linux · Docker · Prometheus / Nightingale · PostgreSQL · GitHub Actions · C++
- **算法主页**：[Codeforces](https://codeforces.com/profile/imicola) &nbsp;/&nbsp; [洛谷](https://www.luogu.com.cn/user/1422275) &nbsp;/&nbsp; [牛客](https://ac.nowcoder.com/acm/contest/profile/693475085)

## 05 / 数据统计

<div align="center">
  <table>
    <tr>
      <td align="center" valign="top">
        <img src="https://github-readme-stats-fast.vercel.app/api?username=imicola&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub Stats" />
      </td>
      <td align="center" valign="top">
        <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=imicola&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
      </td>
    </tr>
    <tr>
      <td align="center" valign="top">
        <img src="https://streak-stats.demolab.com?user=imicola&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
      </td>
      <td align="center" valign="top">
        <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=imicola&theme=tokyonight&utcOffset=8" alt="Productive Time" />
      </td>
    </tr>
  </table>
</div>

---

<p align="center">
  <b>还在学习，也一直在动手。</b><br />
  <sub>Still learning. Still building.</sub>
</p>

<p align="center">
  <a href="https://imicola.cn/work">imicola.cn/work</a>
  &nbsp; / &nbsp;
  <a href="mailto:imicola@outlook.com">imicola@outlook.com</a>
  &nbsp; / &nbsp;
  <a href="https://github.com/imicola">@imicola</a>
</p>
