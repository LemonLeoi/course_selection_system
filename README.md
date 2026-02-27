# 学生管理系统技术文档

## 1. 系统概述

本系统是为西十高级中学设计的学生管理系统，包含学生端功能模块，主要实现学生主页、选科意向、成绩查询和请假申请等功能。

## 2. 学生端功能模块

### 流程图

```mermaid
graph TD
    subgraph 学生端功能模块
        A[学生主页 student_admin.html] --> B[公告通知]
        A --> C[课程表]
        A --> D[功能导航]
        
        E[选科意向 course_selection.html] --> F[科目选择]
        E --> G[提交审核]
        
        H[成绩查询 student_scores.html] --> I[学期筛选]
        H --> J[成绩展示]
        H --> K[排名分析]
        
        L[请假申请 leave_application.html] --> M[填写表单]
        L --> N[提交审批]
        L --> O[记录查询]
    end
    
    subgraph 数据交互
        B -->|需实现| P[通知API]
        C -->|需实现| Q[课表API]
        F -->|需实现| R[选科API]
        J -->|需实现| S[成绩API]
        M -->|需实现| T[请假API]
    end
    
    subgraph 数据存储
        P & Q & R & S & T --> U[(数据库)]
    end
```



### 2.1 学生主页 (student_admin.html)

**功能说明**：

- 展示学校公告和考试通知
- 显示当前课程表
- 提供快速导航到其他功能模块的入口

**实现文件**：

- `student_admin.html` - 主页面布局和样式
- `static/img/` - 存放相关图片资源
- `static/js/` - 相关JavaScript脚本

### 2.2 选科意向 (course_selection.html)

**功能说明**：

- 允许学生选择首选科目和赋分科目
- 提交选科意向到教务管理系统
- 防止重复提交

**实现文件**：

- `course_selection.html` - 选科表单页面
- 相关JavaScript处理表单验证和提交逻辑

```mermaid
sequenceDiagram
    学生->>前端: 选择科目组合
    前端->>后端: 提交选科数据(POST)
    后端->>数据库: 存储选科记录
    后端-->>前端: 返回提交结果
    前端->>学生: 显示提交状态
```

### 2.3 成绩查询 (student_scores.html)

**功能说明**：

- 按学期查看各科考试成绩
- 显示班级和年级排名
- 成绩状态可视化（优秀、良好等）

**实现文件**：

- `student_scores.html` - 成绩展示页面
- 相关JavaScript处理数据加载和渲染

```mermaid
graph LR
    A[成绩查询] --> B[学期选择]
    B --> C[科目成绩]
    C --> D[班级排名]
    C --> E[年级排名]
    C --> F[成绩分析]
```

### 2.4 请假申请 (leave_application.html)

**功能说明**：

- 填写请假申请表单
- 提交请假申请到班主任审核
- 查看请假记录和状态

**实现文件**：

- `leave_application.html` - 请假申请页面
- 相关JavaScript处理表单提交和记录展示

```mermaid
graph TB
    A[请假申请] --> B[填写表单]
    B --> C[提交审核]
    C --> D[班主任审批]
    D --> E[批准/拒绝]
    E --> F[通知学生]
```

# 普通教职工技术文档

## 1. 系统概述

本系统是为西十高级中学设计的教师管理平台，主要面向普通教职工提供教学管理功能。系统包含主页展示、教学计划管理和考试成绩管理三大核心模块。

## 2. 用户功能与对应文件

### 流程图

```mermaid
graph TD
    subgraph 教师端功能模块
        A[教师主页 teacher_admin.html] --> B[考试通知]
        A --> C[教师课表]
        A --> D[周次查询]
        B --> E[关键词搜索]
        C --> F[表格展示]
        D --> G[周次切换]

        H[教学计划 teaching_progress.html] --> I[学期周次]
        H --> J[科目展示]
        H --> K[教学进度]
        K --> L[理论教学]
        K --> M[实验实践]
        K --> N[复习测试]

        O[成绩管理 exam_score_management.html] --> P[班级成绩]
        O --> Q[成绩编辑]
        O --> R[数据验证]
    end

    subgraph 待实现接口
        B --> S[通知API]
        C --> T[课表API]
        E --> U[搜索API]
        G --> V[校历API]
        I --> W[学期API]
        J --> X[科目API]
        P --> Y[成绩API]
        Q --> Z[提交API]
    end

    subgraph 数据存储
        S & T & U & V & W & X & Y & Z --> DB[(数据库)]
    end
```

