# IndexWeb-
仿Linux命令行式的浏览器主页终端
# IndexWeb - 浏览器主页终端

<p align="center">
  <strong>一个用终端命令操作浏览器的主页终端</strong>
  <br/>
  <strong>把 Linux 命令行的爽感，搬到你的浏览器主页上</strong>
</p>

<p align="center">
  <img alt="Vue" src="https://img.shields.io/badge/Vue-3.2-brightgreen?logo=vue.js">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-4.6-blue?logo=typescript">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-2.9-646CFF?logo=vite">
  <img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-orange">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Web%20%2F%20CRX%20%2F%20Docker-informational">
</p>

---

## 项目简介

**IndexWeb** 是一个将「终端命令行」与「浏览器主页」结合的项目。

它通过模拟并执行一系列仿 Linux 命令，用户只需在终端中输入相应的命令，系统便能立即识别并解析这些命令，随后在后台执行相应的操作，并将结果实时反馈给用户。

一行命令，直达你想要的功能 —— 搜索、翻译、查天气、听音乐、摸鱼、更换背景、管理常用网址、设置待办等等，全部用敲命令的方式完成。

> 把无聊的主页，变成一台可以玩的「终端」。
<img width="2870" height="1453" alt="image" src="https://github.com/user-attachments/assets/b6c32079-638f-4e21-a76c-fa6acbf16207" />


---

## 核心设计

系统的核心架构划分为三个紧密协作而又职责分明的核心模块：
① 微终端模块：UI 展示和终端交互逻辑
② 命令系统模块：连接微终端和命令集（中介者），负责匹配、解析和执行命令，并通过终端提供的操作接口给予其反馈
③ 命令集模块：各种不同功能的命令定义和实现
这三个核心模块相互依存、相互促进，共同构成了系统坚实而灵活的基础。它们之间的紧密协作，不仅确保了系统的高效运行。
<img width="1508" height="1188" alt="image" src="https://github.com/user-attachments/assets/6fee1f97-5ff0-4273-900c-ef6985b0c7b3" />


## 核心特性

- **命令行驱动**：仿 Linux 交互体验，支持命令别名、子命令、参数解析、Tab 补全、历史记录。
- **可扩展架构**：每个命令都是独立模块，注册即用，方便二次开发。
- **本地持久化**：基于 Pinia 持久化插件，命令历史、空间条目、终端配置等本地保存。
- **多端部署**：支持 Web 站点、Chrome 浏览器扩展、Docker 容器一键部署。
- **后端服务**：可选接入 Express + MySQL 后端，支持用户登录注册、音乐、翻译等能力。
- **视觉沉浸**：全屏终端 UI，支持自定义 / 随机背景壁纸。
<img width="2103" height="1321" alt="image" src="https://github.com/user-attachments/assets/84845685-efa0-45de-a91d-40d25bb4f139" />


---

## 命令一览

项目内置了丰富的命令，覆盖检索、空间管理、工具、休闲娱乐等场景。

### 检索类

快速从不同网站检索内容。

| 命令 | 说明 | 别名 |
| --- | --- | --- |
| `search` | 网页搜索（支持指定平台） | s / sousuo / sou / query |
| `baidu` | 百度搜索 | - |
| `baidudev` | 百度开发者搜索 | dev |
| `bing` | 必应搜索 | - |
| `google` | Google 搜索 | - |
| `duckduckgo` | DuckDuckGo 搜索 | - |
| `sogou` | 搜狗搜索 | - |
| `zhihu` | 知乎搜索 | - |
| `douban` | 豆瓣搜索 | - |
| `douyin` | 抖音搜索 | - |
| `bilibili` | B 站搜索 | bzhan / bili |
| `github` | GitHub 搜索 | - |
| `mdn` | MDN 文档搜索 | - |
| `wangyiyun` | 网易云搜索 | - |
| `geng` | 梗搜索 | xiaoji |
| `codenav` | 编程资源搜索 | - |

### 空间管理

像管理文件一样管理你的常用网站。

