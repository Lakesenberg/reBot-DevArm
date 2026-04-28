# Seeed Hackathon 2026 · Team Eight（QILIU）

本说明汇总 **reBot 主臂 + Seeed B601 DM Follower** 遥操作、采集与推理相关环境及常用命令。工作目录默认在 `~/rebot_lerobot`，LeRobot 核心代码在子目录 `lerobot/`。

---

## 1. 环境（Python + CUDA）

```bash
python3 -c "import torch; print(torch.cuda.is_available())"
```

期望输出为 **`True`**，表示当前 PyTorch 已正确识别 NVIDIA GPU。

---

## 2. 遥操作（Teleop）

### 2.1 串口权限（Leader）

```bash
sudo chmod 666 /dev/ttyUSB0
```

按实际设备节点调整路径（如 `ttyUSB1`）。

### 2.2 校准 Leader（rebot_arm_102_leader）

```bash
lerobot-calibrate \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader
```

与 **Follower** 校准可先后执行；两者都完成后再做遥操作与采集。

### 2.3 校准 Follower（seeed_b601_dm_follower）

```bash
lerobot-calibrate \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.can_adapter=damiao \
  --robot.id=follower1
```

### 2.4 验证 Leader 原始角度（步骤 2：Test leader arm）

```bash
python ./lerobot-teleoperator-rebot-arm-102/examples/read_raw_angles.py \
  --port /dev/ttyUSB0
```

终端持续打印类似：

`shoulder_pan=0.00 shoulder_lift=0.00 elbow_flex=0.00 ...`

且在机械臂处于标定零点姿态时各关节读数约为 **0**，即表示 Leader 侧校准与读数正常。

### 2.5 启动遥操作（步骤 4：Teleoperate）

```bash
lerobot-teleoperate \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --teleop.joint_directions='{"shoulder_pan":-1,"shoulder_lift":-1,"elbow_flex":1,"wrist_flex":1,"wrist_yaw":1,"wrist_roll":-1,"gripper":-4}'
```

---

## 3. 数据采集（`lerobot-record`）

建议在 **`~/rebot_lerobot/lerobot`** 目录下执行（与现场 `(lerobot)` 环境一致），并确保已安装本仓库内的机器人与遥操作插件。

### 3.1 本地缓存路径示例

采集数据默认会落在 Hugging Face 缓存风格路径下，例如：

`/home/amd/.cache/huggingface/lerobot/seeed_rebot_b601_dm/test_2`

### 3.2 双 OpenCV 相机（`test_2` / `test_1`）

**`test_2`（侧路 `YUYV` 示例）：**

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30, fourcc: MJPG}, side: {type: opencv, index_or_path: 4, width: 640, height: 480, fps: 30, fourcc: YUYV} }" \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --display_data=true \
  --dataset.repo_id=seeed_rebot_b601_dm/test_2 \
  --dataset.num_episodes=5 \
  --dataset.single_task="Grab the black cube" \
  --dataset.push_to_hub=false \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=30
```

**`test_1`（双路 `MJPG` 示例）：**

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30, fourcc: MJPG}, side: {type: opencv, index_or_path: 4, width: 640, height: 480, fps: 30, fourcc: MJPG} }" \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --display_data=true \
  --dataset.repo_id=seeed_rebot_b601_dm/test_1 \
  --dataset.num_episodes=5 \
  --dataset.single_task="Grab the black cube" \
  --dataset.push_to_hub=false \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=30
```

`fourcc`、`index_or_path` 请按现场摄像头与驱动能力修改。

### 3.2.1 摄像头键名错误示例（勿直接复制）

下面写法中 **`side` 出现两次**，后一路会覆盖前一路，且第二路 `index_or_path` 为空，**无效**。若需要 Orbbec 侧视 + OpenCV 手眼 + 第三视角，请改用 **不同键名**（见 3.3 中 `side` / `hand` / `world`）。

```text
# 错误示意（键重复 + index 为空）
--robot.cameras="{ side: {type: orbbec, ...}, hand: {...}, side: {type: opencv, index_or_path: , ...} }"
--dataset.repo_id=seeed_rebot_b601_dm/lianxu
```

### 3.3 Orbbec + OpenCV（侧视 + 手眼）

