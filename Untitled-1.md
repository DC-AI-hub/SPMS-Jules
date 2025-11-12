{
  "project_metadata": {
    "name": "Company Management Module",
    "overall_objective": "提供组织内公司信息的增删改查、批量操作、导入及层级关系管理功能，支持多语言界面和数据校验。"
  },
  "actors": [
    {
      "id": "administrator",
      "name": "Administrator",
      "description": "系统管理员，拥有公司管理模块的所有操作权限，包括查看、创建、编辑、删除、批量操作和导入公司数据。"
    }
  ],
  "functional_requirements": [
    {
      "id": "FR-1",
      "name": "View Company List",
      "description": "管理员可以在组织模块的'Company Name'标签页中查看公司列表。",
      "actor_id": "administrator",
      "trigger": "访问Company Name标签页",
      "preconditions": "用户已登录且具有管理员权限",
      "postconditions": "公司列表被正确显示",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-2",
      "name": "Display Company List Columns",
      "description": "公司列表应包含以下列：CompanyName, CompanyType, Active, LastModified, Edit。",
      "actor_id": "administrator",
      "trigger": "进入公司列表页面",
      "preconditions": "公司列表已加载",
      "postconditions": "指定列正确显示",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-3",
      "name": "Enable Bulk Selection",
      "description": "公司列表必须具有'全选'功能，支持批量操作。",
      "actor_id": "administrator",
      "trigger": "进入公司列表页面",
      "preconditions": "列表中有数据",
      "postconditions": "用户可勾选所有行进行批量操作",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": []
    },
    {
      "id": "FR-4",
      "name": "Display Top Right Action Buttons",
      "description": "在列表右上角显示三个按钮：'Create Company', 'Operation', 'Delete'。",
      "actor_id": "administrator",
      "trigger": "进入公司列表页面",
      "preconditions": "用户有操作权限",
      "postconditions": "按钮可见并可交互",
      "related_data_entity": null,
      "related_business_rule_ids": [],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-5",
      "name": "Enable Fuzzy Search",
      "description": "在列表左上角提供搜索框，支持对公司信息的模糊搜索。",
      "actor_id": "administrator",
      "trigger": "在搜索框输入关键词",
      "preconditions": "列表已加载",
      "postconditions": "列表根据搜索条件动态过滤",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": []
    },
    {
      "id": "FR-6",
      "name": "Enable Pagination",
      "description": "公司列表必须支持分页功能。",
      "actor_id": "administrator",
      "trigger": "列表数据量超过单页容量",
      "preconditions": "分页组件已配置",
      "postconditions": "用户可通过翻页浏览数据",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": []
    },
    {
      "id": "FR-7",
      "name": "Create New Company",
      "description": "点击'Create Company'按钮后弹出表单，填写公司信息并创建新公司。",
      "actor_id": "administrator",
      "trigger": "点击'Create Company'按钮",
      "preconditions": "用户有创建权限",
      "postconditions": "新公司数据保存至数据库并显示在列表中",
      "related_data_entity": "Company",
      "related_business_rule_ids": ["BR-1", "BR-2", "BR-3", "BR-4", "BR-5"],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-8",
      "name": "Edit Company",
      "description": "点击'Edit'按钮弹出编辑表单，除CompanyName外可修改其他字段。",
      "actor_id": "administrator",
      "trigger": "点击行内'Edit'按钮",
      "preconditions": "公司记录存在",
      "postconditions": "公司信息更新并反映在列表中",
      "related_data_entity": "Company",
      "related_business_rule_ids": ["BR-1", "BR-2", "BR-3", "BR-4", "BR-5"],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-9",
      "name": "Delete Single Company",
      "description": "点击行内'Delete'按钮弹出确认框，确认后删除单条公司记录。",
      "actor_id": "administrator",
      "trigger": "点击行内'Delete'按钮",
      "preconditions": "公司记录可删除（无子依赖等）",
      "postconditions": "公司记录从数据库中移除并从列表消失",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-10",
      "name": "Bulk Delete Companies",
      "description": "选择多条记录后点击顶部'Delete'按钮，弹出包含公司名的确认框，确认后批量删除。",
      "actor_id": "administrator",
      "trigger": "选择多条记录并点击'Delete'按钮",
      "preconditions": "至少选择一条可删除的记录",
      "postconditions": "所选公司记录从数据库中批量删除",
      "related_data_entity": "Company",
      "related_business_rule_ids": [],
      "related_compliance_ids": ["COMP-1"]
    },
    {
      "id": "FR-11",
      "name": "Import Companies via File",
      "description": "通过'Operation'菜单下的'Import'功能上传CSV或Excel文件导入公司数据。",
      "actor_id": "administrator",
      "trigger": "点击'Import'菜单项",
      "preconditions": "用户有导入权限",
      "postconditions": "文件被解析，数据预览显示",
      "related_data_entity": "Company",
      "related_business_rule_ids": ["BR-1", "BR-2", "BR-3", "BR-4", "BR-5"],
      "related_compliance_ids": []
    },
    {
      "id": "FR-12",
      "name": "Preview Imported Data with Validation",
      "description": "上传文件后，在对话框中预览数据，错误行标红，冲突行标黄，正常行标绿。",
      "actor_id": "administrator",
      "trigger": "上传CSV或Excel文件",
      "preconditions": "文件格式正确且已上传",
      "postconditions": "数据以颜色标识校验结果并显示在预览表格中",
      "related_data_entity": "Company",
      "related_business_rule_ids": ["BR-1", "BR-2", "BR-3", "BR-4", "BR-5"],
      "related_compliance_ids": []
    },
    {
      "id": "FR-13",
      "name": "Submit Imported Data",
      "description": "点击'Complete'按钮，使用现有API创建有效数据对应的公司记录。",
      "actor_id": "administrator",
      "trigger": "点击'Complete'按钮",
      "preconditions": "预览数据已校验",
      "postconditions": "合法数据被创建为公司记录，非法数据被忽略",
      "related_data_entity": "Company",
      "related_business_rule_ids": ["BR-1", "BR-2", "BR-3", "BR-4", "BR-5"],
      "related_compliance_ids": []
    },
    {
      "id": "FR-14",
      "name": "Cancel Import",
      "description": "点击'Cancle'按钮关闭导入对话框，不执行任何操作。",
      "actor_id": "administrator",
      "trigger": "点击'Cancle'按钮",
      "preconditions": "导入对话框已打开",
      "postconditions": "对话框关闭，无数据变更",
      "related_data_entity": null,
      "related_business_rule_ids": [],
      "related_compliance_ids": []
    }
  ],
  "data_entities": [
    {
      "name": "Company",
      "description": "公司主体信息，包含名称、类型、状态、层级关系等属性。",
      "fields": [
        {
          "name": "CompanyName",
          "type": "string",
          "sensitive": false,
          "constraints": "唯一，创建时必填，编辑时不可修改",
          "ui_label": "CompanyName"
        },
        {
          "name": "CompanyType",
          "type": "enum",
          "sensitive": false,
          "constraints": "值范围: ['Group', 'Business Entity', 'Vendor', 'Customer', 'Other']",
          "ui_label": "CompanyType"
        },
        {
          "name": "Active",
          "type": "boolean",
          "sensitive": false,
          "constraints": "默认true",
          "ui_label": "Active"
        },
        {
          "name": "LastModified",
          "type": "datetime",
          "sensitive": false,
          "constraints": "自动记录最后修改时间",
          "ui_label": "LastModified"
        },
        {
          "name": "ParentCompany",
          "type": "reference",
          "sensitive": false,
          "constraints": "根据CompanyType决定是否可为空",
          "ui_label": "Parent Company"
        }
      ]
    }
  ],
  "business_rules": [
    {
      "id": "BR-1",
      "description": "A company with a type 'Group' must be a kind of Top of company, it cannot related to other company.",
      "constraint": "CompanyType为'Group'时，ParentCompany字段必须为空。",
      "affected_entities": ["Company"],
      "affected_operations": ["Create Company", "Edit Company"]
    },
    {
      "id": "BR-2",
      "description": "A company with a type 'Business Entity' must under a Company with type 'Group' or 'Business Entity'.",
      "constraint": "CompanyType为'Business Entity'时，ParentCompany的CompanyType必须是'Group'或'Business Entity'。",
      "affected_entities": ["Company"],
      "affected_operations": ["Create Company", "Edit Company"]
    },
    {
      "id": "BR-3",
      "description": "A company with a type 'Vendor' must under a Company with type 'Group' or 'Business Entity'.",
      "constraint": "CompanyType为'Vendor'时，ParentCompany的CompanyType必须是'Group'或'Business Entity'。",
      "affected_entities": ["Company"],
      "affected_operations": ["Create Company", "Edit Company"]
    },
    {
      "id": "BR-4",
      "description": "A company with a type 'Customer' MUST under a Company with the type 'Group' or 'Business Entity'.",
      "constraint": "CompanyType为'Customer'时，ParentCompany的CompanyType必须是'Group'或'Business Entity'。",
      "affected_entities": ["Company"],
      "affected_operations": ["Create Company", "Edit Company"]
    },
    {
      "id": "BR-5",
      "description": "A company with a type 'Other' must under a Company with type 'Group'.",
      "constraint": "CompanyType为'Other'时，ParentCompany的CompanyType必须是'Group'。",
      "affected_entities": ["Company"],
      "affected_operations": ["Create Company", "Edit Company"]
    }
  ],
  "compliance_requirements": [
    {
      "id": "COMP-1",
      "description": "The column name, button label should be translated into different Language",
      "type": "Internationalization",
      "test_implication": "验证UI界面上的所有文本元素（列名、按钮标签、弹窗文字）是否支持多语言切换，而非写死的英文。"
    }
  ],
  "ui_models": [
    {
      "name": "Company List Page",
      "description": "公司列表主页面，展示所有公司信息并提供操作入口。",
      "elements": [
        {
          "type": "DataTable",
          "identifier": "company_list_table",
          "columns": ["CompanyName", "CompanyType", "Active", "LastModified", "Edit"],
          "features": ["pagination", "check_all", "fuzzy_search"]
        },
        {
          "type": "Button",
          "identifier": "create_company_btn",
          "label": "Create Company"
        },
        {
          "type": "Button",
          "identifier": "operation_btn",
          "label": "Operation"
        },
        {
          "type": "Button",
          "identifier": "delete_btn",
          "label": "Delete"
        },
        {
          "type": "SearchBox",
          "identifier": "company_search_box",
          "position": "top_left",
          "label": "Search Company"
        }
      ]
    },
    {
      "name": "Create/Edit Company Form",
      "description": "创建和编辑公司时使用的弹窗表单，字段一致。",
      "elements": [
        {
          "type": "PopupForm",
          "identifier": "company_form_popup",
          "fields": ["CompanyName", "CompanyType", "ParentCompany", "Active"],
          "buttons": [
            {
              "identifier": "confirm_btn",
              "label": "Confirm",
              "action": "save_and_close"
            },
            {
              "identifier": "cancel_btn",
              "label": "Cancel",
              "action": "close_without_save"
            }
          ]
        }
      ]
    },
    {
      "name": "Delete Confirmation Dialog",
      "description": "删除公司时的确认弹窗，支持单条和批量删除提示。",
      "elements": [
        {
          "type": "PopupDialog",
          "identifier": "delete_confirm_popup",
          "message": "Are you sure to delete the [CompanyName]?",
          "bulk_message": "Are you sure to delete the Following Companies?",
          "buttons": [
            {
              "identifier": "confirm_delete_btn",
              "label": "Confirm",
              "action": "delete_and_close"
            },
            {
              "identifier": "cancel_delete_btn",
              "label": "Cancle",
              "action": "close_without_delete"
            }
          ]
        }
      ]
    },
    {
      "name": "Import Company Dialog",
      "description": "用于导入公司数据的对话框，支持拖拽上传和数据预览。",
      "elements": [
        {
          "type": "PopupDialog",
          "identifier": "import_company_dialog",
          "title": "Import Companies",
          "upload_area": {
            "supported_formats": ["csv", "xlsx"],
            "features": ["drag_and_drop", "manual_upload"]
          },
          "preview_table": {
            "columns": ["CompanyName", "CompanyType", "Active", "ParentCompany"],
            "validation_indicators": {
              "error": "red_row",
              "warning": "yellow_row",
              "success": "green_row"
            }
          },
          "buttons": [
            {
              "identifier": "complete_import_btn",
              "label": "Complete",
              "action": "submit_import"
            },
            {
              "identifier": "cancel_import_btn",
              "label": "Cancle",
              "action": "close_dialog"
            }
          ]
        }
      ]
    }
  ]
}






