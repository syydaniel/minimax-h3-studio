# H3 Studio

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/minimax-h3-studio-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/minimax-h3-studio-light.svg" width="100%" alt="H3 Studio：在自己的 Mac 上生成视频"></picture>
<!-- /series:head -->

在自己的 Mac 上跑 MiniMax-H3，打一段字，出一段带声音的视频。

![H3 Studio 的界面，这时候还没有装模型](.github/preview.jpg)

MiniMax-H3 是个 330 亿参数的模型，官方推荐的跑法都要服务器显卡。后来 antirez 写了 [h3.c](https://github.com/antirez/h3.c)，苹果芯片也能跑了，不过它是命令行的。这里给它配了一个网页界面，还有一键安装和下载模型的脚本。

先说清楚，很慢。我的 M3 Max（128 GB 内存）出一段 768p、10 秒的视频，要三个半小时左右。开 Turbo 出 480p、4.5 秒的，大概 13 分钟。

## 装之前看一眼

- 只能用苹果芯片的 Mac，系统 macOS 26 以上。
- 内存最好 64 GB 以上，模型常驻就要四十多 GB。
- 硬盘空出 215 GB。想用 Turbo 的话再加 121 GB。
- 先装好 Xcode 命令行工具和 Homebrew。

```bash
git clone https://github.com/syydaniel/minimax-h3-studio.git ~/h3-studio
cd ~/h3-studio
./install.sh                    # 检查环境，编译 h3.c
./scripts/download-weights.sh   # 下模型，约 210 GB，断了可以接着下
./scripts/smoke-test.sh         # 可选，花一分钟确认能跑
./start.sh                      # 打开 http://127.0.0.1:7870
```

下模型的时候我卡了很久。Hugging Face 现在默认的下载方式在我这里只有 0.15 MB/s，要下十几天，换回老的方式就有 5 到 8 MB/s 了。脚本里已经替你换好了，自己手动下的话记得加上 `HF_HUB_DISABLE_XET=1`。

更细的安装说明和常见问题看 [docs/DEPLOY.md](docs/DEPLOY.md)。

## 能干什么

可以只给文字，也可以给第一帧，或者第一帧和最后一帧都给，还可以拿图片、视频、声音当参考。画幅和时长只放了官方支持的那几档。

想法用中文写，点一下「Claude 优化」，它会照官方的格式改成英文。这个按钮要你电脑上登录过 Claude Code，或者填一个 API key，提示词也会发给 Claude；不用它的话，全程都在本机。跑的时候能看到进行到哪一步、还要多久。

嫌慢可以装这两样：

- [Turbo](docs/TURBO.md)，步数从 20 步减到 5 到 8 步。
- [vPipe](docs/VPIPE.md)，另一个引擎，同样的模型，我这里快 1.4 到 1.7 倍。装的时候注册那一步不能跳过。

我在 M3 Max 128 GB 上量的时间。4 步是预览，拿来试构图的，画质比较糙：

| 画面 | 设置 | 用时 |
| --- | --- | --- |
| 256×256，0.9 秒 | 4 步 | 35 秒 |
| 1344×768，0.9 秒 | 4 步 | 4 分钟 |
| 864×480，4.5 秒 | Turbo，5 步 | 13 分钟 |
| 768×768，4.5 秒，4 个参考素材 | 4 步 | 55 分钟 |
| 1024×768，10 秒，带参考 | Turbo，8 步 | 2.7 小时 |
| 1344×768，10 秒 | 20 步，开了复用和 token 缩减 | 3.5 小时 |

天空和雾里有时候会出现细细的网格，我一开始以为是视频压缩的问题，查到最后是解码时画面分块太大。改成官方的 256 像素以后好了很多，还是没有完全消掉，过程记在 [docs/NOTES.md](docs/NOTES.md)。

涉及未成年人的色情内容，界面会直接拒绝。

## 许可

我写的部分是 [MIT](LICENSE)。h3.c 也是 MIT，版权归 Salvatore Sanfilippo。模型不在仓库里，下载前要自己接受 [MiniMax H3 的社区许可](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE)。别的都列在 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

谢谢 [h3.c](https://github.com/antirez/h3.c)、[MiniMax](https://huggingface.co/MiniMaxAI)、[vPipe](https://github.com/tgo-app-dev/vpipe) 和 [diffusers](https://github.com/huggingface/diffusers)。Turbo 用的 LoRA（一种小的补丁模型）来自 [larryvrh](https://huggingface.co/larryvrh/MiniMax-H3-Turbo-Lora) 和 [lightx2v](https://huggingface.co/lightx2v/Minimax-h3-Turbo)，把它合并进模型的脚本是 [Guy Zyskind](https://github.com/antirez/h3.c/pull/14) 写的。

<sub>In English: a local web page for running MiniMax-H3, which makes video with sound, on an Apple silicon Mac. It wraps antirez/h3.c with an installer and a download script. The page and the docs are in Chinese.</sub>
