# 松雾 Pine Mist

**A VS Code theme for people who write more than code.**

Notes, specs, docs, long chats with an AI assistant: if that is how you spend your day in VS Code, Pine Mist is made for you. Soft forest greens, clear headings, and nothing that shouts. Light and dark versions included.

[中文介绍](#中文介绍)

![Pine Mist in light and dark, with a Markdown file and a chat panel](images/preview-en.png)

## Is it for you?

- **You write in Markdown.** Each of the first five heading levels has its own color, so you can see where you are in a long document at a glance.
- **You work with Claude Code.** The chat panel was designed along with the editor: clean message boxes, a sprout green outline, and no harsh red around the input.
- **You spend all day in the editor.** Backgrounds are tinted instead of pure white or pure black, and contrast is gentle without going blurry.
- **You switch between day and night.** Both versions share one palette, so your files still feel familiar after dark.

Prefer neon colors and strong contrast? This one is probably not for you.

## And when you do write code

Every color has one job: keywords are pine green, functions lake blue, types wheat, strings moss, and numbers bark orange. Code text keeps a contrast ratio of at least 4.5:1 against the editor background.

![TypeScript, Python, JSON and CSS in Pine Mist](images/code.png)

## Get started

1. Click **Install**.
2. Press `Cmd+K` then `Cmd+T` (`Ctrl+K` then `Ctrl+T` on Windows and Linux).
3. Pick **松雾 Pine Mist Light** or **松雾 Pine Mist Dark**.

To switch automatically with your system, add this to your settings:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Pine Mist Light",
  "workbench.preferredDarkColorTheme": "Pine Mist"
}
```

## 中文介绍

**给不只写代码的人用的 VS Code 皮肤。**

如果你每天在 VS Code 里写笔记、写需求、写文档，或者长时间和 AI 对话，松雾就是为你做的。松林色系，标题清楚，颜色不吵，含浅色和深色两套。

![松雾的浅色和深色](images/preview.png)

**适合这样的你**

- **常写 Markdown**：一到五级标题各有一种颜色，文档再长，也能一眼看出自己在哪一层
- **常用 Claude Code**：对话面板和编辑区是一起设计的，消息框干净，输入框是嫩芽绿的细边，没有刺眼的红框
- **一整天都开着编辑器**：背景不是纯白或纯黑，对比柔和，但字不发虚
- **白天晚上都要用**：深浅两套是同一组颜色，可以跟随系统自动切换

喜欢霓虹色、强对比的话，它可能不适合你。

**怎么用**：安装后按 `Cmd+K` 再按 `Cmd+T`（Windows 和 Linux 把 `Cmd` 换成 `Ctrl`），选「松雾 Pine Mist Light」或「松雾 Pine Mist Dark」。想跟随系统切换，把上面那段设置加进 VS Code。

## Good to know

- Some Claude Code modes draw the input outline with the theme's error color. Pine Mist makes that color green, so error text in that panel is green too. Errors in the editor and file list stay red.
- The folder icons in the preview are not part of this theme.
- Pine Mist is an independent project and is not affiliated with Anthropic.

Found a color that looks off? [Open an issue](https://github.com/hexhexin/pine-mist-theme/issues) with a screenshot.

**说明**：Claude Code 面板里的报错文字也会是绿色，编辑器和文件列表里的报错仍是红色。预览图里的文件夹图标不包含在皮肤里。松雾是个人作品，与 Anthropic 无关。发现哪里颜色不对，欢迎[带截图反馈](https://github.com/hexhexin/pine-mist-theme/issues)。

## License

MIT
