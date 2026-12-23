# docker-mirror

把 [appstore](https://cnb.cool/u/sfr97/appstore) 里用到的 Docker Hub 镜像转存到 `ghcr.io/sfr97`，方便在国内直接走 `ghcr.nju.edu.cn` 加速拉取。

- 源：`docker.nju.edu.cn/<namespace>/<repo>:<tag>`（南京大学 Docker Hub 加速，避开 Docker Hub 对共享 IP 的限流）
- 目标：`ghcr.io/sfr97/dh-<repo>:<tag>`
- 覆盖：11 个应用、12 个镜像、31 个 tag，单版本合计约 1.9 GB，三版本合计约 5.5～6 GB

## 镜像清单

| appstore 应用 | 上游镜像 | 本仓镜像 |
|---|---|---|
| `danmu-api` | `logvar/danmu-api` | `ghcr.io/sfr97/dh-danmu-api` |
| `docker-proxy` | `dqzboy/registry` | `ghcr.io/sfr97/dh-registry` |
| `docker-proxy` | `dqzboy/hubcmd-ui` | `ghcr.io/sfr97/dh-hubcmd-ui` |
| `dozzle` | `amir20/dozzle` | `ghcr.io/sfr97/dh-dozzle` |
| `fastnet` | `linkease/fastnet` | `ghcr.io/sfr97/dh-fastnet` |
| `ghproxy` | `wjqserver/ghproxy` | `ghcr.io/sfr97/dh-ghproxy` |
| `litepan` | `ponphil/litepan` | `ghcr.io/sfr97/dh-litepan` |
| `myip` | `jason5ng32/myip` | `ghcr.io/sfr97/dh-myip` |
| `oneimg` | `onexru/oneimg-oneimg` | `ghcr.io/sfr97/dh-oneimg-oneimg` |
| `pixhelf` | `eureka6688/pixhelf` | `ghcr.io/sfr97/dh-pixhelf` |
| `radar` | `zichuanlan/freebie-radar` | `ghcr.io/sfr97/dh-freebie-radar` |
| `taosync` | `dr34m/tao-sync` | `ghcr.io/sfr97/dh-tao-sync` |

## 怎么用

1Panel 应用安装表单里把镜像换成自己的地址，国内再加一行加速备选：

```yaml
image: ghcr.io/sfr97/dh-dozzle:v11.6.5
# image: ghcr.nju.edu.cn/sfr97/dh-dozzle:v11.6.5
```

两种地址是同一个镜像，`ghcr.nju.edu.cn` 是南京大学对 ghcr 的反代，只改域名、路径与 tag 完全一致。

## 为什么要走 docker.nju.edu.cn 拉源

GitHub Actions 的 runner 是共享出口 IP，Docker Hub 对匆名拉取按 IP 限到每 6 小时 100 次，31 个 tag 并行拉很容易撞 429。改用 `docker.nju.edu.cn` 作为源，Actions 侧只跟南京大学服务器通信，不消耗 Docker Hub 额度。

## 加新镜像

1. 在 `mirror.txt` 追加一行 `docker.nju.edu.cn/<ns>/<repo>:<tag>|dh-<repo>:<tag>`
2. 提交后 `.github/workflows/mirror.yml` 自动跑到 Actions，逐个 `pull → tag → push`
3. 只补单个应用时用 `Actions → mirror-dockerhub → Run workflow`，`only` 填关键字（如 `pixhelf`）即可

## 注意

- ghcr 的包**默认是 private**，第一次推送完要到 `https://github.com/sfr97?tab=packages` 逐个把 Visibility 改成 Public，否则 1Panel 拉取要登录。
- 浮动 tag（`latest`、`beta`）每次运行都会被重新覆盖，属于预期行为。
- 每周一 03:30（北京时间）定时跑一次，负责把浮动 tag 和上游重新对齐。
