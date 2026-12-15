# iQOO温控管家（iqoo15-thermal）

适配：iQOO 15 / 15 Ultra / Neo12（V2505A/PD2505、V2546/PD2506、V2618A/PD2618），Android 16（内核 6.12.58），KernelSU（Magisk 亦可，WebUI 需管理器支持）
通用：其它 vivo / iQOO 机型走通用模式，只要内核开放可写 `emul_temp` 即可伪装，未识别热区归入「其他热区」；厂商级激进操作（停温控服务 / rmmod / 改 PEM / 风扇）只在已验证的 iQOO 15 / 15 Ultra / Neo12 上执行；15 Ultra / Neo12 半解限 + CPU 105 补写（保留原厂 thermal-engine / 风扇），「解除温控降频」在通用机型默认关闭

## v1.8.11 模块信息调整

- 模块名改为「iQOO温控管家」，模块介绍精简
- 只改名称与介绍，功能与 v1.8.10 完全一致

## v1.8.10 风扇机型改回半解限

- 15U / Neo12 不再停 thermal-engine、不再启动 fanctld
- 原因：风扇控制依赖 thermal-engine；停引擎后 `/dev/fanpwm` 接管不可靠，风扇会失效
- 风扇机型改为半解限：只恢复 CPU 最大频率 + 清 cooling（跳过 fan / battery）
- 默认不伪装 `ddr` / `main_batt_temp` / `tz_shell` / `tz_game_shell`
- CPU 105 通过 `hw-wall-keep` 每 5 秒补写；thermal-engine 可能回写 90000，以实测为准
- 永久方案仍是 patch thermal-engine / config 到 105 后挂载
- 非风扇机型（iQOO 15）保持完整解锁 + 一次写入 105
## v1.8.9 加入 iQOO Neo12

- Neo12（V2618A / PD2618）加入已验证列表
- 风扇识别：`/dev/fanpwm` 或 V2618 / PD2618
- 默认不伪装 `ddr`、`main_batt_temp`、`tz_shell`、`tz_game_shell`
- 开启解除温控后完整解锁：停 thermal-engine、写 `cpu-hw-trip=105000`、启动 fanctld
- fanctld 读取真实 `ddr` / `main_batt_temp`，风扇按 `fan.conf` 曲线工作
- Neo12 默认解除温控关闭，手动开启后生效
- 其它风扇机型仍保留原厂 thermal-engine / 风扇；非风扇机型不变

## v1.8.8 风扇识别通用化

- `is_fan_dev` 用 `/dev/fanpwm` 或 15U 型号识别，不再只认 15U
- 所有风扇机型默认不伪装 `ddr`、`main_batt_temp`、`tz_shell`、`tz_game_shell`
- 完整解锁 + fanctld 接管只在已验证的 iQOO 15 / 15U 上启用
- 其它风扇机型保留原厂 thermal-engine / 风扇，避免 fanctld 与原厂控制打架
- 非风扇机型不变，继续全量伪装
## v1.8.7 风扇机型完整解锁 + fanctld 接管

- 风扇机型（15U）默认不伪装 `ddr`、`main_batt_temp`、`tz_shell`、`tz_game_shell`
- 开启解除温控后完整解锁：停 thermal-engine、写 `cpu-hw-trip=105000`、启动 fanctld
- fanctld 读取真实 `ddr` / `main_batt_temp`，风扇按 `fan.conf` 曲线工作
- 不再使用 5 秒补写；非风扇机型保持原有完整解锁
- 15U 默认仍关闭解除温控，手动开启后生效
- 注意：fanctld 启动失败会导致风扇停转，需要实测
## v1.8.6 15 Ultra CPU 105 补写（保留 thermal-engine / 风扇）

- 15U 在半解限基础上增加 `hw-wall-keep`：每 5 秒补写 `cpu-hw-trip=105000`
- 不停止 thermal-engine、不 rmmod、不改 PEM、不启动 fanctld、不碰 `/dev/fanpwm`
- `tz_shell` / `tz_game_shell` 仍保持真实温度，风扇继续原厂曲线
- thermal-engine 可能在 30–60 秒内回写 90000，补写会再次拉回；最终 CPU 能否稳定 105 取决于引擎策略
- 非风扇机型仍完整解锁 + 一次写入 105
- 关闭解除温控会停止补写并恢复原值
## v1.8.5 15 Ultra 半解限 / 保留原厂风扇

- 15U 的“解除温控降频”改为半解限：不停 thermal-engine、不 rmmod、不改 PEM、不启动 fanctld、不写 `/dev/fanpwm`
- 只恢复 CPU 硬件最大频率 + 清 cooling（跳过 fan / battery），保留原厂温控和风扇
- 风扇读取 `tz_shell` / `tz_game_shell`；15U 上这两个热区不再伪装，保持真实温度，原厂曲线继续控风扇
- 普通机型不排除这两个热区，继续正常伪装壳温
- 15U 半解限不写 `cpu-hw-trip` 105；CPU 105 固件墙仍只在非风扇机型启用
- iQOO 15 完整解除温控 + CPU 105 保留
## v1.8.4 回滚 15 Ultra 风扇接管 / CPU 105 通用化

