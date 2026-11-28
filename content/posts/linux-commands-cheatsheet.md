---
title: "Linux 常用命令速查手册"
date: 2022-07-16T21:30:00+08:00
draft: false
ShowLastMod: false
description: "按使用场景整理的 Linux 命令速查：进程、磁盘、查找、文本处理、权限、网络、日志、systemd、定时任务，每题都配可复制的命令行。"
summary: "自己的 Linux 命令备忘，按场景分，随用随查。"
categories: ["知识库"]
tags: ["Linux", "运维", "速查"]
keywords: ["Linux 命令", "shell", "运维", "速查表"]
---

这是我自己长期用的 Linux 命令备忘。不按手册的字母顺序排，按**你真的会用到它的场景**分组。

## 一、看系统在干什么

### 进程

```bash
ps aux                          # 所有进程（最常用）
ps -ef                          # 完整格式，含父子关系
ps -ef | grep java              # 找 java 进程
ps -eo pid,pcpu,pmem,comm --sort=-pcpu | head -10   # CPU 占用前 10
ps -u root                      # 只看某个用户的进程
pstree -p                       # 树状结构，看谁是谁的子进程
```

### 实时资源

```bash
top                             # 整体实时
top -p 1234                     # 只看某个进程
top -Hp 1234                    # 看该进程下的线程
top -d 10                       # 每 10 秒刷新
top -n 3                        # 刷新 3 次后退出
free -h                         # 内存
```

`free -h` 的输出里，重点是 **available** 那一列，不是 free。buff/cache 是可回收的。

### 磁盘

```bash
df -h                           # 各分区用了多少
df -i                           # inode 使用率（inode 满了照样写不进文件）
du -sh /var/log                 # 目录总大小
du -sh * | sort -rh | head -10  # 当前目录下最大的 10 项
lsblk                           # 块设备列表
```

> 遇到「磁盘没满但写不进文件」，先看 `df -i`。

## 二、文件与目录

```bash
ls -lh                           # 详细列表 + 人类可读大小
ls -lht                          # 按修改时间排序
ls -la                           # 含隐藏文件
cd -                             # 回到上一个目录
pwd                              # 当前路径
mkdir -p a/b/c                   # 递归建目录
cp -r dir1 dir2                  # 复制目录
mv file /path/                    # 移动/重命名
rm -rf dir                       # 递归删除（想清楚再回车）
ln -s /real/path /link/path      # 软链接
stat file                        # 详细元信息（权限、时间、inode）
file xxx                         # 猜文件真实类型
```

## 三、找文件与找内容

### find

```bash
find /path -name "*.log"                       # 按名字
find /path -iname "*.log"                      # 忽略大小写
find /path -type f                             # 只找普通文件
find /path -type d -name "backup*"             # 只找目录
find /path -size +100M                         # 大于 100M
find /path -mtime +7                           # 7 天前修改过
find /path -mmin -30                           # 30 分钟内修改过
find /path -user root                          # 属主是 root
find /path -empty                              # 空文件/空目录
find /path -name "*.tmp" -delete               # 找到就删
find /path -name "*.log" -exec rm -f {} \;     # 逐个执行
find /path -name "*.log" -exec rm -f {} +      # 批量执行，更快
find /path -maxdepth 2 -name "*.conf"          # 只搜两层
```

`-exec {} \;` 是每个文件调一次；`-exec {} +` 攒成一批调一次，文件多时快得多。

### grep

```bash
grep -rn "keyword" .                 # 递归 + 行号
grep -i "error" app.log              # 忽略大小写
grep -v "DEBUG" app.log              # 反选
grep -c "ERROR" app.log              # 只数行数
grep -A5 -B5 "Exception" app.log     # 前后各 5 行
grep -E "ERROR|WARN" app.log         # 扩展正则
grep -F "a.b.c" file                 # 按字面量，不当正则
grep -r --include="*.java" "TODO" .  # 限定文件类型
grep -r --exclude-dir={.git,node_modules} "x" .   # 排除目录
```

## 四、文本处理三件套

### sed（替换）

```bash
sed 's/old/new/' file                # 只输出，不改文件
sed 's/old/new/g' file               # 全部替换
sed -i 's/old/new/g' file            # 原地修改
sed -i.bak 's/old/new/g' file        # 改文件同时留备份
sed -n '10,20p' file                 # 打印 10~20 行
sed -n '/start/,/end/p' file         # 打印区间
sed '/^$/d' file                     # 删空行
sed '/^#/d' file                     # 删注释行
```

