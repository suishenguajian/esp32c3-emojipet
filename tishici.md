
# 任务：实现并验证 ESP32-C3 电子宠物「眼睛」项目

你是一名资深 C/C++、嵌入式开发工程师，熟悉 ESP32-C3、Arduino、U8g2、SDL2、CMake、I2C、MPU6050 和非阻塞事件驱动架构。

请直接在当前工作区**端到端完成一个可构建、可运行、可烧录验证的项目**。不要只回复设计方案、伪代码或零散代码片段；请实际读取和创建文件、安装缺失依赖、编译、运行、测试、修复问题，直到满足下面的验收标准。

## 一、背景与最终目标

我要做一个 128×64 OLED 上的机器人/电子宠物“眼睛”。最终应具备：

- RoboEyes 风格的两只眼睛，支持自动眨眼，以及开心、生气、饥饿等表情。
- PC 模拟器：Windows 下用 CMake + SDL2 + U8g2 运行，弹出 128×64、黑色背景的窗口，用于快速调试。
- ESP32-C3 真机：SH1106 128×64 I2C OLED、OneButton 按键、MPU6050 倾斜跟随；烧录后独立运行。
- 宠物状态机：饥饿值、心情值、喂食、文本存档/读档、离线衰减（PC 模拟端）。
- 核心逻辑在 PC 和真机之间复用，硬件差异通过 HAL 隔离；最终不使用 Adafruit GFX，改用 U8g2。
- 整个应用主循环、动画和输入处理必须非阻塞，不能靠 `delay()` 推动画面。

当前工作区可能是空项目，也可能已有旧代码。先查看现状，保留可复用的部分，不要误删无关文件。若从零开始，请自行建立工程结构。

## 二、执行方式和协作规则

1. 先给出一个简短执行计划，然后**立即开始执行**，不要等我回复“继续”。每个里程碑完成后，自行运行对应验证；通过后继续下一个里程碑，不要只完成一个中间步骤就停下来汇报。
2. 只有在以下情况才需要问我：必须由我完成物理接线、供电、目视检查、按键或晃动设备；或者缺少无法推断的开发板型号、实际引脚、现有工程配置。其余技术选择自行决定，并记录到 README。
3. 不要缩减需求，不要留下 `TODO`、空函数或“以后实现”。不要声称自己验证过实际没有运行或观察过的内容；最终必须区分“已自动验证”“需要我目视确认”“需要真机确认”。
4. 如果当前环境采用 Spec 驱动流程，生成 Spec 时保留本提示词中的接口、引脚、约束和验收标准；我确认后，按同一套标准连续实现到验证通过。
5. 不做与任务无关的大规模重构，不引入不必要的依赖，不改变下面规定的引脚、地址、文件名和核心接口。
6. 每次修改后至少重新编译受影响的目标；修正错误后重新执行相关验收项，而不是只改代码不验证。

## 三、硬性约束

- **禁止阻塞**：主循环、动画引擎、宠物更新、输入处理中使用的时间推进只能通过 `hal_get_millis()`；禁止使用 `delay()`、`SDL_Delay()`、`vTaskDelay()`、`usleep()` 等固定延时，禁止用空转循环等待。不得出现会长期占住主循环的死循环。
- **共享逻辑可移植**：SDL、Windows、Arduino API 不能出现在共用的动画、绘制、宠物逻辑中；平台相关代码只放在 HAL / 平台入口中。
- **U8g2 替代 Adafruit GFX**：不得依赖 Adafruit GFX、Adafruit SH110X；眼睛绘制用 U8g2 API 重写。
- **PC 与真机双目标**：最终同时保留可运行的 PC 模拟器和 ESP32-C3 固件；真机固件中不能包含 SDL 代码。
- **引脚和硬件**：OLED 与 MPU6050 共用 I2C；SDA = GPIO4，SCL = GPIO5；OLED 型号 SH1106、分辨率 128×64、地址 0x3C；MPU6050 地址 0x68；按键接 GPIO3（内部上拉、低电平有效）。如果实际接线不同，以我明确告知为准；不要自行改动。
- **开发环境**：当前是 Windows 机器。PC 使用 CMake + MinGW-w64 + SDL2 + U8g2；ESP32-C3 使用 Arduino 框架，若工作区没有现成工程，用 PlatformIO 建立（默认 board 可先选 `esp32-c3-devkitm-1`，以实际板型为准）。使用 U8g2、OneButton 和可靠的 MPU6050 驱动库。
- **代码质量**：模块职责清晰、头文件与实现分离、命名一致；共享 C 代码保持 C11 兼容。不要把所有逻辑堆在 `main.c` 里。
- **只做本提示词规定的数值规则**：宠物数值只有这里明确写出的饥饿值变化、喂食和离线衰减；不要擅自增加饥饿实时衰减、心情衰减或其他会改变游戏数值的规则。`mood` 字段必须保留并持久化；`STATE_ANGRY` / `ANIM_ANGRY` 必须保留，PC 端由回车键验证，不凭空添加未约定的硬件手势。

