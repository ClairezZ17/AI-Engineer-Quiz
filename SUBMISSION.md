# 提交说明

- 仓库：https://github.com/ClairezZ17/AI-Engineer-Quiz
- 分支：main
- 功能提交：087bdfff6797f2e2897cf1e808897cc41d8b062a
- 最终 commit SHA：main 上包含本文件的最新提交。

## 运行

在仓库根目录，使用 Python 3.12 环境：

```powershell
uv venv --python 3.12
uv pip install -e ".[dev]"
$env:KEEPSTACK_AI_ENABLED = "false"
$env:KEEPSTACK_OCR_ENABLED = "false"
uv run --no-sync python -m keepstack seed
uv run --no-sync python -m keepstack
```

打开 http://localhost:8000 ，账号 `admin` / `admin`。`seed` 会写入演示数据；重复执行会再插入一套，不要对已有库再跑一次。

测试：

```powershell
uv run --no-sync python -m pytest -q
```

本次结果：23 passed，2 skipped。跳过的是依赖本机 Tesseract 或本地视觉模型的既有测试。

## 实现取舍

- 列表和 CSV 导出共用同一套筛选与排序。关键词仍用原来的 FTS5 前缀查询。包含标签是「全部都有」，排除标签是「有任意一个就去掉」。
- 有关键词时也按用户选择的排序，不再按相关度。创建时间相同的行再用素材 id 排定次序，避免翻页重复或遗漏。
- 每页 12 条。侧边栏上的数量是全库统计，不是当前匹配数。
- CSV 列为 `uuid`、`title`、`description`、`filename`、`media_type`、`tags`、`created_at`。多个标签按名称排序，用分号加空格连接（`approved; campaign`）。文件使用 UTF-8 BOM，方便 Excel 打开中文。零条结果仍有表头。
- 语义搜索入口已从页面隐藏。后端语义接口还在，本次不验收。

## 限制和未完成项

- 演示种子数据里没有 README 场景中的 `harbor`、`approved`、`campaign`、`internal`。这些组合由自动化测试造数覆盖。
- 没有异步导出、新的权限体系，也没有把统计数字改成随筛选联动。
- 分页在数据发生变化时不保证跨请求快照。这与题目范围一致。
