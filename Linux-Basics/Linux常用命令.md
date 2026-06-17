## 1. 文件与目录操作

| 命令 | 作用 | 我的练习记录 |
|------|------|-------------|
| `pwd` | 显示当前路径 | `pwd` → 输出：`/home/kali` |
| `ls` | 列出文件 | `ls -la` → 看到隐藏文件 `.bashrc` |
| `cd` | 切换目录 | `cd /var/log` → 再 `pwd` 确认 |
| `mkdir` | 创建目录 | `mkdir test-folder` |
| `touch` | 创建空文件 | `touch notes.txt` |
| `rm` | 删除文件 | `rm notes.txt` |
| `rm -r` | 删除目录 | `rm -r test-folder/` |
| `cp` | 复制 | `cp file1.txt file2.txt` |
| `mv` | 移动/重命名 | `mv file1.txt /tmp/` |

---

## 2. 用户与权限（安全核心）

| 命令 | 作用 | 我的练习记录 |
|------|------|-------------|
| `whoami` | 当前用户 | `whoami` → `kali` |
| `id` | 用户ID和组 | `id` → `uid=1000(kali) gid=1000(kali)` |
| `sudo` | 提权执行 | `sudo apt update` → 输入密码 |
| `chmod` | 修改权限 | `chmod 755 script.sh` |
| `chown` | 修改所有者 | `sudo chown root:root file` |
| `passwd` | 修改密码 | `passwd` → 输入新密码 |

### 权限数字速查
| 数字 | 权限 | 含义 |
|------|------|------|
| 7 | rwx | 读+写+执行 |
| 6 | rw- | 读+写 |
| 5 | r-x | 读+执行 |
| 4 | r-- | 只读 |
| 0 | --- | 无权限 |

---

## 3. 网络相关命令（渗透测试常用）

| 命令 | 作用 | 我的练习记录 |
|------|------|-------------|
| `ip addr` | 查看IP地址 | `ip addr show eth0` |
| `ping` | 测试连通性 | `ping -c 4 baidu.com` |
| `netstat` | 查看端口状态 | `netstat -tlnp` |
| `ss` | 查看套接字 | `ss -tlnp` |
| `curl` | 请求网页 | `curl -I http://example.com` |
| `wget` | 下载文件 | `wget http://example.com/file` |

---

## 4. 进程与系统监控

| 命令 | 作用 | 我的练习记录 |
|------|------|-------------|
| `ps aux` | 查看所有进程 | `ps aux | grep ssh` |
| `top` | 动态监控 | `top` → 按 `q` 退出 |
| `kill -9 PID` | 强制结束进程 | `kill -9 1234` |
| `df -h` | 磁盘空间 | `df -h` |
| `free -m` | 内存使用 | `free -m` |

---