- 15 Ultra 暂不启用解除温控降频与 fanctld 接管，保留原厂 thermal-engine 风扇控制；默认 unlock=0
- 原因：fanctld 读取 `ddr` / `cpu-0-0-0` 与 `main_batt_temp`，被温度伪装成 34°C，占空比恒为 0；同时 15U 进入激进流程后原厂风扇曲线被停
- 升级后按 pid 文件清理旧 fanctld，未碰原厂风扇
- `cpu-hw-trip` 105°C 改为通用：不再要求 iQOO 15，只要设备存在 `cpu-hw-trip-*` 且开启解除温控降频就尝试写 105000；写不进去保持原值
- 风扇机型（15U）跳过该写入
- iQOO 15 的 CPU 105 修复保留

## v1.8.3 CPU 固件墙 / 风扇接管 / 15 Ultra

- 修复 `cpu-hw-trip-*` 温控墙没有抬到 105°C：
  - `keep_real.conf` 原本排除了 `cpu-hw-trip-*`，软墙逻辑不会碰它
  - 固件 dyntj 墙上限 105001，写 110000 会 `-ERANGE`
  - 现在单独写 **105000**，停 `thermal-engine` 后等 6 秒，最多重试 20 次（SCM 刚停会 `-EACCES`）
- 写入放在后台执行，避免 WebUI 同步调用卡住；开机 `verify` 会复核，被回写则重写
- `status` 新增 `hw_trip` / `hw_target`，可直接确认 CPU 固件墙
- 风扇接管改用 `fanctld` + `fan.conf`，增加 pid 校验、配置指纹、孤儿进程清理，还原时停风扇并归零
- 新增 iQOO 15 Ultra（PD2506 / V2546）识别；风扇机型跳过 `rmmod qti_cpufreq_cdev`，`cooling_device` 清零跳过 `*fan*`
- 补 `thml_key_type` 原值备份/还原
- 注意：CPU 105°C 属于「解除温控降频」，只开「提高温控墙」时不会强停 thermal-engine

## v1.8.1 关键修复（P0）

- 修复开机不会启动动态伪装：`service.sh` 调用的 `dynd-start` 未注册，现补上该命令
- 修复「全部还原 / 关闭伪装」后动态守护仍在运行：现在无区间或温度分类、连接器全部关闭时会自动退出，不再每 5 秒写 0 覆盖其它模块
- 修复只开「连接器/主板」或「电池循环」时重启后不生效：开机 `apply` / `apply-early` 的提前退出条件已纳入连接器与循环开关
- 修复开启/关闭「解除温控降频」后温度伪装被清空：启停厂商温控服务后重新执行 `apply_spoof`，开机流程也改为最后写伪装
- 分类、连接器、循环、全部开关现在都会联动动态守护的启动/停止

## v1.8.0 动态伪装 / 自定义温度

- 配置页新增「动态伪装 / 自定义温度」面板，15 个分类 + 连接器/主板共 16 项可分别设置
- 每项支持固定值（如 `34`）或随机区间（如 `43-47`），单位 °C，允许 0-47
- 区间写法参考 AaTempSpoof：守护进程默认每 5 秒（1-30 秒可调）用 `/dev/urandom` 重新掷一次，同一分类的所有热区共用同一数值
- 动态守护只在存在区间配置时启动；全部改回固定值后自动退出，不常驻耗电
- 自定义值保存在 `/data/adb/iqoo15_thermal_data/targets.conf`，模块更新/重装不丢失
- 「设置」页目标温度滑块上限从 42°C 放宽到 45°C；拖动滑块会把所有分类统一覆盖为固定值
- 电池、连接器/主板、`cms_class/fixed_temp`、uevent 守护都会跟随对应分类的动态值

## v1.7.23 通用模式进一步放开

- 相机 / 视频 / 壳温 / 屏幕 / 射频 / WiFi / 其他：最高 115°C
- 充电 IC / 电池 / USB / 无线充：最高 110°C
- 仍按各热区 `critical - 5°C` 下压；原值高于上限时保持不动，不会下调
- 继续跳过 `hot` / `critical` / `hw-trip` / `bcl` / `ibat` / `vbat` / `socd` / `pmic` / `xo-therm` 等会触发保护的热区/trip
- iQOO 15 维持原来的 110°C 策略

## v1.7.22 通用模式抬墙细化

