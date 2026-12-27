# Short Links · Cloudflare Pages URL 缩短器

[English](README.en.md)

采用 Fluent Design 2 风格的 URL 短链工具，前端为静态页面，Cloudflare Pages Functions 提供短链创建与跳转，Cloudflare D1 数据库保存短链记录。

原项目演示站：[shortlinks.dpdns.org](https://shortlinks.dpdns.org/)（本次未访问或验证服务器可用性）。

## 功能

- 输入目标网址，生成随机或自定义 slug 短链。
- 通过短链路径跳转至对应目标网址。
- D1 保存链接记录和部分访问日志。
- 仓库含管理路径的中间件；当前实现未经安全测试。

## 项目结构

| 文件 | 说明 |
| --- | --- |
| [index.html](index.html) | 静态短链创建页面 |
| [functions/create.js](functions/create.js) | 短链创建接口 |
| [functions/](functions/) | 动态跳转与管理路径 |
| [short.sql](short.sql) | D1 表结构及重建脚本 |
| [package.json](package.json) | Wrangler 本地开发配置 |

## 安全的本地开发与部署准备

项目使用 Wrangler（package.json 中声明 3.5.1 范围）。请先审查当前代码的兼容性与安全性。

1. 在自己的测试项目安装依赖 `npm install`。
2. 创建独立且空的 D1 测试数据库，绑定变量名 `DB`。表包括 links 与 logs。
3. **重要：** [short.sql](short.sql) 包含删除已有表的语句，`npm run d1` 同样会运行该脚本。不要在现有数据库上执行；仅在新的独立空数据库初始化，先备份并确认操作对象。已有数据无需重新初始化。
4. [package.json](package.json) 提供 `npm run dev` 作为 Wrangler Pages 开发入口；请核对本地模拟数据库与 `DB` 绑定是否匹配。
5. 部署到自己的 Cloudflare Pages 时，导入 Git 仓库，按 [Cloudflare 控制台](https://dash.cloudflare.com/) 的 Pages 设置准备根目录静态站点和 Functions，并绑定相应 D1 数据库。确认新部署可以连到正确的数据库后再切换流量，不要改变已有数据库绑定。

## API 概览

`POST /create` 接收 JSON 格式的 `url` 和可选 `slug`。例如，响应结构为：

```json
{
  "slug": "<slug>",
  "link": "https://example.com/<slug>"
}
```

`GET /<slug>` 用于查询并跳转。示例仅说明接口格式；不要向并非自己运营的实例发送测试写入请求。

## 在专用本地实例验证一条短链

```bash
git clone https://github.com/ksda9001/urls.git
cd urls
npm install
```

核对 [package.json](package.json) 的 Wrangler 绑定脚本与函数使用的 `DB` 变量。只为新的隔离测试数据库建立表，确认目标无既有数据后才考虑使用历史初始化文件；不要对已部署的 D1 执行 `npm run d1`。

本地模拟可尝试 `npm run dev`。打开 Wrangler 日志显示的本地 URL，在自有测试实例提交 `https://example.com/`。应显示可点击的短链；打开它可检查是否跳转到 example.com。若报缺少 DB 绑定，先核对模拟存储与绑定名，不要连接生产 D1 作为临时绕过。

此项目尚未完成公开部署安全评估。请勿使用自己的账号登录链接、密码重置链接或他人隐私内容作为测试数据。

## 隐私与状态

现有代码记录部分网络访问元数据（包括 IP、用户代理与来源页面等）。运营实例时应评估告知、保留周期与数据访问授权，避免将敏感 URL 提交给公共短链服务。输入校验、管理认证、滥用防护和数据库操作尚需安全审查，不应视为可直接面向公网的生产服务。未在本次文档整理中部署、重建数据库或进行线上 API 写入测试。

## 许可

[MIT](LICENSE)，原包作者标记为 Cicero，许可证保留 Norns Interactive 版权声明。