### 2.1 教师主页 (`teacher_admin.html`)

**功能说明**:

- 展示考试通知信息
- 显示教师课表
- 提供周次查询功能
- 考试通知搜索功能

**实现细节**:

- 使用固定侧边栏导航
- 主内容区分为考试通知和课表两部分
- 考试通知支持关键词搜索
- 课表以表格形式展示一周课程安排

### 2.2 教学计划 (`teaching_progress.html`)

**功能说明**:

- 展示当前学期和周次
- 显示教师所授科目
- 分理论教学、实验实践、复习测试三部分展示教学计划
- 以表格形式详细展示教学内容

**实现细节**:

- 使用响应式表格布局
- 分模块展示教学计划
- 预留了API接口注释供后端连接

### 2.3 考试成绩管理 (`exam_score_management.html`)

**功能说明**:

- 展示教师所管理班级的学生成绩
- 支持成绩编辑和保存
- 按学生学号、姓名、班级和科目组织数据

**实现细节**:

- 使用可编辑表格
- 实现编辑/保存状态切换
- 前端数据验证(成绩必须为数字)

# 班主任端技术文档

## 1. 文件与功能对应表

| 功能模块     | 对应文件                       | 主要功能                           |
| ------------ | ------------------------------ | ---------------------------------- |
| 班主任主页   | `h_teacher_admin.html`         | 展示考试通知、课表信息             |
| 教学计划     | `h_teaching_progress.html`     | 查看和接收教务管理处发布的教学计划 |
| 考试成绩管理 | `h_exam_score_management.html` | 管理任教班级的成绩数据             |
| 请假管理     | `leave_manage.html`            | 处理学生请假申请                   |

## 2. 功能实现说明

### 流程图

```mermaid
graph TD
    subgraph 班主任功能模块
        A[班主任主页 h_teacher_admin.html] --> B[考试通知]
        A --> C[班级课表]
        A --> D[周次查询]
        B --> E[通知搜索]
        C --> F[课表展示]
        D --> G[周次切换]

        H[教学计划 h_teaching_progress.html] --> I[理论教学]
        H --> J[实验实践]
        H --> K[复习测试]
        H --> L[学期信息]

        M[成绩管理 h_exam_score_management.html] --> N[成绩编辑]
        M --> O[成绩保存]
        M --> P[成绩分析]

        Q[请假管理 leave_manage.html] --> R[请假审批]
        Q --> S[审批记录]
    end

    subgraph 待开发接口
        B --> T[通知API]
        C --> U[课表API]
        E --> V[搜索API]
        G --> W[校历API]
        I & J & K --> X[教学计划API]
        N --> Y[成绩提交API]
        P --> Z[分析API]
        R --> a[审批API]
    end

    subgraph 数据存储
        T & U & V & W & X & Y & Z & a --> b[(数据库)]
    end
```



### 2.1 班主任主页 (`h_teacher_admin.html`)

**实现功能**:

- 展示最新的考试通知信息
- 显示当前班级的课程表
- 提供周次查询功能
- 考试通知搜索功能

**技术实现**:

- 使用静态HTML表格展示课表
- 模拟数据展示考试通知
- 简单的JavaScript搜索功能

### 2.2 教学计划 (`h_teaching_progress.html`)

**实现功能**:

- 展示理论教学、实验与实践、复习与测试三部分教学计划
- 显示当前周次和学期信息
- 科目信息展示

**技术实现**:

- 使用表格布局展示教学计划
- 静态数据展示
- 预留了API接口注释

### 2.3 考试成绩管理 (`h_exam_score_management.html`)

**实现功能**:

- 展示任教班级学生成绩
- 提供成绩编辑功能
- 成绩保存功能

**技术实现**:

- 表格展示成绩数据
- 内容可编辑功能实现
- 模拟数据操作

### 2.4 请假管理 (`leave_manage.html`)

**实现功能**:

- 展示待处理请假申请
- 同意/驳回请假申请
- 展示已处理请假记录

