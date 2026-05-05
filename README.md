# bearing-docs

> 轴承工艺文件、标准规范与模板库 | Bearing Process Documents, Standards & Templates
>
> 本仓库用于集中管理轴承生产相关的工艺文件、检测标准、SOP模板及技术报告，以 Markdown 格式存储，便于 Claude AI 直接读取和引用。
>
> ---
>
> ## 📁 目录结构
>
> ```
> bearing-docs/
> ├── sop/                        # 标准作业程序（SOP）
> │   ├── process-validation/     # 工艺验证 SOP
> │   ├── inspection/             # 检测操作 SOP
> │   └── assembly/               # 装配工艺 SOP
> ├── standards/                  # 技术标准与规范
> │   ├── nitride/                # 氮化层检测标准
> │   ├── dimension/              # 尺寸公差标准
> │   ├── surface/                # 表面质量标准
> │   └── life/                   # 寿命评估标准（ISO 281等）
> ├── reports/                    # 报告模板
> │   ├── inspection-report/      # 检测报告模板
> │   ├── calculation-report/     # 校核计算报告模板
> │   └── validation-report/      # 工艺验证报告模板
> ├── technical/                  # 技术资料
> │   ├── materials/              # 材料技术规格
> │   ├── lubrication/            # 润滑脂技术资料
> │   └── equipment/              # 设备技术参数
> └── knowledge-base/             # 知识库（供 Claude 引用）
>     ├── faq.md                  # 常见问题与解答
>     ├── glossary.md             # 专业术语表
>     └── best-practices.md       # 最佳实践经验
> ```
>
> ---
>
> ## 🤖 配合 Claude AI 使用
>
> ### 最佳实践
> 将本仓库同步到 **Claude Projects** 后，Claude 可以：
>
> - 直接引用仓库中的 SOP 文档回答操作规范问题
> - - 基于标准参数进行精准的技术计算
>   - - 使用报告模板自动生成格式化文档
>     - - 从知识库中检索历史经验和最佳实践
>      
>       - ### 文档编写规范
>       - - 所有文档使用 **Markdown 格式**，便于 Claude 解析
>         - - 关键参数用表格呈现，便于结构化读取
>           - - 每份文档顶部包含元信息（版本、日期、适用范围）
>            
>             - ---
>
> ## 📋 文档索引
>
> | 文档类型 | 数量 | 最近更新 |
> |----------|------|----------|
> | SOP 文件 | 0 | - |
> | 技术标准 | 0 | - |
> | 报告模板 | 0 | - |
> | 技术资料 | 0 | - |
> | 知识库条目 | 0 | - |
>
> ---
>
> ## 🔗 关联仓库
>
> - [bearing-tools](https://github.com/Evan2026AI/bearing-tools) — 工程计算与分析工具脚本库
>
> - ---
>
> *本仓库由 Claude AI 协助规划与维护*
