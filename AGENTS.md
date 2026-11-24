# parkinson-monitor.worktrees（已归档）

`parkinson-monitor` 的历史 Git Worktree 容器（`copilot-worktree-2026-05-31T21-34-30`），已归档于 `archive/iot-firmware/parkinson-monitor.worktrees`，默认只做必要修复；主归档工程见 `archive/iot-firmware/parkinson-monitor`。

## 用途与 Target 判定

| 平台 | 需要? | 方式 |
|------|-------|------|
| 移动端 | 需要 | Flutter（子目录含 `android/`、`ios/`） |
| 智能硬件 | 需要 | BLE 可穿戴设备 50Hz 加速度计/陀螺仪实时监测 |

## 命令

```bash
cd copilot-worktree-2026-05-31T21-34-30
flutter pub get
flutter test
flutter analyze
```

## Harness / Loop（助手）

- 遵循根 `/Users/skat/AGENTS.md`：**Harness Engineering** + **Loop Engineering**
- 已归档 Worktree：默认冻结，不在此目录新增功能；Sensor = 子目录 `flutter test`

## 验证环 / Done

```bash
cd copilot-worktree-2026-05-31T21-34-30 && flutter test
```

**Done 示例**：仅在必要修复时验证子工作树 `flutter test` 通过。
