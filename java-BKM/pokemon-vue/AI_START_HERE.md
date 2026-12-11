# AI_START_HERE.md —— 宝可梦项目快速启动提醒（AI 必读）

> 本文件是给 AI 看的"备忘单"。每次电脑重置后，AI 读这一份即可完成全部启动，不要重复探索环境。

## ✅ 2026-12-11 实测已成功启动（在线模式，前后端联通）

项目已迁移到 `D:\workSpace\new-java\java-BKM`，本机 IP 仍是 `192.168.68.38`。完整启动流程（本次已验证，约 2 分钟）：

```bash
# 1) 前端依赖（node_modules 被删时才需要，约 1 分钟）
cd "D:/workSpace/new-java/java-BKM/pokemon-vue" && npm install --no-audit --no-fund

# 2) 前端（后台常驻）
cd "D:/workSpace/new-java/java-BKM/pokemon-vue" && npm run dev > _vite.log 2>&1
#   成功标志：日志出现 "Network: http://192.168.68.38:5173/"

# 3) 建库 + 导入数据（MySQL 8.0 已在 3306 监听时）
cd "D:/workSpace/new-java/java-BKM/springBootTest"
mysql -uroot -p123456 --default-character-set=utf8mb4 < sql/pokemon_game.sql
mysql -uroot -p123456 --default-character-set=utf8mb4 pokemon_game < sql/t_pokemon_data.sql
#   验证：t_pokemon 应有 1025 行

# 4) 编译后端（jar 被删时才需要，约 15 秒）
cd "D:/workSpace/new-java/java-BKM/springBootTest"
"C:/Users/Administrator/.m2/wrapper/dists/apache-maven-3.9.16-bin/5grr65jo27hi51sujmtcldfovl/apache-maven-3.9.16/bin/mvn.cmd" clean package -DskipTests -q

# 5) 后端（后台常驻，显式端口防环境变量劫持）
cd "D:/workSpace/new-java/java-BKM/springBootTest"
SERVER_PORT= java -jar target/springBootTest-0.0.1-SNAPSHOT.jar --server.port=8081 > log/_run.log 2>&1
#   成功标志：日志出现 "Started SpringBootTestApplication"、"Tomcat started on port 8081"

# 6) 验证联通
curl -s --noproxy '*' "http://192.168.68.38:5173/api/pokemon/list" | grep -o '"id"' | wc -l   # 应输出 1025
```

访问：`http://192.168.68.38:5173`（localhost 不可用，因绑定了局域网 IP）。管理员 `admin/123456`。

### ⚠️ 曾丢失并已重建的两个源文件（2026-12-11）

项目迁移到 D 盘时，以下两个文件整个丢失，导致 Vite 报 `Failed to resolve import`、页面出现红色错误覆盖层。已依据调用契约重建，**勿删除**：

- `src/data/megaData.js`：导出 `MEGA_DEX`(20只) / `MEGA_STONES` / `canMega` / `TYPE_FX`(18属性) / `MOVE_FX`(26招式) / `fxForMove`
- `src/components/BattleArena3D.vue`：对战 3D 舞台组件（纯 CSS 透视，无 three.js 依赖），props = mine/foe/hitMine/hitFoe/fxMine/fxFoe/megaEvolving

**排查前端"假就绪"**：HTTP 200 不代表页面可用。`npm run dev` 后必须看 `_vite.log` 有无 `Failed to resolve import` / `Internal server error`；最可靠的是跑一次 `npm run build`（全量编译，任何模块缺失/语法错误都会暴露）。本次已验证 build 通过、全站模块转换 200、日志无 error。
> 用户偏好：中文沟通、结构化输出、直接交付可运行成果、少追问。

## ⚠️ 最重要：项目已改造为「双模式通用版」

前端已支持**无后端独立运行**（2026-11-19）：
- `src/api/index.js` 会探测后端：有后端→在线模式；无后端→自动降级本地模式
- `src/data/pokemon.js` 内置 12 只宝可梦完整数据
- `src/data/localStore.js` 用 localStorage 模拟用户注册/登录/权限/宝可梦 CRUD
- 所以在**任何环境**只要 `npm install && npm run dev` 就能完整使用，不依赖后端/MySQL/Maven
- `.env.example` 可配置端口、后端地址、强制模式；详见 README.md
- 首页右上角有模式标识：绿色`● 在线` / 黄色`● 本地模式`
- 若用户只是想看网页/演示，直接启动前端即可，无需折腾后端和数据库

