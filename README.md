## 视频链接：
[抖音视频--功能演示及介绍](https://v.douyin.com/dl0PQwpc0vY/)
[抖音视频--英文版](https://v.douyin.com/OBoJNmoA3_g/)
[B站视频--功能演示及介绍](https://www.bilibili.com/video/BV1idp46FEsr?vd_source=f490910edd8377ede51d548e299f52f1)
[B站视频--英文版](https://www.bilibili.com/video/BV1RZp46oEPu?vd_source=f490910edd8377ede51d548e299f52f1)
## 项目简介
**MuMu **是一款融合**情感陪伴**、**离线语音交互**、**双蓝牙控制**与**音乐播放**功能的智能桌面机器人。整机以 STM32F103C8T6 为核心，通过 1.3 英寸 OLED 呈现开心、惊讶、左右张望、无聊和生气等动态眼睛表情，并利用两路 SG90 舵机驱动左右手，完成立正、打招呼、上才艺和稍息等拟人化动作。用户既可以通过 SU-03T 离线语音模块自然下达指令，也可以借助 JDY-31 串口蓝牙实现手机远程控制；M38 蓝牙功放模块搭配左右声道扬声器，还能让 MuMu 直接连接手机播放音乐，使机器人同时具备互动陪伴和桌面蓝牙音箱两种角色。项目采用模块化双 PCB 与铜柱结构，兼具低门槛、易复现和强扩展性，可应用于桌面情感陪伴、青少年编程教育、创客实践和科技展示等场景。
![封面](https://github.com/XiaoYeJIA10/MuMu-Robot-V2.0/blob/main/MuMu%20V2.0%20%E6%8A%96%E9%9F%B3%E5%B0%81%E9%9D%A2.png?raw=true)
![正脸照.jpg](https://image.lceda.cn/oshwhub/pullImage/00066473c8e94836b3ec93e78cd94460.jpg)
## 项目功能
- **①语音交互，MuMu 定位为会看、会听、会动、会回应的低成本互动伙伴**。平时，MuMu 会在 OLED 上随机播放眼睛表情并自然眨眼，使设备具有拟人化的情绪表现。用户通过 SU-03T 发出语音指令后，系统会根据命令实时切换表情并驱动两个 SG90 舵机完成对应动作；（立正时双手向下并显示开心，打招呼时右手摆动并显示惊讶，上才艺时双手快速摇摆并依次显示左右张望和无聊，稍息时双手抬起并显示生气）
- **②蓝牙音乐，M38 蓝牙功放模块则可直接连接手机播放音乐**，使 MuMu 同时成为一台具有左右声道输出的桌面蓝牙音箱。语音识别通道、控制通道和音乐播放通道相互独立，机器人既能执行动作指令，也能播放音乐和语音提示，兼顾陪伴、娱乐和交互功能。
## 组装流程
1. 系统整体框图
![框图.png](https://image.lceda.cn/oshwhub/pullImage/b6843c1d47fc4c58bde4baa4408161e3.png)
2. 焊接成果正反图
正面焊接发光二极管、排针、排母以及接线端子和开关，为了复用STM32、M38、语音模块、蓝牙模块等，节省成本。注意，自锁开关的方向参考我的PCB的丝印，专门画的和实际一样的，便于方向正确
![主控板正面.jpg](https://image.lceda.cn/oshwhub/pullImage/4a3f9e4e149740e899d62cbe52e3eca8.jpg)
反面仅需焊接二极管显示的限流电阻和M38双声道的自恢复保险丝
![主控板背面.jpg](https://image.lceda.cn/oshwhub/pullImage/65b17e052cc848e9a61fdcc25e9dafe2.jpg)
3. 将STM32最小系统板和M38模块插上
 ![主控板.jpg](https://github.com/XiaoYeJIA10/Robot-of-STM32/blob/main/image/%E4%B8%BB%E6%8E%A7%E6%9D%BF.jpg)
4. 配置好语音板
    ①SU-03T模块资料 
![image.png](https://image.lceda.cn/oshwhub/pullImage/04b89a4a2d86400aa8e62c4965a0736c.png)
![语音板.jpg](https://github.com/XiaoYeJIA10/Robot-of-STM32/blob/main/image/%E8%AF%AD%E9%9F%B3%E6%9D%BF.jpg)
![语音板背面.jpg](https://image.lceda.cn/oshwhub/pullImage/504a98529c744f6aaef4b14f295ce6e2.jpg)
    ②实际烧录（采用多合一串口调试器）：
![image.png](https://image.lceda.cn/oshwhub/pullImage/6ce34ea4473047149261c2909cadb6ac.png)
    ③指令与串口对应图
![image.png](https://image.lceda.cn/oshwhub/pullImage/0225db51f0404c6d9f225b8d4734e3b1.png)
    ④具体烧录过程：
打开【MuMu】软件包→【MuMu】语音固件以及烧录工具→语音模块烧录工具→UniOneUpdateTool，选择【MuMu】语音固件以及烧录工具中的镜像文件jx_su_03t_release_update.bin，注意，**文件地址不能包含中文，最好放在电脑桌面，** 开始点击烧录，烧录后不能立马成功，**要拔掉调试器的5V引脚2秒左右重新插上，就会显示开始烧录，** 之后显示成功就可以尝试用唤醒词“你好，MuMU”唤醒了。注意安全起见，烧录时候最好不要双电源供电！
5. 将语音板与主控板连接
![连接.jpg](https://image.lceda.cn/oshwhub/pullImage/12bf591182664d09bbf70d729e522173.jpg)
6. 铜柱连接整体
![铜柱连接.jpg](https://image.lceda.cn/oshwhub/pullImage/5b02c85cc43f4f459e57ba6e7a00ba6c.jpg)
7. 锂电池接入与电量情况
![锂电池接入.jpg](https://image.lceda.cn/oshwhub/pullImage/92d2e68d409a43ad8db0c9a92d375b7a.jpg)
电量正常电压为3.7V及以上
![电量正常情况.jpg](https://image.lceda.cn/oshwhub/pullImage/e3eccb453a9c4179be25d2a824597fd5.jpg)
电量不足时会断电
![电量不足情况.jpg](https://github.com/XiaoYeJIA10/Robot-of-STM32/blob/main/image/%E7%94%B5%E9%87%8F%E4%B8%8D%E8%B6%B3%E6%83%85%E5%86%B5.jpg)
充电指示灯情况
![充电指示灯.jpg](https://image.lceda.cn/oshwhub/pullImage/4b2a8dab9c854af4a0ff64d86199c944.jpg)
8. 蓝牙串口模块连接JDY-31（**此处为串口拓展控制，如不需要可跳过**）
主包使用的软件，仅供参考
![67038c1258575b68ff78ec3c3f9e92f9.png](https://image.lceda.cn/oshwhub/pullImage/75da1ade4fcf44fc96c6e28917b35265.png)
串口蓝牙名称
![5f21fa5b907d080b7d8854c491996eac.png](https://image.lceda.cn/oshwhub/pullImage/36a483a5814e4d3c9cf06905cdc5a5ae.png)
9. 手机蓝牙音乐
**确保 M38 模块与左右声道扬声器正常工作后**，再进行手机蓝牙音乐播放测试。手机蓝牙初始名称是**M38一大串英文**的，后续主包自己修改了蓝牙备注
![微信图片_20261005180426_590_2.png](https://image.lceda.cn/oshwhub/pullImage/04c8cf90d70d4c2a9c04af6992234261.png)
10. 上电效果
先检查 5V 与 3.3V 电源指示灯是否正常。**接线端子左VCC，右GND，千万别反接电源！！！**
## 实物图
![侧颜.jpg](https://image.lceda.cn/oshwhub/pullImage/f9fcad590b3f4603b4f9329c3791bcef.jpg)

## 注意事项
- **OLED 为倒装结构**，驱动初始化必须保持 0xA0 与 0xC0 指令，否则表情和文字都会颠倒。
- **语音模块** USART1 使用**9600**波特率，JDY-31 蓝牙模块 USART3 使用**115200**波特率。
- M38 功放和 SG90 舵机均使用 5V 供电，舵机启动电流较大，建议使用**独立且电流充足**的 5V 电源。
- 舵机**初始角度和立正角度**可在 main.c 中通过四个独立宏调整，防止不同安装方向造成动作反向或卡死。
- 执行长时间动作时，如果收到新的 0x31~0x34 指令，程序会**中断当前动作并执行新命令**。
- **M38** **左右声道扬声器接线**必须区分 L± 与 R±，避免左右声道接反或短路。至于保险丝，主包是为了防止扬声器正负极短接烧坏M38功放，**因为我之前已经烧坏了两块M38模块了，都是因为意外的短接导致的不可逆转的损失，大家一定要做好防护措施。**
## 项目参数
- **主控平台**：STM32F103C8T6，ARM Cortex-M3 内核，采用 Keil MDK 与 STM32 标准外设库开发。
- **显示模块**：1.3 英寸 128×64 OLED，I²C 接口连接 PB8、PB9，用于显示 5 种动态眼睛表情与眨眼动画。
- **语音模块**：SU-03T 离线语音识别模块，USART1 通信，波特率 9600，自带咪头麦克风和 8Ω/0.25W 扬声器。
- **运动模块**：两路 SG90 舵机作为左右手，分别连接 PA2、PA3，由 TIM2 输出 50Hz PWM 控制，PCB 预留 4 路舵机接口。
- **无线控制**：JDY-31 串口蓝牙模块连接 USART3 的 PB10、PB11，波特率 115200，用于手机或上位机指令控制。
- **音频播放**：M38 蓝牙功放模块采用 5V 供电，外接左右声道两个 8Ω/0.25W 扬声器，可直接连接手机播放音乐。
- **电源方案**：使用 3.7V 锂电池，经 5V 充放电一体模块输出稳定 5V，再由 STM32 核心板转换为 3.3V。
- **结构方案**：当前采用两块 PCB 与铜柱组成主体结构

## 原理解析（硬件说明）
- **MuMu **采用**模块化设计**，整体由主控与显示、语音识别、舵机动作、双蓝牙通信、音频播放和电源管理六部分组成。系统以 STM32F103C8T6 为中心，通过 UART 接收语音模块和串口蓝牙模块的指令，通过定时器 PWM 控制两个 SG90 舵机，通过 I²C 驱动 1.3 英寸 OLED 显示表情，并允许 M38 蓝牙功放独立完成手机音乐播放。接收到有效指令后，主程序会先切换表情，再启动对应舵机动作；动作结束或收到新指令时，系统自动回到初始状态并恢复随机表情播放。
- **主控与显示部分**使用 STM32F103C8T6 负责命令解析、表情状态维护、PWM 波形生成和多模块调度。OLED 通过 PB8、PB9 与主控通信，程序采用显存缓冲和局部区域刷新提高动画流畅度。由于 OLED 采用倒装结构，初始化时使用 0xA0 与 0xC0 指令让整块屏幕旋转 180°，无需逐帧修改表情数据。
- **语音交互**由 SU-03T 离线语音模块完成，模块自带咪头和扬声器，用户无需联网即可通过“你好慕木”等唤醒词进入识别状态。识别到“立正、打个招呼吧、上才艺、稍息”等命令后，模块通过 USART1 向 STM32 发送 0x31、0x32、0x33、0x34，主程序据此触发表情与舵机动作。
- **动作系统**使用两个 SG90 舵机模拟左右手，PA2 控制左手，PA3 控制右手，TIM2 的通道 3、通道 4 输出 50Hz PWM 信号。为了同时兼顾 OLED 动画与舵机摆动，程序使用 TIM3 定时中断在后台更新舵机角度，使表情播放和动作控制可以并行执行。左右舵机采用镜像安装和独立角度参数，便于校正旋转方向与初始位置。
- **无线通信与音频播放**采用双蓝牙架构。JDY-31 串口蓝牙负责控制数据传输，连接 USART3，接收手机或上位机的动作指令；M38 蓝牙功放负责音频播放，直接连接手机蓝牙并由 5V 供电，驱动左右声道两个 8Ω/0.25W 扬声器。控制与音频通道相互独立，机器人可以一边执行动作，一边播放手机音乐。
## 软件代码
工程采用 STM32 **标准外设库**开发，代码按主程序、OLED 表情、舵机动作、语音与蓝牙通信等模块划分。完整工程源码见项目附件，核心命令调度逻辑如下：
```
#define MUMU_CMD_UPRIGHT  0x31
#define MUMU_CMD_GREET    0x32
#define MUMU_CMD_TALENT   0x33
#define MUMU_CMD_REST     0x34

while (1)
{
    Command = BlueTooth_GetCommand();

    if (Command == MUMU_CMD_UPRIGHT)
    {
        MuMu_MoveArmsDown();
        MuMuFace_ShowHappyOnce();
        Servo_ReturnToInit();
    }
    else if (Command == MUMU_CMD_GREET)
    {
        Servo_StartRightWave(MUMU_RIGHT_ARM_INIT_ANGLE,
                             MUMU_GREET_LOW_ANGLE,
                             MUMU_GREET_HALF_PERIOD_MS,
                             MUMU_GREET_TOTAL_MS);
        MuMuFace_ShowSurprisedOnce();
        Servo_ReturnToInit();
    }
    else if (Command == MUMU_CMD_TALENT)
    {
        Servo_StartBothSwing(180.0f, 0.0f, 250, 4000);
        MuMuFace_ShowLookAroundOnce();
        MuMuFace_ShowBoredOnce();
        Servo_ReturnToInit();
    }
    else if (Command == MUMU_CMD_REST)
    {
        Servo_StartBothHold(120.0f, 2000);
        MuMuFace_ShowAngryOnce();
        Servo_ReturnToInit();
    }

    MuMuFace_PlayRandomEmotion();
}
```

## 附录：
**元件清单（大家根据自己需求选购）**   
仅供参考，有自己想法的朋友也可以调整
![微信图片_20261005221207_603_2.png](https://image.lceda.cn/oshwhub/pullImage/e2be3df562ce42ad9d66fa098bbb4a8b.png)


![微信图片_20261005221208_604_2.png](https://image.lceda.cn/oshwhub/pullImage/734f1c3296ff499398ed62e2d278cf34.png)

![微信图片_20261005221209_605_2.png](https://image.lceda.cn/oshwhub/pullImage/76df6c02d5cc4de9b122c064929df518.png)

![微信图片_20261005221210_606_2.png](https://image.lceda.cn/oshwhub/pullImage/37559db2ee89401bb650f07487bfe795.png)

![微信图片_20261005221210_607_2.png](https://image.lceda.cn/oshwhub/pullImage/f29c0981f34c4b27bf4bc310c806f51f.png)

![微信图片_20261005221211_608_2.png](https://image.lceda.cn/oshwhub/pullImage/c072748c7f10471fbd4be782dfc3fa07.png)

![微信图片_20261005221212_609_2.png](https://image.lceda.cn/oshwhub/pullImage/fb2369c2966e418c98a832c05dcc1ea3.png)

![微信图片_20261005221212_610_2.png](https://image.lceda.cn/oshwhub/pullImage/a75d14492c654df9a18ab136e3cfeac7.png)

![微信图片_20261005221213_611_2.png](https://image.lceda.cn/oshwhub/pullImage/cbbaaa3a7be74db9bdc2683a4a22954c.png)

![微信图片_20261005221214_612_2.png](https://image.lceda.cn/oshwhub/pullImage/be8e02c14acc4079bc5d6ca1d4444ff8.png)

![微信图片_20261005221215_613_2.png](https://image.lceda.cn/oshwhub/pullImage/8cc852b2ba3b4ac6a0da444e84360845.png)

**非必须元件，以下元件是博主复用电赛的，有以后想打电赛的朋友们可以考虑入手，这都是经常用到的**

![微信图片_20261005221215_614_2.png](https://image.lceda.cn/oshwhub/pullImage/cd9e6856d89e479dbac4502f97fa9bd3.png)

![微信图片_20261005221216_615_2.png](https://image.lceda.cn/oshwhub/pullImage/c8fde7167c1540faaa78b4bd9f7c2424.png)

![微信图片_20261005221217_616_2.png](https://image.lceda.cn/oshwhub/pullImage/cc206800204148a3bed18e629c7e2ef1.png)

![微信图片_20261005221218_617_2.png](https://image.lceda.cn/oshwhub/pullImage/c501e17fa96d4d16ab2207bac4cfe704.png)

![微信图片_20261005221218_618_2.png](https://image.lceda.cn/oshwhub/pullImage/b95c3293560b4ddfb2f003ac30a104da.png)

![微信图片_20261005221219_619_2.png](https://image.lceda.cn/oshwhub/pullImage/661d4b575ad14331b739ca0b1ca255fd.png)

## 结语
**教程制作不易，内容或许有不足，但也请大家能够发表意见，提出批评！我是硬件小烨JIA，感谢您抽出宝贵的时间看到这里，谢谢！**
