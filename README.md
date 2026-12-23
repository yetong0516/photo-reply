# Photo Reply · 照片回信

给深夜的那杯咖啡，加一条下班提示。

**404 Not Found**<br>
One more revision?<br>
Not tonight.

![三张风格示意图，树冠上铺着浅色代码，咖啡旁有一条 404 提示，海面上浮着声波](docs/showcase.png)

*上图是 AI 生成的风格示意。打开编辑器，可以用内置的海边日落图直接试。*

[下载整包 ZIP](https://github.com/yetong0516/photo-reply/archive/refs/heads/main.zip) · [查看 Skill](skills/photo-reply/SKILL.md) · [六份示例](examples/)

## 想自己动手，直接打开编辑器

1. 在电脑上下载 ZIP 并解压。进入 `skills → photo-reply → assets`，双击 **`photo-reply.html`**，用浏览器打开。GitHub 文件预览只显示源码。
2. 点「选照片」，选择 JPEG、PNG 或 WebP。点一种样式，改一两行字。也可以点「导入配方」，选解压目录下 `examples` 里的任意一个 JSON 文件。
3. 用鼠标或手指拖动文字。选「代码」时，点一下人脸或招牌，周围的代码就会淡下去。用「不透明度」调整整层的浓淡。
4. 点「下载 PNG」。成图保留原比例，长边最多 3840 像素，小图不会放大。原片留在原处。
5. 想把同一套字和位置用到下一张？点「保存配方 JSON」，下次导入就能接着改。配方里保留了你输入的文字，不含照片。

编辑器是单个离线文件。无需注册、安装软件或提供 API Key。照片和文字在浏览器里处理，不会由这个页面上传。手机若只能预览 HTML，请改用电脑浏览器。

## 想让 AI 帮你想一句，安装 Skill

把下面这句话发给支持安装 Skill 的 Codex。

```text
请用 $skill-installer 从 https://github.com/yetong0516/photo-reply/tree/main/skills/photo-reply 安装 photo-reply。
```

手动安装时，将解压后的整个 `skills/photo-reply` 文件夹复制到客户端的技能目录。保留 `SKILL.md`、`agents`、`assets` 和 `references` 的相对位置。安装后重新打开客户端，在新对话里试试下面两种说法。

**附上照片，直接要成图**

```text
用 $photo-reply 给这三张照片做一组插图。第一张树影铺满淡淡的代码，
让路牌露出来。第二张咖啡用 404，想一句跟加班有关的玩笑。
第三张海边只放一个声波和 Listening… 。按顺序分别给图，不要写名字。
```

**只描述照片，原片留在本机**

```text
用 $photo-reply 只给我一份能导入离线编辑器的 JSON 配方。
照片是竖版，深夜的车窗，右下角有一只手，左上方全黑。
我坐过了一站。帮我想一句很短的中文，放在暗处。
```

配方是一份只写样式、文字、位置和透明度的设置文件。选好照片再导入，就可以接着调。AI 能否直接交付成图取决于客户端的图片编辑能力。想保留招牌原字、人物细节，或不想把原片发送给 AI，可以用第二种方式。

## 六个起点

| 你的照片里有什么 | 可以试试 | 导入哪份配方 |
| --- | --- | --- |
| 树荫、光斑、穿过校园的路 | 满版等宽代码，先从 13% 不透明度试起 | [01-code.json](examples/01-code.json) |
| 还剩一口的咖啡 | 404 Not Found，今晚就改到这里 | [02-404.json](examples/02-404.json) |
| 一段有风声的语音 | Dear you, 你寄来的语音里，风比你先开口。 | [03-letter.json](examples/03-letter.json) |
| 车窗里一闪而过的站名 | Thinking… 再坐一站吧。 | [04-thinking.json](examples/04-thinking.json) |
| 海浪、现场音乐 | 只留声波和 Listening… | [05-listening.json](examples/05-listening.json) |
| 刚放下的球拍 | 发送箭头和 Your turn. | [06-turn.json](examples/06-turn.json) |

## 让它更像你的照片

把“今天很开心”换成只有你知道的那件小事。比如“我们明明只打算听一首。”如果一句话已经说完，就让剩下的地方空着。

分享前放大看一次。局部淡化只会减弱叠加的代码，原片上的姓名、校名和人脸仍然可见。需要隐藏的内容请先裁掉或遮好。使用自己的代码做纹理时，删掉密钥、私人路径和真实数据。

[构图和文案笔记](skills/photo-reply/references/design.md) · [JSON 配方字段](skills/photo-reply/references/recipe.md)