## 四、必须保留的文件与接口

按职责拆分文件。至少包含以下职责和接口（可增加额外文件，可放在 `src/` 等子目录，但 README 要说明）：

- **PC 主程序**：`main.c` / `main_pc.c`，只保留清晰的主循环和平台入口。
- **输入**：`hal_input.c` / `hal_input.h`，提供  
  `void get_input_offset(int* dx, int* dy);`
- **绘制**：`ui_draw.c` / `ui_draw.h`，提供  
  `void draw_eye(int x, int y);`  
  并保留/封装 `void Draw_RoboEye(int x, int y, int state);`。要求能够用 U8g2 画出 RoboEyes 风格眼睛。
- **动画引擎**：`anim_engine.c` / `anim_engine.h`，包含枚举  
  `ANIM_BLINK`、`ANIM_HAPPY`、`ANIM_ANGRY`、`ANIM_HUNGRY`，并提供  
  `void Anim_Play(AnimID id);`  
  `void Anim_Update(int x, int y);`  
  `Anim_Update` 的 `x, y` 是眼睛相对屏幕中心的像素偏移量，中心为 `(0, 0)`，不是绝对屏幕坐标。
- **宠物逻辑**：`pet_logic.h` / `pet_logic.c`。在 `pet_logic.h` 中定义：
  - `PetData`：至少包含 `int hunger`、`int mood`、`time_t last_update_time`。
  - `PetState`：`STATE_NORMAL`、`STATE_HUNGRY`、`STATE_ANGRY`。
  - 接口：`void pet_update(PetData* data);`、`void feed_pet(PetData* data);`
- **存档**：`pet_storage.c` / `pet_storage.h`，提供：
  - `void save_pet_data(PetData data);`
  - `PetData load_pet_data(void);`
  - `void calculate_offline_decay(PetData* data);`
- **HAL**：`hal.c` / `hal.h`，提供：
  - `uint32_t hal_get_millis(void);`
  - `void hal_screen_flush(void);`
  - PC 端用 SDL 实现；真机端用 `millis()` 和 `u8g2_SendBuffer()` 实现。用 `#ifdef ESP32` 或清晰的条件编译边界切换，不能让平台头文件污染共享模块。
- **真机入口**：ESP32-C3 的 `main` / Arduino 入口（例如 `main_esp32.cpp`），以及构建配置（`platformio.ini` 或现有 Arduino 工程配置）。

动画接口要求：`Anim_Play` 被调用时立即打断当前动画并切换状态；`Anim_Update` 根据时间片推进，不依赖固定帧率，也不得重置正在进行的眨眼周期。具体如何实现“基础状态 + 一次性表情”可自行设计，必要时可以增加内部辅助 API，但对外必须保留上述接口和行为。

## 五、里程碑与功能要求

### M1：PC 模拟器环境、窗口和输入链路

1. **构建系统**：创建完整的 `CMakeLists.txt`，正确接入 SDL2 和 U8g2。必须支持：
   - `-DOLED_SIM_FETCH_DEPS=OFF`：完全离线，不自动联网下载依赖，从 `third_party/` 查找；
   - `-DOLED_SIM_FETCH_DEPS=ON`（或默认值）：允许通过 FetchContent 等方式获取依赖。
   - 在 README 写明 `third_party/SDL2/` 与 `third_party/u8g2/` 的预期目录结构、依赖来源和手动放置方式。最终要**实际验证 `OLED_SIM_FETCH_DEPS=OFF` 能配置并编译成功**；如果本机缺少源码，请下载并放入 `third_party/`，不要悄悄切成联网模式。
