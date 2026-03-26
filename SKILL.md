---
name: git-commit
description: Create safe and clear git commits, including change inspection, commit message generation, and commit execution. Use when the user asks for 提交代码、写 commit message、创建 git commit、规范提交信息.
---

# Git Commit

## 用途

用于在本地 Git 仓库中完成一次规范提交：先分析变更，再生成提交信息，最后执行提交并校验结果。

## 触发场景

当用户提到以下需求时使用本技能：

- 帮我提交代码
- 写一个 commit message
- 创建 git commit
- 按规范提交这次改动

## 开始编码

1. 先确认当前目录是 Git 仓库：`git rev-parse --is-inside-work-tree`
2. 查看改动范围：
   - `git status --short`
   - `git diff`
   - `git diff --staged`
3. 识别本次提交应包含的文件，避免把无关改动一起提交。

## 提交规范

默认采用 Conventional Commits，常用类型如下：

- `feat`：新功能（例：`feat: 添加用户登录功能`）
- `fix`：修复 bug（例：`fix: 修复登录超时未提示的问题`）
- `docs`：文档更新（例：`docs: 更新 API 文档`）
- `style`：代码格式调整（不影响逻辑）（例：`style: 修复缩进问题`）
- `refactor`：重构（既不是新功能也不是修复）（例：`refactor: 重构用户验证模块`）
- `perf`：性能优化（例：`perf: 优化图片加载速度`）
- `test`：测试相关（例：`test: 添加用户服务单元测试`）
- `chore`：构建过程或辅助工具变动（例：`chore: 更新依赖包版本`）
- `ci`：CI/CD 配置（例：`ci: 修改 GitHub Actions 配置`）
- `revert`：回滚提交（例：`revert: 回滚上一版`）

## 类型选择决策规则

按以下顺序判断，命中后即使用该类型：

1. **是否回滚历史提交？**
   - 是：用 `revert`
2. **是否只改 CI/CD 流程或流水线配置？**
   - 是：用 `ci`
3. **是否只改文档内容（README、注释文档、接口说明）？**
   - 是：用 `docs`
4. **是否只改代码格式且不影响运行逻辑？**
   - 是：用 `style`
5. **是否主要是测试代码或测试配置？**
   - 是：用 `test`
6. **是否主要是构建、依赖、脚手架或工具链维护？**
   - 是：用 `chore`
7. **是否新增了用户可感知的功能或能力？**
   - 是：用 `feat`
8. **是否修复了已有错误、异常或错误行为？**
   - 是：用 `fix`
9. **是否没有新增功能也不是修复，主要是结构优化？**
   - 是：用 `refactor`
10. **是否核心目标是性能提升（耗时、内存、吞吐）？**
   - 是：用 `perf`

冲突处理规则：

- 同时“修复 bug + 优化结构”，优先 `fix`
- 同时“新增功能 + 重构”，优先 `feat`
- 同时“性能优化 + 重构”，优先 `perf`
- 若一次改动跨多个大类，优先使用一个 commit；标题写“主要改动”，其余改动写在正文

快速判断表：

| 改动特征 | 推荐类型 |
|---|---|
| 新增页面、新增接口、新增业务能力 | `feat` |
| 修复报错、修复线上问题、修复错误逻辑 | `fix` |
| 仅改 README / 文档 / 注释文档 | `docs` |
| 仅调整格式（空格、缩进、lint 格式化） | `style` |
| 不改行为的结构调整（拆函数、提取模块） | `refactor` |
| 降低耗时/内存、提升吞吐或加载速度 | `perf` |
| 新增或修改单测/集成测试/E2E | `test` |
| 升级依赖、脚手架、构建脚本、工程维护 | `chore` |
| 修改 CI 流程、流水线、Actions 配置 | `ci` |
| 撤销已提交改动 | `revert` |

## scope 命名建议

`scope` 用于标记影响模块，推荐使用短名、小写、统一词汇。

常见 scope 示例：

- `auth`：登录、鉴权、权限
- `api`：接口层、请求封装
- `ui`：页面组件、交互样式
- `router`：路由配置与守卫
- `state`：状态管理（store）
- `deps`：依赖升级
- `build`：构建配置
- `ci`：流水线配置
- `docs`：文档体系

使用规则：

- 不确定模块时可以省略 scope：`fix: 修复空指针异常`
- 一次只填一个 scope，避免 `auth-api-ui` 这种组合
- 同项目保持一致命名，不混用 `user` / `users` / `usr`

推荐标题格式：

`<type>(<scope>): <summary>`

## summary 写作规则

