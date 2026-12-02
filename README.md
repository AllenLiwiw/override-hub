## Mihomo Party 常用覆写脚本/示例

### 使用方法

1. 复制对应文件 raw 直连，如 `https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js`。
2. 打开 Mihomo Party，左侧导航栏打开“覆写”页面，粘贴链接后导入，即可看到对应的覆写脚本/配置。
3. 左侧导航栏打开“订阅管理”，点击需要覆写的订阅右上角的三个点，选择“编辑信息”。
4. 在打开的对话框中最后一项“覆写”，选择刚刚导入的覆写脚本/配置，保存即可。

### YAML

[布丁狗的订阅转换.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.yaml)

[ACL4SSR_Online_Full.yaml](https://raw.githubusercontent.com/AllenLiwiw/override-hub/main/yaml/ACL4SSR_Online_Full.yaml)

[ACL4SSR_Online_Full_WithIcon.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.yaml)

[添加直连规则.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E6%B7%BB%E5%8A%A0%E7%9B%B4%E8%BF%9E%E8%A7%84%E5%88%99.yaml)

### 开发分流

在 Clash Party 中更新 [ACL4SSR_Online_Full.yaml](https://raw.githubusercontent.com/AllenLiwiw/override-hub/main/yaml/ACL4SSR_Online_Full.yaml) 覆写。Linux mihomo 可引用同一份 `DevelopmentDirect` 和 `DevelopmentProxy` 规则提供者。内核每日刷新两份域名清单。

| 分流 | 地址 |
| --- | --- |
| [开发直连](rules/DevelopmentDirect.list) | 国内镜像，以及 npm、PyPI、Node.js、Rust 下载、Maven Central 等可直连的官方地址 |
| [开发代理](rules/DevelopmentProxy.list) | GitHub 和下载资源、GHCR、Hugging Face、Docker Hub、Go 官方模块服务、crates.io API |

`🛠️ 开发代理` 每 10 分钟用 GitHub Raw 的 HTTPS 请求探测节点，选择第一个返回 HTTP 200 的可用节点。开发规则放在 AI / OpenAI 后面，以及 `ProxyGFWlist` 和 `MATCH` 前面。Linux 可在开发组中用 `use` 指定本机订阅顺序。

包管理器的源地址在各自工具中配置。推荐清单只采用阿里系与清华 TUNA 的公开镜像，每类工具保留一个入口。官方源也可直连时，可用于核对新发布版本。

| 工具 | 国内镜像 |
| --- | --- |
| npm | [npmmirror（原淘宝 npm 镜像）](https://developer.aliyun.com/mirror/NPM) · `https://registry.npmmirror.com` |
| pip / uv | [清华 TUNA PyPI](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/) · `https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple` |
| Node.js 安装包 | [清华 TUNA Node.js](https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/) · `https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/` |
| Go Modules | [阿里云 Go Modules](https://developer.aliyun.com/mirror/goproxy) · `https://mirrors.aliyun.com/goproxy/` |
| Maven Central | [阿里云 Maven](https://maven.aliyun.com/mvn/guide) · `https://maven.aliyun.com/repository/central` |

### JavaScript

[布丁狗的订阅转换.js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js)

[防止dns泄露(雾).js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E9%98%B2%E6%AD%A2dns%E6%B3%84%E9%9C%B2(%E9%9B%BE).js)