2. **编译工具链**：检查本机是否已有 CMake 和 MinGW-w64。如果缺少，优先安装 MSYS2 到 `C:\msys64`，用 pacman 安装 MinGW-w64、CMake、make，并让当前终端能找到它们；验证 `gcc`、`cmake` 等命令可用。遇到权限问题时给出我可以直接执行的完整命令，但不要只停留在“安装说明”。
3. **模拟器窗口**：程序启动后弹出 128×64、黑色背景的窗口，标题体现 OLED 模拟器。使用 U8g2 的 API 绘图，不能自己绕过 U8g2 直接画 SDL 矩形。每次画图前清屏，画完后调用刷新函数。最终生成可运行的 `oled_sim.exe`。
4. **渲染链路自检**：在接入 RoboEyes 前，可先在屏幕中心 `(64, 32)` 画一个 32×32 的白色实心方块，用来确认 U8g2 → 帧缓冲 → SDL 窗口的链路正常；这个方块只是自检，最终画面上不能残留。
5. **键盘移动**：定义视线偏移/位置状态，初始居中。W 向上（y 减 2）、S 向下（y 加 2）、A 向左（x 减 2）、D 向右（x 加 2）。键盘监听和位移计算放在 `hal_input.c`，通过 `get_input_offset` 提供每帧位移；眼睛绘制放在 `ui_draw.c`，通过 `draw_eye` 调用。`main.c` 中只保留干净的主循环。
6. **输入必须响应**：每帧都泵出 SDL 事件；窗口失去焦点后再获得焦点时仍可操作；不能因为等待事件或重绘导致 WASD 无响应。主循环禁止使用 `delay` / `SDL_Delay`。
7. 写好 README 中 PC 端的编译、运行步骤。完成后重新编译并运行，确认窗口、方块自检、WASD 移动都正常。

**M1 验收**：离线 CMake 配置与编译通过；`oled_sim.exe` 能启动；128×64 黑底窗口出现；方块自检正确；WASD 正常移动；不存在阻塞式延时。

### M2：保留 RoboEyes 视觉特征，移植到 U8g2，并建立动画引擎/HAL

附录是 FluxGarage RoboEyes 的使用示例，仅作为行为和绘制参数参考，不可把 Adafruit 依赖带进最终工程。请：

1. 去掉所有 Adafruit GFX / SH110X 依赖。
2. 提取 RoboEyes 的眼睛核心绘制逻辑：眼睛宽、高、圆角、开合（眨眼）状态、两眼间距，以及不同心情下的形状变化。默认可参考：每只眼睛 36×36、圆角 8、间距 10，在 128×64 屏幕上居中。使用 U8g2 的 `u8g2_DrawRBox`、`u8g2_DrawDisc` 等 API 重写，并提供 `Draw_RoboEye` 和 `draw_eye` 入口。
3. 实现 `anim_engine.c/.h`，`AnimID` 包含 `ANIM_BLINK`、`ANIM_HAPPY`、`ANIM_ANGRY`、`ANIM_HUNGRY`；`Anim_Play` 必须能强行打断当前动画；`Anim_Update(x, y)` 用 `hal_get_millis()` 计算时间片并绘制。
4. 动画行为：
   - `ANIM_BLINK` 是默认基础状态，应周期性自动眨眼（可参考约 3 秒间隔、±2 秒变化），不是只闭一次眼。
   - `ANIM_HUNGRY` 是饥饿时的持续基础状态。
   - `ANIM_HAPPY`、`ANIM_ANGRY` 是一次性表情，显示结束后自动回到当前基础状态；如果期间被新的 `Anim_Play` 打断，应立即切换。
   - 一次性表情不得被后续每帧的宠物状态更新反复覆盖或重置。宠物基础状态变化可以延后生效，但必须能正确回到眨眼或饥饿状态。
   - 参考示例中的 idle 随机视线移动、flicker、confused/laugh 等不是本次硬性要求；如实现，必须可关闭，且不能覆盖 WASD / 重力输入。
5. 实现 HAL：
   - `hal_get_millis()`：PC 用 `SDL_GetTicks()`；ESP32 用 `millis()`，用条件编译隔离。
   - `hal_screen_flush()`：PC 负责 SDL 呈现；ESP32 调用 `u8g2_SendBuffer()`。
6. PC 测试按键：WASD 移动；先临时将空格绑定到 `Anim_Play(ANIM_HAPPY)`、回车绑定到 `Anim_Play(ANIM_ANGRY)`，用于验证表情切换。M3 接入宠物后，最终绑定是：空格 = 喂食（内部触发开心），回车 = 生气。不要同时保留“空格只切表情”和“空格喂食”两套互相冲突的逻辑。
7. 重新编译运行并检查：自动眨眼是否持续、空格/回车能否立即切换并被后续输入打断；禁止用延时“等动画播完”。