- 性能类热区（CPU / GPU / DDR / 基带）最高 110°C，仍按各热区 `critical - 5°C` 下压
- 非性能热区（相机 / 壳温 / 充电 / 电池 / USB / PMIC 等）最高 95°C
- 只跳过会触发保护/关机的热区：`hot` / `critical` / `hw-trip` / `bcl` / `ibat` / `vbat` / `socd` / `pmic` / `charger` / `chg` / `usb` / `wireless` / `battery` / `bq_bms` / `fg_` / `xo-therm`
- 没有 `critical` 的热区：性能类最高 105°C，其它 95°C
- 通用机型抬墙默认开启，激进解限默认关闭
- 已安装 v1.7.21 的用户覆盖安装并重启即可

## v1.7.21 安全修复（其它高通机型死机，已被 v1.7.22 细化）

- 问题：温控墙固定抬到 110°C，在 `critical` 上限较低的高通机型上会超过 critical，
  厂商温控/内核直接触发死机；之前只对 iQOO 15 做了保护
- 现在抬墙前先读取每个热区的 `critical`，永远压在 `critical - 5°C` 以下
- 非 iQOO 15 / 15 Ultra 机型：抬墙上限 95°C，只处理明确标记为 `passive` 的 trip，
  跳过 hot/critical/hw-trip/bcl/ibat/vbat/socd/pmic/charger/usb/battery/xo-therm 等安全关键热区
- 非 iQOO 15 / 15 Ultra 机型首次升级：自动关闭「提高温控墙」与「解除温控降频」，
  需要时可在 WebUI 手动开启（开启后仍受上面的上限保护）
- 温度伪装目标硬上限 45°C，避免上报温度过高被厂商服务判定过热
- 安装时清除 `/dev/.iq15` 旧解密缓存，升级后不会继续跑旧脚本

## 功能
- 温度伪装总开关 + 15 个温度分类独立开关：CPU / GPU / 内存 / 基带 / 相机 / 视频 / 主板壳温 / 屏幕外壳 / 电池 / 充电 IC / USB 无线充 / 射频 / WiFi / PMIC / 其他
- 默认伪装 34.0°C，可按分类自定义固定值或随机区间（如 43-47），热区通过内核 `emul_temp` 生效（内核热控读到的就是设定值）
- 电池上报温度通过 vivo `cms_class/fixed_temp` 锁定（`battery/temp`、`dumpsys battery` 均为 34.0）
- 只读节点伪装：USB 口 / 无线充 / USB 连接器 / 主副板 / 放电曲线 / `bat_therm`，用 bind mount 覆盖
- 电池循环次数伪装（默认 22 次），覆盖所有带 `cycle_count` 的 power_supply 及其 uevent
- uevent 同步守护：自动发现机型上的电量计/充电器节点，每 10 秒重生成假 uevent
- 解除温控降频（iQOO 15 完整解锁；15 Ultra / Neo12 半解限 + CPU 105 补写，保留原厂 thermal-engine / 风扇）：温度墙抬到 110°C、CPU 频率上限恢复硬件最大值、冷却设备清零，并关闭厂商温控服务与 PEM 限制
- 「提高温控墙」与「解除温控降频」独立于温度伪装，关掉温度伪装后仍单独生效
- 提高温控墙时自动跳过 `critical` 与未启用的 trip，只处理普通降频墙
- 外观设置：跟随系统深浅色、自定义壁纸、玻璃模糊、触感反馈、页面切换动画
- 开关与备份保存在 `/data/adb/iqoo15_thermal_data`，模块更新 / 重装不会重置，卸载时清除
- 安装时检测机型 / Root 方案 / 冲突模块，非 vivo 或内核不支持 `emul_temp` 会拒绝安装

## 安装
管理器安装 `release/iqoo15_thermal_v1.8.11.zip`，安装后脚本立即生效，开机脚本下次启动接管。

## 异常恢复
开机脚本支持安全模式：新建空文件 `/data/adb/iqoo15_thermal_data/safe_mode` 后重启，模块开机阶段不做任何写入；删除该文件即恢复。

## 使用
WebUI 四个页签：
- 状态：总状态、温度伪装 / 提高温控墙 / 解除温控降频开关、实时读数
- 配置：只读节点伪装（连接器/主板、电池循环）、15 个分类开关、动态伪装 / 自定义温度（固定值或随机区间）
- 热区：全部热区与实时温度
- 设置：目标温度（28–45°C）、外观设置、重新应用、全部还原

## 风险提示
- 温度伪装会让系统热控失去真实温度参考，长时间高负载可能过热
- 解除温控会放开温度墙与 CPU 频率限制，请自行评估硬件风险
- 只读节点用 bind mount 实现，仅影响上层读取，不改内核充电算法

## 目录
```
module.prop / customize.sh / service.sh / post-fs-data.sh / action.sh / uninstall.sh
bin/thermal.sh      核心逻辑
bin/ueventd.sh      uevent 同步守护
bin/check_env.sh    安装环境检测
conf/               分类映射与保持真实名单
webroot/index.html  WebUI（AES-256-GCM 加密）
release/            发布包
```
