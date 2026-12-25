> **等软著通过了再开源。** 目前仅公开 OnlineTraining 的三个前端页面，供大家预览。

# OnlineTraining · AI 创作学习平台

OnlineTraining 面向小学三至五年级的信息科技和人工智能课堂。你可以从学生首页查看一节课的任务与进度，再进入五年级算法岛，浏览从顺序结构到决策树的课程目录。

## 本次公开的页面

| 页面 | 预览内容 | Vue 源码 |
| --- | --- | --- |
| 平台首页 | 平台介绍和学习入口 | [index.vue](src/pages/index.vue) |
| 学生首页 | 今日任务、继续学习和 AI 课程卡片 | [student.vue](src/pages/student.vue) |
| 五年级算法岛 | 学习流程、六个主题和课时目录 | [algorithms/index.vue](src/pages/algorithms/index.vue) |

所有任务和进度均为静态示例。页面无需登录，不连接学校服务，也不收集或保存个人信息。

本仓库不包含核心业务逻辑、课程练习实现、模型训练、后端服务、数据库、部署配置或真实师生数据。页面之间可以切换，不能在这里完成训练、提交作业或进行评价。

## 本地预览

使用 Node.js 22.12 或更新版本，在仓库根目录运行以下命令。

```sh
npm ci
npm run dev
```

打开终端显示的本地地址即可预览。运行 `npm run build` 可执行类型检查并生成静态文件，再用 `npm run preview` 检查构建结果。

## 使用许可

当前公开的页面沿用项目的[非商用许可](LICENSE)（NC-NoClaude-1.0）。具体使用条件见许可全文。
