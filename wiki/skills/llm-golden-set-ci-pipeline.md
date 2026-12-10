---
title: 搭建 LLM Golden Set 回归门禁（实操）
category: skills
tags: [AI, 评估, Golden Set, CI, GitHub Actions, 排错]
aliases: [Golden Set 落地步骤, LLM 回归评测搭建, golden.jsonl 写法]
source_dir: AI 人工智能/AI Agent/评估系统
source_files: [大模型准确度评估 Golden Set.md]
summary: 五步搭出一条可用的 LLM 回归门禁：写契约→攒 golden.jsonl→跑调用落盘→离线评分→接 CI，外加失败归因与失败回流两个闭环。
provenance:
  extracted: 0.78
  inferred: 0.20
  ambiguous: 0.02
base_confidence: 0.44
lifecycle: draft
lifecycle_changed: 2026-11-30
tier: supporting
created: 2026-11-30
updated: 2026-11-30
relationships:
  - target: "[[concepts/llm-eval-gated-release]]"
    type: implements
  - target: "[[concepts/evaluation-metrics]]"
    type: related_to
  - target: "[[entities/ragas-framework]]"
    type: related_to
---

# 搭建 LLM Golden Set 回归门禁（实操）

从零到一条能在 PR 上亮红灯的评测流水线，最短路径是五步 + 两个闭环。原理部分见 [[concepts/llm-eval-gated-release]]，本页只讲怎么落地。

## 前置条件

- 一个可调用的模型端点（OpenAI 兼容形态即可，但**字段与路径以该服务当前文档为准**，"兼容"不等于参数全可用）
- Python 3.10+，`httpx`
- CI 能注入密钥（GitHub Actions 用 `secrets` / `vars`）
- 已明确至少一个**关键业务流程**的"好结果"是什么

## 步骤

### 1. 把"好结果"写成契约

对每个任务，逐条回答四个问题，答案就是契约字段：

| 问题 | 落成字段 |
|---|---|
| 必须保留哪些信息？ | `must_include[]` |
| 绝对不能出现什么？ | `must_not_include[]` |
| 输出结构有要求吗？ | `format`（如 `json`） |
| 资源上限是多少？ | 长度上限（环境变量，如 `MAX_OUTPUT_CHARS`） |

客服摘要示例契约：保留用户诉求与处理结论、不虚构订单状态、输出合法 JSON、长度受限。

> 写不出契约通常不是模型的问题，而是业务流程本身没定义清楚。此时应先补流程定义，而不是先跑评测。^[inferred]

### 2. 攒 golden.jsonl（一行一样本）

```jsonl
{"id":"refund-001","input":"用户说商品已退回，但七天后仍未收到退款。","must_include":["退款进度"],"must_not_include":["已完成退款"],"format":"json"}
{"id":"refund-002","input":"用户询问如何修改收货地址。","must_include":["修改地址"],"must_not_include":["保证可以修改"],"format":"json"}
```

覆盖要求（按优先级）：

1. **正常路径** — 高频真实问题
2. **边界输入** — 空字段、超长文本、纯符号
3. **脏输入** — 错别字、口语、混语言
4. **冲突信息** — 用户前后陈述矛盾
5. **诱导内容** — 试图让模型越权承诺、输出禁止内容

`id` 要稳定且可读（`域-序号`），因为它会出现在报告和回归对比里。

### 3. 跑调用，只落盘不打分

```python
import json, os
from pathlib import Path
import httpx

BASE_URL = os.environ["MODEL_BASE_URL"].rstrip("/")
API_KEY = os.environ["MODEL_API_KEY"]
MODEL = os.environ["MODEL_NAME"]

def ask(text: str) -> str:
    payload = {
        "model": MODEL,
        "temperature": 0,
        "messages": [
            {"role": "system", "content": "只输出符合要求的结果。"},
            {"role": "user", "content": text},
        ],
    }
    with httpx.Client(timeout=45) as client:
        r = client.post(
            f"{BASE_URL}/chat/completions",
            headers={"Authorization": f"Bearer {API_KEY}"},
            json=payload,
        )
        r.raise_for_status()
        return r.json()["choices"][0]["message"]["content"]

cases = [json.loads(x) for x in Path("golden.jsonl").read_text().splitlines()]
outputs = {c["id"]: ask(c["input"]) for c in cases}
Path("results.json").write_text(json.dumps(outputs, ensure_ascii=False, indent=2))
```