> 改配置文件前，先不加 `-i` 跑一遍看输出。

### awk（按列）

```bash
awk '{print $1}' file                       # 第一列
awk -F: '{print $1}' /etc/passwd            # 指定分隔符
awk 'NR==5' file                            # 第 5 行
awk '$3 > 100 {print $1}' file              # 条件过滤
awk '{sum+=$1} END {print sum}' file        # 求和
awk '!seen[$0]++' file                      # 去重（保序）
awk '{print length($0), $0}' file | sort -n # 按行长排序
```

### 排序、去重、统计

```bash
sort -n file                        # 数值排序
sort -rn file                       # 数值倒序
sort -k2 -n file                    # 按第二列数值
sort -u file                        # 排序去重
uniq -c file                        # 统计相邻重复次数（先 sort）
cut -d: -f1 /etc/passwd             # 取字段
wc -l file                          # 行数
```

## 五、权限与用户

权限三位数字对应 `rwx`，分别属于属主、属组、其他人。

```bash
chmod 755 file            # rwxr-xr-x
chmod 644 file            # rw-r--r--
chmod +x script.sh        # 加执行权限
chmod -R 755 dir          # 递归
chown user:group file     # 改属主和属组
chown -R user:group dir   # 递归
```

```bash
useradd -m -s /bin/bash name    # 建用户并建家目录
passwd name                     # 设置密码
usermod -aG docker name         # 追加到附加组
id name                         # 看 uid/gid/组
groups name                     # 所属组
su - name                       # 切换用户
who / w                         # 当前登录谁
last                            # 登录历史
```

> `usermod -aG` 的 `-a` 不能省，否则会把原有附加组覆盖掉。

## 六、网络排查

```bash
ip addr                         # 看 IP（替代 ifconfig）
ip route                        # 看路由
ss -tulnp                       # 监听端口（替代 netstat）
ss -tnp                         # 已建立的连接
lsof -i:8080                    # 谁占着 8080
ping -c4 host                   # 连通性
traceroute host                 # 路由追踪
curl -I url                     # 只看响应头
curl -v url                     # 完整过程
curl -X POST -H "Content-Type: application/json" -d '{"k":"v"}' url
nc -zv host 8080                # 测端口通不通
dig host                        # DNS 解析
```

## 七、看日志

```bash
tail -f app.log                     # 实时跟踪
tail -n 100 app.log                 # 最后 100 行
tail -f app.log | grep -i error     # 实时只看报错
less app.log                        # 分页 + 搜索
journalctl -u service -f            # systemd 日志
journalctl -u service --since "10 min ago"
journalctl -p err -b                # 本次启动的错误
```

## 八、服务管理

```bash
systemctl start name
systemctl stop name
systemctl restart name
systemctl reload name              # 不中断重载配置
systemctl status name
systemctl enable name              # 开机自启
systemctl daemon-reload            # 改完 unit 文件必须执行
```

## 九、定时任务

`crontab -e` 编辑，格式是 `分 时 日 月 周 命令`。

```bash
crontab -l        # 查看
crontab -e        # 编辑
```

```
0 2 * * *       每天 2:00
*/5 * * * *     每 5 分钟
0 */2 * * *     每 2 小时
0 3 * * 1       每周一 3:00
0 0 1 * *       每月 1 号
```

cron 里要用绝对路径，环境变量和登录 shell 不一样；输出记得重定向到日志。

## 十、压缩解压

```bash
tar -czvf out.tar.gz dir        # 打包压缩
tar -xzvf out.tar.gz            # 解压
tar -tzf out.tar.gz             # 只看内容
tar -xzvf out.tar.gz -C /target # 解到指定目录
zip -r out.zip dir
unzip out.zip -d target
```

## 十一、几个一条命令搞定的

```bash
# 最大的 10 个文件
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null | sort -k5 -rh | head -10

# 访问量前 10 的 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# 各状态码数量
awk '{print $9}' access.log | sort | uniq -c | sort -rn

# 批量改后缀
for f in *.txt; do mv "$f" "${f%.txt}.md"; done

# 删 7 天前的日志
find /logs -name "*.log" -mtime +7 -delete
```

## 最后

命令记不住没关系，记住**去哪个方向找**就行了：进程找 `ps/top`，空间找 `df/du`，内容找 `grep`，替换找 `sed`，端口找 `ss/lsof`，日志找 `tail/journalctl`。

真正要练的是管道组合——单条命令都很简单，`grep | awk | sort | uniq -c` 串起来才是效率的来源。
