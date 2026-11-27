# SummerwaveOrg/Python

Summerwave 自带的 CPython。客户端只读这一个仓库，地址由
`SUMMERWAVE_PYTHON_DOMAIN` 决定，默认指向本仓库的 raw 地址。

## 为什么要自带解释器

用户机器上的 `python3` 由 Homebrew / pyenv / 发行版自带的版本轮流接管，升级一次
就可能换掉解释器，而第三方依赖仍留在旧版本的 `site-packages` 里 —— 3.0.5 之前
真实发生过一次「系统 Python 从 3.14 升到 3.15，所有命令都报模块缺失」。

自带之后，「用哪个解释器」由 Summerwave 自己决定，报错也就能稳定复现。
下载失败（网络问题）时回退到系统 `python3`，安装不会因此中断。

## 目录

```
pythondata/
    latest.toml                   现在用哪个版本（唯一入口）
    3.14.9/
        python_url.toml           四个 <os>_<arch> 的上游地址与 sha256
        cpython-…-aarch64-apple-darwin-install_only_stripped.tar.gz
        cpython-…-x86_64-apple-darwin-install_only_stripped.tar.gz
        cpython-…-aarch64-unknown-linux-gnu-install_only_stripped.tar.gz
        cpython-…-x86_64-unknown-linux-gnu-install_only_stripped.tar.gz
```

平台与架构的组合是封闭的四个：`macos-arm64` / `macos-amd64` /
`linux-arm64` / `linux-amd64`，与 `config/platforminfo.py` 的 `bottle_tag`
词表同一套。

## 为什么这里是二进制，而不是像 Bottle 那样只放索引

解释器没法「按需重打包」：它必须是一个能直接解开、直接跑的整体。体积也确实
大（四份共 ~120 MB），但换来的是「装完之后不依赖系统 Python 能不能用」——
这正是当初要自带它的理由。

## 「stripped」是什么意思

`python-build-standalone` 每个平台发两个变体：

| 变体 | 体积 | 差别 |
| --- | --- | --- |
| `install_only` | 大 | 未 strip，带调试符号 |
| `install_only_stripped` | 约一半 | `strip` 过，符号表没了 |

运行时行为完全一样，所以这里一律用 stripped。Linux 的 `x86_64` 也只取 plain
版本，不取 `x86_64_v2` / `x86_64_v3` —— 那两个要求 AVX2 与更新的 glibc，老 CPU
上直接 `SIGILL`。

## 怎么加一个新版本

1. 在 `pythondata/<版本>/python_url.toml` 里写四段 `<os>_<arch>_url` +
   `<os>_<arch>_sha256`；
2. 把对应的四个 tar.gz 原样放进去（文件名必须与 URL 末段一致，客户端共用同一个
   校验值）；
3. 改 `latest.toml` 的 `version`。

客户端只在 `latest.toml` 变了的时候才会去比对，所以第二步漏了会表现为
「下载完校验失败」而不是「悄悄用了旧的」。
