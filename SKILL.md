---
name: workspace-backup
description: 定时备份 OpenClaw 工作区。每两小时备份一次（凌晨除外），保留7份，自动清理旧备份。使用时触发于：备份工作区、定时备份、backup、备份配置。
---

# Workspace Backup

自动备份 OpenClaw 工作区到本地，支持定时任务和手动触发。

## 工作原理

- **备份频率**：每两小时一次（06:00 - 22:00，凌晨不备份）
- **保留份数**：7份（FIFO，超出自动删除最旧）
- **备份路径**：`/root/.openclaw/backups/workspace-YYYYMMDD-HHMM.tar.gz`
- **备份脚本**：`/root/.openclaw/backup.sh`

## 备份内容

以下目录/文件**排除**在备份之外（节省空间）：
- `.learnings/` — 学习日志（可从上下文恢复）
- `node_modules/` — npm 包（可重新安装）
- `.git/` — Git 目录（可重新 clone）

## 常用操作

### 立即手动备份
```bash
/root/.openclaw/backup.sh
```

### 查看备份列表
```bash
ls -lh /root/.openclaw/backups/
```

### 解压某份备份到临时目录
```bash
tar -xzf /root/.openclaw/backups/workspace-YYYYMMDD-HHMM.tar.gz -C /tmp/
```

### 修改备份保留份数
```bash
# 编辑 backup.sh，把 tail -n +8 改成 tail -n +N
sed -i 's/tail -n +8/tail -n +15/' /root/.openclaw/backup.sh
```

### 修改备份时间（cron）
```bash
crontab -e
# 格式：分 时 日 月 周
# 例：每3小时备份一次
# 0 */3 * * * /root/.openclaw/backup.sh >> /tmp/openclaw-backup.log 2>&1
```

### 删除备份任务
```bash
crontab -l | grep -v "openclaw/backup.sh" | crontab -
```

### 恢复备份
```bash
# 1. 解压备份
tar -xzf /root/.openclaw/backups/workspace-YYYYMMDD-HHMM.tar.gz -C /tmp/

# 2. 停止 Gateway
openclaw gateway stop

# 3. 替换工作区（谨慎！）
cp -r /tmp/workspace/* /root/.openclaw/workspace/

# 4. 重启 Gateway
openclaw gateway start
```

## 触发关键词

backup、备份、定时备份、backup skill、备份技能、workspace backup
