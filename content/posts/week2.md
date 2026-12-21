---
title: "Linux、Docker、Flask，和一个让我纠结了一周的 400 报错"
date: 2026-12-21
draft: false
tags: ["学习记录", "Linux", "Docker", "Web安全"]
summary: "这一周从装 Kali 到在 PortSwigger 打出第一次 XXE：把过程、卡点和改掉的错记下来。"
---

这周的任务是打好环境基础 + 把六类漏洞各答一遍六问，最后做了一次 XXE 实战。
按时间顺序记，重点写**卡在哪、怎么解决的**，因为那才是真正学到的部分。

## 一、Linux：先把虚拟机弄通

先遇到的问题不是命令，是**虚拟机没网**。

`ip a` 一看，`eth0` 是 `NO-CARRIER`，状态 DOWN，没有 IP。排查过程：

```
ip a 看状态 → NO-CARRIER → 查 VMware 服务 →
VMware NAT Service、VMware DHCP Service 都没启动 →
services.msc 启动 → 重启 NetworkManager → 拿到 192.168.79.128
```

**教訓**：`ip a` 的输出要先会读。`UP`、`NO-CARRIER`、有没有 `inet` 行，这些说明状态。

然后是命令。这周背了 12 条常用命令和一个易混点：

```bash
whoami      # 我是谁（不是"我在哪"）
pwd         # 我在哪
ls -la      # 隐藏文件 + 权限
grep kali /etc/passwd   # 关键词 + 文件
```

一开始我把 `whoami` 和 `pwd` 搞混过；还拼错过 `whoaim`、`updata`，后来才知道报错里 `did you mean` 会直接给正确写法。

## 二、Docker：分清客户端和引擎

装 Docker 踩了三个坑：

1. 只装了 `docker-cli` → `docker run` 报 `Cannot connect to the Docker daemon`
2. 于是再装 `docker.io`（引擎），`systemctl start docker`
3. 拉 `hello-world` 超时 → 在 `/etc/docker/daemon.json` 配了 `registry-mirrors`，重启后成功

还有两次把镜像名写成 `helloworld`，正确的是 `hello-world`。

最后跑通：

```bash
docker images      # 本地有哪些镜像
docker ps -a       # 容器，包括已退出的
docker run --rm hello-world
```

**`docker run` 的步骤**：客户端 → daemon → 拉镜像 → 起容器 → 输出。这和计划里说的"用 Docker 拉靶场环境"是一回事。

## 三、Flask 登录页：从"看不懂"到能打自己写的站

Week1 欠的 Flask 登录页，这周补上了。

先是写了一个最小的：

```python
from flask import Flask, request
app = Flask(__name__)

@app.route("/", methods=["GET", "POST"])
def home():
    if request.method == "POST":
        name = request.form.get("name", "")
        return f"你提交了 {name}"
    return "表单..."
```

中间卡过的地方：

- 把网址敲进终端（应该是浏览器地址栏）
- 把网址搜进百度
- 按了 Ctrl+C 服务停了，浏览器打不开
- `request.form` 在 GET 时是空的 —— `.get("name", "")` 给了默认值所以没报错，我以为"两种方法都能取到"

最后做了一个**故意有洞的登录页**（SQL 拼接）：

```python
sql = f"SELECT * FROM users WHERE username='{u}' AND password='{p}'"
```

用 `admin' -- ` 打进去，登录成功：admin。

原因：

```sql
SELECT * FROM users WHERE username='admin' -- ' AND password='xxx'
```

`--` 把后面的密码判断注释掉了。

修：改参数化

```python
c.execute("SELECT * FROM users WHERE username=? AND password=?", (u, p))
```

改完再打 `admin' -- ` 就登录失败了。

**这一下才真正理解"参数化"**：SQL 先编译好，值单独传，输入不会变成语句。

## 四、六类漏洞的六问

按计划的六个问题，把这几类各过了一遍：

| 漏洞 | 一句话原理 |
|---|---|
| SQL 注入 | 输入拼进 SQL，改变语句结构 |
| 文件上传 | 上传的文件被当脚本解析 |
| XSS | 输入输出到页面没转义，浏览器当代码执行 |
| CSRF | 借用户的 Cookie 发请求，服务器以为是本人 |
| SSRF | 服务器替你发起请求，访问内网 |
| RCE | 输入拼进系统命令（`;`、`&&`、`\|`） |

改掉的几个错：

- **上传防御**：原来写"黑名单写全"，后来改成"白名单 + 重命名 + 目录禁执行"
- **XSS 的 DOM 型**：原来写"攻击服务器"，实际也是打用户浏览器
- **CSRF 的利用**：原来把"怎么发现"抄进了"怎么利用"；利用是 `<img src>` / 自动提交表单
- **RCE 的防御**：原来写"参数化查询"，那是 SQL 的；命令注入要"参数数组 + 不用 shell"

## 五、认代码练习：6 题只对 3 题

让 AI 出了 6 段小代码（SQL/XSS/SSRF/目录穿越/命令注入/越权），我认漏洞类型。

结果：**只对了 3 题**。SSRF 和目录穿越我都答成了"文件上传"。

问题在哪：

```python
requests.get(url)         # 输入进了 URL → SSRF
open(path)                # 输入进了文件路径 → 目录穿越
f.save(...)               # 有 request.files 才是文件上传
```

**判断依据不是"有没有文件"，而是"用户输入最后去了哪一行"。**

后来练了固定顺序：

```
① 找输入：request.args / form / files / headers / cookies / json
② 追去向：SQL？HTML？命令？URL？文件路径？
③ 对类型
```

## 六、XXE：那个 400 报错

最后是 XXE。先理解了 XML 里的实体：

```xml
<!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck><productId>&xxe;</productId><storeId>1</storeId></stockCheck>
```

在 PortSwigger 官方 lab 里用 Burp Repeater 打这串，返回的是 **400**：

```
Invalid product ID: root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
...
```

当时以为失败了。其实：**服务器把 `&xxe;` 替换成了 /etc/passwd 的内容，"商品 ID" 变成整段文本 → 报错 → 内容被带回**。

所以判断 XXE 成功不看状态码，看**数据有没有出来**。

中间还踩了两个坑：

- 响应是空的 → 右键 **Update Content-Length**、切到 HTTP/1.1
- lab 实例 504 了 → 回 PortSwigger 页面重新 Access the lab

## 七、下周

按计划继续：

- SSTI（之前被它困住的那一类）
- 反序列化 / 文件包含 / 原型链
- 每天一段"认代码"练习

---

**本周最大的收获**：不是记住某个 payload，而是学会了一套**判断顺序**：

> 输入从哪来 → 去了哪 → 对应哪类漏洞 → 怎么修。
