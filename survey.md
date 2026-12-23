# 身边的开源软件与 VS Code 社区观察

调研日期为 2026 年 12 月 23 日。判断一个项目是否开源时，我先找源代码仓库，再核对许可证。

| 软件 | 能解决的问题 | 开源依据 |
| --- | --- | --- |
| Git | 记录文件的版本，比较提交前后的变化 | [Git 的 COPYING 文件](https://github.com/git/git/blob/master/COPYING) |
| PowerShell（自主选取） | 用脚本批量列出文件，检查目录内容 | [PowerShell 的 MIT 许可证](https://github.com/PowerShell/PowerShell/blob/master/LICENSE.txt) |
| Code - OSS | 在同一个编辑器中浏览代码、定位问题并调试 | [VS Code 源码仓库的 MIT 许可证](https://github.com/microsoft/vscode/blob/main/LICENSE.txt) |

## 一个按钮为什么会改写剪贴板？

[微软的 VS Code 源码仓库](https://github.com/microsoft/vscode)主要使用 TypeScript。查询时有 194,682 个 Star，GitHub 显示仓库最近更新于 2026 年 12 月 23 日。这里的 MIT 指仓库源码，不能直接推断所有发行版及扩展都采用相同条款。

在 [PR #354577](https://github.com/microsoft/vscode/pull/354577) 中，kycutler 描述了一个容易忽略的问题。外部浏览器打不开某些本地文件链接时，对话框只有“确定”。用户点它关闭提示，原本复制好的内容却会被失败的链接覆盖。

原因是程序把“确定”和“复制链接”当成同一个选择。修复后，只有明确选择复制链接才会写入剪贴板。该 PR 已合并，GitHub 记录的合并者也是 kycutler。合并记录能证明改动被接纳，但不能单凭它判断有其他人参与评审。

这个例子让我注意到，描述错误时应交代操作前的状态。若只写“链接打不开”，就很难发现剪贴板被改写。我会在复现前先复制一段可识别的文字，分别测试关闭提示和主动复制链接后的粘贴结果。