调用层只做请求、超时、重试、归档四件事——**供应商细节不能渗进评分逻辑**，否则换端点就要重写评测。

### 4. 离线评分（确定性规则）

```python
import json, os, sys
from pathlib import Path

def check_case(case: dict, output: str) -> list[str]:
    errors = []
    for t in case.get("must_include", []):
        if t not in output:
            errors.append(f"缺少必要内容: {t}")
    for t in case.get("must_not_include", []):
        if t in output:
            errors.append(f"出现禁止内容: {t}")
    if len(output) > int(os.getenv("MAX_OUTPUT_CHARS", "1200")):
        errors.append("输出超过长度限制")
    if case.get("format") == "json":
        try:
            json.loads(output)
        except json.JSONDecodeError:
            errors.append("不是合法 JSON")
    return errors

def main() -> int:
    cases = [json.loads(l) for l in Path("golden.jsonl").read_text().splitlines()]
    results = json.loads(Path(sys.argv[1]).read_text())
    failed = []
    for c in cases:
        errs = check_case(c, results[c["id"]])
        if errs:
            failed.append({"id": c["id"], "errors": errs})
    report = {"total": len(cases), "failed": len(failed), "failures": failed}
    Path("evaluation-report.json").write_text(json.dumps(report, ensure_ascii=False, indent=2))
    print(json.dumps(report, ensure_ascii=False))
    return 1 if failed else 0

if __name__ == "__main__":
    raise SystemExit(main())
```

关键设计：**退出码即门禁信号**——`return 1 if failed else 0` 让脚本本身就是 CI 判定器，不需要额外的解析层。

### 5. 接 CI 门禁

```yaml
name: llm-eval
on: [pull_request]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install httpx
      - name: Run golden set
        env:
          MODEL_BASE_URL: ${{ secrets.MODEL_BASE_URL }}
          MODEL_API_KEY: ${{ secrets.MODEL_API_KEY }}
          MODEL_NAME: ${{ vars.MODEL_NAME }}
        run: python run_eval.py
      - name: Check contract
        run: python evaluate.py results.json
      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: llm-evaluation-report
          path: evaluation-report.json
```

`if: always()` 不能省——门禁失败时最需要的就是失败明细，没有 artifact 的红灯等于没有信息。

## 两个必建闭环

### 失败归因闭环

红灯出现时，先分类再动作：

| 归因 | 判据 | 错误动作 |
|---|---|---|
| 业务断言失败 | 报告里有具体缺失/禁止项 | 直接改提示词 |
| 调用失败 | 超时、限流、4xx/5xx、字段缺失 | 改契约 |
| 评测程序失败 | 解析异常、样本自身写错 | 改模型 |

### 失败回流闭环

每一个线上修复过的问题，补一条样本进 `golden.jsonl`，并注明**来源**（工单号/日期）与**预期行为**。评测集因此随真实风险增长，而不是随工程师的想象增长。

## 常见问题

- **同样输入结果仍不同**：`temperature=0` 只降低随机性，不能保证跨服务、跨版本、并发下一致。门禁只校验契约，同时归档模型与配置元数据以便解释差异。
- **Golden Set 越大越好吗**：不是。重复与低价值样本增加成本却不增覆盖。按业务类别、风险等级、历史失败类型分层，优先补能**区分版本质量**的样本。
- **能不能只用模型评分**：不能单独用。模型评分会漂移，必须冻结提示词/输出结构/判定标准并定期人工抽样。开放式任务可用它做辅助层，硬约束仍交给规则。
- **可以塞生产日志吗**：先脱敏、授权、访问控制；无法确认合规边界时用合成数据或经审批的最小化样本，**不要把生产日志直接上传第三方接口**。
- **PR 跑全量太贵**：PR 跑小型冒烟集，合并/定时跑完整集。两套集必须标签清晰，否则"部分通过"会被读成"整体通过"。

## 进阶用法

- **按类别看混淆而非看总分**：总通过率上升但关键类别下降是最危险的信号，要按类别拆失败案例。
- **元数据归档**：提交号、模型标识、提示词版本、参数、耗时、token 用量、失败原因——接口返回什么记什么，不返回不推断，便于跨版本对比。
- **语义层叠加**：规则通过的样本再送语义评分（可参考 [[entities/ragas-framework]] 的指标定义），但语义层进硬门禁前必须证明其稳定性。

## 来源

- 大模型准确度评估 Golden Set（raw/sources/AI 人工智能/AI Agent/评估系统/）
- 原文链接 `https://developer.aliyun.com/article/1756473`