| 命令 | 说明 | 别名 |
| --- | --- | --- |
| `list` | 列举空间条目 | ls |
| `add` | 新增空间条目 | touch / new |
| `mkdir` | 创建空间目录 | - |
| `remove` | 删除空间条目 | rm / delete / del |
| `move` | 移动空间条目 | - |
| `copy` | 复制空间条目 | cp |
| `cd` | 切换空间目录 | - |
| `pwd` | 显示当前空间位置 | - |

### 工具类

| 命令 | 说明 |
| --- | --- |
| `goto` | 网页跳转（别名：to / open / visit / jump） |
| `fanyi` | 翻译（基于百度翻译） |
| `ping` | 检测目标地址是否存活 |
| `todo` | 待办事项管理 |
| `timing` | 定时器 |
| `date` | 查看日期 |
| `varbook` | 变量词典 |

### 用户系统

| 命令 | 说明 |
| --- | --- |
| `user register` | 用户注册 |
| `user login` | 用户登录 |
| `user logout` | 用户注销 |

### 休闲娱乐

| 命令 | 说明 |
| --- | --- |
| `music` | 在线听音乐 |
| `moyu` | 摸鱼小游戏 |
| `ikun` | 坤坤彩蛋 |
| `hot` | 热搜热榜 |

### 终端操作与配置

| 命令 | 说明 | 别名 |
| --- | --- | --- |
| `help` | 查看帮助 | man |
| `clear` | 清屏 | cl |
| `history` | 查看执行历史 | h |
| `info` | 查看本站信息 | author / about |
| `shortcut` | 查看快捷键 | - |
| `background` | 切换终端背景 | bg |
| `reset` | 重置终端配置 | - |
| `hint` | 开关输入提示 | - |
| `welcome` | 欢迎语设置 | - |

> 在终端内输入 `help` 可查看完整命令列表；输入 `help <命令名>`（例如 `help search`）可查询某条命令的具体用法；输入 `shortcut` 可查看全部快捷键。

---

## 技术栈

### 前端

- **Vue 3** —— Composition API + `<script setup>`
- **TypeScript** —— 类型安全
- **Vite** —— 极速构建
- **Ant Design Vue** —— UI 组件库
- **Pinia** —— 状态管理（含持久化）
- **Vue Router 4** —— 路由
- **xterm** —— 终端组件底层支持

### 后端（可选）

- **Node.js + Express** —— Web 服务
- **Sequelize + MySQL** —— 数据持久化
- **Redis** —— 会话与缓存
- **网易云音乐 API / 百度翻译 API** —— 第三方能力

### 工程化

- **ESLint + Prettier** —— 代码规范
- **CRX** —— Chrome 扩展打包
- **Docker** —— 容器化部署

---

## 项目结构

```
IndexWeb/
├── build/                  # 构建脚本（Chrome 扩展打包）
├── doc/                    # 项目文档与命令手册
├── public/                 # 静态资源
├── server/                 # 后端服务（Express + MySQL）
│   ├── src/
│   │   ├── controller/     # 控制器
│   │   ├── service/        # 业务层
│   │   ├── thirdpart/      # 第三方 API（百度翻译、网易云等）
│   │   ├── model/          # 数据模型
│   │   └── config/         # 配置
│   └── Dockerfile
├── src/                    # 前端源码
│   ├── components/         # 组件（核心：yu-terminal 终端组件）
│   ├── core/
│   │   ├── commands/       # 命令模块（按功能分类）
│   │   │   ├── search/     # 检索类命令
│   │   │   ├── space/      # 空间管理命令
│   │   │   ├── terminal/   # 终端相关命令
│   │   │   ├── relax/      # 休闲娱乐命令
│   │   │   ├── todo/       # 待办命令
│   │   │   ├── fanyi/      # 翻译命令
│   │   │   └── ...
│   │   ├── commandExecutor.ts   # 命令解析与执行器
│   │   └── commandRegister.ts   # 命令注册中心
│   ├── pages/              # 页面
│   ├── plugins/            # 全局插件（axios、dayjs）
│   └── utils/              # 工具函数
├── Dockerfile              # 前端容器化
├── vite.config.ts
└── package.json
```

---

## 快速开始

### 环境要求

- Node.js 16+
- 包管理器：npm / yarn / pnpm 任选

### 安装依赖

```bash
yarn install
# 或
npm install
```

### 启动开发服务器

