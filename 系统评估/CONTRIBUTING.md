# 贡献指南

感谢您对本项目的关注！本指南帮助您有效地参与项目开发。

## 📋 如何开始

### 1. 阅读核心文档

在开始开发前，请阅读：
- [.github/copilot-instructions.md](.github/copilot-instructions.md) - AI编码代理指导
- [README.md](README.md) - 项目概述
- [4-团队共享/260226 团队共享/](4-团队共享/260226%20团队共享/) - 核心架构与规范

### 2. 环境配置

```bash
# 克隆仓库
git clone <repo-url>
cd 系统评估

# 创建Python虚拟环境（如需）
python -m venv .venv
.\.venv\Scripts\Activate.ps1  # Windows PowerShell
source .venv/bin/activate      # Linux/Mac

# 安装依赖（如有）
pip install -r requirements.txt
```

## 🎯 工作流程

### 添加新功能

遵循以下五步流程：

1. **需求文档** (`5-阶段合集/` 中按日期建立文件夹)
   - 记录用户旅程和功能需求
   - 明确业务价值和技术约束

2. **架构设计** (`4-团队共享/260226 团队共享/` 中新增或更新文档)
   - 数据流图和交互设计
   - 集成点和依赖关系分析
   - 安全影响评估

3. **实现代码**
   - 遵循既有的代码约定
   - 包含注释和文档字符串
   - 考虑向后兼容性

4. **测试验证** (`3-功能测试/` 中创建Jupyter Notebook)
   - 数据schema验证
   - 功能测试脚本
   - 性能基准测试（如需）

5. **文档更新**
   - 更新 [1-SQL探查编辑器PRD.md](4-团队共享/260226%20团队共享/1-SQL探查编辑器PRD.md)
   - 更新相关的架构文档
   - 保持README.md同步

### 提交代码

#### 提交信息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type（必须）**：
- `docs:` - 文档
- `feat:` - 新功能
- `fix:` - 缺陷修复
- `refactor:` - 代码重构
- `test:` - 测试相关
- `chore:` - 构建、依赖等杂项

**Scope（可选）**：
- `sql-editor` - SQL编辑器相关
- `security` - 安全相关
- `data-schema` - 数据schema
- `policy` - 策略相关

**Examples**：
```bash
git commit -m "docs(security): 新增OPA策略示例"
git commit -m "feat(sql-editor): 实现SQL语法高亮"
git commit -m "fix(data-schema): 修复医疗表外键约束"
```

## 📁 文件组织

### 阶段工作 (`5-阶段合集/`)

按**日期**建立文件夹管理阶段性工作：

```
5-阶段合集（0212）/
├── 0126 SQL编辑器/        ← 日期：2026-01-26
│   ├── 需求清单.md
│   ├── 编辑器规格/
│   └── 0122 禅道需求/
├── 0128 合约策略/         ← 日期：2026-01-28
├── 0201 模拟数据/         ← 日期：2026-02-01
│   ├── cardio_risk_prediction.ipynb
│   ├── medical_data.csv
│   └── sql脚本/
└── 0219 PRD标准化/        ← 日期：2026-02-19
    ├── 安全需求设计.md
    ├── 关键组件.md
    └── images/
```

**命名规范**：
- 文件夹：`MMDD <主题>/` 或 `MMDD 中文名称/`
- 文件：`<类型>_<日期>_<状态>.md` 或 `<内容>_<日期>.ipynb`

### 稳定内容 (`4-团队共享/260226 团队共享/`)

将成熟的、长期有效的文档放在这里：

```
4-团队共享/260226 团队共享/
├── 1-SQL探查编辑器PRD.md           ← 产品规范
├── 2-数据沙箱与安全策略分析文档.md ← 安全架构
├── 3-数据沙箱系统-合约策略...md    ← 合约整合
├── 4-ODRL与OPA策略模型对比...md    ← 政策比较
├── 7-sql-editor-components...md    ← UI规范
└── sql脚本/                        ← 数据库脚本
    ├── README.md
    ├── 01_create_database.sql
    ├── 02_insert_sample_data.sql
    └── sql_0228/
```

## 📊 数据和Schema

### 创建新Schema

1. **SQL脚本** (`4-团队共享/260226 团队共享/sql脚本/`)
   ```sql
   -- 命名：<table_name>_schema_<date>.sql
   -- 包含：CREATE TABLE, FK约束, INDEX, 时间戳字段
   CREATE TABLE patients (
       id INT PRIMARY KEY,
       name VARCHAR(100),
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   );
   ```

2. **数据字典** (配套.md文件)
   - 字段定义、数据类型、约束
   - 业务含义、隐私分类
   - 例子：参考 [cardiovascular_patient_2024.csv](5-阶段合集（0212）/0201%20模拟数据/cardiovascular_patient_2024.csv) 的元数据说明

