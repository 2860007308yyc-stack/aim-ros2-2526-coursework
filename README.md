# aim-ros2-2526-coursework

**_多节点机器人巡逻系统（Patrol System with Action & Modules）_**

## **任务概述**

### 关于仓库

这次你需要使用我们仓库 template 的同时，将自己的仓库设为私有（Private）。

同时请在仓库设置中依次将如下几位用户添加为 Collaborators，以便我们能访问你的代码进行评分：

- lvxin1024
- Calc1te
- HNRobert

这时你 clone 和 push 的时候请使用 SSH 的方式认证，而不是 http。对于这一步操作流程的学习禁止使用 AI，请使用浏览器自行上网搜索文章，并在提交前在 patrol_system 中的 README 的第一个 section 注明你参考的网址。

### 作业任务

你要实现一个 **多节点协作系统**，机器人接收到“开始巡逻”指令后，会自动完成若干个巡逻点的移动，并在途中根据传感器模拟数据（topic）决定是否暂停/绕行。

系统需要完成：

- 接受巡逻点列表
- 驱动机器人按顺序移动
- 根据虚拟传感器数据自动停/走
- 记录巡逻日志
- 最终输出巡逻结果

整个系统至少包含 4 个节点：

1. **巡逻 Action Server（PatrolActionServer）**
2. **运动控制节点（MotionController）**
3. **传感器模拟节点（FakeSensorPublisher）**
4. **管理节点 / 客户端（ControllerClient）**

我们已经在 ros_ws 目录下创建了 patrol_system 包的 placeholder。请将你的代码和资源放在该包内，替换掉占位符内容。

合理使用 gitignore 忽略不必要的文件（如编译产物、日志等）。

### 评分细节

总分：100 分

如果在自动化测试中有扣分，包括 commit message 和修改文件测试，则无法进入人工评分环节，具体扣分细节请见自动化测试报告。

人工评分细节：

- 如果我们在你提交 forms 后的检查中发现无法访问代码，会邮件通知你并 -5 分（不可撤销）。
- 如果在截止日期后仍无法访问代码，则视为未提交，得 0 分。
- 如果我们发现你将仓库设为了公开，-10 分（不可撤销），且我们不会继续批阅，并邮件通知你修改为私有。
- 向任何队员问出 `明显 可轻易通过已知的其他方式 获取到答案的 问题` -5 分/个，具体判定和先前一样。
- 作业细节：每一个部分任务均有明确要求，未完成或未达标会相应扣分，按照严重程度每次 5 分起扣（可以通过继续 commit 恢复），注意下方每条说明。
- README 文档：若不完善酌情扣 5 ～ 10 分。

及格线：60 分

---

## 📡 **数据流图**

```mermaid
flowchart TD
  ControllerClient -- sends goal --> PatrolActionServer
  PatrolActionServer -- sends /cmd_target --> MotionController
  MotionController -- /odom --> PatrolActionServer
  FakeSensorPublisher -- /obstacle_distance --> PatrolActionServer
  PatrolActionServer -- calls /log_waypoint service --> LogWaypointService
```

---

## 详细任务

### 🧩 **Part 1：定义 Action 接口（StartPatrol.action）**

创建 `action/StartPatrol.action` 文件，内容必须包含：

#### **1.1 Goal**

- `geometry_msgs/msg/Point[] waypoints`
- `bool allow_avoidance`

#### **1.2 Feedback**

- `int32 current_index`
- `geometry_msgs/msg/Point current_pose`
- `float32 distance_to_goal`

#### **1.3 Result**

- `float32 total_time`
- `int32 reached_points`
- `bool interrupted`

#### 📌 **1.4 Submission Contents**

- 完整 `.action` 文件
- 编译成功并生成接口

---

### 🧩 **Part 2：运动节点 MotionController（topic 驱动）**

#### **2.1 Subscription**

- `/cmd_target : geometry_msgs/msg/Point`
  - 下一个应该移动到的位置

#### **2.2 Publish**

- `/odom : geometry_msgs/msg/Point`
  - 当前模拟位置

#### **2.3 Action Requirements**

- 用定时器模拟“缓慢移动”
  - 每次向目标移动 0.1 米
- 到达目标点后自动停止
- 不关心障碍物和状态机，只管动

#### 📌 **2.4 Submission Contents**

- `motion_controller.py` 或 `.cpp`
- 可在终端看到 /odom 连续更新

#### 📌 **2.5 Tips**

- 注意处理“到达目标点”的阈值（<0.1 m）
- 用简单的匀速模型即可，不用 PID

---

### 🧩 **Part 3：虚拟传感器 FakeSensorPublisher（topic + param）**