### SPEC需求 - 测试用例映射总表

| 编号 | 原始 SPEC 需求要点 | 映射的功能需求 ID (FR) | 映射的测试用例编号 | 测试覆盖类型 | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 列表与创建 (List & Create)** | | | | | |
| 1.a | 在`Company Name`标签页查看列表 | FR-1 | `COMPANY-FUNC-VIEW-001` | 功能测试 | 主流程验证 |
| 1.b | 列表包含指定列 | FR-2 | `COMPANY-FUNC-COLUMNS-002` | 功能测试 | UI显示验证 |
| 1.c | 全选功能 | FR-3 | `COMPANY-FUNC-SELECTALL-003` | 功能测试 | 批量操作基础 |
| | | | `COMPANY-ERROR-SELECTALL-017` | 错误测试 | 空列表时的状态 |
| 1.e | 右上角按钮 `[Create, Operation, Delete]` | FR-4 | `COMPANY-FUNC-BUTTONS-004` | 功能测试 | 按钮可见性与交互 |
| | | | `COMPANY-ERROR-BUTTONS-018` | 错误测试 | 无权限时的状态 |
| 1.f | 左上角模糊搜索框 | FR-5 | `COMPANY-FUNC-SEARCH-005` | 功能测试 | 搜索功能正例 |
| | | | `COMPANY-ERROR-SEARCH-019` | 错误测试 | 数据未加载时的状态 |
| 1.i | 分页功能 | FR-6 | `COMPANY-FUNC-PAGINATION-006` | 功能测试 | 分页功能正例 |
| | | | `COMPANY-ERROR-PAGINATION-020` | 错误测试 | 分页未启用时的状态 |
| **2. 创建公司 (Create Company)** | | | | | |
| 2, 2.a | 点击按钮弹出表单创建 | FR-7 | `COMPANY-FUNC-CREATE-007` | 功能测试 | 创建成功流程 |
| | | | `COMPANY-ERROR-CREATE-PERM-021` | 错误测试 | 权限校验 |
| | | | `COMPANY-ERROR-CREATE-REQUIRED-022` | 错误测试 | 必填项校验 |
| | | | `COMPANY-ERROR-CREATE-UNIQUE-023` | 错误测试 | 唯一性校验 |
| | | | `COMPANY-ERROR-CREATE-TYPE-024` | 错误测试 | 类型枚举值校验 |
| | | | `COMPANY-BOUNDARY-NAME-LENGTH-038` | 边界测试 | 名称最小长度 |
| | | | `COMPANY-BOUNDARY-NAME-EMPTY-039` | 边界测试 | 名称为空 |
| | | | `COMPANY-BOUNDARY-TYPE-VALID-040` | 边界测试 | 类型有效值 |
| | | | `COMPANY-BOUNDARY-TYPE-INVALID-041` | 边界测试 | 类型无效值 |
| | | | `COMPANY-BOUNDARY-ACTIVE-DEFAULT-042` | 边界测试 | 默认值 |
| | | | `COMPANY-BOUNDARY-ACTIVE-FALSE-043` | 边界测试 | 设置非默认值 |
| | | | `COMPANY-PERF-CREATE-049` | 性能测试 | 并发创建压力 |
| | | | `COMPANY-SEC-SQLINJECT-052` | 安全测试 | SQL注入防护 |
| **3. & 4. 多语言与翻译** | **COMP-1** | | `(贯穿所有UI相关测试用例)` | 合规性测试 | 需在多语言环境下验证所有UI标签 |
| **Edit & Delete Company** | | | | | |
| 1.a | 点击Edit弹出表单（同创建） | FR-8 | `COMPANY-FUNC-EDIT-008` | 功能测试 | 编辑成功流程 |
| | | | `COMPANY-ERROR-EDIT-PERM-025` | 错误测试 | 编辑权限校验 |
| | | | `COMPANY-ERROR-EDIT-NOTFOUND-026` | 错误测试 | 记录不存在 |
| 1.b | CompanyName不可编辑 | *(Data Entity约束)* | `COMPANY-ERROR-EDIT-NAMELOCK-027` | 错误测试 | 字段只读校验 |
| 1.c | 表单有Confirm/Cancel按钮 | *(UI Model)* | `(在创建和编辑测试中覆盖)` | 功能测试 | 按钮交互已覆盖 |
| 2.a | 单条删除确认 | FR-9 | `COMPANY-FUNC-DELETE-SINGLE-009` | 功能测试 | 单删成功流程 |
| | | | `COMPANY-ERROR-DELETE-PERM-029` | 错误测试 | 删除权限校验 |
| | | | `COMPANY-ERROR-DELETE-DEPENDENCY-030` | 错误测试 | 业务依赖校验 |
| 2.b | 批量删除确认 | FR-10 | `COMPANY-FUNC-DELETE-BULK-010` | 功能测试 | 批删成功流程 |
| **Import Company** | | | | | |
| 1.a | Operation下的Import**菜单** | FR-11 | `COMPANY-FUNC-IMPORT-PREVIEW-011` | 功能测试 | 隐含在导入流程中 |
| | | | `COMPANY-ERROR-IMPORT-PERM-031` | 错误测试 | 菜单项权限 |
| 1.b | 弹出上传对话框，支持拖拽 | FR-11, UI Model | `COMPANY-FUNC-IMPORT-PREVIEW-011` | 功能测试 | 流程中包含 |
| 1.c | 支持CSV&Excel | FR-11, UI Model | `COMPANY-BOUNDARY-FILE-CSV-046` | 边界测试 | 支持格式正例 |
| | | | `COMPANY-ERROR-IMPORT-FORMAT-032`<br>`COMPANY-BOUNDARY-FILE-TXT-047` | 错误/边界测试 | 不支持格式反例 |
| 1.d | 解析预览，同列表格式 | FR-12 | `COMPANY-FUNC-IMPORT-PREVIEW-011` | 功能测试 | 核心预览功能 |
| | | | `COMPANY-ERROR-IMPORT-PARSE-033` | 错误测试 | 解析失败 |
| 1.e | 数据校验颜色提示 | FR-12 | `COMPANY-FUNC-IMPORT-PREVIEW-011` | 功能测试 | 核心校验功能 |
| 1.f | 提交使用现有API | FR-13 | `COMPANY-FUNC-IMPORT-SUBMIT-012` | 功能测试 | 提交成功 |
| | | | `COMPANY-ERROR-IMPORT-SUBMIT-034` | 错误测试 | 未预览禁止提交 |
| 1.g | 取消关闭 | FR-14 | `COMPANY-FUNC-IMPORT-CANCEL-013` | 功能测试 | 取消成功 |
| | | | `COMPANY-ERROR-IMPORT-CANCEL-035` | 错误测试 | 取消按钮状态 |
| **Company Business Rules** | | | | | |
| BR-1 | Group类型为顶级公司 | BR-1 | `COMPANY-ERROR-BR-CREATE-036`<br>`COMPANY-BOUNDARY-PARENT-NOTNULL-045` | 错误/边界测试 | 创建时违反规则 |
| | | | `COMPANY-ERROR-BR-EDIT-037` | 错误测试 | 编辑时违反规则 |
| | | | `COMPANY-BOUNDARY-PARENT-EMPTY-044` | 边界测试 | 遵守规则正例 |
| BR-2 to BR-5 | 各类公司层级关系规则 | BR-2, BR-3, BR-4, BR-5 | `COMPANY-ERROR-BR-EDIT-037` | 错误测试 | 编辑时违反多条规则 |
| | | | `(在创建和编辑的成功用例中隐含)` | 功能测试 | 遵守规则的正例已在`COMPANY-FUNC-CREATE-007`等用例中覆盖 |
| **通用与非功能性需求** | | | | | |
| - | 身份认证与权限 | - | `COMPANY-ERROR-AUTH-VIEW-014`<br>`COMPANY-ERROR-AUTH-VIEW-015`<br>`COMPANY-SEC-AUTHZ-051`<br>`COMPANY-SEC-PRIVILEGE-054` | 安全测试 | 登录、授权、越权 |
| - | 性能要求 | - | `COMPANY-PERF-VIEW-048`<br>`COMPANY-PERF-CREATE-049`<br>`COMPANY-PERF-IMPORT-050` | 性能测试 | 接口响应、并发、稳定性 |
| - | 安全性要求 | - | `COMPANY-SEC-DATALEAK-053` | 安全测试 | 数据泄露防护 |

