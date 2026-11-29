# VSCF-Pro 变更记录

## 2026-11-29｜将英文目录名称统一改为中文
- `gallery-thumbnails/` 更名为 `图鉴预览图/`。
- `profiles/` 更名为 `风格档案库/`。
- `templates/` 更名为 `通用模板/`。
- `workflows/` 更名为 `工作流程/`。
- 同步更新系统入口、架构文档、跨平台指南、风格图鉴、风格提取工作流和风格档案索引中的目录路径。
- 保留所有 `README.md` 文件名、STYLE编号、档案内容、模板内容、工作流内容及四张图鉴预览图。

## 2026-11-29｜将图鉴迁移至模块根目录并删除 reference-images
- 将 `REFERENCE_GALLERY.md` 从 `reference-images/` 移至 VSCF-Pro 模块根目录。
- 将四张STYLE预览缩略图移至模块根目录的 `gallery-thumbnails/`。
- 删除旧 `reference-images/` 文件夹及其中的索引、STYLE子目录说明文件和缩略图副本。
- 更新 README、MASTER SYSTEM PROMPT、START_HERE、系统架构、风格提取工作流和 profiles 索引中的路径。
- 后续新克隆源例图仍自动生成预览并写入根目录图鉴；仓库默认不保存原始全分辨率图片，跨主题测试图仍归入对应档案的 validation。

## 2026-11-29｜设定克隆源例图自动生成预览并更新总览图鉴
- 更新 MASTER SYSTEM PROMPT、风格提取工作流、启动入口和模块README。
- 用户将图片明确作为克隆源例图提交且STYLE ID确定后，自动生成JPEG预览缩略图并写入 `reference-images/gallery-thumbnails/`。
- 自动将预览嵌入 `reference-images/REFERENCE_GALLERY.md` 对应STYLE条目；新增例图按序号递增，不覆盖旧图。
- 明确预览图自动入图鉴与原始高清图归档是两项不同操作；原图归档仍遵循用户确认的来源、使用权限和存储范围。
- 明确生成测试图不得进入原始参考例图库。

## 2026-11-29｜新增 STYLE_001—STYLE_004 原始参考例图总览页
- 新增 `reference-images/REFERENCE_GALLERY.md`，在一个 GitHub 页面集中查看四个STYLE档案的例图预览、编号、风格名称、原始尺寸和档案链接。
- 新增 `reference-images/gallery-thumbnails/` 下四张对应STYLE编号的轻量预览图。
- 更新 `reference-images/README.md`，将总览页设为快速浏览入口。
- 预览图来自此前上传的原始参考图；为便于仓库页面快速加载，缩略图压缩为小尺寸JPEG。
- 本次提交包含预览图，不包含四张原始全分辨率PNG；高清原图仍需单独上传到各自STYLE子目录。

# VSCF-Pro 变更记录

## 2026-11-29｜新增按STYLE编号关联的参考例图库
- 在模块根目录新增 `reference-images/`，用于存放原始被克隆例图，与 `profiles/` 风格档案库分开管理。
- 为 STYLE_001 至 STYLE_004 建立与档案编号一一对应的图片子目录。
- 新增参考例图库索引和各STYLE目录说明，统一图片命名规则：`STYLE_xxx_参考例图_01.png`。
- 明确原始参考例图与跨主题生成测试图分开存放；测试输出仍归入对应档案的 `validation/`。
- 同步更新模块 README、启动入口、系统架构、MASTER SYSTEM PROMPT、风格提取工作流和 profiles 索引。
- 本次提交仅建立目录、索引和归档规则，不自动复制历史图片；实际图片需按来源和使用权限确认后再归档。

## 2026-11-29｜新增 STYLE_003 与 STYLE_004 风格档案
- 新增 STYLE_003「暖赭金与深青绿叙事厚涂插画」，保留永久编号 STYLE_003_DeepTeal_Ochre_Painterly_Narrative。
- 新增 STYLE_004「极简肌理纸片拼贴插画」，profile_id 为 STYLE_004_Minimalist_Textured_Paper_Cut_Collage。
- 两个档案均新增 style-profile.json、中文JSON提示词、英文JSON提示词、中文简易提示词、自然语言提示词和跨主题验证记录。
- STYLE_003 记录「传统工艺」与「古老建筑与人物」两项9:16迁移测试。
- STYLE_004 记录「城市自行车」与「水果静物」两项迁移测试。
- 两个档案状态登记为 tested；尚不标记 stable。
- 更新 profiles/README.md 与模块 README 目录树。
- 原始参考图和生成测试图未复制到仓库；验证目录保存测试主题、文件名、尺寸（已知时）和视觉观察。

## 2026-11-26｜通用JSON模板文件中文命名
- 将 style-profile.template.json 重命名为 01_风格档案创建模板_STYLE_PROFILE.json。
- 将 theme-input.template.json 重命名为 02_主题迁移输入模板_THEME_INPUT.json。
- 保留两个模板原有JSON字段和功能区别，不将通用模板绑定到单一STYLE档案。
- 更新模块README目录树，并补充两个模板的职责说明。

## 2026-11-26｜风格档案目录中文命名
- 将 STYLE_001_Luminous_Painterly_Fantasy/ 重命名为 STYLE_001_明亮通透的幻想环境绘画/。
- 将 STYLE_002_Conceptual_Red_Editorial/ 重命名为 STYLE_002_高对比红色概念摄影海报/。
- 保留STYLE_001、STYLE_002永久编号及原有JSON档案内容，不修改风格DNA。
- 同步更新模块README目录树和风格档案命名规则。

## 1.0｜审核版
- 建立VSCF-Pro独立视觉风格克隆模块。
- 建立启动入口、超级系统提示词、架构文档、JSON Schema、跨平台指南和标准口令。
- 建立风格提取、主题迁移、主题扩展、风格校验四个工作流。
- 建立风格档案模板与主题输入模板。
- 纳入STYLE_001和STYLE_002两个单图初步提取示例。
- 两个示例档案均标记为provisional，尚未通过跨主题稳定性验证。
