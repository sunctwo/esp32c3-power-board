# ESP32-C3 六口供电底板 — 测试方法文档（TEST-METHODS）

> 配套文档：[TEST-DATA.md](TEST-DATA.md)（实测数据，持续追加）· [design-check.md](design-check.md)（单次校验摘要）· [README.md](README.md)（设计说明）
> 文档版本：**v1.0** ｜ 最后更新：2026-12-18 ｜ 适用对象：`/workspace/esp32c3-power-board/` 工程（当前基线 **v2.1**：v2 重画 + 45° 倒角）

---

## 0. 文档约定（持续更新规则）

两份文档分工固定，**互相不混写**：

- **TEST-METHODS.md（本文件）**：只写「测什么、怎么测、命令是什么、判定阈值是什么」。方法一变就更新本文件并 bump 版本号。
- **TEST-DATA.md**：只写「每次实测出来的数值和结论」。按时间**只追加、不删除、不改旧记录**（最新记录放在最上面）。

每次改动设计（`design.json`）或工具版本后，按以下流程执行：

1. 按 §2 的 T01 → T09 顺序复跑（不涉及的项可跳过，但必须在数据表写明 `skip + 原因`）；
2. 在 TEST-DATA.md 追加一条新记录（模板见 TEST-DATA.md §4），写明日期、版本、变更点、每项实测值、判定、遗留问题；
3. 若测试方法/命令/阈值发生变化：更新本文件 §3，并在 §7 变更记录登记；
4. 原始产物留在工程目录，不做手工修改：`build-report.json`、`pcb-skill-gates.txt`、`design.json`、`pcb.png`、`schematic.png`；打样前补客户端 DRC/ERC 截图（T10）。
5. **判定不通过时**：回改 `design.json` 并重跑全流程，不允许手改 `.eprj3/.epcb2` 绕过检查。

---

## 1. 被测对象与环境

| 项 | 值 |
|---|---|
| 工程目录 | `/workspace/esp32c3-power-board/esp32c3_power_hub/`（`esp32c3_power_hub.eprj3`） |
| 源设计 | `/workspace/esp32c3-power-board/design.json`（唯一数据源，改设计只改它） |
| 板子规格 | 3900 × 3900 mil（99.06 × 99.06 mm）双层板，31 个器件，192 个焊盘，22 个过孔，未铺铜 |
| 设计规则 `pcb.rules` | `clearance: 6`、`trackWidth: 6`、`edgeClearance: 12`（mil）；`minAngle/minDrill/minRing` 取工具默认 45 / 12 / 4 |
| 嘉立创 EDA 专业版 | V4.1.128（Linux x64，二进制在客户端解压目录 `$LCEDA_DIR/lceda-pro/lceda-pro`，headless 渲染用 Xvfb）+ 配合自写 JS 截图脚本（`shot-hub-pcb*.js` / `shot-hub-sch*.js`，经 `invoke` 执行） |
| easyeda-eprj3-skill | `/workspace/jlc-eda-skills/easyeda-eprj3-skill`（离线生成 + ERC/DRC/网表/lint） |
| pcb-skill | `/workspace/jlc-eda-skills/pcb-skill`（布局/通道/本体间距门禁） |
| 运行环境 | Linux（sandbox），Node 22.13，Python 3.11，Xvfb + xdotool + scrot |

---

## 2. 测试项总览

