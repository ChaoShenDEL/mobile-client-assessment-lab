# mobile-client-assessment-lab

Android 客户端 APK 构建产物存档与反编译工作区。

## 构建

```bash
apktool d XF-Launcher-5.0.78.apk -o src
apktool b src -o out.apk
apksigner sign --ks debug.keystore out.apk
```

## 产物

| 文件 | 说明 |
|---|---|
| `XF-Launcher-5.0.78.apk` | Release 附件，68,135,452 字节 |
| `artifacts/CHECKSUMS.txt` | SHA-256 校验值 |

## 目录

```text
artifacts/   校验值
```

APK 通过 Release 分发，不放进 git 树，保持仓库为纯文本。
