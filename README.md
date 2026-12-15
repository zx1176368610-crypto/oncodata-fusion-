# OncoData Fusion
## 肿瘤多源数据整合与治理平台 （原创作者：郑鑫）
**Oncology Multi-source Data Integration & Governance Platform**

OncoData Fusion 是一个面向肿瘤科研与药物研发场景设计的数据整合与治理平台原型，主要用于演示不同来源的肿瘤相关数据如何经过字段映射、数据标准化、质量检查和关联整合，形成结构统一、便于后续分析的数据集。

项目围绕肿瘤研究中常见的多源异构数据管理问题展开，覆盖临床信息、病理信息、基因检测、样本资源、肿瘤模型及药物实验等数据类型。

本项目以实际业务流程为参考，构建了一个可交互的前端演示系统。

---

## 1. Project Background | 项目背景

在肿瘤科研和药物研发过程中，数据通常来自不同系统和研究环节，例如：

- 临床数据：患者基本信息、诊断信息及临床特征。
- 病理数据：组织类型、病理诊断及分子病理信息。
- 基因数据：基因变异、检测结果及相关分子指标。
- 样本数据：组织样本、血液样本及样本保存信息。
- 肿瘤模型数据：PDC、PDO 和 PDX 等模型信息。
- 药物实验数据：药物处理条件、实验结果及敏感性指标。

不同来源的数据可能存在字段名称不一致、数据格式不同、关键字段缺失、编号重复以及关联关系不明确等问题。

这些问题会增加数据整理、跨来源整合和后续分析的工作量。

OncoData Fusion 希望通过一个统一的工作界面，演示多源数据从导入到标准化，再到质量检查和整合导出的基本流程。

## 2. Project Objectives | 项目目标

本项目主要围绕以下目标进行设计：

1. **Multi-source Data Integration**：支持不同来源的数据导入与统一管理。
2. **Data Standardisation**：通过字段映射，将不同来源的字段转换为统一的数据结构。
3. **Data Quality Control**：识别关键字段缺失、重复编号及日期格式异常等基础数据质量问题。
4. **Data Relationship Management**：演示患者、病理、基因、样本及肿瘤模型之间的基础关联检查。
5. **Data Export**：支持将标准化数据及质量检查结果导出为 CSV 文件，便于后续分析与使用。

## 3. Core Modules | 核心功能模块

### 3.1 Data Overview | 数据总览

集中展示当前演示数据的基本情况，包括数据记录数量、数据类型及质量检查概况。

### 3.2 Data Import | 数据导入

支持导入 CSV 格式的数据文件，并读取不同来源的数据字段。

系统同时提供示例数据，方便快速了解不同数据类型的组织方式。

### 3.3 Field Mapping | 字段映射

针对不同数据来源中字段命名不一致的问题，提供字段映射功能。

例如：

| Source Field | Standard Field |
|---|---|
| Patient_No | patient_id |
| Sample_Code | sample_id |
| Gene_Name | gene_symbol |
| Collection_Date | collection_date |
| Model_Type | model_type |

通过字段映射，可以将不同来源的数据转换为相对统一的字段结构，为后续数据整合提供基础。

### 3.4 Data Quality Control | 数据质量检查

提供基础数据质量检查，包括：

- 关键字段缺失检查。
- 样本或患者编号重复检查。
- 日期格式异常检查。
- 数据记录完整性检查。

检查结果用于定位可能存在的数据问题，便于后续人工核查和数据修正。

### 3.5 Data Integration | 数据整合

围绕不同类型的数据建立基础关联检查，演示以下数据之间的关系：

- 患者与临床信息。
- 患者与病理信息。
- 患者与基因检测结果。
- 患者与样本资源。
- 样本与肿瘤模型。
- 肿瘤模型与药物实验。

通过编号匹配和关联检查，帮助识别数据之间可能存在的关联及不一致情况。

### 3.6 Data Export | 数据导出

支持导出：

- 标准化后的 CSV 数据。
- 数据质量问题记录。
- CSV 数据模板。

导出结果可用于后续统计分析、数据核查及其他研究工作流程。

## 4. Data Processing Workflow | 数据处理流程

平台按照以下基本流程组织数据处理：

```text
Multi-source Data
        |
        v
    Data Import
        |
        v
    Field Mapping
        |
        v
 Data Standardisation
        |
        v
  Quality Control
        |
        v
  Data Integration
        |
        v
    Data Export
```

该流程展示了从原始数据到标准化数据集的基础处理思路。

## 5. Technology Stack | 技术实现

| Technology | Application |
|---|---|
| HTML5 | 页面结构与内容组织 |
| CSS3 | 页面布局与视觉设计 |
| JavaScript | 前端交互与数据处理 |
| CSV | 数据导入与导出 |
| File API | 浏览器本地文件读取 |
| Browser-based Storage | 演示数据的临时管理 |

项目采用单页面前端原型形式，无需安装额外软件，可通过现代浏览器直接访问。

## 6. Demo Data | 演示数据

当前项目使用虚构的模拟数据，构建肿瘤科研数据管理场景。

模拟数据覆盖：

- Clinical Data
- Pathology Data
- Genomic Data
- Sample Data
- PDC / PDO / PDX Models
- Drug Experiment Data

所有演示记录均为虚构内容，不包含真实患者个人信息或真实临床数据。

## 7. Current Scope and Limitations | 当前实现范围

当前版本主要用于展示多源数据整合与治理的前端交互流程。

已经实现的功能包括：

- CSV 文件读取与导入。
- 不同来源字段的映射。
- 基础字段标准化。
- 关键字段缺失检查。
- 重复编号检查。
- 日期格式检查。
- 样本与模型编号关联检查。
- 标准化数据及质量问题 CSV 导出。

当前版本尚未接入真实医院信息系统、临床数据库或第三方数据接口，也未实现生产级数据库、用户权限管理、多用户协作及长期数据存储。

因此，本项目属于可交互的业务流程原型，不应被视为已部署的生产级临床数据管理系统。

## 8. Future Development | 后续开发方向

后续可围绕以下方向进一步完善：

1. **Data Dictionary**：建立更完整的肿瘤科研数据字典和字段标准。
2. **Advanced Data Validation**：扩展数据类型、取值范围、逻辑一致性及跨表完整性检查。
3. **Master Data Management**：完善患者、样本及模型的统一标识和关联管理。
4. **Database Integration**：接入关系型数据库，实现数据持久化管理。
5. **API Integration**：探索与外部科研数据平台及业务系统的数据接口。
6. **Analytical Applications**：在标准化数据基础上扩展肿瘤模型分析和药物实验数据分析。

---

**Project Type:** Interactive Front-end Prototype  
**Domain:** Oncology Research / Clinical Data Management / Drug Discovery  
**Status:** MVP Demonstration  
**Data:** Synthetic Demonstration Data