| 编号 | 测试项 | 工具 / 脚本 | 判定门槛（放行条件） |
|---|---|---|---|
| T01 | 设计 JSON 字段校验与构建 | `build.js`（内含 validate / issues） | `validate.errors=[]`、`issues=[]`，构建 exit 0 |
| T02 | 原理图 ERC | `build.js` → `erc` | `erc.errors=[]`（warnings 需逐条评审） |
| T03 | 原理图 ↔ PCB 网表一致性 + 意图审计 | `build.js` → `netcheck` / `audit` | `netcheck.match=true`、`unconnected=0`、`audit.ok=true`、`diff.net=[]` |
| T04 | 原理图布局 lint | `build.js` → `lint` | `errors=0`；每条 warn 必须人工评审并在数据文档说明 |
| T05 | PCB DRC（间距/线宽/板边/通断/锐角 D012） | `build.js` → `drc`，或独立 `drc.js` | **0 error**；warnings 仅接受已登记的合理项（当前仅 D006 未铺铜） |
| T06 | 拐角角度与 45° 倒角统计 | 见 §3.6 的自包含 Python 片段 | **90° L 型拐角 0 处**；所有两段衔接拐角 ≥ 45°（理想为 135° 倒角衔接 / 180° 直通） |
| T07 | 可制造性布局门禁（courtyard / 本体 / 通道） | pcb-skill `courtyard_check.py`、`body_clearance.py`、`channels.py` | courtyard 重叠 0 且最紧间距 > 0；本体重叠 0；通道 via-capable 横纵均 100%，无逃生通道器件数 0，孔到孔违规 0 |
| T08 | 独立几何复核（高阈值探针） | `drc.js` 放大 clearance 到 50 mil | 实测最小异网间距 ≥ 6 mil；逐项记录「走线-焊盘」「走线-过孔」「焊盘-过孔」「走线-走线」最小值；异网走线穿通孔 0 例（随 T05 DRC 0 error 自动成立） |
| T09 | 官方客户端打开 + 渲染截图 | `lceda-pro` CLI + Xvfb + scrot + 人工目检 | 工程可打开、PCB 页不崩溃、`zoomToAllPrimitives` 成功、截图人工复核通过（无错位/悬空/明显重叠） |
| T10 | 客户端自带 DRC / ERC（打样前必做） | 客户端 GUI 手工执行 | 0 error；打样前在数据文档补一行客户端结果与截图文件名 |

---

## 3. 各测试项详细方法

> 统一工作目录：`/workspace/esp32c3-power-board`。所有命令均在沙箱内实际执行过（v2.1 基线）。

### 3.1 T01–T05：一键构建 + 全套离线校验

```bash
cd /workspace/esp32c3-power-board
node ../jlc-eda-skills/easyeda-eprj3-skill/scripts/build.js \
  --design design.json --dir esp32c3_power_hub --force \
  --report build-report.json --quiet
```

- 重新生成 `esp32c3_power_hub/`（`.eprj3` 工程目录）并写出 `build-report.json`。
- 从 `build-report.json` 提取字段记录：`validate`、`erc`、`netcheck`、`audit`、`lint`、`drc`（含 `errors / warnings / score / counts`）。
- 也支持单独复跑 DRC（不重建工程）：

```bash
node ../jlc-eda-skills/easyeda-eprj3-skill/scripts/drc.js \
  --dir esp32c3_power_hub --design design.json
```

- **判定细节**：
  - DRC 必须带上 `--design design.json`，否则用工具默认规则（clearance 10 / min-track 8）会与设计声明（6/6/12）不一致，产生假报。
  - D006（无铺铜）是本板**已知并接受**的 warning，原因：离线技能不生成铺铜，且无法在本地验证平面连接；本板用底层 80 mil GND 干线 + 24 mil 分支替代。每次记录都要带上这条 warning。
  - D012（锐角 < 45°）由 DRC 内置检查；T06 再用独立统计做交叉验证。

### 3.2 T06：拐角角度与 45° 倒角统计

对 `design.json` 的 `pcb.tracks` 展开成线段，按 `(net, layer, 端点)` 聚合；恰好被两条不共线线段共享的端点算一个拐角；拐角角度 = 两条线段从端点出发方向向量的夹角 `acos(dot)`（直通 = 180°，45° 倒角衔接 = 135°，直角 = 90°）。

```bash
python3 - <<'EOF'
import json, math
from collections import defaultdict
d = json.load(open('/workspace/esp32c3-power-board/design.json'))
segs, ends = [], defaultdict(list)
for t in d['pcb']['tracks']:
    for a, b in zip(t['points'], t['points'][1:]):
        i = len(segs); segs.append((t['net'], t['layer'], tuple(a), tuple(b)))
        ends[(t['net'], t['layer'], tuple(a))].append((i, 0))
        ends[(t['net'], t['layer'], tuple(b))].append((i, 1))
from collections import Counter
angs = []
for k, lst in ends.items():
    if len(lst) != 2: continue
    (i1, e1), (i2, e2) = lst
    o1 = segs[i1][3] if e1 == 0 else segs[i1][2]
    o2 = segs[i2][3] if e2 == 0 else segs[i2][2]
    p = k[2]
    v1 = (o1[0]-p[0], o1[1]-p[1]); v2 = (o2[0]-p[0], o2[1]-p[1])
    l1, l2 = math.hypot(*v1), math.hypot(*v2)
    if l1 < 1e-9 or l2 < 1e-9: continue
    dot = (v1[0]*v2[0] + v1[1]*v2[1]) / (l1*l2)
    angs.append(round(math.degrees(math.acos(max(-1, min(1, dot)))), 1))
print('bends:', len(angs), Counter(angs))
print('90-deg L corners:', sum(1 for a in angs if abs(a-90) < 0.1))
EOF
```

