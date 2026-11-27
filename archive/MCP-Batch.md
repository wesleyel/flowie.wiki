# Agent MCP 批量操作

状态：已完成（`bec40e2`），保留作为设计记录。

现状（实施前）：一次真实整理作文的会话调了 159 次 Flowie MCP，其中 `update` 116 次（一条一次）、`create` 17 次、`move` 14 次（都移到同一个父节点）、`read` 12 次。每次写入都是一个撤销步，116 次 update 等于 116 个撤销步，模型改错了几乎没法撤回。工具定义在 `crates/flowie-app/src/agent/mcp.rs`，实现在 `crates/flowie-app/src/agent/tools.rs`。

- [x] 新增 `batch` 工具：`ops` 数组，每项是 `create` / `update` / `move` / `delete` / `complete`，参数和单条工具一致。
  - 整批原子执行：任何一项失败就全部不生效，并报出是第几项、为什么。
  - 整批只算一个撤销步。
  - `create` 可以带临时 key，后面的 op 用它当 `parent` / `after` / `id`，这样新建再挂子节点也能一次完成；返回结果里给出临时 key 对应的真实 id。
- [x] `move` 支持 `ids: []`，一次把多条移到同一位置（按给出的顺序），和 `delete` 一样。
- [x] `read` 支持 `ids: []`，一次返回多个子树。
- [x] 更新 MCP server instructions：多处写入合并成一次 `batch`，不要逐条调用。
