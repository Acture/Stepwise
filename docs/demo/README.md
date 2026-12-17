# 终端练习动图

这是按当前 TUI 实测状态重建的动画，不是录屏，也不是自动求解。中间是终端内容；上下边栏、按键标签、指针与点击圈是 Hyperframes 演示标注。为方便阅读，调整了字号、配色和反馈换行，省略闪烁光标。原式是灰色，带下划线的是下方的输入，并非原式。

在仓库根目录按[首页](../../README.md)启动同一道题。点乘号，依次按 1、3、Enter、退格、2、Enter，点左括号，按 1、4、Enter。输入改成 12 后，旧反馈一直保留到再次提交。去括号后自动出现最后一空。

状态取自 [TUI 测试](../../src/tui/tests.rs) 的 `app()`、`draw`、`click_text` 和按键事件：用 80 列 TestBackend 逐次读取 `screen_text` 和选区颜色，并用 [Transcript::sync](../../src/app/transcript.rs) 记录追加行。可对照测试 `click_creates_inline_blank_and_only_correct_answer_appends_history`；动图用逐键输入代替粘贴，略过测试中故意提前点加号的分支。

## 重建

仅制作动图需要 Node.js >=22.19.0、npm、Python 3.11 或更高版本、Pillow、Chrome、FFmpeg 和 ffprobe。确保后两者在 PATH 中；也可设置 HYPERFRAMES_BROWSER_PATH、HYPERFRAMES_FFMPEG_PATH、HYPERFRAMES_FFPROBE_PATH 指向对应程序的绝对路径。原图使用 Windows 的 Consolas 和微软雅黑，其他系统需有中文回退字体。

在本目录运行（不修改应用依赖）：

```sh
npm install --prefix . --no-save hyperframes@0.10.46 gsap@3.13.0
npx --no-install hyperframes render . --format gif --fps 10 --workers 1 -o raw.gif
python -m pip install Pillow==13.0.0
```

Hyperframes 导出的背景可能透明。继续在本目录用 Python 运行以下代码，将每帧叠在不透明的 `#101923` 底色上，保留每帧时长并优化循环动图：

```python
from PIL import Image, ImageSequence

frames: list[Image.Image] = []
durations: list[int] = []
with Image.open("raw.gif") as source:
	for frame in ImageSequence.Iterator(source):
		rgb = Image.new("RGB", source.size, "#101923")
		rgba = frame.convert("RGBA")
		rgb.paste(rgba, mask=rgba.getchannel("A"))
		frames.append(rgb)
		durations.append(frame.info["duration"])

frames[0].save(
	"stepwise.gif", save_all=True, append_images=frames[1:],
	duration=durations, loop=0, optimize=True,
)
```

[时间线](index.html)用 Hyperframes 的 GSAP 接口控制每次按键、标注和点击。检查[输出](stepwise.gif)中首次提交、改正、去括号和最后的历史，特别是中文反馈不能与底栏重叠。
