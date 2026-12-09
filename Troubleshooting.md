## 常见问题与排障

- **列表中找不到集成**：检查 `custom_components/lunar_calendar/manifest.json` 是否位于正确层级，重启并查看 Home Assistant 日志。
- **集成添加后卡片仍为空**：先用开发者工具确认实际实体 ID 和状态，再更新卡片。部分安装的实体 ID 与 README 示例不同。
- **报 `lunardate` 依赖错误**：依赖在集成 manifest 中声明，先看 HA 日志及运行环境是否能安装依赖；在无关的系统 Python 环境里安装通常不会修复 HA。
- **倒计时用于精确提醒不吻合**：当前实现用约 29 天/月的近似算法，跨月倒计时不适合精确提醒；默认一小时轮询也不是实时推送。节气及独立脚本里的节日不一定属于本集成的输出。

[Wiki 首页](https://github.com/Jane84894/ha-lunar-sensor/wiki) · [项目 README](https://github.com/Jane84894/ha-lunar-sensor#readme)