```bash
yarn dev
# 或
npm run dev
```

启动后访问 Vite 默认地址即可看到终端主页。

### 构建生产版本

```bash
yarn build
# 或
npm run build
```

### 打包 Chrome 扩展

```bash
yarn build:crx
# 或
npm run build:crx
```

打包后到 `chrome://extensions` 开启开发者模式，加载已解压的扩展程序即可。

---

## Docker 部署

项目自带 Dockerfile，前端与后端均可容器化部署。

### 前端

```bash
docker build -t indexweb .
docker run -d -p 80:80 indexweb
```

### 后端

```bash
cd server
docker build -t indexweb-server .
docker run -d indexweb-server
```

---

## 交互与快捷键

IndexWeb 终端内置了贴近真实 Shell 的交互体验：

- **↑ / ↓**：在历史命令间快速切换
- **Ctrl + L**：清屏
- **Tab**：命令自动补全
- **!编号**：执行指定编号的历史命令（如 `!3`）

输入 `shortcut` 命令可随时查看全部快捷键。

---

## 命令扩展

项目采用模块化命令注册机制，每条命令都是一个独立模块，包含：

- **命令名 / 别名** —— 用户输入与触发
- **参数与选项定义** —— 自动解析
- **执行动作（action）** —— 具体逻辑
- **帮助信息** —— 用于 `help` 命令展示

只需在 `src/core/commands/` 下新建命令模块，并在 `commandRegister.ts` 中注册，即可让新命令立即生效。

> 详见 [命令手册](doc/commands.md)。

---

## 相关文档

- [命令大全](doc/commands.md)

---

## 成果展示

### 输入 `background` 命令 —— 更换背景

支持传入指定图片地址，或不传参数随机更换一张壁纸。

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968087853-01abb3f3-163a-407c-9a73-be369bd02fff.png" width="1143" alt="background 命令" />

---

### 输入 `baidu` 命令 —— 利用百度实现搜索功能

直接通过命令行调用百度搜索，结果在新页面中打开。

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968243950-079ff5af-aa7c-4d01-ad49-3287101d7d35.png" width="860" alt="baidu 命令 - 输入" />

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968269280-1400d4b7-bb7b-45f9-a202-dce85f7bfdca.png" width="1268" alt="baidu 命令 - 结果" />

---

### 输入 `douyin` 命令 —— 利用抖音搜索直达短视频页面

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968359968-eae5340b-e6e0-4ca2-8b7e-356d6d89b95b.png" width="774.5" alt="douyin 命令 - 输入" />

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968378417-46443447-21a6-44c8-8849-c72834b1d8da.png" width="1375" alt="douyin 命令 - 结果" />

---

### 输入 `todo` 命令 —— 实现待办列表清单功能

把命令行变成你的 To-Do 清单，敲一行命令即可添加任务。

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968463456-ca2ebc62-74f8-4037-919e-5adfc1aed1fc.png" width="902" alt="todo 命令" />

---

### 输入 `ping` 命令 —— 检测某个地址是否存活

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968544163-ce0804d5-f2b9-4323-b142-201c9cc70d12.png" width="645" alt="ping 命令" />

---

### 输入 `moyu` 命令 —— 上班趁机摸鱼

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968608947-821341c9-2d06-4336-b70b-f91274b16278.png" width="1136" alt="moyu 命令" />

---

### 输入 `clear` 命令 —— 一键清空

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968716509-8c9f2427-f14c-413e-bfae-308e76a9272b.png" width="556.5" alt="clear 命令 - 清空前" />

<img src="https://cdn.nlark.com/yuque/0/2024/png/36000559/1734968733177-e4fb13ec-009b-4047-ac40-176b568dd30f.png" width="1182" alt="clear 命令 - 清空后" />

---

## 所有权声明

本项目（IndexWeb 浏览器主页终端）由 **chp** 独立设计并开发，相关知识产权归作者所有。

- 本项目仅用于 **学术交流** 目的，不得用于任何商业用途。
- 未经作者书面许可，禁止将本项目代码、设计文档、论文内容等用于商业出版、售卖或二次分发。
- 引用本项目代码或设计思想时，请注明出处并保留原作者信息。
- 作者保留对本项目的最终解释权。

