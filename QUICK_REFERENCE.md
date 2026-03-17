# MongoDB 源代码架构速查手册

## 🗂️ 文件结构速查

### 按功能分类查找代码

#### 数据操作相关
```
src/mongo/db/ops/         # CRUD操作（Create, Read, Update, Delete）
src/mongo/db/commands/    # 所有MongoDB命令实现（100+个）
src/mongo/db/query/       # 查询规划和优化
src/mongo/db/exec/        # 查询执行引擎
```

#### 存储和索引
```
src/mongo/db/storage/     # 存储引擎抽象层
src/mongo/db/index/       # 索引数据结构
src/mongo/db/catalog/     # 表(Collection)和数据库管理
```

#### 复制和分片
```
src/mongo/db/repl/        # 副本集复制逻辑
src/mongo/s/              # 分片系统
src/mongo/s/catalog/      # 分片元数据
```

#### 网络和通信
```
src/mongo/transport/      # 网络I/O框架
src/mongo/rpc/            # Wire Protocol实现
src/mongo/bson/           # BSON序列化
```

#### 工具和辅助
```
src/mongo/client/         # 客户端库
src/mongo/shell/          # mongosh命令行
src/mongo/scripting/      # JavaScript支持
src/mongo/util/           # 工具库（线程池、缓存等）
```

---

## 🔑 关键类和接口

### 核心数据结构

| 类名 | 位置 | 用途 |
|-----|------|------|
| `Document` | bson/ | BSON文档表示 |
| `Query` | query/ | 查询对象 |
| `OperationContext` | db/ | 操作上下文 |
| `Collection` | db/catalog/ | 集合对象 |
| `Database` | db/ | 数据库对象 |
| `StorageEngine` | db/storage/ | 存储引擎接口 |
| `RecordStore` | db/storage/ | 记录存储接口 |
| `SortedDataInterface` | db/storage/ | 索引接口 |
| `Cursor` | db/ | 查询游标 |
| `ClientConnection` | transport/ | 客户端连接 |

### 重要基类

```cpp
// 执行计划基类
class PlanStage {
    virtual StageState work(WorkingSetID* out) = 0;
};

// 存储引擎基类
class StorageEngine {
    virtual RecordStore* getRecordStore() = 0;
    virtual SortedDataInterface* getIndex() = 0;
};

// 命令基类
class Command {
    virtual Status run(OperationContext* opCtx) = 0;
};
```

---

## 🔍 查找特定功能的方法

### 方法1: 按命令名找实现

```bash
# 查找find命令的实现
grep -r "class FindCommand" src/mongo/db/commands/

# 结果: src/mongo/db/commands/find_cmd.cpp
```

### 方法2: 按模块查看导出函数

```bash
# 查看db模块的导出
cat src/mongo/db/BUILD.bazel | grep -A5 "db_sources"
```

### 方法3: 追踪函数调用

```bash
# 查找调用特定函数的所有地方
grep -r "executeCommand" src/mongo/db/ --include="*.cpp" | head -20
```

---

## 📊 数据流图

### 完整请求处理流程

```
┌─────────────────┐
│  客户端连接      │ mongosh/drivers
└────────┬────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  transport/service_entry_point.cpp  │ 接收消息
│  (ServiceEntryPointImpl)              │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  rpc/op_msg.cpp                      │ 解析OpMsg
│  (parseOpMsg)                        │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/service_context.cpp              │ 分派命令
│  (ServiceContext::getOpObserver)     │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/commands/                        │ 执行命令
│  (各种Command实现)                   │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/query/                           │ 查询规划
│  (QueryPlanner::plan)                │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/exec/                            │ 执行计划
│  (各种PlanStage子类)                 │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/storage/                         │ 存储访问
│  (RecordStore::cursor)               │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  WiredTiger引擎                      │ 数据检索
│  (第三方库)                          │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  db/repl/                            │ 复制同步
│  (ReplicationCoordinator)            │
└────────┬────────────────────────────┘
         │
         ↓
┌─────────────────────────────────────┐
│  响应客户端                          │
│  (返回结果或错误)                    │
└─────────────────────────────────────┘
```

---

## 💾 重要概念速查

### 1. OpLog 条目结构

```javascript
{
  "_id": ObjectId("..."),
  "op": "i",              // i(insert), u(update), d(delete), n(noop)
  "ns": "database.collection",
  "o": { /* 新文档 */ },
  "o2": { /* 旧文档ID */ },  // 仅更新时
  "ts": Timestamp(...),   // 操作时间戳
  "t": Long(...),         // 操作所属term
  "h": Long(...),         // OpLog条目哈希
  "v": 2,                 // OpLog版本
  "prevOpTime": Timestamp(...)
}
```

### 2. Wire Protocol 消息格式

```
┌──────────────┬──────────┬──────────────┐
│ size (4B)    │ flags(1) │ sections (?) │
│ (消息大小)    │ (标志)    │ (载荷)       │
└──────────────┴──────────┴──────────────┘
```

