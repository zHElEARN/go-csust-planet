# go-csust-planet

这是 [云岭星球](https://planet.zhelearn.com) 的配套后端项目，基于 Go 和 Svelte 开发，为移动端提供静态配置数据与后台管理支持。

## 功能特性

本后端项目主要提供以下功能支持：

- **校历与配置管理**：提供学期校历、校园地图标注点、公告发布以及应用版本检查等配置信息。
- **后台管理**：提供 Web 端管理页面与配套 API。

后端模块划分与新增功能规范见 [架构文档](docs/architecture.md)。

## 本地构建

运行本项目需要连接 PostgreSQL 数据库。

1. 克隆项目

   ```bash
   git clone https://github.com/zHElEARN/go-csust-planet.git
   cd go-csust-planet
   ```

2. 安装依赖

   本项目使用 Go Modules 管理后端依赖：

   ```bash
   go mod download
   ```

   使用 pnpm 管理后台管理系统依赖：

   ```bash
   cd admin
   pnpm install
   ```

3. 项目配置

   复制环境变量模板并根据实际情况修改配置信息：

   ```bash
   cp .env.template .env
   ```

   你需要确保 `.env` 文件中包含以下关键配置：

   - 数据库连接信息：`DB_HOST`、`DB_PORT`、`DB_USER`、`DB_PASSWORD` 等
   - 后台管理 Token：`ADMIN_BEARER_TOKEN`
   - Swagger 文档访问密码：`SWAGGER_PASSWORD`

   Swagger 文档会始终保持开启，访问地址为 `/swagger/index.html`，并使用 Basic Auth 保护：

   - 用户名固定为 `swagger`
   - 密码来自环境变量 `SWAGGER_PASSWORD`

4. 运行项目

   直接启动：

   ```bash
   go run main.go
   ```

   或者使用 [Air](https://github.com/air-verse/air) 进行热重载开发：

   ```bash
   air
   ```

   同时启动后台管理系统：

   ```bash
   cd admin
   pnpm dev
   ```

## 部署

配套云岭星球应用时，需要同时维护 Debug 和 Release 的后端，参见示例 [docker-compose.yml](docker-compose.yml) 和 [scripts/deploy-remote.sh](scripts/deploy-remote.sh) 文件。

## 相关项目

| 仓库 | 说明 |
| --- | --- |
| [CSUSTPlanet](https://github.com/zHElEARN/CSUSTPlanet) | 云岭星球 iOS、iPadOS 与 macOS 客户端 |
| [CSUSTPlanet-Android](https://github.com/zHElEARN/CSUSTPlanet-Android) | 云岭星球 Android 客户端 |
| [CSUSTKit](https://github.com/zHElEARN/CSUSTKit) | 长沙理工大学校园服务 Swift 库 |
| [csustkit-rs](https://github.com/zHElEARN/csustkit-rs) | 长沙理工大学校园服务 Rust 库 |
| [go-csust-planet](https://github.com/zHElEARN/go-csust-planet) | 云岭星球配套后端服务与管理后台 |
| [csust-planet-share](https://github.com/zHElEARN/csust-planet-share) | 云岭星球官网与多端下载分享页 |

## 贡献

欢迎为 go-csust-planet 做出贡献，你可以 Fork 本仓库，完成修改后提交 Pull Request。

如果你在使用过程中遇到问题或有改进建议，也欢迎提交 Issue。

## 许可证

本项目采用 [MIT License](LICENSE) 开源。

---

_免责声明: 本项目仅供学习与技术研究使用，请勿用于任何非法用途。在使用过程中请遵守学校相关网络安全规定。_
