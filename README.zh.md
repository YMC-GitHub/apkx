# apkx - Alpine Linux APK 镜像源切换工具

## 简介

apkx 是一款轻量级的 Alpine Linux APK 镜像源快速切换工具，支持国内外主流镜像源，自动备份原始配置，一键切换并更新软件包索引。

## 特性

- 🚀 一键切换镜像源
- 📦 支持国内外主流镜像源（阿里云、清华、中科大、华为、腾讯等）
- 💾 自动备份原始配置
- 🔄 自动更新软件包索引
- 🎯 支持自定义镜像源
- 📁 自动识别 Alpine 版本

## 安装

### Linux/macOS

```bash
# 下载二进制文件
wget https://github.com/ymc-github/apkx/releases/latest/download/apkx-linux-amd64
chmod +x apkx-linux-amd64
sudo mv apkx-linux-amd64 /usr/local/bin/apkx

# 验证安装
apkx version
```



## 快速使用

### 查看帮助

```bash
apkx help
apkx --help
apkx -h
```

### 列出所有镜像源

```bash
apkx list
```

### 切换到指定镜像源

```bash
# 切换到阿里云源
apkx aliyun

# 切换到清华源
apkx qinghua

# 切换到中科大源
apkx ustc

# 切换到华为源
apkx huawei

# 切换到腾讯源
apkx tencent

# 切换到官方源
apkx alpine
```

### 查看当前使用的源

```bash
apkx current
```

### 恢复默认源

```bash
apkx --restore
```

### 查看版本

```bash
apkx version
apkx --version
apkx -v
```

## 命令参数

| 命令 | 说明 | 示例 |
|------|------|------|
| `list` | 列出所有镜像源 | `apkx list` |
| `current` | 显示当前使用的源 | `apkx current` |
| `version`, `--version`, `-v` | 显示版本信息 | `apkx version` |
| `help`, `--help`, `-h` | 显示帮助信息 | `apkx help` |
| `aliyun` | 切换到阿里云源 | `apkx aliyun` |
| `qinghua` | 切换到清华源 | `apkx qinghua` |
| `ustc` | 切换到中科大源 | `apkx ustc` |
| `huawei` | 切换到华为源 | `apkx huawei` |
| `tencent` | 切换到腾讯源 | `apkx tencent` |
| `alpine` | 切换到官方源 | `apkx alpine` |
| `--set` | 设置自定义源 | `apkx --set "URL"` |
| `--restore` | 恢复备份的源 | `apkx --restore` |

## 支持的镜像源

| 镜像源 | 名称 | 说明 |
|--------|------|------|
| 阿里云 | `aliyun` | 国内访问速度快 |
| 清华大学 | `qinghua` | 教育网推荐 |
| 中科大 | `ustc` | 国内稳定可靠 |
| 华为云 | `huawei` | 企业级稳定 |
| 腾讯云 | `tencent` | 国内访问快 |
| 官方源 | `alpine` | 国际官方源 |

## 使用示例

### 首次使用

```bash
# 1. 查看可用源
apkx list

# 2. 切换到阿里云源（国内推荐）
apkx aliyun

# 3. 验证当前源
apkx current
```

## 备份机制

apkx 在切换镜像源时会自动备份原始配置：

- 备份文件路径：`/etc/apk/repositories.backup`
- 恢复方式：`apkx --restore`

## 常见问题

### 1. 切换后无法更新索引

```bash
# 手动检查源配置
cat /etc/apk/repositories

# 尝试恢复默认源
apkx --restore

# 重新切换
apkx aliyun
```

### 2. Alpine 版本识别失败

```bash
# 检查 Alpine 版本文件
cat /etc/alpine-release

# 如果版本识别异常，手动指定
# 编辑 /etc/apk/repositories 直接写入源地址
```

### 3. 权限不足

```bash
# 使用 sudo 运行
sudo apkx aliyun

# 或切换到 root 用户
sudo su -
apkx aliyun
```

### 4. 备份文件被覆盖

```bash
# 备份文件已存在时不重复备份
# 如需强制备份新配置，可手动备份
cp /etc/apk/repositories /etc/apk/repositories.backup.manual
```

## 环境变量

```bash
# 自定义备份路径（暂不支持）
# 直接使用工具默认路径 /etc/apk/repositories.backup
```

## 许可证

MIT License

---

**Happy Alpine! 🐧**
