# AI智能组卷 - 快速开始

## 启动项目

### 1. 启动后端服务

```bash
cd questionSystem/server
go run main.go
```

服务将在 `http://localhost:8081` 启动

### 2. 启动前端服务

```bash
cd questionSystem/client
npm install  # 首次运行需要安装依赖
npm run dev
```

前端将在 `http://localhost:5173` 启动（或其他端口，查看终端输出）

## 使用AI智能组卷

### 方式一：通过Web界面（推荐）

1. 打开浏览器访问前端地址
2. 点击导航栏的"试卷管理"
3. 点击右上角的"AI智能组卷"按钮（紫色按钮）
4. 填写试卷信息：
   - 试卷标题：例如"Go语言期末考试"
   - 配置大题：
     - 单选题：10道，每题2分，简单难度，关键词"Go语言基础"
     - 多选题：5道，每题4分，中等难度，关键词"Go并发编程"
     - 编程题：2道，每题10分，困难难度，关键词"算法实现"
5. 点击"开始生成"
6. 等待1-3分钟
7. 自动跳转到试卷预览页面

### 方式二：通过API调用

```bash
curl -X POST http://localhost:8081/api/papers/ai-generate \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Go语言测试试卷",
    "sections": [
      {
        "name": "一、单选题",
        "type": 1,
        "count": 10,
        "score_each": 2,
        "difficulty": 1,
        "language": "go",
        "keyword": "Go语言基础"
      }
    ]
  }'
```

### 方式三：使用测试脚本

```bash
# 在项目根目录执行
./questionSystem/test_ai_paper.sh
```

## 配置说明

### 题型类型

- `1` - 单选题
- `2` - 多选题
- `3` - 编程题

### 难度级别

- `1` - 简单
- `2` - 中等
- `3` - 困难

### 支持的编程语言

- `go` - Go语言
- `javascript` - JavaScript
- `java` - Java
- `python` - Python
- `c++` - C++

## 示例配置

### 示例1：基础试卷（30分钟完成）

```json
{
  "title": "Go语言基础测试",
  "sections": [
    {
      "name": "一、单选题",
      "type": 1,
      "count": 10,
      "score_each": 2,
      "difficulty": 1,
      "language": "go",
      "keyword": "Go语法基础"
    },
    {
      "name": "二、多选题",
      "type": 2,
      "count": 5,
      "score_each": 4,
      "difficulty": 2,
      "language": "go",
      "keyword": "Go数据类型"
    }
  ]
}
```

总分：40分，总题数：15道

### 示例2：综合试卷（90分钟完成）

```json
{
  "title": "Go语言期末考试",
  "sections": [
    {
      "name": "一、单选题",
      "type": 1,
      "count": 20,
      "score_each": 2,
      "difficulty": 1,
      "language": "go",
      "keyword": "Go语言基础知识"
    },
    {
      "name": "二、多选题",
      "type": 2,
      "count": 10,
      "score_each": 3,
      "difficulty": 2,
      "language": "go",
      "keyword": "Go并发编程"
    },
    {
      "name": "三、编程题",
      "type": 3,
      "count": 3,
      "score_each": 10,
      "difficulty": 3,
      "language": "go",
      "keyword": "算法与数据结构"
    }
  ]
}
```

总分：100分，总题数：33道

### 示例3：专项练习（难度递进）

```json
{
  "title": "Go并发编程专项练习",
  "sections": [
    {
      "name": "一、基础题",
      "type": 1,
      "count": 5,
      "score_each": 2,
      "difficulty": 1,
      "language": "go",
      "keyword": "goroutine基础"
    },
    {
      "name": "二、进阶题",
      "type": 2,
      "count": 5,
      "score_each": 4,
      "difficulty": 2,
      "language": "go",
      "keyword": "channel通信"
    },
    {
      "name": "三、实战题",
      "type": 3,
      "count": 2,
      "score_each": 15,
      "difficulty": 3,
      "language": "go",
      "keyword": "并发模式实现"
    }
  ]
}
```

总分：60分，总题数：12道

## 注意事项

1. **生成时间**
   - 题目越多，生成时间越长
   - 10道题约需30秒-1分钟
   - 50道题约需2-3分钟

2. **题目限制**
   - 单次最多生成100道题
   - 建议每次生成20-50道题

3. **关键词设置**
   - 关键词越具体，生成的题目越精准
   - 建议使用具体的知识点，如"goroutine"而不是"并发"

4. **成本控制**
   - AI生成会消耗API额度
   - 建议先小批量测试，确认效果后再大批量生成

5. **题目质量**
   - AI生成的题目建议人工审核
   - 可以在题库中编辑或删除不合适的题目