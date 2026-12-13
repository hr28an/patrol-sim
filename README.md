# 巡迹：Web 智能巡检机器人二维仿真

一个面向编程初学者的课程项目：在网页中手动控制机器人，或让它使用广度优先搜索（BFS）依次访问三个巡检点并显示路线。纯软件仿真，无需真实机器人和第三方 Python 包。

[![Test and container check](https://github.com/hr28an/patrol-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/hr28an/patrol-sim/actions/workflows/ci.yml)

**在线演示：[打开巡迹控制台](https://pg.talang.team/g/32/)** · [成果展示](#成果展示) · [部署报名 PR #32](https://github.com/Yhimhas/patrol-sim/pull/32)

## 功能

- 12 × 8 网格、固定障碍物、三个巡检点和机器人位置。
- 方向键或按钮控制；障碍物、边界阻挡与状态反馈。
- 模拟电量随步数下降，前方距离显示上方到障碍或边界之间的空格数；这些数值并非真实传感器。
- 自动巡检：依次前往 1、2、3 号点；可停止、手动接管或重置。
- Python HTTP API、基础自动测试、GitHub Actions 配置与 Dockerfile。

## 运行

安装 Python 3.10 或更新版本，在本目录执行：

```bash
python server.py
```

浏览器打开 http://localhost:8000 。按 Ctrl+C 停止。若端口被占用，可设置环境变量 `PORT` 后重新启动。服务端静态文件路径以程序位置为准。

运行测试：`python -m unittest discover -v`。

Docker（需要先安装并启动 Docker）：

```bash
docker build -t patrol-sim .
docker run --rm -p 8000:8000 patrol-sim
```

也可以直接拉取本次报名使用的公开 Linux/amd64 镜像：

```bash
docker run --rm --platform linux/amd64 -p 8000:8000 ghcr.io/hr28an/patrol-sim@sha256:4e7252bae81016de801db57c5fa69e084391fefb8a3607efb9c43244698fe37f
```

容器默认监听端口 `8000`，没有必填环境变量。打开 http://localhost:8000 即可操作，通过 `/api/state` 查看状态。

## 架构

```mermaid
flowchart LR
    U[用户] --> W[网页：地图与控制]
    W -->|HTTP JSON| A[Python 后端 API]
    A --> S[内存中的机器人状态]
    A --> B[BFS 路径规划]
    B --> S
    A -->|状态反馈| W
```

GET `/api/state` 返回地图和状态。POST `/api/action` 接受 `{"action":"move","direction":"up"}`、`{"action":"step","target":0}` 或 `{"action":"reset"}`。自动巡检的定时器在网页中，每次请求后端规划并走一步；关闭页面后不会继续自动巡检。状态保存在服务器内存中，重启会重置，所有访问者共享同一台机器人。该演示服务没有账号、鉴权或持久化，不适合直接用于公开生产环境。

## 文件与提交

`server.py` 是后端和 BFS；`static/` 是网页；`test_server.py` 是测试；`test_http.py` 是 HTTP 集成测试；`.github/workflows/ci.yml` 是 CI 配置；`Dockerfile` 用于容器化。请阅读 [学习与展示指南](GUIDE.md)。

这是由 `hr28an` 报名的个人项目。[学习与展示指南](GUIDE.md#个人参与与-ai-辅助)记录了个人参与内容及 Codex 的辅助范围。

## 验证记录

- 2026-11-21，本机（Windows，Python 3.14）：`python -m unittest discover -v` 共 6 项单元及 HTTP 集成测试通过，覆盖障碍、路线、错误请求、三个巡检点及复位；`node --check static/app.js` 通过。
- 2026-11-21，本机浏览器：实际点击验证手动移动、自动巡检三个点和复位。
- 2026-11-22，GitHub Actions（Ubuntu，run [44922424754](https://github.com/hr28an/patrol-sim/actions/runs/44922424754)）：测试、JavaScript 语法检查、`docker build -t patrol-sim .`、启动容器并轮询 `http://127.0.0.1:8000/api/state`，全部步骤通过。
- 2026-12-13，[基础 CI](https://github.com/hr28an/patrol-sim/actions/runs/49096129758)通过。[镜像发布与浏览器验收](https://github.com/hr28an/patrol-sim/actions/runs/49096129726)按报名摘要拉取并启动容器，实测目录前缀下的地图加载、手动移动、障碍提示、自动巡检、停止与重置。
- 2026-12-13，在[公网演示](https://pg.talang.team/g/32/)用浏览器验证地图、按钮和方向键移动、障碍阻挡、步数与电量反馈、路线显示、停止巡检、依次到达三个巡检点及重置。[工作组部署通知](https://github.com/Yhimhas/patrol-sim/pull/32#issuecomment-7673872573)。

## 成果展示

截图采集于本地运行的报名版本。[巡检操作顺序与说明](GUIDE.md#建议展示流程)。

![巡迹控制台和虚拟园区巡检地图](docs/images/overview.png)

[查看自动巡检执行中的规划路线](docs/images/patrol-running.png)。

## 对照考核目标

| 范围 | 项目现状 |
| --- | --- |
| 基础版 | Web 页面、后端 API、二维地图、手动控制、状态反馈、本地 Git、CI 和 Docker 配置 |
| 标准版选做 | BFS 路径规划、自动巡检与路线显示；附模拟距离和电量 |
| 公网验收 | 已在课程工作组提供的[展示地址](https://pg.talang.team/g/32/)实测通过 |

更多操作、讲解和展示准备见 [学习与展示指南](GUIDE.md)。
