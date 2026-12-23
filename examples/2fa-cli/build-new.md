---
layout: default
title: "2fa-cli"
description: "A simple 2FA command-line utility"
toc: true
---

<p><small>Example: <a href="https://github.com/jurakovic/2fa-cli/blob/495f81abd2735b8a508489cc08a6b48852b48d62/BUILD.md">2fa-cli/BUILD.md</a>. With the new options; <a href="build.html">see it as it is</a> · <a href="../">all examples</a></small></p>


#### Step 0

Windows requires [Git Bash](https://gitforwindows.org), or more specifically [MSYS2](https://www.msys2.org).

```
# Windows/Linux
version="1.0.0"

# Show help
./publish.sh -h
```

#### Step 1

```bash
# Windows
./publish.sh publish -v $version -a win-x64

# Linux
./publish.sh publish -v $version -a linux-x64
```

#### Step 2

```bash
# Windows
./publish.sh package -v $version -a win-x64 -u true
./publish.sh package -v $version -a linux-x64 -u true
```

#### Step 3

```bash
# Windows
./publish.sh release -v $version
```
