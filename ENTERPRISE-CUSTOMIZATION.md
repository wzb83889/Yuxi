# 企业定制与部署改动说明

本文件记录基于上游 `v0.8.0` 克隆后为本企业部署所做的全部改动，按模块拆分，便于升级上游版本时快速复用或移植。上游实现以源码为准，本文件只描述定制点。

## 0. 基线与变更范围

| 项目 | 内容 |
| --- | --- |
| 上游基线 | `v0.8.0`（提交 `0fa68b0`，`test(mcp): 对齐停用后的个人连接测试`） |
| 定制分支 | `feat/enterprise-customization` |
| 代码改动 | 16 个前端文件、1 个后端测试文件、2 个品牌静态资源 |
| 不入库配置 | `.env`、`backend/yuxi/modules/system/static/info.local.yaml`、`docker/volumes/` |

模块划分：品牌配置（后端）、品牌接线（前端）、主题色、上游引流入口收敛、协议页落款、部署与运行时。

## 1. 品牌配置（后端事实 Owner）

品牌名称、Logo、登录背景、页脚版权全部由后端 `/api/system/info` 下发，前端不硬编码业务品牌（仅保留兜底文案）。

- 加载逻辑：[system.py](backend/yuxi/api/routers/system.py#L193-L213)，优先读取 `YUXI_BRAND_FILE_PATH`，否则读取 `backend/yuxi/modules/system/static/info.local.yaml`，缺失时回退 `info.template.yaml`。
- 配置文件：`backend/yuxi/modules/system/static/info.local.yaml`，被 `.gitignore` 的 `*.local.yaml` 规则忽略，需要在新环境中手工创建：

```yaml
# 产品品牌配置
branding:
  name: "数智绿建AI+知识库"
  logo: "/logo.png"
  title: "更智能的知识库智能体平台"
  login_bg: "/login-bg.jpg"

# 页脚信息（{{YUXI_VERSION}} 由后端替换为实际版本）
footer:
  copyright: "© 中国葛洲坝集团一公司绿色建筑工程公司 2026 v{{YUXI_VERSION}}"
  user_agreement_url: "/protocols/user-agreement.template.html"
  privacy_policy_url: "/protocols/privacy-policy.template.html"
```

- 单元测试适配：[test_system_router.py](backend/test/unit/routers/test_system_router.py#L70-L80) 显式设置 `YUXI_BRAND_FILE_PATH` 指向包内模板，避免部署方的 `info.local.yaml` 影响“包内模板可读”的断言。
- 部署注意：
  - 开发模式 Compose 将 `./backend/yuxi` 以 bind mount 挂到 `/app/yuxi`，本地文件改动重启 `api` 即生效。
  - 生产镜像构建依赖构建上下文中的该文件；从 Git 全新克隆后构建前必须先创建 `info.local.yaml`，否则只会显示上游默认品牌。

## 2. 品牌接线（前端）

| 文件 | 改动 | 目的 |
| --- | --- | --- |
| [index.html](frontend/index.html) | `icon` 改为 `/logo.png`；标题改为「数智绿建AI+知识库」 | 浏览器标签与 favicon |
| [AppLayout.vue](frontend/src/app/layouts/AppLayout.vue#L148) | `productName` 兜底值改为企业名 | 侧栏品牌文案 |
| [SessionNavigation.vue](frontend/src/modules/session/ui/SessionNavigation.vue#L45) | `productName` 兜底值改为企业名 | 会话导航品牌文案 |
| [LoginView.vue](frontend/src/pages/LoginView.vue#L643-L650) | `brandName` 兜底值改为企业名；页脚版权优先取 `infoStore.footer.copyright` | 登录页品牌与版权 |
| [SessionWorkspace.vue](frontend/src/modules/session/ui/SessionWorkspace.vue#L896-L903) | 打招呼文案改为企业口号 | 首页会话引导语 |
| `frontend/public/logo.png` | 企业 Logo（favicon、侧栏、登录页、首页共用） | 静态资源 |
| `frontend/public/login-bg.jpg` | 登录页背景图（由 `branding.login_bg` 引用） | 静态资源 |

品牌数据的读取链路：`infoStore`（[info.js](frontend/src/modules/settings/model/info.js#L24)）→ `/api/system/info` → 后端 yaml。升级上游后若兜底文案被重置，只需改上述 4 处兜底值，业务品牌仍以 yaml 为准。

## 3. 主题色

主题完全由 CSS 变量驱动，不新增依赖。

- 浅色：[base.css](frontend/src/assets/css/base.css#L11-L31) 的 `--main-*` 色阶改为企业蓝，`--main-700` 为基准色 `#0065c0`。
- 深色：[base.dark.css](frontend/src/assets/css/base.dark.css#L6-L26) 的 `--main-*` 反向色阶同步改为企业蓝。
- 品牌辅助变量：`--main-color`、`--main-bright` 与色阶保持一致。

复用方式：更换主色时只改这两个文件的 `--main-*` 色阶。生成规则为以目标主色作为 700 档，向深色方向推 800/900/1000，向浅色方向推 600/500/…/50，保持原有明度步进，避免逐组件改色。

## 4. 上游引流入口收敛

移除所有指向上游文档、GitHub、Star 倡导的入口，避免企业用户被引导到外部站点。

| 文件 | 移除内容 |
| --- | --- |
| [SettingsModal.vue](frontend/src/modules/settings/ui/SettingsModal.vue) | 「给 Yuxi 点个 Star」卡片及 `yuxi-settings-star-card-dismissed` 本地存储逻辑 |
| [UserInfoComponent.vue](frontend/src/modules/settings/ui/UserInfoComponent.vue) | 菜单中的「文档中心」「给个 Star / 提个 Issue」 |
| [FileUploadModal.vue](frontend/src/modules/knowledge/ui/FileUploadModal.vue) | 「文档处理说明」外链按钮 |
| [BenchmarkGenerateModal.vue](frontend/src/modules/knowledge/ui/BenchmarkGenerateModal.vue) | 页脚「使用说明」外链 |
| [BenchmarkUploadModal.vue](frontend/src/modules/knowledge/ui/BenchmarkUploadModal.vue) | 页脚「使用说明」外链 |
| [HomeView.vue](frontend/src/pages/HomeView.vue) | 顶部「使用文档」、GitHub 图标、错误页「常见问题」按钮 |
| [LoginView.vue](frontend/src/pages/LoginView.vue) | 页脚「联系我们 / 使用帮助」链接 |

连带调整：外链删除后页脚容器由 `space-between` 改为 `flex-end`，按钮保持右侧对齐；浏览器回归脚本同步改为断言这些入口不存在：

- [homeEntry.js](frontend/test/browser/homeEntry.js#L241)：断言 `.header-docs`/`.github-link` 数量为 0。
- [themeModes.js](frontend/test/browser/themeModes.js#L21)：菜单截图定位改为取第一个菜单项，不再依赖「文档中心」文案。

## 5. 协议页落款

- [user-agreement.template.html](frontend/public/protocols/user-agreement.template.html)
- [privacy-policy.template.html](frontend/public/protocols/privacy-policy.template.html)

两处改动一致：

1. 落款占位符 `{{ORG_NAME}}`、`{{PRODUCT_NAME}}`、`{{EFFECTIVE_DATE}}` 直接替换为「中国葛洲坝集团一公司绿色建筑工程公司」「数智绿建AI+知识库」「2026-11-28」。
2. 删除页尾「本文件为模板协议…需法务审核」的提示块及其 `.notice` 样式。
3. 协议页 `--brand` 由 `#2563eb` 改为 `#0065c0`，与产品主题一致。

复用方式：换组织时只改上述 3 处文案与生效日期，注意由法务审核后再上线。

## 6. 部署与运行时（不入库）

以下内容因含环境差异或密钥，只在本机维护，不提交：

| 内容 | 说明 |
| --- | --- |
| `.env` | 权限 600；键为 `SILICONFLOW_API_KEY`、`JWT_SECRET_KEY`、`API_KEY_DERIVATION_SECRET`、`YUXI_INSTANCE_ID`、`SANDBOX_BACKEND=container`、`SANDBOX_RUNNER_TOKEN` |
| `backend/yuxi/modules/system/static/info.local.yaml` | 见第 1 节，Git 忽略，需随环境复制 |
| `docker/volumes/` | PostgreSQL、Redis、MinIO、Milvus、Neo4j、etcd 数据 |
| 网页搜索凭据 | 不写入 `.env`，登录后在「设置 → 网络搜索」填写 |

常用命令（仓库根目录执行）：

```bash
docker compose --profile container up -d
docker compose --profile container ps
docker compose --profile container logs -f api
docker compose --profile container down
```

## 7. 升级复用清单

1. 取上游新版本后，先按第 1 节创建 `info.local.yaml`，确认 `/api/system/info` 返回企业品牌。
2. 按第 2 节改 4 处前端兜底品牌文案，替换 `logo.png`、`login-bg.jpg`。
3. 按第 3 节改两个 CSS 文件的 `--main-*` 色阶。
4. 按第 4 节清理上游引流入口，并同步相关浏览器测试断言。
5. 按第 5 节替换协议落款。
6. 验证：后端 `test/unit/routers/test_system_router.py`、前端 `pnpm run lint:check`、`pnpm run test:unit`，并在真实页面确认登录页、首页、侧栏、设置弹窗的品牌与主题。