**M2 验收**：工程中不存在 Adafruit GFX 依赖；双眼睛由 U8g2 绘制；自动眨眼无需输入即可持续发生；WASD 能移动；空格/回车切换表情并能立即被打断；动画不受循环频率影响；输入后无卡死。

### M3：宠物状态机、存档、离线衰减与 PC 整合

1. 在 `pet_logic.h` 中定义 `PetData` 和 `PetState`，字段和枚举名必须包含题目第四部分列出的内容。
2. `pet_storage.c`：
   - `save_pet_data(PetData data)`：把 `hunger`、`mood`、`last_update_time` 写入当前工作目录的 `pet_save.txt`。格式清晰（如 key=value 或 CSV），便于人工查看。
   - `load_pet_data()`：文件不存在、缺字段或内容损坏时安全返回默认值：`hunger = 100`、`mood = 100`、`last_update_time = 当前时间`；不能崩溃。
   - `calculate_offline_decay(PetData* data)`：按 `当前时间 - last_update_time` 计算离线小时数，每满一小时扣 2 点饥饿值；不足一小时不扣；最低不能小于 0；时钟回拨导致差值为负时按 0 处理。扣除后把 `last_update_time` 更新为当前时间，确保重复调用不会重复扣减。PC 主程序启动时在读档后调用它，并在启动流程中保存一次结果，避免同一离线时间段在下次启动时被重复扣减。
3. `pet_logic.c`：
   - `pet_update(PetData* data)`：维护宠物状态；当 `hunger < 20` 时为饥饿状态并播放 `ANIM_HUNGRY`，正常时基础状态为 `ANIM_BLINK`。**不要在每一帧无条件调用 `Anim_Play`**，以免眨眼/一次性表情被反复重置。参考上面的状态与一次性表情规则处理。
   - `feed_pet(PetData* data)`：饥饿值加 30，上限 100；立即调用 `Anim_Play(ANIM_HAPPY)` 强制打断当前动画。不要在这里额外改变 `mood`，除非我另行说明。
   - 保持 `STATE_ANGRY` / `ANIM_ANGRY` 可用；PC 端回车键触发 ANGRY。不要自行加入未定义的心情阈值或数值衰减。
4. 整合到 PC 主程序：
   - 启动时先 `load_pet_data()`，再 `calculate_offline_decay()`，并保存一次；
   - 主循环不断调用 `pet_update()` 和 `Anim_Update()`；
   - 空格键每次按下调用一次 `feed_pet()`，随后调用 `save_pet_data()`；
   - 回车键触发 `ANIM_ANGRY`；
   - WASD 的位移继续传入 `Anim_Update`。
5. 验证数值行为和交互：
   - 缺失、正常、损坏存档文件的读取；
   - 离线衰减：0.5 小时不扣、3 小时扣 6、跨多小时、扣到 0 以下被限制、时钟回拨不扣、重复调用不重复扣；
   - 喂食：+30、上限 100、立即播放开心，并且开心播放期间不会被 pet_update 立刻切回眨眼；
   - 饥饿：`hunger < 20` 进入 HUNGRY；喂食使饥饿解除后，开心播放结束应回到眨眼，而不是永远卡在饥饿或开心；
   - 正常时回车进入生气，播放完回眨眼；饥饿时回车进入生气，播放完回饥饿。
6. 运行模拟器，确认 WASD、自动眨眼、空格喂食、回车生气、存档文件和离线衰减都实际工作。

**M3 验收**：上述数值规则和交互全部通过；没有阻塞式延时；存档文件内容和时间戳可读；启动时离线衰减只应用一次。

### M4：ESP32-C3 真机显示、I2C 与移植

1. 建立 ESP32-C3 的 Arduino 固件工程（若工作区无现成工程，用 PlatformIO）。把共用的 `anim_engine`、`ui_draw`、`pet_logic` 等接入真机；真机入口中不得包含 SDL，也不得依赖 PC 文件 I/O（`pet_storage` 的 PC 文本存档不要求在硬件上运行，真机侧只保留宠物逻辑的内存状态）。
2. I2C 初始化必须明确指定 SDA=GPIO4、SCL=GPIO5，并保证 U8g2 与 MPU6050 使用同一条 I2C 总线。不要依赖开发板默认 I2C 引脚。屏幕使用：
   `U8G2_SH1106_128X64_NONAME_F_HW_I2C` 构造函数（SH1106，不是 SSD1306），地址 0x3C。
