# ffmpeg

这个目录存放 FFmpeg 构建包，供 `.github/workflows/render.yml` 的汇总阶段把 PNG 序列编码成 mp4。

## 为什么不直接放可执行文件

`ffmpeg-master-latest-linux64-gpl.tar.xz` 解压后：

| 文件 | 大小 |
| --- | --- |
| `bin/ffmpeg` | 约 180 MB |
| `bin/ffprobe` | 约 180 MB |
| `bin/ffplay` | 约 182 MB |

单个二进制远超 GitHub 单文件 100 MB 的硬限制，无法入库；压缩包本身约 62 MB，可以入库。所以这里存压缩包，workflow 运行时解压到本目录，并对解压结果做 `actions/cache`，key 绑定压缩包的 hash。

## 来源

- 地址：https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-linux64-gpl.tar.xz
- 抓取时体积：64,789,896 字节
- 抓取时 sha256：`1c68de5229fa8cc779ef944902f10884d19438521187b7b089e3a57a9d9e6e47`
- 版本：`ffmpeg version N-129927-g09108af8f4-20261212`（静态链接，GPL，含 libx264）

注意上游路径带 `latest`，内容会随时间变化，上面的 sha256 只对应抓取当天的那一份。

## 怎么用

workflow 里已经处理好了，手动复现的话：

```bash
tar -xJf ./ffmpeg/ffmpeg-master-latest-linux64-gpl.tar.xz -C /tmp/ffx
cp /tmp/ffx/*/bin/ffmpeg ./ffmpeg/ffmpeg
chmod +x ./ffmpeg/ffmpeg
./ffmpeg/ffmpeg -hide_banner -version
```

## 把它提交进仓库

本地没有推送凭据时，用仓库里的 `.github/workflows/vendor-ffmpeg.yml`：Actions 页面手动触发一次，选好目标分支，它会下载压缩包并用 Actions 自己的 token 提交到该分支。

如果压缩包不在仓库里，`render.yml` 会退化为运行时直接下载（同样会写进本目录并缓存），不阻塞渲染。
