<img width="1282" height="954" alt="image" src="https://github.com/user-attachments/assets/99b583dc-4d8c-4458-a8d5-63ab883b6915" />


ffuf（全称 Fuzz Faster U Fool）是一款使用 Go 语言编写的高性能开源 Web 模糊测试（Fuzzing）工具，主要用于渗透测试、安全审计和漏洞挖掘。

它能够以极高的并发速度向目标 Web 服务器发送大量经过变异的 HTTP 请求，从而发现隐藏的资源或潜在的安全漏洞。

一、 核心应用场景
目录与文件爆破（Content Discovery）
探测网站未公开的后台路径、备份文件（如 .bak、.zip）、配置文件（如 .env、.git）以及隐藏的 API 接口。

虚拟主机与子域名枚举（VHost / Subdomain Discovery）
通过修改 HTTP 请求头中的 Host 字段或 DNS 域名，发现同一台服务器上托管的其他虚拟主机或子域名。

参数与值模糊测试（Parameter & Value Fuzzing）
枚举 GET/POST 请求中未在前端暴露的参数名，或测试特定参数对不同输入值的响应（辅助排查 SQL 注入、XSS、IDOR 越权等问题）。

HTTP 请求头与方法测试
对 Cookie、User-Agent、X-Forwarded-For 或自定义 Header 进行字典测试。

二、 主要特性
极高的执行效率：基于 Go 语言的 Goroutine 并发模型，资源占用低，扫描速度远超传统的 Python/Perl 扫描器（如 Dirb、Dirsearch）。

单文件跨平台部署：编译后为独立的二进制可执行文件，无外部运行库依赖，原生支持 Windows（x86/x64）、Linux 和 macOS。

灵活的占位符与多字典模式：

默认使用 FUZZ 作为替换标记，可以放在 URL、Header、请求体甚至 HTTP Method 的任意位置。

支持多字典联合测试（如 FUZZ1、FUZZ2），提供 clusterbomb（笛卡尔积组合）和 pitchfork（一一对应）等模式。

强大的匹配与过滤机制（核心优势）：

匹配（Matcher）：按状态码（-mc）、响应大小（-ms）、单词数（-mw）、行数（-ml）、正则（-mr）或响应时间（-mt）筛选有效结果。

过滤（Filter）：按上述相同维度排除干扰项（例如 -fc 404 过滤 404，-fs 1234 过滤固定长度的错误页）。

自动校准（-ac）：自动识别目标服务器的默认错误页特征并动态过滤，大幅减少误报。

递归扫描与代理联动：支持发现目录后自动向深层递归（-recursion）；支持通过 -x 参数接入 HTTP/SOCKS5 代理（方便将流量转发至 Burp Suite 等抓包工具进行进一步分析）。

多格式报告导出：支持将结果导出为 JSON、HTML、CSV、Markdown 等格式，便于自动化流水线集成或编写报告。

三、 典型命令示例
1. 基础目录爆破（并开启自动校准过滤误报）：

Bash
ffuf -u https://example.com/FUZZ -w wordlist.txt -ac
2. 指定文件扩展名扫描：

Bash
ffuf -u https://example.com/FUZZ -w wordlist.txt -e .php,.html,.bak,.zip
3. 虚拟主机（VHost）枚举（过滤掉固定响应大小的默认页面）：

Bash
ffuf -u https://example.com -H "Host: FUZZ.example.com" -w subdomains.txt -fs 4242
4. POST 请求参数爆破：

Bash
ffuf -u https://example.com/login -X POST -d "user=admin&pass=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -w passwords.txt -fc 401