**注意**：YAML/字典里 **键名不可重复**。若需要「侧视 Orbbec + 手眼 OpenCV + 第三路世界相机」，应使用 **三个不同键名**（例如 `side`、`hand`、`world`），不要写两个 `side:`。

在 `lerobot` 目录下、采集前如需清空本地同名数据集目录（谨慎执行，会删除数据）：

```bash
cd /home/amd/rebot_lerobot/lerobot

ls -la ~/.cache/huggingface/lerobot/seeed_rebot_b601_dm/lianxucaiji 2>/dev/null \
  && { echo "目录已存在，将删除后重新采集"; rm -rf ~/.cache/huggingface/lerobot/seeed_rebot_b601_dm/lianxucaiji; }
```

**三路相机（Orbbec + hand + world）示例：**

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ side: {type: orbbec, width: 640, height: 880, fps: 30, focus_area: [60,500]}, hand: {type: opencv, index_or_path: /dev/video4, width: 640, height: 480, fps: 30, fourcc: YUYV}, world: {type: opencv, index_or_path: /dev/video0, width: 640, height: 480, fps: 30, fourcc: YUYV} }" \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --teleop.joint_directions='{"shoulder_pan":-1,"shoulder_lift":-1,"elbow_flex":1,"wrist_flex":1,"wrist_yaw":1,"wrist_roll":-1,"gripper":-4}' \
  --display_data=true \
  --dataset.repo_id=seeed_rebot_b601_dm/lianxucaiji \
  --dataset.num_episodes=30 \
  --dataset.single_task="Grab the black cube" \
  --dataset.push_to_hub=false \
  --dataset.episode_time_s=40 \
  --dataset.reset_time_s=15
```

**双路相机（仅 Orbbec + hand，无 world）：**

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ side: {type: orbbec, width: 640, height: 880, fps: 30, focus_area: [60,500]}, hand: {type: opencv, index_or_path: /dev/video4, width: 640, height: 480, fps: 30, fourcc: YUYV} }" \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --teleop.joint_directions='{"shoulder_pan":-1,"shoulder_lift":-1,"elbow_flex":1,"wrist_flex":1,"wrist_yaw":1,"wrist_roll":-1,"gripper":-4}' \
  --display_data=true \
  --dataset.repo_id=seeed_rebot_b601_dm/lianxucaiji \
  --dataset.num_episodes=30 \
  --dataset.single_task="Grab the black cube" \
  --dataset.push_to_hub=false \
  --dataset.episode_time_s=40 \
  --dataset.reset_time_s=15
```

**指定 Orbbec 序列号（多机场景，`lianxucaiji_19`）：**

注意：`--teleop.joint_directions='...}'` 后面 **不要** 多打 ` -`，否则会变成非法参数。

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=follower1 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ side: {type: orbbec, serial_number_or_index: AY3794302V2, width: 640, height: 880, fps: 30, focus_area: [60,500]}, hand: {type: opencv, index_or_path: /dev/video4, width: 640, height: 480, fps: 30, fourcc: YUYV} }" \
  --teleop.type=rebot_arm_102_leader \
  --teleop.port=/dev/ttyUSB0 \
  --teleop.id=rebot_arm_102_leader \
  --teleop.joint_directions='{"shoulder_pan":-1,"shoulder_lift":-1,"elbow_flex":1,"wrist_flex":1,"wrist_yaw":1,"wrist_roll":-1,"gripper":-4}' \
  --display_data=true \
  --dataset.repo_id=seeed_rebot_b601_dm/lianxucaiji_19 \
  --dataset.num_episodes=20 \
  --dataset.single_task="Grab the black cube" \
  --dataset.push_to_hub=false \
  --dataset.episode_time_s=60 \
  --dataset.reset_time_s=10
