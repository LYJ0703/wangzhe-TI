# 王者TI - 寻找你的本命英雄

> 25道灵魂拷问，唤醒你内心的王者

一个王者荣耀风格的 MBTI 人格测试应用，通过答题匹配最契合你的英雄。

## 快速开始

```bash
npm install
npm run dev
```

打开 http://localhost:5173/

## 可用脚本

- `npm run dev` — 启动本地开发服务器
- `npm run build` — 生产环境构建，输出到 `dist/`
- `npm run preview` — 本地预览构建结果

## 在线体验

已部署至 https://wangzhe-ti.pages.dev/

## 项目结构

```
王者TI/
├── index.html              # 应用入口页面
├── package.json            # 项目配置与依赖
├── package-lock.json       # 依赖版本锁定
├── public/                 # 静态资源
│   ├── data/questions.json # 主测试题目（20 道 MBTI 维度题） 
│   └── hero_images/        # 英雄立绘（用作结果页配图）
└── src/
    ├── main.js             # 应用入口逻辑
    ├── quiz.js             # 答题流程控制
    ├── result.js           # 结果渲染
    └── style.css           # 样式主题
```

## 技术栈

- Vite 5
- 原生 JavaScript / HTML / CSS
- Node.js 20.x

## License

MIT