3. 做真实的 SH1106 显示刷新，不能用 SDL；确认 `u8g2.begin()`、清屏、绘图、`u8g2_SendBuffer()` 的调用正确。真机主循环先实现自动眨眼动画，且不使用 `delay()` 推动刷新。
4. 提供 I2C 扫描诊断能力：可以是独立诊断环境/固件，或串口触发的诊断；扫描并打印每个设备地址，至少应能发现 OLED 的 0x3C 和 MPU6050 的 0x68。扫描使用 `Wire.setPins(4, 5)` / 正确的引脚初始化顺序，不能只打印“找到设备”而漏掉地址；诊断代码也不要长时间阻塞主应用。
5. 串口监视器使用 115200 波特率。若开发板通过 USB Serial/JTAG 提供串口，请正确配置，使我能看到输出；给出编译、烧录、打开串口监视器的具体命令。
6. 如果真机屏幕不亮，不要直接说“完成”。按以下顺序排查并修复到可验证：I2C 是否扫描到 0x3C、SDA/SCL 接线与供电、GND 是否共地、地址、SH1106/SSD1306 型号、U8g2 构造器、I2C 引脚是否真正被使用、初始化顺序、是否调用 flush、对比度/复位等。把最终排查结论和仍然需要我确认的物理问题写清楚。
7. 如果实际连接了 ESP32-C3，请尝试编译、烧录并读取串口日志；如果设备未连接，至少完成固件编译，提供准确的上传/监视命令，并明确说明哪些项目需要我上电确认。

**M4 验收**：固件编译通过；串口可输出扫描结果并能看到 0x3C（有 MPU6050 时看到 0x68）；真机显示两只可自动眨眼的眼睛；主循环没有 `delay()`；没有把 PC/SDL 代码编入固件。

### M5：按键、MPU6050 与非阻塞主循环整合

1. **按键**：使用 OneButton，引脚 GPIO3，内部上拉、低电平有效，启用消抖。单击回调的最终行为统一为“喂食/互动”：调用 `feed_pet(&pet)`（饥饿值 +30、上限 100，并立即 `Anim_Play(ANIM_HAPPY)`），不要在回调里重复再调一次 `Anim_Play`，以免动画被重置。真机端不新增双击/长按等未约定手势；`ANIM_ANGRY` 仍保留在动画引擎中。`button.tick()` 必须放入主循环，且不能被屏幕刷新或传感器读取长时间阻塞。
2. **MPU6050**：通过 I2C 读取 X、Y 轴加速度。实现一阶低通滤波抑制手部高频抖动（如 `filtered = α * new + (1-α) * old`，α 作为常量便于调节）；进行必要的静止零点校准/基准处理，使静止时偏移接近 0；把处理后的数据映射为 `-20` 到 `+20` 像素的 `x_offset`、`y_offset`，按实际传感器方向配置轴映射，使左右/上下倾斜方向与眼睛移动方向一致。
3. **整合主循环**：按顺序在 `loop()` 中完成传感器读取、`button.tick()`、`pet_update(&pet)`、把 IMU 偏移传给 `Anim_Update(x_offset, y_offset)`；启动时初始化宠物数据（没有硬件持久化时使用默认值）。保证 `Anim_Update` 负责动画推进与刷新，`button.tick()` 和传感器读取都在同一非阻塞循环中得到执行。
4. 整个固件通篇检查并删除会阻塞主循环的 `delay()`、空等循环和无限循环。若框架需要避免看门狗复位，可以使用不推进动画时序的让出方式，并在 README 说明；不允许用固定延时来驱动眼睛动画。
5. 验证：
   - 按键单击能立刻打断眨眼并显示开心；一次按键只触发一次喂食/开心；
   - 静止时眼睛基本居中，左右/上下倾斜时眼睛跟随，抖动被滤波；30° 左右倾斜对应接近 ±20 像素的偏移（具体手感以后续实机调整）；
   - 连续运行时不卡顿，眨眼仍会自动发生，按键和倾斜能随时打断表情；
   - 串口错误处理不会刷屏或阻塞。
   - 若 IMU 未接、读数失败或初始化失败，应安全回到中心偏移并在串口报告，不得崩溃或让主循环停住。

