# STYLE Library｜风格档案库-提示词Json

本目录保存经过 VSCF-Pro 提取的独立 STYLE DNA。每个风格档案使用永久编号和中文风格名称，便于直接从目录名识别风格。

## 命名规则

统一采用「STYLE编号_中文风格名称」格式。STYLE编号是唯一身份ID，不因中文名称调整而改变。

本目录只保存风格档案、四种提示词和验证记录。对应的参考图预览统一展示在模块根目录的 `风格参考图鉴.md`，缩略图保存在 `图鉴预览图/`。

## 档案结构

~~~text
STYLE_XXX_中文风格名称/
├── 风格档案.json
├── 中文提示词.json
├── 英文提示词.json
├── 中文简易提示词.md
├── 自然语言提示词.md
└── 验证记录/
    └── 跨主题测试记录.md
~~~

## 已收录风格

| STYLE ID | 中文名称 | 英文名称 | 状态 | 识别锚点 |
|---|---|---|---|---|
| STYLE_001 | 明亮通透的幻想环境绘画 | Luminous Painterly Fantasy Illustration | provisional | 蓝绿明亮调、柔和自然光、空气透视、层叠空间、数字绘画笔触 |
| STYLE_002 | 高对比红色概念摄影海报 | High-Contrast Red Conceptual Editorial Poster | provisional | 红色主导、俯视摄影、强方向性阴影、非对称现代主义排版 |
| STYLE_003 | 暖赭金与深青绿叙事厚涂插画 | Warm Ochre & Deep Teal Painterly Narrative Illustration | tested | 深青绿与暖赭金、方向性暖光、斜俯视层叠空间、几何化厚涂 |
| STYLE_004 | 极简肌理纸片拼贴插画 | Minimalist Textured Paper-Cut Collage Illustration | tested | 钴蓝纸纹背景、有机几何剪纸、纯色色块、全画面纸张颗粒、大留白 |

## 档案状态

- provisional：初步提取，尚未完成跨主题测试。
- reviewed：关键字段已由用户审核。
- tested：已完成实际生成和至少两个不同主题的初步迁移测试。
- stable：在多参考图、多主题及适用模型条件下完成更充分的稳定性验证。

## 管理规则

1. 每种风格独立编号，不同风格不得合并。
2. 主题变化不创建新风格ID。
3. 核心 DNA 变化时升级档案版本并记录原因。
4. 四种提示词必须从同一份风格档案派生。
5. 参考图预览由模块根目录的 `风格参考图鉴.md` 统一管理，缩略图保存在 `../图鉴预览图/`，文件名必须包含对应STYLE ID。仓库默认不保存原始全分辨率参考图。
6. 测试输出和评估记录存放在对应档案的 `验证记录/`，不与原始参考例图混放。
7. 文件夹名称采用「STYLE编号_中文风格名称」；修改中文名称不得改变 STYLE ID 或风格 DNA。


## VSCF-Pro四版本交付完整性
STYLE_001—STYLE_004统一提供四种同源提示词：中文JSON、英文JSON、中文简易提示词、自然语言提示词。STYLE_001和STYLE_002原先只有风格档案文件，本次依据既有STYLE DNA补齐四版本提示词；没有修改其原始风格恒定项，也没有把`provisional`状态升级为`tested`或`stable`。