- 除非用户明确要求，否则默认使用中文提交信息（标题和正文）
- 用动词开头，描述“做了什么价值改变”
- 控制在 50-72 字符内，避免过长
- 不写实现细节（细节放正文）
- 避免空泛描述：如“update code”“fix issue”

好的示例：

- `feat(auth): 支持短信验证码登录`
- `fix(order): 修复退款状态未同步问题`
- `perf(image): 减少首屏图片加载耗时`

不推荐示例：

- `feat: update`
- `fix: modify bug`
- `refactor: optimize code`

示例：

`feat(auth): add token refresh flow`

## 多改动合并提交规则

当一次改动包含多个目标时，默认使用一个 commit。

合并原则：

- 标题只写本次“主要价值改动”
- 次要改动放在正文分点列出
- 正文每条一句话，尽量不超过 30 字
- 正文总字数不超过 200 字

合并示例：

- 标题：`feat(order): 新增退款申请入口`
- 正文：
  - `补充退款状态修复`
  - `新增退款流程单元测试`
  - `调整退款相关 CI 任务`

## BREAKING CHANGE 规则

当改动不兼容旧行为（接口字段变更、配置项删除、命令参数变化）时，使用以下规则：

- 标题使用 `!` 标记：`feat(api)!: 调整用户详情返回结构`
- 正文必须包含 `BREAKING CHANGE:` 描述迁移方式

示例：

```text
feat(api)!: 调整用户详情返回结构

BREAKING CHANGE: user_name 字段已改为 username，调用方需同步修改解析逻辑。
```

## 提交正文模板

推荐在复杂改动中补充正文，结构如下：

```text
<type>(<scope>): <summary>

- 主要改动: 一句话说明核心变化
- 次要改动: 列 1-3 条补充项
- 验证结果: 一句话说明验证方式
```

正文约束：

- 每条尽量不超过 30 字
- 总字数不超过 200 字

正文裁剪优先级：

- 保留优先级：`主要改动` > `验证结果`
- 当改动点较多时，可只保留“主要改动 + 次要改动”
- 改动点很多且接近字数上限时，删除“验证结果”

## 执行步骤

1. 暂存目标文件：`git add <files...>`
2. 先生成提交信息草稿并展示给用户预览，然后使用 `AskQuestion` 进行交互式确认（不要让用户手动输入）：
   - 推荐问题：`是否使用该提交信息并立即提交？`
   - 推荐选项：
     - `使用该提交信息并提交`
     - `我想修改标题或正文`
     - `取消本次提交`
   - 仅当用户选择“使用该提交信息并提交”时进入下一步 `git commit`
   - 若用户选择“我想修改标题或正文”，先让用户编辑草稿，再次发起同一交互确认
   - 若用户选择“取消本次提交”，停止执行，不提交
3. 用户确认“使用该提交信息并提交”后，再使用 HEREDOC 执行提交，避免引号转义问题：

```bash
git commit -m "$(cat <<'EOF'
feat(scope): concise summary

- 主要改动: ...
- 次要改动: ...
- 验证结果: ...

EOF
)"
```

提交前交互示例（草稿预览后立即发起）：

```json
{
  "title": "请确认提交信息",
  "questions": [
    {
      "id": "confirm_commit_message",
      "prompt": "是否使用该提交信息并立即提交？",
      "options": [
        { "id": "commit_now", "label": "使用该提交信息并提交" },
        { "id": "edit_message", "label": "我想修改标题或正文" },
        { "id": "cancel_commit", "label": "取消本次提交" }
      ]
    }
  ]
}
```

4. 提交后校验：
   - `git status`
   - `git show --stat --oneline -1`
5. 提交完成后使用 `AskQuestion` 提供交互式选择（不要让用户手动输入）：
   - 推荐问题：`这次提交是否现在推送到远程？`
   - 推荐选项：
     - `立即 push 到远程`
     - `暂不 push，稍后再说`
   - 仅当用户选择“立即 push 到远程”时执行：`git push`
   - 其余选择一律不自动执行 push

示例（提交成功后立即发起交互）：

```json
{
  "title": "提交已完成",
  "questions": [
    {
      "id": "push_after_commit",
      "prompt": "这次提交是否现在推送到远程？",
      "options": [
        { "id": "push_now", "label": "立即 push 到远程" },
        { "id": "push_later", "label": "暂不 push，稍后再说" }
      ]
    }
  ]
}
```

## 异常处理

- 若无可提交变更：提示先执行 `git add`
- 若被 hook 拦截：根据报错修复后再提交，不默认跳过 hook
- 若疑似敏感文件（如 `.env`）：先提醒用户确认是否排除

