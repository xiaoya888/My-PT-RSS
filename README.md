# My-PT RSS 自建 Docker 版安装说明

PT 站 RSS 自动追番 / 追剧工具：订阅 RSS 源 → 用 TMDB 识别片名、季集与类型 → 去重后推送到 qBittorrent → 下载完成按模板自动重命名归档，自带网页管理界面。

## 主要功能

- **订阅追番**：RSS 源 + 动漫 / 电影 / 电视剧订阅，按 TMDB 判断连载或完结，自动追更、电影自动收尾
- **RSS 预览**：多源聚合刷新，建议名清洗、合集区间识别（如「第 1 季 · 第 1-173 集 合集」），已订阅 / 已下载 / 已过滤一目了然，可按分类筛选并一键订阅或下载
- **下载管理**：下载中 / 已完成分组，实时进度与速度，支持暂停 / 继续、重命名（同步修改 qB 任务名与磁盘文件 / 文件夹名）、删除任务或仅删记录
- **手动添加**：支持磁力链接 / 种子链接 / `.torrent` 文件，按电影或合集处理（由应用代理取种后上传给 qB）
- **自动重命名**：单集按 `番剧名 S01E01` 模板、电影按 `片名 (年份)` 模板重命名；合集按集数批量重命名，跨季自动合并到对应 Season 目录
- **通知推送**：在「设置 → 通知推送」里配置企业微信 / 飞书群机器人或微信推送（PushPlus / WxPusher），下载完成、合集整理完成、电影完成、订阅完结 / 恢复追更、下载失败时推送到手机，支持事件开关与发送测试
- **其他**：去重记录与本地片库扫描、操作日志页、亮 / 暗主题、手机端适配

## 目录里有什么

- `Dockerfile`：镜像构建文件（Alpine + Python3 + Flask / requests）
- `server.py` / `run.py`：程序主体与启动入口
- `templates/`：网页模板
- `docker-compose.yml`：编排文件（按需改一处路径即可）
- `data/`：首次启动自动生成，放配置 / 历史 / 日志（备份它就等于备份全部数据）

> 镜像名为 `my-pt-rss:local`，容器名与 compose 服务名均为 `my-pt-rss`，界面显示名称为 **My-PT RSS**（旧版名为 `mtrss`，升级后数据目录与配置不受影响）。

## 安装步骤

1. 把整个文件夹拷到目标机器（飞牛 / 群晖 / Linux 均可，需支持 Docker 与 docker compose）。
2. 按需编辑 `docker-compose.yml`：
   - 端口冲突就改左边，如 `"17788:7788"`；
   - 想启用「本地已存在去重」，取消最后一行注释，把左边换成 qBittorrent 的下载目录。
3. 在该目录执行构建并启动：

   ```bash
   docker compose up -d --build
   ```

   首次构建约 1~2 分钟（已用国内阿里云镜像源，无需改 Docker 源）。
4. 浏览器打开 `http://<机器IP>:7788`。
5. 进入网页「设置」填写自己的配置：
   - RSS 源地址
   - qBittorrent 地址、账号、密码（qB 在宿主机上可填 `http://host.docker.internal:8080`）
   - TMDB API Key（到 themoviedb.org 免费申请一个自己的）
   - 国内网络下 TMDB 接口需要代理：在「TMDB 专用代理」填代理地址（如 `http://<代理IP>:7890`），RSS 抓取不会走这个代理
6. 保存后即可添加订阅。

## 更新版本

把新的 `server.py`、`run.py`、`templates/index.html` 覆盖进来，重新执行：

```bash
docker compose up -d --build
```

配置与历史数据都在 `data/`，不受影响。

## 注意

- 从旧版 `mtrss` 升级：先删除旧容器（`docker rm -f mtrss`），再按上方步骤执行 `docker compose up -d --build`；`data/` 目录与配置不受影响。
- 不要把别人的 `data/` 目录拷过去：里面有 RSS 地址、qB 密码、TMDB Key 等个人配置。
- 数据目录不要用 `docker compose down -v` 以外的方式清理；`data/` 本身建议定期备份。
- 如果对方机器构建不了（比如无法访问 apk/pip 源），可以在已有镜像的机器上导出镜像再传过去：
  ```bash
  docker save my-pt-rss:local -o my-pt-rss-local.tar
  # 拷到对方机器后
  docker load -i my-pt-rss-local.tar
  ```
  对方 `docker-compose.yml` 里把 `build: .` 改成 `image: my-pt-rss:local` 即可直接 `docker compose up -d`。
  注意导出镜像与对方机器 CPU 架构必须一致（x86_64 通用）。