- 判定：`90-deg L corners: 0`；`Counter` 中只允许出现 180.0（直通）与 ≥ 135.0 的倒角衔接（若出现 45–90° 之间的值说明有未倒角/锐角，需回改）。
- 同时记录：倒角个数（= 135° 计数 ÷ 2）、倒角尺寸（脚本参数 `CH=55 mil`，特殊规避位置单独列出）。

### 3.3 T07：pcb-skill 布局门禁

```bash
cd /workspace/jlc-eda-skills/pcb-skill
python3 scripts/placement/import_easyeda.py /tmp/board.json \
  /workspace/esp32c3-power-board/esp32c3_power_hub/pcb/PCB1.epcb2
python3 scripts/placement/courtyard_check.py /tmp/board.json
python3 scripts/placement/body_clearance.py /tmp/board.json --near 3.0
python3 scripts/placement/channels.py /tmp/board.json --track-width 0.10
```

把四段输出按 `### courtyard_check / ### body_clearance / ### channels` 合并保存到
`/workspace/esp32c3-power-board/pcb-skill-gates.txt`（头两行 `###` 为节标题）。

记录指标：
- `courtyard_check`：component pairs、OVERLAPS、最紧 pairs、最紧 pad 到板边、最紧 drill 到板边、hole-to-hole violations；
- `body_clearance`：pairs measured、最紧 pairs、VIOLATIONS（重叠数必须 0）；
- `channels`：horizontal/vertical via-capable 百分比、dead ends、`parts with NO via-capable side`（必须 0）。

> 布局门禁只跟布局有关；只改走线（如 v2 → v2.1 倒角）不会变，但仍需在数据表注明「布局未变，沿用 v2 实测值」；**一动布局就必须重跑**。

### 3.4 T08：独立几何复核（高阈值 DRC 探针）

不传 `--design`，把 clearance 阈值人为放大到 50 mil，让 DRC 把所有间距不足 50 mil 的异网对象都报出来，从消息里取「`is N mil from`」的最小值：

```bash
cd /workspace/jlc-eda-skills/easyeda-eprj3-skill
node scripts/drc.js --dir /workspace/esp32c3-power-board/esp32c3_power_hub \
  --clearance 50 --min-track 6 2>&1 | grep -oE "is [0-9.]+ mil from" | sort -t' ' -k2 -n | head -10
```

- 判定：最小实测值 ≥ 6 mil（设计规则）；并把最小值对象写进数据文档（例如 v2.1 最小是 J1 GND 焊盘 ↔ VBUS 过孔 7.9 mil，为 USB-C 封装内部固有；走线相关最小 8.8 mil CC2 ↔ J1 VBUS 焊盘；走线 ↔ 过孔 9.5 mil）。
- 异网走线穿非本网通孔：DRC 把通孔/过孔作为铜特征参与间距检查，若穿过会以 0 或负间距报错，因此 T05 为 0 error 时该项自动为 0 例；如需单独证伪可在探针输出里搜索 `track .* from .*via` 中距离 < 线宽/2 的项。

### 3.5 T09：官方客户端打开 + 渲染截图

运行前提（Linux 无 GPU 环境，缺一件都会崩）：
- `~/LCEDA-Pro/config.json` 中 `"gpu": "disabled"`；
- 启动环境变量 `ELECTRON_DISABLE_SANDBOX=1`、`LIBGL_ALWAYS_SOFTWARE=1`，参数 `--use-gl=angle --disable-dev-shm-usage --no-sandbox`；
- Xvfb 虚拟屏 `:99`，分辨率 `1920x1080x24`。

