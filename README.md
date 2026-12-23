# docker-mirror

把 [appstore](https://cnb.cool/u/sfr97/appstore) 里用到的 Docker Hub 镜像转存到 `ghcr.io/sfr97`，方便在国内直接走 `ghcr.nju.edu.cn` 加速拉取。

- 目标：`ghcr.io/sfr97/dh-<repo>:<tag>`
- 覆盖：11 个应用、12 个镜像、31 个 tag，单版本合计约 1.9 GB，三版本合计约 5.5～6 GB
- 拉源：Docker Hub 官方名，Actions 上先连 `registry-1.docker.io`，失败自动回退 `docker.m.daocloud.io`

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

## 为什么源不用 docker.nju.edu.cn

最初想用南京大学的 Docker Hub 加速做源，实测它对 GitHub Actions 的海外出口直接返回 `403 Forbidden`（裸请求 `/v2/` 也是 403），第一个版本 31 个 job 全挂。所以改成 Docker Hub 官方名，先直连 `registry-1.docker.io`，失败再回退 `docker.m.daocloud.io`。

Docker Hub 对匆名拉取按 IP 限到每 6 小时 100 次，31 个 tag 在共享 runner IP 上有触发 429 的几率，回退源就是兼这个的。

## 加新镜像

1. 在 `mirror.txt` 追加一行 `<namespace>/<repo>:<tag>|dh-<repo>:<tag>`（源不带域名）
2. 提交后 `.github/workflows/mirror.yml` 自动跑到 Actions，逐个 `pull → tag → push`
3. 只补单个应用时用 `Actions → mirror-dockerhub → Run workflow`，`only` 填关键字（如 `pixhelf`）即可

## 注意

- ghcr 的包默认 private，但本仓首次推送后已验证可匆名拉取（`ghcr.io/v2/sfr97/dh-*` 取 token 不报 DENIED）；若哪个包又变回 private，到 `https://github.com/sfr97?tab=packages` 改 Visibility。
- 浮动 tag（`latest`、`beta`）每次运行都会被重新覆盖，属于预期行为。
- 每周一 03:30（北京时间）定时跑一次，负责把浮动 tag 和上游重新对齐。
- appstore 里的自动更新如果 bump 到了尚未转存的新 tag，那个版本会拉不到；发现时往 `mirror.txt` 补行重跑即可。
