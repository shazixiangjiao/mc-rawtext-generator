# MC Rawtext 生成器（基岩版）

给《我的世界》基岩版写 `rawtext` 指令的可视化生成器：打字机、自创动画、`translate` 条件显示、进度条、综合编辑，还能把已有的指令**反向解析**回参数继续改。

纯前端单文件，无后端、无网络请求，双击 `index.html` 就能离线运行；手机浏览器同样可用。

**在线直接用：** https://shazixiangjiao.github.io/mc-rawtext-generator/
**下载单文件：** [Releases · v1.0.0](https://github.com/shazixiangjiao/mc-rawtext-generator/releases/latest)

> 配套教程视频（B站）：[BV1Pi2FzrEA1](https://www.bilibili.com/video/BV1Pi2FzrEA1) ｜ UP：啥子香蕉

## 功能

| 分类 | 能做什么 |
| --- | --- |
| 打字机 | 一句话按字逐帧追加/累积推进，`§` 颜色码与后面的字同帧出现 |
| 自创动画 | 手动写帧，逐帧或位移 |
| translate 显示 | 按计分板条件显示不同文字，`%%2` 多路条件 |
| 进度条 | 用「等号」数量做进度，区间 `{sb=..10}`、`{sb=11..20}` 自动推算 |
| 综合编辑 | 把上面几种拼成一条 `rawtext`，自定义 `score` / `selector` 块 |
| 反向解析 | 粘贴已生成的 `/titleraw`、`/tellraw`、`/execute … run` 指令，还原成表单 |

设置（左上角齿轮）：主题色可选预设色板或自定义取色，保存在本地；
其他：目标选择器全局生效（同时作用于 `execute as` 和指令尾部）、`execute` 外壳开关、游戏内预览（半透明底板 / GUI 缩放 ×1×2×3 / 原版字形缺字检查）。

## 使用

1. 打开 `index.html`；
2. 选分类，填文本或计分板名、初始积分；
3. 点「生成」，先选 `tellraw` 还是 `titleraw`（选 `titleraw` 后还要再选 `actionbar` / `title` / `subtitle`）；
4. 把生成的一条指令粘进命令方块：**循环 + 保持开启，条件「不受制约」**，回车生效。

配套计分板（生成页底部有一键复制）：

```
/scoreboard objectives add sb dummy
/scoreboard players set @a sb 1
/execute as @a[scores={sb=1..}] run scoreboard players remove @s sb 1
```

## 关于那 878 KB 字形数据

`index.html` 里 `window.FONT_DATA` 一段约 878 KB，是基岩版**原版字形**，只用于「游戏内预览」的逐字宽度与对齐计算。字形版权归 Mojang。删掉这段页面照样能跑，只是预览区会空白——如果你只是要生成指令、不需要所见即所得，可以自行精简。

预览用像素字体为 Cubic 11（[TakWolf](https://github.com/TakWolf/fusion-pixel-font)，SIL OFL 1.1），联网时从 jsDelivr 加载 woff2，断网自动回退系统字体。

## 已知坑

- iOS 中文输入法会把 `"` 自动替换成全角引号，生成出来直接语法错误 → 粘贴前切英文输入法；
- `actionbar` 只在 `\n` 处换行，首行加换行会失去居中；
- 综合编辑里多个计分板共存时容易和全局计分板冲突，需自己核对；
- 计分板栏位不存在时，数值位会一直空着。

## 联系

- QQ：`3688457289`
- 微信：`hgg6667891`
- 仓库：<https://github.com/shazixiangjiao/mc-rawtext-generator>
- 页面底部的「关于我们」里也有同样的联系方式，一键复制。

## 许可

自由使用、修改、二次分发，**保留作者署名**，禁止打包倒卖。详见 [LICENSE](LICENSE)。
