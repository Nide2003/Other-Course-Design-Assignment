# Other Course Design Assignments

除「智能茶仓」外的其他课程设计 / 仿真作业合集。每个项目单独一个根目录，内部按 `源码 / 仿真 / 文档 / 图片` 分类，点进各项目 README 查看详细说明。

| 编号 | 项目 | 课程 / 类型 | 工具与技术 | 主要内容 |
| --- | --- | --- | --- | --- |
| 01 | [PIR_Human_Detection](PIR_Human_Detection/) | 传感器课程设计 · 电路仿真 | LTspice、AD8601 运放、1N5819 | 热释电红外人体检测系统：两级带通放大 + 窗口比较 + 二极管或 + RC 保持，输出 DOUT 触发波形 |
| 02 | [Library-Network-Design](Library-Network-Design/) | 计算机网络课程设计 · 组网 | Cisco Packet Tracer | 图书馆三层网络拓扑：核心层、接入层、出口与无线，含设备配置命令附录 |

## 目录约定

```text
.
├── README.md                          # 本总览
├── PIR_Human_Detection/               # 01 传感器课设
│   ├── README.md
│   ├── LTspice/                       # .asc 原理图、.plt 波形配置、.raw 仿真结果
│   ├── docs/                          # 设计说明 docx、原理/波形矢量 PDF
│   └── images/                        # 报告插图与波形解析 PNG
└── Library-Network-Design/            # 02 计网课设
    ├── README.md
    ├── 图书馆.pkt                     # Packet Tracer 拓扑工程
    └── 代码附录.txt                   # S-Core / S1~S3 / R1 / ISP 配置命令
```

> 仓库为个人课程作业归档，仅供学习参考；已隐去成员姓名与学号。