# Chinese Lunar Calendar

公农历双显的日历 Web 应用：查农历和节气节日、管理倒计时、生成分享海报。

## 功能

- 农历 / 公历双历：1900–2100 年农历换算，24 节气、传统节日、干支纪年与生肖；点击任意日期查看详情
- 月历视图：月网格 + 周数显示，周起始日可切换
- 倒计时管理：
  - 日期支持农历 / 公历两种录入
  - 重复规则基于锚点 + 间隔：不重复 / 按天 / 按周 / 按月 / 按年，间隔 1–99（如每 6 周一次），按周可指定星期
  - 分类（生活 / 工作 / 纪念日 / 节日 / 其他）、8 色强调色、自定义图标
- 倒计时海报：将倒计时条目生成为海报图
- 全屏倒计时页：单条倒计时全屏展示，秒级刷新
- 设置本地持久化（localStorage），无账号无后端

## 技术栈

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Base UI

## 本地运行

```bash
pnpm install
pnpm dev      # http://localhost:3000
pnpm build    # 生产构建
```

## 部署

Vercel 导入仓库即可，框架自动识别为 Next.js，构建命令 `pnpm build`，无额外配置。

## 目录结构

```
app/                    # 页面路由、全局样式
components/             # 日历主体、倒计时表单/海报/全屏页、设置页
lib/
├── lunar.ts            # 农历核心算法（1900–2100，含节气/干支/生肖）
├── countdown.ts        # 倒计时结构与重复规则计算
├── countdown-icons.ts  # 分类图标映射
└── preferences.ts      # 偏好设置（周起始、显示项）
```
