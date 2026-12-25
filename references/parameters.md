# 参数速查表

| 动效 | 参数 |
|---|---|
| 波纹 Ripple | 按下位置扩散，透明度 0.25，0.6s，松手不截断 |
| 复选框 Draw | 对勾一笔画 0.35s ease-out，背景同步填充 |
| 按压回弹 | scale 0.94，刚度 260，阻尼 18 |
| 点赞迸发 | 放大 1.25，6 粒子，0.4s |
| 加载转圈 | ≤1.2s/圈 |
| 开关滑动 | 0.3s 轻微过冲 |
| 纹理进度 | 六纹理 12s 无缝循环（可选不强加） |
| 对比度 | 正文/次要字 ≥4.5:1，大字 ≥3:1，深浅都验 |
| 配色比例 | 同色系约 90%，对比色 ≤10% |
| 身份色 | 色相拉开约 40°+明度错开，如深海蓝/紫罗兰 |
| 图表 tooltip | cursor 关闭，无整列灰块 |
| 列表落地 | 飞行中渐变长相，落地同帧替换，无双影无高亮跳色 |

## 四空间映射示例（通用）

- 数据看板类：雾蓝同色系+陶土点异常，悬浮导航，点卡联动只动对应图。
- 待办类：暖纸同色系+一个点缀色点今天/选中，胶囊展开表单，波纹复选框原文参数，打勾滑落。
- 订阅/财务类：蓝紫同色系，身份色深海蓝/紫罗兰，+ 号展开新增与同步，琥珀只点即将扣款。
- 一屏/小组件类：石墨蓝灰同色系+琥珀点关键数字，天气背景加可读层，拉绳昼夜。
| 强 ease-out（入场/离场） | cubic-bezier(0.23, 1, 0.32, 1) |
| 强 ease-in-out（屏内移动） | cubic-bezier(0.77, 0, 0.175, 1) |
| 时长预算 | 按压 100–160ms；小浮层 125–200ms；下拉 150–250ms；常规 UI ≤300ms（词典定版参数除外） |
| 入场起始 | scale 0.9–0.97 + opacity 0，禁止 scale(0)；浮层 transform-origin 对准触发点 |
| 可打断 | transition/弹簧，不用 keyframes；只动 transform/opacity，禁止 transition: all |
| 反模式清单 | 开工前按空间类型列 3–5 条「绝不出现什么」，验收逐条对照 |
| 主规则+覆盖 | 共用原则为主规则，空间皮肤差异记覆盖项，改主规则逐空间核对覆盖 |
| 文字韧性 | 375px/放大字号不裁切；截断有看全文路径；徽章不只靠颜色 |
| 表单容错 | 失败不丢输入、改对清错、未保存关闭提醒、IME 组词回车不提交 |
| 触控底线 | 热区 ≥44×44px、间距 ≥8px、键盘焦点可见、桌面 cursor: pointer |
| 组件优先 | 复杂交互先查 20 组件清单（Sonner/cmdk/input-otp/Number Flow/Embla/dnd-kit/React Day Picker/Dropzone/TanStack Table/Floating UI/Radix/Headless UI/Vaul/Resizable Panels/Recharts/React Hook Form/React Hot Toast/React Select/Swiper/React Markdown），同类二选一，皮肤与词典参数对齐主规则 |