```bash
# 1) 虚拟屏 + 客户端（各自后台运行）
Xvfb :99 -screen 0 1920x1080x24 -nolisten tcp &
cd "$LCEDA_DIR/lceda-pro"   # 嘉立创 EDA 专业版 Linux x64 客户端解压目录
export DISPLAY=:99 ELECTRON_DISABLE_SANDBOX=1 LIBGL_ALWAYS_SOFTWARE=1
./lceda-pro --use-gl=angle --disable-dev-shm-usage --no-sandbox &

# 2) 等网关就绪后打开工程
./lceda-pro doctor            # 期望 connected:true, versionMatch:true
./lceda-pro open --path /workspace/esp32c3-power-board/esp32c3_power_hub/esp32c3_power_hub.eprj3
# 3) 打开 PCB 文档、缩放全板（脚本 ../shot-hub-pcb.js，打开 schematic 用 shot-hub-sch*.js）
./lceda-pro invoke --session <sessionId> --code-file ../shot-hub-pcb2.js --timeout 60000

# 4) 窗口 1880x1000 @ (20,20)，鼠标移开避免悬停高亮，截图并裁剪
DISPLAY=:99 xdotool windowsize <wid> 1880 1000; DISPLAY=:99 xdotool windowmove <wid> 20 20
DISPLAY=:99 xdotool mousemove 1750 990; sleep 1
DISPLAY=:99 scrot -o /tmp/pcb_full.png
python3 -c "from PIL import Image; Image.open('/tmp/pcb_full.png').crop((213,90,213+1591,90+960)).save('/workspace/esp32c3-power-board/pcb.png')"
# 原理图裁剪框是 (213,139,1591,960)，输出 schematic.png

# 5) 收尾
./lceda-pro session close --session <sessionId> --destroy
./lceda-pro stop
```

- 判定：`open` 返回 `ok:true`、`invoke` 返回 `ok:true`；`pcb.png` 中可见顶层（红）/底层（蓝）走线、丝印、绿色焊盘且无错位；拐角全部 45° 斜角（与 T06 数据互相印证）；人工目检无悬空/重叠。
- 注意：窗口有多个（欢迎页 + 工程页）时务必让工程窗口（标题含工程路径）置顶再截，否则会截到欢迎页；`open` 后立刻 `invoke` 偶发 `Cannot read properties of undefined` 是文档尚未加载完，重试一次即可。

### 3.6 T10：客户端自带 DRC / ERC（待执行，打样前必做）

在客户端 GUI 里对 `esp32c3_power_hub.eprj3` 执行 设计 → DRC / 原理图 ERC，截图存 `client-drc.png`、`client-erc.png`，在 TEST-DATA.md 记录 error/warn 数与截图文件名。该项为打样放行的最后一道闸，离线侧的 DRC 不能替代。

---

## 4. 放行门槛汇总

| 阶段 | 必须通过 |
|---|---|
| 每次改设计后（离线） | T01–T09 全过；唯一接受的 warning：D006（未铺铜，已写明理由） |
| 打样下单前 | 离线全过 + T10 客户端 DRC/ERC 0 error + 复核 F1 2A PTC 对 6 板满载的裕量（建议换 3A） |

---

## 5. 已知局限（写实，不隐瞒）

1. **未铺铜**：GND 用底层 80 mil 走线干线 + 24 mil 分支替代，D006 为已知 warning。若后续在客户端铺铜，需在客户端重新验证连通与间距并补 T10。
2. **未做热/压降仿真**：F1 2A PTC 在 6 块开发板同时满载时裕量偏小，仅在设计说明中建议换 3A，无仿真数据。
3. **3D/结构干涉未查**：pcb-skill 的 `mesh3d.py` 需要真实 3D 导出，目前只做了 2D courtyard/本体间距。
4. **J1 为简化 USB-C 6 焊盘封装**：仅电源/CC 焊盘；如需数据线/外壳固定需换完整封装重布局。
5. **T07 通道假设**：`channels.py` 按 `--track-width 0.10`（mm）估算通道车道数，不代表实际每通道走线条数。
6. **T08 是探针法**：靠放大阈值取 DRC 报出的距离，不是独立几何引擎；最小点的判定依赖 DRC 消息格式（`is N mil from`）。
7. 布局门禁（T07）在 v2 时执行；v2.1 只动走线所以沿用，动布局必须重跑并在数据文档记录。

---

## 6. 变更记录

| 版本 | 日期 | 变更 |
|---|---|---|
| v1.0 | 2026-12-18 | 首次建立：T01–T10 定义、命令、阈值；固化持续更新规则；登记 v2.1 基线 |
