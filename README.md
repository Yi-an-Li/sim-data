# 仿真原始数据

本仓库存放数值仿真和 CityFlow 微观仿真输出的逐秒原始数据。

## 目录

| 目录 | 内容 |
|---|---|
| `runs/attackfree/` | 无攻击条件下的 6 次运行，每个运行目录一个 `1.csv` |
| `runs/fixed_intensity_beta015/` | 固定攻击强度下的 6 次运行，每个运行目录一个 `1.csv` |
| `runs/six_bin_measurement/` | 量测侧攻击的 36 个场景，每个场景 100 次运行 |
| `runs/six_bin_tampering/` | 控制器侧状态篡改的 36 个场景，每个场景 100 次运行 |
| `cityflow/` | CityFlow 仿真的 5 次运行，每个运行目录一个 `01/data.csv` |

## 场景目录

每个场景目录里是该场景 100 次运行的轨迹，第 k 次运行为 `k.csv`，打包成 `raw_csv.zip`。GitHub 不接受超过 100 MB 的文件，较大的场景拆成 `raw_csv_001-050.zip` 和 `raw_csv_051-100.zip` 两个包。

## 运行目录名

`log_<日期>_<时间>_<触发方式>_<控制策略>_<攻击强度>_<攻击类型>_<观测器>_Trans_Static`

| 字段 | 取值 |
|---|---|
| 触发方式 | `TTC` 时间触发；`Static_ETC` 事件触发 |
| 控制策略 | `PI` 比例反馈控制；`ADP` 近似动态规划 |
| 攻击强度 | 单次运行为强度值；场景目录为强度区间的上限，区间宽 0.1 |
| 攻击类型 | `None` 无攻击；`Information_Loss` 量测侧攻击；`Cyber_Attack` 控制器侧状态篡改 |
| 观测器 | `Close` 无观测器；`Open` 带 Luenberger 观测器 |

CityFlow 的运行目录名同样包含触发方式、攻击类型和观测器（`none` 或 `luenberger`）。

## 文件格式

CSV 文件每秒一行，第一行为列名。
