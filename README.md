# 电池安心倒计时

> 给智能门锁、保险箱等高货值设备登记电池装机日期，按倒计时估算剩余电量，临近耗尽时分级预警，提醒及时更换，防止电池漏液损坏设备。

**Live Demo**: https://ziqighhhhhh.github.io/battery-countdown/

> 倒计时按装机日期与典型续航估算，不读取电池真实电量，仅供参考。记录保存在本机浏览器（localStorage）。

## 背景

源于一份独立的电池市场痛点分析报告（另附，不与本站内容混合）：设备自带电量信号不可信或不存在，"突然没电"是最核心的用户痛点。本网站是针对该痛点提出的解决方案 Demo。

## 功能

- 登记设备：名称 + 使用场景预设（智能门锁 / 保险箱 / 燃气报警器等，可自定义月数）+ 装机日期
- 倒计时展示：剩余天数、剩余比例、建议更换日，电池图形随电量排空
- 四级状态：状态良好（>25%）→ 安全预警（≤25% 或 ≤30 天）→ 请尽快更换（≤10% 或 ≤14 天）→ 已到期
- 状态插画：森林（良好）/ 沙漠（预警）/ 雨伞（紧急）/ 星空（到期）
- 「我换了新电池」一键重置倒计时
- 「日历提醒」导出 ICS 文件，系统日历到期当天推送提醒
- 多设备管理，最紧急的自动排在最前
- PWA：可安装到手机主屏幕，素材离线缓存

## 技术

React 19 + TypeScript + Vite + Tailwind CSS + shadcn/ui + vite-plugin-pwa

```bash
npm install
npm run dev    # 开发
npm run build  # 构建到 dist/
```

## 素材来源

- 视觉风格、SVG 插画与字体来自 [animal-island-ui](https://github.com/guokaigdg/animal-island-ui)（MIT License）
- 图标：lucide-react