**技术实现**:

- 模拟消息队列管理请假申请
- 简单的审批流程
- 状态变更功能

```mermaid
graph TD
  A[学生请假申请] --> B[班主任审批]
  B --> C{审批结果}
  C -->|同意| D[教务管理员]
  C -->|驳回| E[学生端通知]
  F[教务管理处] --> G[教学计划发布]
  G --> H[班主任端接收]
  I[成绩录入] --> J[成绩系统]
  J --> K[班主任查看/编辑]
```



# 教务管理系统技术文档

## 1. 系统概述

本教务管理系统是为西十高级中学设计的综合管理平台，包含学生管理、教师管理、课程管理、考试管理和学籍管理等功能模块。系统采用前后端分离架构，前端使用HTML、CSS和JavaScript实现，后端将使用Python Flask框架开发。

## 2. 用户角色与功能对应文件

### 流程图

```mermaid
graph TD
    subgraph 教务管理端系统
        A[教务主页 edu_admin_dashboard.html] --> B[数据统计]
        A --> C[考试通知]
        A --> D[功能导航]
        
        E[学生管理 edu_student_manage.html] --> F[信息管理]
        E --> G[成绩管理]
        E --> H[搜索筛选]
        
        I[教师管理 edu_teacher_manage.html] --> J[信息管理]
        I --> K[班级分配]
        I --> L[班主任设置]
        
        M[课程管理 edu_course_manage.html] --> N[课程设置]
        M --> O[课表发布]
        M --> P[课程分析]
        
        Q[考试管理] --> R[考试安排]
        Q --> S[监考分配]
        Q --> T[成绩分析]
        
        U[学籍管理 edu_student_status_manage.html] --> V[学籍变更]
        U --> W[学籍统计]
        U --> X[证明打印]
    end
    
    subgraph 数据接口层
        B --> Y1[统计API]
        C --> Y2[通知API]
        F --> Y3[学生API]
        G --> Y4[成绩API]
        J --> Y5[教师API]
        N --> Y6[课程API]
        O --> Y7[排课API]
        R --> Y8[考试API]
        V --> Y9[学籍API]
    end
    
    subgraph 数据存储
        Y1 & Y2 & Y3 & Y4 & Y5 & Y6 & Y7 & Y8 & Y9 --> Z[(教务数据库)]
    end
```



#### 1) 主页功能（edu_admin_dashboard.html）

**功能说明**:

- 实时统计全校师生人数、课程总数、考试数量
- 接收并显示考试事务管理发布的考试通知
- 提供快捷入口到各管理模块

#### 2) 学生管理（edu_student_manage.html）

**功能说明**:

- 学生信息增删改查
- 学生成绩管理
- 学生信息搜索与筛选

#### 3) 教师管理（edu_teacher_manage.html）

**功能说明**:

- 教师信息管理
- 教师任课班级分配
- 班主任设置
- 教师信息统计



#### 4) 课程管理（edu_course_manage.html）

**功能说明**:

- 课程信息管理
- 课表发布
- 课程统计与分析



#### 5) 考试事务管理

- **文件**: 
  - `edu_exam_affairs_management.html` (管理端)
  - `edu_exam_notice.html` (查看端)
- **功能说明**:
  - 考试信息发布与管理
  - 考试通知发送
  - 考试安排与监考分配

#### 6) 学生学籍管理（edu_student_status_manage.html）

**功能说明**:

- 学生学籍信息管理
- 学籍状态变更
- 学籍统计与分析
- 学籍证明打印



## 3. 系统关系图

```mermaid
graph TD
    A[教务管理系统] --> B[学生管理]
    A --> C[教师管理]
    A --> D[课程管理]
    A --> E[考试管理]
    A --> F[学籍管理]
    
    B --> G[学生信息]
    B --> H[成绩管理]
    
    C --> I[教师信息]
    C --> J[任课安排]
    C --> K[班主任管理]
    
    D --> L[课程设置]
    D --> M[课表管理]
    
    E --> N[考试安排]
    E --> O[成绩分析]
    
    F --> P[学籍信息]
    F --> Q[状态管理]
    
    G --> R[数据库]
    I --> R
    L --> R
    N --> R
    P --> R
```





