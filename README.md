# Zero-mongodb

一个包含MongoDB官方开源源代码的完整学习仓库，包括详细的学习指南和快速参考文档。

## 📦 包含内容

### 核心代码
- **mongo-source/** - MongoDB官方开源源代码（841MB）
  - C++实现的数据库引擎
  - 完整的副本集、分片系统
  - JavaScript shell和脚本支持
  
### 学习文档
- **MONGODB_LEARNING_GUIDE.md** - 完整的学习路线图
  - 项目架构概览
  - 核心组件详解
  - 编译和运行指南
  - 学习路径建议（初级→中级→高级）
  
- **QUICK_REFERENCE.md** - 快速参考手册
  - 文件结构速查
  - 关键类和接口
  - 数据流图解
  - 常用命令集合

## 🚀 快速开始

### 1. 查看学习指南

```bash
cat MONGODB_LEARNING_GUIDE.md
```

### 2. 了解项目结构

MongoDB源代码主要目录：

```
mongo-source/
├── src/mongo/                 # 核心源代码
│   ├── db/                   # 数据库引擎（最大，103MB）
│   ├── s/                    # 分片系统
│   ├── bson/                 # BSON序列化
│   ├── shell/                # mongosh命令行
│   ├── transport/            # 网络层
│   └── ...
├── docs/                     # 文档
├── jstests/                  # JavaScript测试
├── buildscripts/             # 构建脚本
└── bazel/                    # Bazel构建系统
```

### 3. 编译和运行

参考 `mongo-source/docs/building.md` 和 `MONGODB_LEARNING_GUIDE.md` 中的编译步骤。

### 4. 运行测试

```bash
cd mongo-source
python buildscripts/resmoke.py --suite=jstests/core
```

## 📚 学习路径

### 初级（1-2周）
- ✅ 理解项目结构
- ✅ 学习BSON格式
- ✅ 熟悉命令行工具

### 中级（2-4周）
- 研究查询执行引擎
- 学习索引系统
- 了解复制机制

### 高级（4-8周）
- 事务处理深入
- 分片系统研究
- 存储引擎优化

## 🔍 快速导航

| 目标 | 查阅资源 |
|------|--------|
| 了解总体架构 | MONGODB_LEARNING_GUIDE.md - 架构部分 |
| 找特定代码位置 | QUICK_REFERENCE.md - 文件结构速查 |
| 学习执行流程 | QUICK_REFERENCE.md - 数据流图 |
| 编译和构建 | MONGODB_LEARNING_GUIDE.md - 编译与运行 |
| 贡献代码 | MONGODB_LEARNING_GUIDE.md - 贡献指南 |

## 💡 关键概念速查

### 核心组件

1. **Query Engine** (`src/mongo/db/query/`)
   - 查询规划和优化
   - 执行引擎（PlanStage）

2. **Storage Layer** (`src/mongo/db/storage/`)
   - 存储引擎抽象
   - WiredTiger集成

3. **Replication** (`src/mongo/db/repl/`)
   - 副本集管理
   - OpLog同步

4. **Sharding** (`src/mongo/s/`)
   - 分片数据分布
   - 路由和均衡

5. **BSON** (`src/mongo/bson/`)
   - 二进制JSON格式
   - 序列化/反序列化

## 🧪 测试

MongoDB包括：
- **JTests**: JavaScript测试框架（`jstests/`）
- **C++ Unit Tests**: Google Test框架

运行测试：
```bash
# Python所有重要测试
python buildscripts/resmoke.py --suite=jstests/core

# 运行特定测试
python buildscripts/resmoke.py --suite=jstests/repl/
```

## 📖 资源链接

- **官方仓库**: https://github.com/mongodb/mongo
- **官方文档**: https://docs.mongodb.com/manual/
- **社区论坛**: https://mongodb.com/community/forums/
- **GitHub Issues**: https://jira.mongodb.org/
- **规范**: https://github.com/mongodb/specifications

## 📋 文件清单

```
Zero-mongodb/
├── README.md                          # 本文件
├── MONGODB_LEARNING_GUIDE.md         # 详细学习指南 ⭐
├── QUICK_REFERENCE.md                # 快速参考手册 ⭐
└── mongo-source/                     # 完整源代码
    ├── src/                          # C++源代码
    ├── docs/                         # 文档
    ├── jstests/                      # JavaScript测试
    ├── buildscripts/                 # 构建脚本
    ├── README.md                     # MongoDB README
    └── CONTRIBUTING.rst              # 贡献指南
```

## 🎯 推荐学习步骤

1. 📖 阅读本README了解整体结构
2. 📚 深入学习 `MONGODB_LEARNING_GUIDE.md` 
3. 🔍 使用 `QUICK_REFERENCE.md` 快速定位代码
4. 💻 尝试编译和运行MongoDB
5. 🔧 修改源代码进行实验
6. 🧪 运行测试验证修改
7. 📤 考虑向官方repo贡献

## 💬 常见问题

**Q: MongoDB源代码主要用什么语言？**
A: 主要是C++17，还有Python和JavaScript。

**Q: 如何快速找到特定功能的代码？**
A: 使用QUICK_REFERENCE.md中的查找方法，或grep搜索。

**Q: 可以修改源代码后编译吗？**
A: 可以！参考docs/building.md编译，运行测试验证。

**Q: 如何贡献代码给MongoDB？**
A: Fork官方仓库，修改后提交PR，参考CONTRIBUTING.rst指南。

## 📝 更新记录

- **2026-03-17**: 初始创建，包含最新的MongoDB源代码和学习文档

## 📜 许可证

MongoDB源代码采用 Server Side Public License (SSPL) v1
详见 `mongo-source/LICENSE-Community.txt`

---

**开始学习MongoDB源代码之旅！** 🚀

建议从 `MONGODB_LEARNING_GUIDE.md` 开始，这是一份最全面的学习资源。