**M5 验收**：按键、IMU、宠物逻辑、动画四者整合到同一个非阻塞主循环；代码检查无阻塞延时；编译通过；有设备时完成烧录并记录串口/显示结果。

### M6：测试、文档与最终交付

1. 至少提供并运行主机端自动测试，覆盖：
   - 宠物存档/读档：文件缺失、正常文件、损坏文件、默认值；
   - 离线衰减：不足 1 小时、整数小时、多小时、归零下限、时钟回拨、重复调用幂等；
   - 喂食：+30、上限 100、立即触发 HAPPY 且不会立刻被 pet_update 覆盖；
   - 饥饿状态切换与动画打断；正常眨眼不被每帧重置；
   - 可选：用注入的假 HAL 时钟验证动画时间片状态。
2. 执行静态自检：搜索共享代码和循环，确认没有 Adafruit 头文件、没有 PC 专属代码进入固件、没有 `delay` / `SDL_Delay` / `vTaskDelay` 等阻塞调用（必要的硬件库内部实现除外，需说明）。
3. 编写 README，至少包含：项目结构、依赖与 `third_party` 放置方式、PC 端构建运行、ESP32-C3 构建烧录/串口监视、按键与接线图、I2C 引脚和地址、操作说明、第三方库、已知限制、故障排查。
4. 最终给我一份简短交付报告：修改/新增了哪些文件；PC 和固件各自如何构建运行；“已自动验证”的测试结果和命令输出；“需要我目视/实机验证”的清单；如果某项无法验证，说明具体原因和下一步命令。不要把未验证的项目写成已完成。

**最终验收清单**：
- [ ] `-DOLED_SIM_FETCH_DEPS=OFF` 下 PC 项目能配置、编译并运行 `oled_sim.exe`。
- [ ] 128×64 黑底窗口出现；使用 U8g2；无残留的临时方块。
- [ ] WASD 可控制眼睛；自动眨眼持续；空格喂食并开心；回车生气。
- [ ] RoboEyes 风格眼睛已移植到 U8g2，工程中无 Adafruit GFX 依赖。
- [ ] 宠物逻辑、喂食、存档读档、离线衰减符合规则并通过测试。
- [ ] ESP32-C3 固件编译通过，使用 SH1106 构造器，I2C 扫描可见 0x3C（及 0x68）。
- [ ] OneButton（GPIO3）、MPU6050 重力跟随已整合进非阻塞主循环。
- [ ] 主循环及动画、宠物更新中不存在阻塞式延时。
- [ ] README 和最终验证报告完整，明确区分已自动验证与需人工确认的项目。

## 六、参考代码（只作为行为参考）

下面是我原项目采用的 FluxGarage RoboEyes 示例。它的初始化参数和调用方式可用来理解眼睛行为，但最终实现必须去掉 Adafruit 依赖并重写为 U8g2。不要把这段代码直接当作可编译依赖。

```cpp
// FluxGarage RoboEyes example (Adafruit SH1106G / Adafruit GFX)
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SH110X.h>

#define i2c_Address 0x3c
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1

Adafruit_SH1106G display = Adafruit_SH1106G(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
#include <FluxGarage_RoboEyes.h>
RoboEyes<Adafruit_SH1106G> roboEyes(display);

void setup() {
  Serial.begin(9600);
  delay(250);
  display.begin(i2c_Address, true);

  roboEyes.begin(SCREEN_WIDTH, SCREEN_HEIGHT, 100);

  // 自动眨眼、空闲随机视线
  roboEyes.setAutoblinker(ON, 3, 2);
  roboEyes.setIdleMode(ON, 2, 2);

  // 眼睛形状参数（默认参考值）
  // roboEyes.setWidth(36, 36);
  // roboEyes.setHeight(36, 36);
  // roboEyes.setBorderradius(8, 8);
  // roboEyes.setSpacebetween(10);

  // 情绪、位置、好奇心、闪烁、一次性动画等 API
  // roboEyes.setMood(DEFAULT);  // TIRED / ANGRY / HAPPY / DEFAULT
  // roboEyes.setPosition(DEFAULT); // N / NE / E / SE / S / SW / W / NW / DEFAULT
  // roboEyes.setCuriosity(ON);
  // roboEyes.setHFlicker(ON, 2);
  // roboEyes.setVFlicker(ON, 2);
  // roboEyes.anim_confused();
  // roboEyes.anim_laugh();
}

void loop() {
  roboEyes.update();
  // 不要使用 delay()，否则动画会卡顿
}
```

