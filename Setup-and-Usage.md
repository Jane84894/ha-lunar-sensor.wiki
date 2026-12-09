## 安装与使用

1. 在 HACS 添加当前仓库为“集成”并安装；或将发布包解压，把含有 `manifest.json` 的集成文件夹放到 Home Assistant 配置目录的 `custom_components/lunar_calendar/`。不要把整个源码仓库根目录复制成集成文件夹。
2. 重启 Home Assistant，在「设置 → 设备与服务 → 添加集成」搜索“农历传感器”。
3. 实现注册 8 个实体：农历日期、农历年、农历月、农历日、生肖、干支年、下一个传统节日及节日倒计时。实际实体 ID 以开发者工具的状态列表为准，仪表盘可参考 README 示例。
4. 当前集成按小时轮询，不注册节气实体；独立脚本和自动化示例不等同于集成功能。

[Wiki 首页](https://github.com/Jane84894/ha-lunar-sensor/wiki) · [项目 README](https://github.com/Jane84894/ha-lunar-sensor#readme)
