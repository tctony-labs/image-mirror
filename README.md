# Image Mirror

通过 GitHub Actions 将公开容器镜像同步到腾讯云 TCR 个人版。每次运行同步一个 Linux 架构的镜像。

## 首次配置

1. 在 [TCR 个人版控制台](https://console.cloud.tencent.com/tcr) 确认已有命名空间和登录密码。目标镜像路径为 `ccr.ccs.tencentyun.com/<namespace>/<repo>:<tag>`。
2. 在本仓库的 **Settings → Secrets and variables → Actions** 中添加仓库变量 `TCR_NAMESPACE`，并添加两个仓库 Secrets：`TCR_USERNAME`（腾讯云账号 ID）和 `TCR_PASSWORD`（TCR 个人版登录密码）。
3. TCR 可以在首次推送时自动创建镜像仓库。如需指定公有或私有，请先在控制台创建对应仓库。[腾讯云配置说明](https://cloud.tencent.com/document/product/1141/63910)

## 手动同步

在 **Actions → Mirror image to TCR → Run workflow** 填写：

| 参数 | 填法 |
| --- | --- |
| `source_image` | 带 registry 的公开镜像，例如 `ghcr.io/pocket-id/pocket-id:v2`、`quay.io/oauth2-proxy/oauth2-proxy:latest` 或 `docker.io/library/nginx:latest`。 |
| `target_repo` | TCR 命名空间下的仓库名，例如 `pocket-id` 或 `oauth2-proxy`。 |
| `target_tag` | 选填。默认沿用源标签，源镜像省略标签时用 `latest`。按 digest 指定源镜像时必填。 |
| `arch` | 默认 `amd64`，也可选 `arm64`。同步另一个架构时请使用不同的目标标签，同一标签指向最后一次推送的镜像。 |

也可以用 GitHub CLI 触发：

```sh
gh workflow run mirror.yml --repo tctony-labs/image-mirror \
  -f source_image=ghcr.io/pocket-id/pocket-id:v2 -f target_repo=pocket-id

gh workflow run mirror.yml --repo tctony-labs/image-mirror \
  -f source_image=quay.io/oauth2-proxy/oauth2-proxy:latest -f target_repo=oauth2-proxy

gh run list --repo tctony-labs/image-mirror --workflow mirror.yml
```

运行成功后，Job Summary 会显示目标镜像地址和 digest。私有镜像需要先在拉取端登录 TCR。
