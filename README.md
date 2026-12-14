# xen-setup

x-lang CI setup action：一条 `uses` 装好 xen CLI + 全平台交叉 g++ + 缓存 Android NDK r27c，供
`xen pack build . --targets x86_64,i686,aarch64,armv7,aarch64-bionic,armv7-bionic` 使用。

## 用法

```yaml
jobs:
  publish:
    runs-on: ubuntu-24.04   # 交叉 g++ 在 26.04 起不可用，勿改 ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: rxlang/xen-setup@v1
      - run: xen pack build . --targets x86_64,i686,aarch64,armv7,aarch64-bionic,armv7-bionic
      - run: xen publish --ci
```

## 输入

| 输入 | 默认 | 说明 |
|---|---|---|
| `xen-version` | `latest` | xen 版本 tag |
| `install-ndk` | `true` | 是否装 NDK（bionic 目标需要） |
| `ndk-version` | `r27c` | Android NDK 版本 |

`xen init <name> --module` 生成的 `.github/workflows/publish.yml` 已含完整配置。
