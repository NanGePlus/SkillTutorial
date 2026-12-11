# AI 记账 Skill

通过 Skill 实现AI 记账：用户与 Agent 聊天，发送账单**图片**（微信支付截图、支付宝截图、发票拍照等）或直接输入账单**文本**（支付通知、银行短信、手动描述等），AI 自动识别内容，提取金额、商户、日期等信息，自动录入飞书多维表格；图片链路还会将原始账单图片作为**票根**一并保存至表格记录中。

- **图片识别链路**：图片 → 结构化识别 JSON → 校验 → 写入多维表格 → 上传票根并更新记录。
- **文本识别链路**：文本 → 结构化识别 JSON → 校验 → 写入多维表格。

可交付目录是 `feishu-bill-bitable/`，上传时可以用这个文件夹，也可以打成压缩包。

安装就绪后，点名 `feishu-bill-bitable`，或直接说「帮我录入账单」「识别并记账到多维表格」即可触发。只闲聊财务、不要求入库时，不会自动启用。

---

## 具体效果展示和实操视频

- B站：
- YouTube ：

---

## AI 记账 Skill 搭建

### 步骤 1：创建企业自建应用

1. 访问 [飞书开放平台](https://open.feishu.cn/app)
2. 点击「创建企业自建应用」
3. 填写应用信息：
   - **应用名称**：AI 记账助手
   - **应用描述**：发送账单图片或文本，AI 自动识别并录入记账
   - **图标**：可上传一个记账相关的图标
4. 点击「确定创建」

### 步骤 2：开通权限

进入「权限管理」页面，开通以下权限（权限类型：应用身份）：

**必须开通（核心权限）：**

```
bitable:app                   # 查看、评论、编辑和管理多维表格
base:record:create            # 新增记录
```

开通方式：

1. 在搜索框中搜索权限名称（如 `base:record:create`）
2. 选中后点击「确认开通」
3. 确认开通，重复以上步骤直到全部开通

### 步骤 3：发布应用

1. 进入「版本管理与发布」页面
2. 点击「创建版本」
3. 填写版本信息：
   - **版本号**：1.0.0
   - **更新说明**：初始版本
4. 点击「保存」
5. 点击「申请发布」→「确认申请」
6. 联系企业管理员审核通过

### 步骤 4：创建飞书多维表格

手动搭建方式，详情请参考 **多维表格配置说明.md** 文件内具体描述。也可以通过提供的“AI 记账本.base”多维表格文件直接导入

多维表格创建成功后，记得将表格与自建的企业应用关联，否则接口将无权限访问，具体设置方式：  
多维表格右上方 **「...」** -> **「... 更多」** ->**「添加文档应用」** ，搜索你的自建应用，权限选择可管理，添加即可

创建完成后可以访问飞书开放平台，在「**开发文档**」 -> **「服务端API」** 页面进行在线调试，验证整条链路是否通顺

### 步骤 5：配置环境变量

在技能根目录下的 `scripts/.env` 中设置以下变量：

- `FEISHU_APP_ID`：飞书平台自建应用的 APP_ID
- `FEISHU_APP_SECRET`：飞书平台自建应用的 APP_SECRET
- `FEISHU_APP_TOKEN`：飞书平台多维表格 URL 中 `/base/` 后面的那段
- `FEISHU_TABLE_ID`：飞书平台多维表格 URL 中 `table=` 后面的表 ID
- `FEISHU_SENDER_OPEN_ID`：写入飞书用户即录入者 `OPEN_ID`

举例如下所示：

```
FEISHU_APP_ID="YOUR_APP_ID"
FEISHU_APP_SECRET="YOUR_APP_SECRET"
FEISHU_APP_TOKEN="YOUR_APP_TOKEN"
FEISHU_TABLE_ID="YOUR_TABLE_ID"
FEISHU_SENDER_OPEN_ID="YOUR_SENDER_OPEN_ID"  
```

### 步骤 6：让Agent安装Skill

在Agent工具中新增对话，先上传Skill文件（可以是文件夹或压缩包）输入如下prompt：

```
将上传的Skill文件安装到当前项目中，安装完成后同时验证该Skill是否就绪。
```

---

## 它怎么工作

```
发送账单图片或文本
  ↓
按内容类型选用图片 / 文本识别 Prompt，输出结构化 JSON
  ↓
校验：code === 200 且 amount 非 null；枚举字段归一化
  ↓
./.venv/bin/python scripts/create_feishu_record.py <识别JSON>
  ↓
（仅图片）./.venv/bin/python scripts/upload_receipt_image.py 挂票根
  ↓
按固定模版回复录入结果与识别摘要
```

写入与票根上传**只能**通过技能目录内的上述脚本、且必须用 `./.venv/bin/python`。识别不达标时只说明原因，不强行入库。

---

## 使用前确认

- 飞书自建应用已开通多维表格相关权限，并已发布；多维表格已按 `多维表格配置说明.md` 建好，且已把该应用添加为文档应用。
- `scripts/.env` 已填写 `FEISHU_APP_ID`、`FEISHU_APP_SECRET`、`FEISHU_APP_TOKEN`、`FEISHU_TABLE_ID`、`FEISHU_SENDER_OPEN_ID`。
- 图片链路需要模型具备视觉理解能力，并能严格按 Prompt **只输出 JSON**。
- 网络可访问 `open.feishu.cn`；Python 3.11+，依赖装在 `feishu-bill-bitable/.venv`。

---

## 怎么用

1. 发送一张账单截图/票根，或直接发一段账单文本（例如：`瑞幸咖啡 -¥38.5 2026-04-24 09:32 微信支付 生椰拿铁`）。
2. Agent 按技能走完识别 → 映射 → 写入（图片再传票根），然后用固定结构回复：记录 ID、票根状态（若有）、识别摘要表。
3. 打开飞书多维表格核对金额（支出为负）、商户、日期、分类、支付方式；图片链路确认「票根」列已有附件。
4. 识别失败、金额缺失或脚本报错时，会返回「未写入 / 失败」及原因与建议，不会创建空记录。

自测脚本可在技能根目录执行：

```bash
cd feishu-bill-bitable
./.venv/bin/python scripts/create_feishu_record.py /绝对路径/recognition.json
./.venv/bin/python scripts/upload_receipt_image.py --record-id RECORD_ID --image /绝对路径/receipt.png
```

---

## 文件结构

```
feishu-bill-bitable/
├── SKILL.md                                                    # 技能说明：边界、双链路、反馈模版、脚本约定
├── references/
│   ├── bill-image-structured-recognition-prompt_v1.0.md      # 图片识别 Prompt（只输出 JSON）
│   ├── bill-text-structured-recognition-prompt_v1.0.md       # 文本识别 Prompt（只输出 JSON）
│   └── field-bitable-column-mapping.md                       # JSON 字段 ↔ 多维表格列映射与枚举
└── scripts/
    ├── requirements.txt                                      # Python 依赖
    ├── .env                                                  # 飞书凭证与表格 ID（勿提交 Git）
    ├── create_feishu_record.py                               # 新建多维表格记录
    └── upload_receipt_image.py                               # 上传票根并更新记录
```

`SKILL.md` 里的 `name` 为 `feishu-bill-bitable`，版本 `1.0.0`。

识别 JSON 与表格列的对应关系以 `field-bitable-column-mapping.md` 为准。写入前会对支付方式、交易类型、分类、置信度做枚举归一化；无法归类且明显含支付信息时拒绝写入。

---

## 识别字段与分类

识别成功时，摘要里常见字段如下（支出金额为负）：

| 字段 | 说明 |
| --- | --- |
| 金额 | 数字；支出为负、收入为正 |
| 商户 | 商户名称 |
| 交易日期 | `YYYY-MM-DD` |
| 交易时间 | `HH:MM`；缺失时脚本可默认「暂无」 |
| 交易类型 | `收入` / `支出` / `其他` |
| 分类 | 与多维表格单选选项一致 |
| 支付方式 | `微信支付` / `支付宝` / `银行卡` / `现金` / `其他` |
| 交易备注 | 备注或「暂无」 |
| 置信度 | `高` / `中` / `低` |

分类选项（11 种）与表格配置一致：

| 分类 | 典型场景 |
| --- | --- |
| 餐饮 | 外卖、餐厅、超市食品 |
| 交通 | 打车、公交、加油、停车 |
| 购物 | 电商、线下购物 |
| 娱乐 | 电影、游戏、会员订阅 |
| 医疗 | 医院、药店、体检 |
| 教育 | 课程、书籍、培训 |
| 住房 | 房租、水电煤、物业 |
| 通讯 | 话费、宽带、视频会员 |
| 旅游 | 机票、酒店、景点门票 |
| 投资 | 理财、基金、保险 |
| 其他 | 无法归类 |

---

## 改映射或扩展表格

字段名、默认值、枚举与归一化规则集中在 `references/field-bitable-column-mapping.md`。多维表格增删列或改选项后，需同步改映射文档与脚本写入逻辑，并保证 `scripts/.env` 指向正确的 `FEISHU_APP_TOKEN` / `FEISHU_TABLE_ID`。

图片 / 文本的抽取规则分别改对应 Prompt 文件即可；下一轮对话会按新 Prompt 识别。不要绕过 `./.venv/bin/python scripts/*.py` 用其他方式写飞书。

## 脚本测试与验证

### 步骤 1：工作目录与解释器

- **工作目录**：必须为 `feishu-bill-bitable`，以便 `scripts` 与包路径正确。
- **解释器**：默认使用 `./.venv/bin/python` 调用 CLI，勿用未装依赖的系统 Python。

### 步骤 2：常用 CLI 示例

1. 在 `scripts` 目录下手动创建一个 `recognition.json` 文件，内容需确保 `code=200` 且 `amount` 字段有值，例如：
   ```json
         {
           "code": 200,
           "amount": -10.9,
           "currency": "CNY",
           "merchant": "自测-瑞幸咖啡",
           "date": "2026-05-09",
           "time": "16:03",
           "transaction_type": "支出",
           "category": "餐饮",
           "payment_method": "微信支付",
           "description": "脚本自测写入",
           "raw_text": "selftest",
           "confidence": "高"
         }
   ```
2. 在技能根目录 `feishu-bill-bitable/` 下，依次执行以下命令完成自测：
   ```bash
         cd feishu-bill-bitable
         ./.venv/bin/python scripts/create_feishu_record.py scripts/recognition.json
         ./.venv/bin/python scripts/upload_receipt_image.py --record-id "YOUR_RECORD_ID" --image "/path/to/receipt.png"
   ```

> 注意：`record-id` 替换为上一步创建记录后返回的实际 ID，`image` 参数为待上传的票根图片文件路径