3. **样本数据** (CSV或INSERT)
   - 测试用例覆盖
   - 边界条件
   - 隐私脱敏

### 创建Jupyter验证

```python
# 文件命名：<model>_<date>_<status>.ipynb
# 例如：Medical_0228_good.ipynb

import pandas as pd
import numpy as np

# 1. 数据加载
df = pd.read_csv('medical_data.csv')

# 2. Schema验证
# 检查列类型、空值、约束
assert df['id'].dtype == 'int64'
assert df['created_at'].dtype == 'datetime64[ns]'

# 3. 统计分析
df.describe()

# 4. 数据可视化
df.hist()

# 5. 文档化结果（在Markdown单元格中）
```

## 🔐 安全审查

所有涉及数据访问、权限控制、隐私保护的改动需要：

- [ ] 阅读 [安全需求设计.md](5-阶段合集（0212）/0219%20PRD标准化/安全需求设计.md)
- [ ] 更新 [2-数据沙箱与安全策略分析文档.md](4-团队共享/260226%20团队共享/2-数据沙箱与安全策略分析文档.md) 中的威胁模型（如需）
- [ ] 检查RBAC权限模型是否完整
- [ ] 验证OPA策略规则（如涉及）
- [ ] 记录数据脱敏逻辑

### 审计日志检查清单

确保记录了：
- **WHO**: 操作者身份/角色
- **WHAT**: 具体操作（查询SQL、修改权限等）
- **WHEN**: 时间戳
- **WHERE**: 数据位置/表名
- **WHY**: 操作原因/业务场景

## 📝 文档标准

### 文档结构

```markdown
# 文档标题

## 📋 文档信息

| 项 | 内容 |
|-----|-----|
| 名称 | ... |
| 版本 | v1.0.0 |
| 日期 | 2026-03-02 |
| 关联 | ... |

## 目录

1. [部分一](#部分一)
2. [部分二](#部分二)

## 部分一

### 1.1 小节

### 1.2 小节

## 部分二

---

**最后更新**: 2026-03-02 | **作者**: ... | **状态**: 审核中/已发布
```

### 代码示例

在文档中引用代码示例时：

```markdown
**SQL Example**:
\`\`\`sql
SELECT * FROM patients WHERE age > 18;
\`\`\`

**Python Example**:
\`\`\`python
import pandas as pd
df = pd.read_csv('data.csv')
\`\`\`

**TypeScript Example**:
\`\`\`typescript
interface Query {
  sql: string;
  params: Record<string, any>;
}
\`\`\`
```

### 参考链接

使用相对路径引用项目内的文件：
```markdown
[文件名](相对路径)
[SQL探查编辑器PRD](4-团队共享/260226%20团队共享/1-SQL探查编辑器PRD.md)
```

## 🔍 Code Review检查点

提交PR前自检：

- [ ] 遵循提交信息格式
- [ ] 代码注释清晰，函数有文档字符串
- [ ] 没有调试打印或注释掉的代码
- [ ] 破坏性修改有清晰说明
- [ ] 文档已同步更新
- [ ] 没有敏感信息（密钥、密码等）

## 🚀 发布流程

1. **准备Release分支** (如需)
   ```bash
   git checkout -b release/v1.0.0
   ```

2. **更新版本号**
   - 文档的版本字段
   - 更新日期

3. **创建提交**
   ```bash
   git commit -m "chore: release v1.0.0"
   ```

4. **创建Tag**
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   ```

5. **推送代码**
   ```bash
   git push origin master
   git push origin v1.0.0
   ```

## ❓ 常见问题

### Q: 我应该把新文档放在哪里？
**A**: 
- **阶段性工作**（如需求、设计迭代）→ `5-阶段合集/` 中按日期建文件夹
- **稳定成熟的内容**（如PRD、架构文档）→ `4-团队共享/260226 团队共享/`

### Q: 如何处理医疗敏感数据？
**A**: 参考 [2-数据沙箱与安全策略分析文档.md](4-团队共享/260226%20团队共享/2-数据沙箱与安全策略分析文档.md) 中的敏感字段识别与脱敏章节。使用样本数据或脱敏后的数据进行开发测试。

### Q: OPA策略应该怎么写？
**A**: 参考 [4-ODRL与OPA策略模型对比分析.md](4-团队共享/260226%20团队共享/4-ODRL与OPA策略模型对比分析.md)。遵循CNCF标准的Rego语法。

### Q: 如何验证我的改动？
**A**: 在 `3-功能测试/` 中创建Jupyter Notebook，包含数据导入、Schema验证、统计分析三个阶段。

## 📞 联系方式

- **主要维护者**: fushsh (fushanshan092@gmail.com)
- **报告Bug**: 在相应的阶段文件夹中创建Issue
- **建议功能**: 先在 `5-阶段合集/` 中创建需求文档讨论

---

**感谢您的贡献！** 🙏
