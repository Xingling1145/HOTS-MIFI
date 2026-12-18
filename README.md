# 热点管家 · HOTSPOT OS

Windows 移动热点（WinRT Tethering + 原生 ICS）的图形化管理后台，高仿路由器界面。
作者：铃

## 目录

```
hotspot-manager/
├─ launcher.py       启动器：探活 / 自提权 / 单实例 / 起后端 / 托盘（exe 的入口）
├─ app.py            FastAPI 服务 + 巡检线程（4 秒 tick）+ 全部接口
├─ win_hotspot.py    Windows 操作层（PowerShell 串行执行、热点开关、设备踢出、DNS、上游切换）
├─ build.ps1         一键打包成 dist\热点管家.exe
├─ gen_icon.py       生成 assets\icon.ico（托盘与 exe 图标）
├─ static/
│  ├─ index.html     后台页面骨架（8 个板块 + 启动遮罩 + 顶部进度条）
│  ├─ style.css      四套主题变量 + 路由器后台风格组件
│  ├─ app.js         全部前端逻辑
│  └─ portal.html    访客认证页（手机连上 WiFi 后打开）
├─ assets/icon.ico   图标
├─ 启动.bat          源码方式启动（UAC 自提权，首次装依赖走阿里云源）
├─ config.json       运行时配置（首次运行自动生成）
├─ dist/热点管家.exe  打包产物
└─ README.md
```

## 启动

**方式一：单文件 exe（推荐）**

双击 `dist\热点管家.exe` → UAC 确认 → 托盘出现图标 → 浏览器自动打开 <http://127.0.0.1:8000>。

- 全程无控制台黑窗。
- 已经开着的时候再双击 exe：**不会重复起后端**，1 秒内直接开浏览器并退出。
- 托盘图标右键：打开热点管家 / 重启热点 / 退出。退出会关掉后端并释放 8000 端口。
- `config.json` 就在 exe 旁边，换机器时把它一起带走即可保留设置。

重新打包（改完代码后）：

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

**方式二：直接跑源码**

双击 `启动.bat`，UAC 确认后浏览器打开 <http://127.0.0.1:8000>。
**必须管理员权限**，否则 netsh / 共享网络配置会报权限错误。

手动启动：

```powershell
cd hotspot-manager
C:\Users\Administrator\AppData\Local\Programs\Python\Python311\python.exe app.py
```

停止：结束占用 8000 端口的 python 进程即可。

## 八个板块

| 板块 | 作用 |
| --- | --- |
| 主页 | 在线设备数 / 实时上下行 / 系统运行时长；WiFi 信息卡（SSID、密码、加密、频段、信道、网关、上游、无线驱动）＋ 迷你电源开关；系统状态（CPU、内存、OS、运行时长、进程数、三项服务、累计流量）；热点网卡表（承载 / 上游 / 设为上游） |
| 用户管理 | 在线设备列表，搜索、踢出（静态 ARP 投毒）、拉黑 |
| 用户认证 | 左栏 2 秒实时日志；认证方式（访问密码 PIN / 点击即放行）、PIN、会话有效期、欢迎语、断开自动登出、认证页地址预览与复制；待认证设备、认证记录 |
| 名单管理 | 黑名单 / 白名单，支持手工添加 MAC |
| DNS 设置 | 当前生效 DNS 大字展示 + 上游网卡；6 个预设（阿里/腾讯/114/Cloudflare/Google/自动）；自定义首选 / 备用，立即生效 |
| 系统日志 | 全量事件，按接入/放行/阻断/警告/错误筛选，3 秒自动刷新，可清空 |
| 关于 | 版本、作者、检查更新（摆设） |
| 主题设置 | 极光蓝 / 暗夜紫 / 墨林绿 / 珍珠白 ＋ 紧凑密度，存 localStorage |

关闭热点后，主页 WiFi 卡底部按钮会变成「开启热点」，配置文件按钮退回次要位置。

## 关键实现

- **热点开关**：WinRT `NetworkOperatorTetheringManager`。启动前用 `_boot()` 规避 VPN 抢占（先按上游网卡名匹配 ConnectionProfile，再排除 VPN 名前缀，最后才退回系统默认 profile）。
- **改配置立即生效**：`apply_config()` 在热点运行中会 stop → configure → start，前端提示"热点已用新配置重启（约 6 秒）"。
- **踢设备**：`netsh interface ipv4 add neighbors <ifIndex> <ip> 00-00-00-00-00-00` 做静态 ARP 投毒，恢复时删除邻居项。比防火墙可靠，因为 ICS 转发在防火墙之前。
- **认证隔离**：未认证设备被踢出 + 加入黑名单，浏览器访问任意 HTTP 会被引到 `/portal` 认证页；通过后解除。
- **性能**：PowerShell 冷启动各 cmdlet 模块加载极慢，所以把网卡/服务/系统/流量合并成一个 `probe()` 探针进程（一次性输出 JSON，12 秒 TTL）。`/api/overview` 默认只读巡检线程维护的内存快照，加 `?force=1` 才现场查。
- **首屏**：`sys_quick()` 用 ctypes 读内存/开机时长、winreg 读系统版本，不走 PowerShell，1 秒内出内容；网卡表与热点状态约 3 秒到位。
- **前端不闪**：`setHTML()` 比对缓存，内容没变不重写 DOM；所有定时轮询走 `silentRefresh()`，不点亮顶部进度条。

## 主要接口

```
GET  /api/overview?force=0     热点状态 + 系统 + 服务 + 网卡 + DNS + 流量
GET  /api/status?force=0       仅热点状态
GET  /api/adapters             网卡列表（含角色判定）
GET  /api/devices              在线设备
POST /api/hotspot/start|stop
POST /api/hotspot/config       {ssid, password}  → 运行中会自动重启
POST /api/devices/{ip}/kick|restore|block|unblock
GET  /api/settings  /  POST /api/settings
GET  /api/wifi                 物理无线网卡详情与能力
GET  /api/authlog              认证记录
POST /api/lists/{kind}/add|remove     kind = blocked | allowed
GET  /api/events?limit=50  /  POST /api/events/clear
GET  /api/auth  /  POST /api/auth     访客认证
GET  /api/dns   /  POST /api/dns      自定义 DNS
POST /api/upstream                   切换上游网卡（会重启热点）
GET  /portal                         访客认证页
```

## 已知限制

- 只支持 Windows 10/11，且必须是管理员。
- 切换上游网卡走 HNetShare COM，失败会回滚，但个别网卡组合仍可能重启热点失败。
- 开了 VPN 时，热点必须绑到真实的上游网卡（以太网 / Wi-Fi / 蜂窝），不能绑 VPN 适配器。
- 自定义 DNS 只作用于上游网卡；VPN 自己的 DNS 优先级更高。