## 一、项目清单与固定路径（2026-12-11 更新：项目已从桌面迁移到 D 盘）

> ⚠️ 旧桌面路径 `C:\Users\Administrator\Desktop\pokemon-vue` / `...\springBootTest` 及桌面一键脚本**均已不存在**，勿再使用。

| 项 | 路径 |
|---|---|
| 项目根目录 | `D:\workSpace\new-java\java-BKM` |
| 前端 Vue3+Vite | `D:\workSpace\new-java\java-BKM\pokemon-vue` |
| 后端 SpringBoot | `D:\workSpace\new-java\java-BKM\springBootTest` |
| SQL 文件 | `...\springBootTest\sql\pokemon_game.sql`（建库建表）、`t_pokemon_data.sql`（1025 只图鉴数据）、`pokemon.sql`（旧版） |
| 一键启动脚本 | `D:\workSpace\new-java\java-BKM\pokemon-vue\一键启动.cmd`（GBK，用相对路径 `%~dp0`，可直接双击） |
| 一键停止脚本 | `D:\workSpace\new-java\java-BKM\pokemon-vue\停止项目.cmd`（GBK） |

## 二、本机环境（已探测确认，无需重复查）

- **Java**：21.0.10（在 PATH；旧备忘单写的 17.0.12 已过时，pom 目标版本仍是 17，向下兼容可正常编译运行）
- **Node**：22.22.2，**npm**：10.9.7（在 PATH）
- **Maven**：**不在 PATH**！现有版本为 3.9.16，路径为
  `C:\Users\Administrator\.m2\wrapper\dists\apache-maven-3.9.16-bin\5grr65jo27hi51sujmtcldfovl\apache-maven-3.9.16\bin\mvn.cmd`
  （旧备忘单的 3.9.9 路径已不存在；`启动-后端.cmd` 会自动递归探测 `.m2\wrapper\dists` 下的 mvn.cmd，因此无需手改脚本）
- **MySQL**：8.0，客户端 `C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe`（旧备忘单的 8.4 路径已不存在，服务在 3306 已监听）
  - 用户名 `root` 密码 `123456`
  - 库 `pokemon_game`（注意不是旧的 pokemon_db），13 张表：`t_user`、`t_pokemon`、`player`、`player_pokemon`、`player_bag`、`gym`、`badge`、`item`、`skill_base`、`region`、`chapter`、`admin`、`announcement`
  - **导入 SQL 必须加 `--default-character-set=utf8mb4`**，否则中文默认值（如 `rarity DEFAULT '普通'`）报 `ERROR 1067`；且 `t_pokemon_data.sql` 无 `USE` 语句，须显式指定库：`mysql -uroot -p123456 --default-character-set=utf8mb4 pokemon_game < sql\t_pokemon_data.sql`
- **代理坑**：bash 里有 `http_proxy`，用 curl 测本地接口必须加 `--noproxy '*'`
- **端口坑**：环境变量 `SERVER_PORT` 会覆盖 SpringBoot 配置 → 启动必须显式 `--server.port=8081`

## 三、一键启动（推荐，最简单）

直接让用户**双击** `D:\workSpace\new-java\java-BKM\pokemon-vue\一键启动.cmd`（桌面旧 bat 已删除）。
它会自动：打开【后端窗口】(停止旧服务→编译→java -jar 8081) 和【前端窗口】(依赖存在则跳过安装→npm run dev 5173)，并自动打开浏览器。

**用户反馈"卡在 cmd 页面"的真相**：服务窗口本来就会一直显示日志停在那里（java/npm 是前台常驻命令），这是正常的，不是卡住！只要窗口里出现 `Started SpringBootTestApplication`(后端) 和 `Network: http://192.168.68.38:5173/`(前端) 就是成功了，直接看浏览器即可。脚本已优化：依赖存在时跳过 npm install(不再等4分钟)、自动开浏览器、无多余 pause 嵌套。若浏览器没自动开，手动访问 http://192.168.68.38:5173（当前前后端已绑定本机 IP 192.168.68.38，绑定后不再显示 `Local:` 且 localhost 不可用）。

若需 AI 用命令行启动（注意后台进程需用工具的后台任务机制，普通 `&` 会被回收）：

```bash
# 后端（用 run_in_background 方式，显式端口）
cd "D:/workSpace/new-java/java-BKM/springBootTest"
SERVER_PORT= java -jar target/springBootTest-0.0.1-SNAPSHOT.jar --server.port=8081

# 前端
cd "D:/workSpace/new-java/java-BKM/pokemon-vue"
npm install
npm run dev
```

