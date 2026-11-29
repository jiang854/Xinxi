# VSCF-Pro｜视觉风格克隆系统

**版本：** 1.2（参考例图库）  
**英文名称：** Visual Style Cloning Framework — Professional  
**模块定位：** Xinxi 知识库中的独立视觉风格提取、结构化建模、主题迁移与提示词复用工具。

## 1. 模块目标

VSCF-Pro 将参考图中的可观察视觉规律转化为可复用的风格档案（Style DNA），并将风格规则与主题内容分离。系统支持：

- 单图或多图风格分析；
- 13个视觉控制系统与叙事身份分析；
- 风格恒定变量、主题变量、应用变量分层；
- 中文JSON、英文JSON、中文简易提示词、自然语言提示词四种输出；
- 风格迁移、主题扩展、主题变更；
- 风格一致性校验与偏差诊断；
- 风格档案编号、版本管理和复用；
- 原始风格参考例图按 STYLE ID 独立归档。

> 核心原则：迁移视觉生成规则，不机械复制参考图中的具体内容。

## 2. 快速入口

第一次使用：阅读 [START_HERE.md](START_HERE.md)。

执行引擎：[MASTER_SYSTEM_PROMPT.md](MASTER_SYSTEM_PROMPT.md)。

系统方法：[SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md)。

跨平台配置：[INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md)。

标准调用口令：[QUICK_COMMANDS.md](QUICK_COMMANDS.md)。

风格档案索引：[profiles/README.md](profiles/README.md)。

参考例图库索引：[reference-images/README.md](reference-images/README.md)。

原始参考例图总览：[reference-images/REFERENCE_GALLERY.md](reference-images/REFERENCE_GALLERY.md)，集中查看各STYLE的预览图。

## 3. 目录结构

~~~text
07-VSCF-Pro视觉风格克隆系统/
├── README.md
├── START_HERE.md
├── MASTER_SYSTEM_PROMPT.md
├── SYSTEM_ARCHITECTURE.md
├── JSON_SCHEMA.json
├── INTEGRATION_GUIDE.md
├── QUICK_COMMANDS.md
├── REPO_INTEGRATION_PATCH.md
├── CHANGELOG.md
├── workflows/
│   ├── 01-风格提取.md
│   ├── 02-主题迁移.md
│   ├── 03-主题扩展.md
│   └── 04-风格校验.md
├── templates/
│   ├── 01_风格档案创建模板_STYLE_PROFILE.json
│   └── 02_主题迁移输入模板_THEME_INPUT.json
├── reference-images/
│   ├── README.md
│   ├── REFERENCE_GALLERY.md
│   ├── gallery-thumbnails/
│   │   ├── STYLE_xxx_参考例图_01.jpg
│   │   └── ...
│   ├── STYLE_001_明亮通透的幻想环境绘画/
│   ├── STYLE_002_高对比红色概念摄影海报/
│   ├── STYLE_003_暖赭金与深青绿叙事厚涂插画/
│   └── STYLE_004_极简肌理纸片拼贴插画/
└── profiles/
    ├── README.md
    ├── STYLE_001_明亮通透的幻想环境绘画/
    │   └── style-profile.json
    ├── STYLE_002_高对比红色概念摄影海报/
    │   └── style-profile.json
    ├── STYLE_003_暖赭金与深青绿叙事厚涂插画/
    │   ├── style-profile.json
    │   ├── prompt-cn.json
    │   ├── prompt-en.json
    │   ├── prompt-simple-cn.md
    │   ├── prompt-natural-language.md
    │   └── validation/cross-theme-tests.md
    └── STYLE_004_极简肌理纸片拼贴插画/
        ├── style-profile.json
        ├── prompt-cn.json
        ├── prompt-en.json
        ├── prompt-simple-cn.md
        ├── prompt-natural-language.md
        └── validation/cross-theme-tests.md
~~~

## 4. 两种通用模板的用途

| 文件 | 用途 | 主要使用时机 |
|---|---|---|
| 01_风格档案创建模板_STYLE_PROFILE.json | 定义风格档案的数据结构，保存STYLE DNA | 提取新风格、创建新的STYLE档案 |
| 02_主题迁移输入模板_THEME_INPUT.json | 输入新主题及生成要求，并指定调用的STYLE ID | 使用已有风格迁移主题、扩展主题系列 |

这两个文件都是系统级通用模板，不分别对应某一个STYLE档案。所有风格档案共用风格档案创建模板；所有主题迁移任务共用主题迁移输入模板。

## 5. 参考例图与测试图管理

- `reference-images/` 按 STYLE ID 保存原始被克隆例图；跨主题生成图不得混入。
- **自动图鉴规则：** 每当用户明确将图片作为新的风格克隆源例图提交，且该图已归属到一个 STYLE ID 后，自动生成轻量预览缩略图，保存到 `reference-images/gallery-thumbnails/`，并将图片嵌入 `reference-images/REFERENCE_GALLERY.md` 对应风格条目；不需要再次询问是否加入图鉴。
- 同一 STYLE 新增多张源例图时，按 `01、02、03...` 递增编号，追加预览和说明，不覆盖已有图鉴条目或缩略图。
- 新 STYLE 建档时，在图鉴中按编号顺序新增风格标题、预览图、图片信息和档案链接。
- 图鉴预览默认生成适合快速浏览的 JPEG 缩略图；原始高清图片格式不因生成预览而改变。
- **预览图自动入图鉴不等于自动归档原始高清图。** 原始图片写入对应 STYLE 源图目录，仍按用户确认的来源、使用权限和存储范围执行。
- 跨主题生成结果及其评估记录继续存放在对应档案的 `validation/` 中。
- 不得把未提供、无法读取或未实际写入仓库的图片伪装成已归档素材；若当前无法生成或提交预览，应明确说明。

## 6. 证据与质量边界

- 单张参考图只能形成初步风格档案，不能证明跨作品稳定性。
- 观察事实、分析推断和待确认信息必须分开记录。
- 评分是辅助诊断，不是客观测量。
- 跨主题稳定性必须通过实际生成结果验证。
- 不同模型的图像生成能力、文字渲染和参数解释不同；统一JSON不代表像素级结果相同。
- tested 表示已完成初步跨主题测试；stable 需要更多参考样本和主题验证，不能由少量测试自动推定。

## 7. 版本原则

- 只更换主题，不修改风格档案版本。
- 修改核心风格DNA，必须升级风格档案版本并记录原因。
- 模型专属参数单独存放，不污染通用风格DNA。
- 四种提示词必须从同一份已确认的风格档案派生。
- STYLE ID 是风格档案、原始参考例图和验证记录之间的稳定关联键；中文名称可调整，但编号不得复用。