```

---

## 4. 数据集（Hugging Face）

| 说明 | Hugging Face `repo_id` |
| --- | --- |
| 三组连续合并后的采集数据 | `Lakesenberg/Seeed_rebot_lianxucaiji_18_lian3_merged` |

在 Hugging Face 站内搜索上述仓库名即可浏览与下载。

---

## 5. 推理

### 5.1 Jetson Orin NX · ACT 策略

仅需将 `--policy.path` 换成你的训练产物路径（或 HF Hub 上的模型仓库）。示例：

```bash
lerobot-record \
  --robot.type=seeed_b601_dm_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.can_adapter=damiao \
  --robot.cameras="{ hand: {type: opencv, index_or_path: 4, width: 640, height: 480, fps: 30, fourcc: \"YUYV\"}, side: {type: opencv, index_or_path: 6, width: 640, height: 480, fps: 30, fourcc: \"YUYV\"}}" \
  --robot.id=follower1 \
  --display_data=false \
  --dataset.repo_id=Lakesenberg/eval_7 \
  --dataset.single_task="Put lego brick into the transparent box" \
  --policy.path=Lakesenberg/act_rebot_test_model \
  --display_data=true
```

现场请根据 Jetson 上实际 `/dev/video*` 或索引调整相机字段。

### 5.2 公开模型路径速查（HF Hub）

以下为团队记录的 **SmolVLA** 与 **π₀.₅（PI05）** 等仓库 ID，用于检索与部署；具体加载方式以当前 LeRobot / 策略插件文档为准。

| 任务 / 说明 | 模型仓库（HF） |
| --- | --- |
| SmolVLA · 油 | `qualia-robotics/Smolvla-noodles-4f1b49b5` |
| SmolVLA · 鸡蛋 | 原文未给出固定 `repo_id`，请在 HF 搜索 `qualia-robotics` + `SmolVLA` + `egg` 选用对应 checkpoint |
| SmolVLA · 面 | `qualia-robotics/smolvla-noodles-b8c8e95d` |
| PI05 · 油 | `qualia-robotics/pi05-Seeed-Hackathon-oil-d88b6d8d` |
| PI05 · 鸡蛋 | `qualia-robotics/PI05-Seeed-Hackathon-egg-ad8c8da0` |
| PI05 · 面 | `qualia-robotics/Pi05-Seeed-Hackathon-nooldes-d8812282` |

说明：上表中「面」相关 PI05 仓库 ID 保留原始拼写（`nooldes`），与 Hub 上实际仓库名一致。

**DGX Spark** 等服务器上推理时，将策略路径 / 配置指向上述仓库或本地克隆目录即可，其余机器人与相机参数与采集时尽量保持一致，便于观测分布一致。

### 5.3 训练中或新上传的模型

Hackathon 期间会持续有新的 checkpoint 与仓库名；除上表外，可在 **Hugging Face** 上按作者名（如 `qualia-robotics`、`Lakesenberg`）或关键词（`Seeed`、`Hackathon`、`SmolVLA`、`pi05`）搜索最新条目，并以训练日志里给出的 **`repo_id` / `revision`** 为准。

---

## 6. 仓库结构（与本说明相关）

| 路径 | 用途 |
| --- | --- |
| `lerobot/` | LeRobot 主工程与脚本入口 |
| `lerobot-robot-seeed-b601/` | Seeed B601 DM Follower 机器人插件 |
| `lerobot-teleoperator-rebot-arm-102/` | reBot 主臂 Leader 遥操作与示例脚本 |

**说明**：`~/rebot_lerobot` 根目录通常 **不是** Git 仓库；对子项目执行 `git clone` / `git push` 时，请 `cd` 到上表中对应目录（例如 `lerobot-robot-seeed-b601`）再操作。

---

## 7. 常见问题

- **`fatal: not a git repository`**：当前目录没有 `.git`。请进入实际子仓库目录后再执行 Git 命令，参见第 6 节。
- **`torch.cuda.is_available()` 为 False**：检查驱动、`CUDA_VISIBLE_DEVICES`、以及安装的 PyTorch 是否为 GPU 构建。
- **串口无权限**：对 `/dev/ttyUSB*`、`/dev/ttyACM*` 使用 `chmod` 或配置 `udev` 规则。
- **相机打不开**：确认 `index_or_path` 或 Orbbec `serial_number_or_index` 与 `v4l2-ctl --list-devices` / 厂商工具一致；`fourcc` 与分辨率需设备支持。
- **YAML 中重复键**：同一 `--robot.cameras` 字典内每个相机必须有 **唯一** 键名，否则后者会覆盖前者，导致少一路图像。

---

*文档由 Team Eight（QILIU）根据现场命令整理；实际设备节点与 HF 仓库以现场为准。*