### 3. BSON 类型列表

```
0x01 - Double
0x02 - String
0x03 - Object (Embedded Document)
0x04 - Array
0x05 - BinaryData
0x06 - Undefined (deprecated)
0x07 - ObjectId
0x08 - Boolean
0x09 - Date
0x0A - Null
0x0B - Regular Expression
0x0C - DBPointer (deprecated)
0x0D - JavaScript Code
0x0E - Symbol (deprecated)
0x0F - JavaScript Code w/ Scope
0x10 - 32-bit Integer
0x11 - Timestamp
0x12 - 64-bit Integer
0x13 - Decimal128
0xFF - MinKey
0x7F - MaxKey
```

---

## 🧪 测试运行方式

### 运行特定JTest

```bash
# 运行单个测试文件
python buildscripts/resmoke.py --suite=jstests/core/find.js

# 运行特定测试
python buildscripts/resmoke.py --suite=jstests/core/ --test=find_limit.js

# 运行所有复制测试
python buildscripts/resmoke.py --suite=jstests/repl/
```

### 运行C++单元测试

```bash
# 使用Bazel
bazel test //src/mongo/db:query_test

# 直接运行编译后的二进制
./build/debug/mongo/db/query_test
```

---

## 🔧 常用构建命令

### Bazel构建

```bash
# 构建整个项目
bazel build //src/mongo

# 构建特定目标
bazel build //src/mongo/db:query

# 构建并测试
bazel test //src/mongo/db:query_test

# 查看依赖关系
bazel query 'deps(//src/mongo/db:query)'

# 生成编译数据库
bazel run @//tools/clang:generate_compile_database
```

### SCons构建（旧方式）

```bash
# 基本编译
python buildscripts/scons.py mongo

# 编译特定组件
python buildscripts/scons.py src/mongo/db/query/query.o

# 清理构建
python buildscripts/scons.py --clean
```

---

## 🐛 调试技巧

### GDB附加到mongod

```bash
# 启动mongod
./mongod --rest

# 在另一个终端
gdb -p $(pgrep mongod)

# 在gdb中
(gdb) break db/commands/find_cmd.cpp:100
(gdb) continue
```

### VS Code调试配置

编辑 `.vscode_defaults/launch.json` 进行调试配置。

### 日志记录

```bash
# 启用详细日志
./mongod --logLevel=debug

# 特定组件日志
./mongod --logLevel=3 --logComponent.query=5
```

---

## 📈 性能分析

### Profiling

```javascript
// 在mongo shell中
db.setProfilingLevel(1, { slowms: 100 })  // 记录>100ms的查询
db.system.profile.find().pretty()
```

### 统计信息

```javascript
db.collection.stats()    // 集合统计
db.stats()               // 数据库统计
```

---

## 🎯 常见修改模式

### 添加新命令

1. 在 `src/mongo/db/commands/` 创建新文件
2. 继承 `Command` 基类
3. 实现 `run()` 方法
4. 在 `MONGO_REGISTER_COMMAND(...)` 注册

### 修改查询执行

1. 定位在 `src/mongo/db/query/`
2. 修改 `QueryPlanner::plan()` 或相关的 `PlanStage`
3. 添加单元测试
4. 运行 `jstests/core/` 回归测试

### 优化索引

1. 修改 `src/mongo/db/index/`
2. 更新 `SortedDataInterface` 实现
3. 修改 B树算法逻辑
4. 性能基准测试

---

## 📚 源代码导航工具

### 使用Linux工具查找

```bash
# find - 查找文件
find src/mongo/db -name "*.cpp" -type f

# grep - 搜索内容
grep -r "class Database" src/mongo/db --include="*.h"

# cgrep/cscope - C++导航（可选安装）
cscope -R -b src/
cscope -d

# Tags - 创建标签文件
ctags -R src/mongo/
```

### 使用IDE

- **VS Code**: 安装C++扩展 + ClangD
- **CLion**: JetBrains IDEs for C++ development
- **Vim**: coc-clangd插件

---

## ✅ 快速检查清单

- [ ] 已克隆MongoDB仓库
- [ ] 查看了 building.md 编译指南
- [ ] 理解了项目的基本结构
- [ ] 找到了相关的源代码位置
- [ ] 运行过至少一次编译
- [ ] 执行过单元测试
- [ ] 使用debugger追踪过代码

---

## 📞 常用链接

| 资源 | 链接 |
|------|------|
| GitHub | https://github.com/mongodb/mongo |
| Issues | https://jira.mongodb.org/ |
| 规范 | https://github.com/mongodb/specifications |
| 文档 | https://docs.mongodb.com/manual/ |
| 论坛 | https://mongodb.com/community/forums/ |

---

## 版本信息

- **创建日期**: 2026年3月17日
- **基础版本**: MongoDB Latest Development
- **源大小**: 841MB
- **推荐**: 定期更新以跟踪最新变化