## 四、每次重置后 node_modules、target 被删除怎么办

- **前端**：start.bat 里每次都跑 `npm install`，会自动重建 node_modules
- **后端**：start.bat 里每次都跑 `mvn clean package -DskipTests`，会自动重建 target 和 jar
- Maven 依赖缓存在 `%USERPROFILE%\.m2\repository`，重置不清，所以二次编译很快
- 若 MySQL 数据也没了：双击 `springBootTest\初始化数据库.bat`（导入 sql\pokemon.sql）

## 五、账号与权限

- **管理员**：`admin` / `123456`，role=0 → 首页显示"后台管理系统"按钮，可登录后台
- **普通用户**：注册即得 role=1 → 看不到后台按钮，也无法登录后台（接口返回 401）
- 密码**明文**存储，不加密
- 后台登录页：`/admin-login`（只有登录，无注册）；后台数据管理：`/admin`

## 六、接口清单（后端 8081）

| 接口 | 方法 | 说明 |
|---|---|---|
| `/api/user/register` | POST | 注册，body `{username,password}`，默认 role=1 |
| `/api/user/login` | POST | 登录，返回用户信息含 role |
| `/api/admin/login` | POST | 管理员登录，仅 role=0 通过，否则 401 |
| `/api/pokemon/list` | GET | 全部宝可梦 |
| `/api/pokemon/search?keyword=&category=&level=` | GET | 分级分类搜索（category 属性含双属性匹配、level 稀有度） |
| `/api/pokemon` | POST | 新增（后台） |
| `/api/pokemon` | PUT | 修改（后台） |
| `/api/pokemon/{id}` | DELETE | 删除（后台） |

## 七、后端自测（已通过，可复现）

```bash
# 注册 → 用注册账号登录 → 成功即后端完成
curl -s --noproxy '*' -X POST http://192.168.68.38:8081/api/user/register -H "Content-Type: application/json" -d '{"username":"testuser123","password":"abc123"}'
curl -s --noproxy '*' -X POST http://192.168.68.38:8081/api/user/login -H "Content-Type: application/json" -d '{"username":"testuser123","password":"abc123"}'
```

## 八、前端页面

- `/login` 登录、`/register` 注册
- `/home` 首页（搜索栏、导航栏、图鉴卡片、分级分类筛选、后台按钮仅管理员可见、点击卡片看详情弹窗）
- `/admin-login` 后台登录、`/admin` 后台数据管理（增删改查，支持双属性）
- 前端通过 vite 代理 `/api` → `http://192.168.68.38:8081`

## 九、动漫原著还原（2026-11-19 更新）

本项目已按《精灵宝可梦》动漫原著还原：
- **官方立绘**：12 张官方图鉴大图存于 `pokemon-vue\public\pokemon\`（编号 001/003/004/006/007/009/025/026/094/133/143/150.png），来源是 `assets.pokemon.com/assets/cms2/img/pokedex/full/<编号>.png`
- **原著设定**：数据含全国图鉴编号、英文名、双属性（如喷火龙=火+飞行、妙蛙种子=草+毒）、分类、身高体重、原著风格图鉴介绍
- **官方配色**：皮卡丘黄 #FFCB05(Pantone 7408C)、精灵球红 #EE1515、图鉴蓝 #3B4CCA，属性色卡取官方设定
- **图片源可达性**：`assets.pokemon.com` 与 `cdn.jsdelivr.net/gh/PokeAPI/sprites` 可下载；`raw.githubusercontent.com` 不通
- **新增宝可梦方法**：下载 `<编号>.png` 到 public/pokemon/，数据库 image 填 `/pokemon/<编号>.png`，属性填官方属性；可在后台管理页直接增删改
- **jar 占用**：改了后端代码重新编译前需先停 8081 端口进程；start.bat 已内置"自动停止旧后端"逻辑

## 十、已知注意事项

1. 后端必须用 `--server.port=8081` 启动，否则会被 `SERVER_PORT=57814` 环境变量带偏
2. curl 测本地必须 `--noproxy '*'`，否则走代理连接被拒
3. bat 脚本是 GBK 编码，内部全用相对路径（`%~dp0`），改脚本时别存成 UTF-8 否则中文乱码
4. 数据库密码 123456 出现在：application.properties、sql 注释、初始化数据库.bat
5. 本备忘单若丢失，用 AI 重新生成即可（内容即上文）
