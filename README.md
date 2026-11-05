# 报销审核与跨部门协作 · FDE 九阶段作品集

澄岳研究院原创合成案例。先核实报销返工、制度版本与交接问题，再构建可追溯的只读预检查。

## 阅读入口

- [首份平台业务发现报告](docs/01-业务需求发现报告.md)：原样导出的 Markdown，按要求置于 `docs/`。
- [第一阶段评分与标准参考答案](docs/01-业务挖掘-平台评分报告.md)。
- [六角色访谈逐字记录](evidence/访谈逐字记录.md)、[四份案例资料](evidence/澄岳研究院-差旅报销的漫长旅程-四份可核对资料.html)。
- [需求追溯矩阵](docs/需求追溯矩阵.csv)、[现状流程](docs/现状流程.md)、[架构与权限](docs/架构与权限.md)。
- [证据缺口](docs/证据缺口清单.md)、[工程依据](evidence/行业依据.md)。
- [实际测试与回滚证据](results/verification.json)、[异常输出](results/exception-audit-examples.json)、[ROI情景](results/roi-scenarios.json)。

## 阶段产物

|阶段|内容|
|---|---|
|01|[业务机会、基线、决策链](stages/01-业务挖掘.md)|
|02|[访谈、流程、四来源收敛](stages/02-现场调研.md)|
|03|[需求、边界、验收](stages/03-需求定义.md)|
|04|[方案比较、权限、报价与ROI](stages/04-方案设计.md)|
|05|[契约、原型、异常与审计](stages/05-构建集成.md)|
|06|[评估集合、执行、回归](stages/06-测试评估.md)|

## 运行

Python 3 标准库即可，无第三方依赖，无网络请求。

```sh
python3 verify.py
python3 src/expense_review.py data/synthetic-normal.json \
  --identity data/synthetic-identity.json \
  --db /tmp/expense-training.sqlite \
  --now 2026-11-05T06:00:00Z
```

验证执行23项测试并重复3轮；另外投放冲突版本、实际回退快照并验证恢复。测试夹具和身份均显式标为合成替身。构建与输入哈希见 `results/verification.json`。

## 完成与证据边界

35/36项角色事实已采集。出纳统计样本经多次追问仍未提供，保留待补；不编造数字。平台评分代表训练任务理解评审，不是客户授权、真实UAT或生产上线。

本地原型无模型调用、无真实ERP/SSO连接、无审批、付款或业务系统写入。全部输出仍需人工确认。原始50单台账、CSV、制度原文及正式权限待补，生产上线保持阻断；情景ROI不能当实际收益。

原链接练习不存在。当前工作记录为“专题练习2”，ID：`dad57312-0ed3-4611-b35b-028d92f3d759`。用户明确指定的模块为“报销审核与跨部门协作”。
