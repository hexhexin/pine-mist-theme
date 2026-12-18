# 暮云 Dusk Cloud

**A soft violet VS Code theme for people who write more than code.**

Notes, specs, docs, long chats with an AI assistant: if that is how you spend your day in VS Code, Dusk Cloud is made for you. Gentle violets, clear headings, and nothing that shouts. Light and dark versions, plus matching folder icons.

[中文介绍](#中文介绍)

![Dusk Cloud in light and dark, with a Markdown file and a chat panel](images/preview-en.png)

## Is it for you?

- **You write in Markdown.** Each heading level has its own color, so you can see where you are in a long document at a glance.
- **You work with Claude Code.** The chat panel was designed along with the editor: a clean message box with a thin violet outline, and no harsh red around the input.
- **You spend all day in the editor.** Backgrounds are softly tinted instead of pure white or pure black, and the text in the file list stays dark and easy to read.
- **You switch between day and night.** The light version keeps to violet. The dark version adds a few warm gold accents, like the last light of the evening.
- **You like things to match.** Violet folder icons come in the same package.

Prefer neon colors and strong contrast? This one is probably not for you.

## And when you do write code

Every color has one job: keywords are violet, functions blue, types gold, strings green, numbers orange, properties teal and parameters pink. Code colors keep a contrast ratio of at least 4.5:1 against the editor background.

![TypeScript, Python, JSON and HTML in Dusk Cloud](images/code.png)

## Get started

1. Click **Install**.
2. Press `Cmd+K` then `Cmd+T` (`Ctrl+K` then `Ctrl+T` on Windows and Linux).
3. Pick **暮云 Dusk Cloud Light** or **暮云 Dusk Cloud Dark**.
4. Optional: for the violet folders, open the Command Palette, run **Preferences: File Icon Theme** and pick **暮云 Dusk Cloud Folders**.

To switch automatically with your system, add this to your settings:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Dusk Cloud Light",
  "workbench.preferredDarkColorTheme": "Dusk Cloud",
  "workbench.iconTheme": "dusk-cloud-icons"
}
```

## 中文介绍

**给不只写代码的人用的紫色 VS Code 皮肤。**

如果你每天在 VS Code 里写笔记、写需求、写文档，或者长时间和 AI 对话，暮云就是为你做的。暮色里的柔紫，标题清楚，颜色不吵，含浅色和深色两套，还配了一套紫色文件夹图标。

![暮云的白天版和晚上版](images/preview.png)

**适合这样的你**

- **常写 Markdown**：每一级标题都有自己的颜色，文档再长，也能一眼看出自己在哪一层
- **常用 Claude Code**：对话面板和编辑区是一起设计的，消息框干净，输入框是紫色细边，没有刺眼的红框
- **一整天都开着编辑器**：背景不是纯白或纯黑，文件列表的字够深，看得清
- **白天晚上都要用**：白天版统一用紫色，晚上版点缀几处暖金色，像傍晚最后一点天光
- **喜欢整套搭配**：紫色文件夹图标就在同一个插件里

喜欢霓虹色、强对比的话，它可能不适合你。

**怎么用**：安装后按 `Cmd+K` 再按 `Cmd+T`（Windows 和 Linux 把 `Cmd` 换成 `Ctrl`），选「暮云 Dusk Cloud Light」或「暮云 Dusk Cloud Dark」。想用紫色文件夹，打开命令面板，运行「首选项：文件图标主题」（Preferences: File Icon Theme），选「暮云 Dusk Cloud Folders」。想跟随系统自动切换，把上面那段设置加进 VS Code。

## Good to know

- Some Claude Code modes draw the input outline with the theme's error color. Dusk Cloud makes that color violet, so error text in that panel is violet too. Errors in the editor and file list stay red.
- In the folder icon theme, only the folders are new. File icons are VS Code's built-in Seti icons (MIT License, see ThirdPartyNotices.txt).
- Dusk Cloud is an independent project and is not affiliated with Anthropic.

Found a color that looks off? [Open an issue](https://github.com/hexhexin/vscode-themes/issues) with a screenshot.

**说明**：Claude Code 面板里的报错文字也会是紫色，编辑器和文件列表里的报错仍是红色。文件夹图标主题里只有文件夹是新画的，文件图标沿用 VS Code 自带的 Seti 图标（MIT 许可）。暮云是个人作品，与 Anthropic 无关。发现哪里颜色不对，欢迎[带截图反馈](https://github.com/hexhexin/vscode-themes/issues)。

## License

MIT
