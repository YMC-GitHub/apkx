# apkx - Alpine Linux APK Mirror Switcher

## Introduction

apkx is a lightweight tool for quickly switching Alpine Linux APK mirrors. It supports major domestic and international mirrors, automatically backs up original configurations, and enables one-click switching with package index updates.

## Features

- 🚀 One-click mirror switching
- 📦 Support for major domestic and international mirrors (Alibaba Cloud, Tsinghua, USTC, Huawei, Tencent, etc.)
- 💾 Automatic backup of original configuration
- 🔄 Automatic package index update
- 🎯 Support for custom mirrors
- 📁 Automatic Alpine version detection

## Installation

### Linux/macOS

```bash
# Download binary
wget https://github.com/ymc-github/apkx/releases/latest/download/apkx-linux-amd64
chmod +x apkx-linux-amd64
sudo mv apkx-linux-amd64 /usr/local/bin/apkx

# Verify installation
apkx version
```

## Quick Start

### View Help

```bash
apkx help
apkx --help
apkx -h
```

### List All Mirrors

```bash
apkx list
```

### Switch to a Specific Mirror

```bash
# Switch to Alibaba Cloud mirror
apkx aliyun

# Switch to Tsinghua mirror
apkx qinghua

# Switch to USTC mirror
apkx ustc

# Switch to Huawei mirror
apkx huawei

# Switch to Tencent mirror
apkx tencent

# Switch to official mirror
apkx alpine
```

### View Current Mirror

```bash
apkx current
```

### Restore Default Mirror

```bash
apkx --restore
```

### View Version

```bash
apkx version
apkx --version
apkx -v
```

## Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| `list` | List all available mirrors | `apkx list` |
| `current` | Show current mirror in use | `apkx current` |
| `version`, `--version`, `-v` | Show version information | `apkx version` |
| `help`, `--help`, `-h` | Show help information | `apkx help` |
| `aliyun` | Switch to Alibaba Cloud mirror | `apkx aliyun` |
| `qinghua` | Switch to Tsinghua mirror | `apkx qinghua` |
| `ustc` | Switch to USTC mirror | `apkx ustc` |
| `huawei` | Switch to Huawei mirror | `apkx huawei` |
| `tencent` | Switch to Tencent mirror | `apkx tencent` |
| `alpine` | Switch to official Alpine mirror | `apkx alpine` |
| `--set` | Set custom mirror URL | `apkx --set "URL"` |
| `--restore` | Restore backed up mirror | `apkx --restore` |

## Supported Mirrors

| Mirror | Command | Description |
|--------|---------|-------------|
| Alibaba Cloud | `aliyun` | Fast access in China |
| Tsinghua University | `qinghua` | Recommended for education networks |
| USTC | `ustc` | Stable and reliable in China |
| Huawei Cloud | `huawei` | Enterprise-grade stability |
| Tencent Cloud | `tencent` | Fast access in China |
| Official | `alpine` | International official mirror |

## Usage Examples

### First-Time Use

```bash
# 1. List available mirrors
apkx list

# 2. Switch to Alibaba Cloud mirror (recommended for China)
apkx aliyun

# 3. Verify current mirror
apkx current
```

## Backup Mechanism

apkx automatically backs up the original configuration when switching mirrors:

- Backup file path: `/etc/apk/repositories.backup`
- Restore method: `apkx --restore`

## FAQ

### 1. Cannot Update Index After Switching

```bash
# Manually check mirror configuration
cat /etc/apk/repositories

# Try restoring default mirror
apkx --restore

# Switch again
apkx aliyun
```

### 2. Alpine Version Detection Fails

```bash
# Check Alpine version file
cat /etc/alpine-release

# If version detection fails, manually specify
# Edit /etc/apk/repositories directly with the mirror URL
```

### 3. Permission Denied

```bash
# Run with sudo
sudo apkx aliyun

# Or switch to root user
sudo su -
apkx aliyun
```

### 4. Backup File Overwritten

```bash
# Backup file is not overwritten if it already exists
# To force a new backup, manually backup
cp /etc/apk/repositories /etc/apk/repositories.backup.manual
```

## Environment Variables

```bash
# Custom backup path (not yet supported)
# Use default path: /etc/apk/repositories.backup
```

## License

MIT License

---

**Happy Alpine! 🐧**
