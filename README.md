# 星渡 · Starferry

**[在线游玩](https://mgdgs.github.io/starferry/)** · 无需登录，支持电脑和手机

一笔连起海上的星座，听星星奏出旋律。从第一艘帆船到最后一头星鲸，每点亮一幅星图，就能读到一段海边的故事。

![星渡第一关，两个船帆已点亮，船身等待连线](preview.png)

## 玩法

点击一颗星，再沿虚线依次点击相邻的星。也可以用鼠标或手指拖动。每条线必须恰好走一次，同一颗星可以经过多次。

- 右上角的「星图册」可以切换全部八关，已点亮的星图会显示勾号。
- 按 **Z** 撤销一步，按 **R** 重新开始本关，按 **H** 获取提示。触屏上使用底部按钮即可。
- 提示会根据当前路线寻找下一步。如果已经走进死路，它会告诉你需要撤销几步。

<details>
<summary>想知道如何选起点？</summary>

数一数每颗星连着几条线。如果只有两颗星连着奇数条线，就要从其中一颗出发，在另一颗结束。其余星点每次到达都要再离开，经过的线总是成对出现。

</details>

## 离线游玩

下载 [index.html](https://raw.githubusercontent.com/MGDGS/starferry/main/index.html)，用现代浏览器打开即可。画面、关卡和音效都在这个文件里，无需安装依赖或启动服务器。

游戏使用 Canvas 绘制海岸与夜空，使用 SVG 呈现星图，使用 Web Audio 合成音符。进度保存在当前浏览器的本地存储中，换设备或换网址后不会自动同步。

## 发布方式

游戏由 [GitHub Pages](https://mgdgs.github.io/starferry/) 托管，发布源为 `gh-pages` 分支的根目录。将修改提交到本地 `main` 分支后，运行以下命令即可同时更新源码和发布分支。

```sh
git push origin main main:gh-pages
```

可以在 [Actions](https://github.com/MGDGS/starferry/actions) 查看构建与部署进度。