#### **3.1 Publish**

- `/obstacle_distance : std_msgs/msg/Float32`

#### **3.2 Params**

- `/obstacle_probability : double`
  - 0.0 ~ 1.0
  - 随机决定障碍物是否出现

#### **3.3 Actions**

- timer 每 0.2 秒运行：
  - 若随机数 < probability，则生成障碍距离 0.4
  - 否则生成距离 1.0 ~ 2.0（安全）

#### 📌 **3.4 Submission Contents**

- 节点代码
- declare_parameter + get_parameter 使用

#### 📌 **3.5 Tips**

- 使用 `declare_parameter`
- 参数应可在运行时通过 YAML/命令行传入

---

### 🧩 **Part 4：巡逻 Action Server（核心 + 状态机）**

文件名建议：`patrol_action_server.cpp`

#### **4.1 Subscription**

- `/odom`
- `/obstacle_distance`

#### **4.2 Publish**

- `/cmd_target`

#### **4.3 Utilise Services**

- `/log_waypoint`（见 Part 5）

---

#### **Action Server 要求实现：**

##### **状态机：**

- **MOVING**
- **WAITING（障碍阻挡）**
- **FINISHED / CANCELED**

##### **当接收到 goal：**

1. 记录开始时间
2. 读取 waypoints
3. 按顺序进行巡逻

##### **运行中：**

- 持续读取 `/obstacle_distance`
- 若 < 0.5 → 切换 WAITING
- 若恢复 >0.8 → 回到 MOVING
- 若到达某个 waypoint → 调用 service 日志

##### **Feedback 每 100ms 发布一次：**

- 当前 index
- 当前 pose
- 距离目标

##### **Result contents after finishing**

- 总耗时
- Number of reached points
- 是否因障碍提前结束

##### 📌 **Submission Contents**

- Action Server 代码
- 包含状态机逻辑
- 可正常与 motion 节点交互
- 可响应 cancel 请求（可选加分）

##### 📌 **Tips**

- Action Server 需要 **多线程**（回调 + 执行器）
- odom 和 obstacle 都是独立回调
- 注意目标点切换逻辑

---

### 🧩 **Part 5：日志服务 LogWaypoint（service）**

#### 5.1 Service Name

`/log_waypoint`

#### 5.2 Request

- `geometry_msgs/msg/Point waypoint`
- `builtin_interfaces/msg/Time timestamp`

#### 5.3 Response

- `bool success`

#### 5.4 Functionality

- 把“到达时间 + 坐标”写入一个 `.txt` 文件
- Action Server 在每到达一个 waypoint 时调用

#### 📌 **5.5 Submission Contents**

- service server 代码
- 生成的 log 文件（可放在 ros_ws/logs/ 下）

---

### 🧩 **Part 6：管理节点 ControllerClient（action client）**

#### 6.1 Functions

- 读取配置文件（例如 YAML）中的 waypoints
- 发送 Action goal
- 打印 feedback（每条均输出到终端）
- 打印最终 result

#### 📌 **6.2 Submission Contents**

- action client 代码
- CLI 输出截图

---

### 🧩 **Part 7：Launch 文件（整合）**

#### 7.1 需要一个 launch 文件，启动如下

- MotionController
- FakeSensorPublisher
- PatrolActionServer
- LogWaypoint 服务节点（可与 action server 同程序）
- ControllerClient（可选自动启动）

#### 📌 **7.2 Submission Contents**

- `patrol_system.launch.py`
- 一个截图，显示你使用你的 launch 文件启动了所有节点的一个终端日志画面

## 🎯 **最终作业要求**

1. `.action` 文件定义
2. Action Server（含状态机 + 监听 topic）
3. MotionController（模拟运动）
4. FakeSensor（参数控制概率）
5. ControllerClient（启动巡逻，并显示 result）
6. 一张额外的 `rqt_graph` 截图，显示各节点和 topic/service/action 的连接关系
7. 一个 `ros_ws/src/patrol_system/README.md` 文件，简要说明你的实现，每部分如果包含截图要求，请将你的图片放在 `ros_ws/src/patrol_system/docs/` 目录下 (包括上一点中的 `rqt_graph` 截图)，并在 README 文件的最后使用合理的 markdown 语法引用。也请在提交前确保在 README 开头注明了你学习 GitHub SSH 公钥认证方法参考的网址（即使你可能已经会了，但这种情况下这个小步骤对你来说肯定也是小菜一碟吧（手动狗头））。

你依然可以使用任何你可以合法获取到的、可持续性使用的工具完成我们的作业。如果使用 AI，代码包含注释的行数的占比必须超过 20%
