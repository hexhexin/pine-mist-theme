# 松雾 Pine Mist

A calm, low-glare theme inspired by a misty pine forest, with a light and a dark version. Tuned for long reading and writing sessions, not just for code.

松林色系、对比柔和的皮肤，含浅色和深色两套。除了写代码，也特别照顾长时间读写文档。

![Pine Mist preview](images/preview.png)

## Features

- **Light and dark, one palette.** Switch between them with your system appearance.
- **Markdown first.** Each heading level has its own color, and bold text and list markers stay easy to spot.
- **One color, one meaning in code.** Keywords are pine green, functions lake blue, types wheat, strings moss, numbers bark orange.
- **Readable by design.** Code text keeps a contrast ratio of at least 4.5:1 against the editor background.
- **The current item stands out.** The active tab, the selected file and the input border share one sprout green.

## 特点

- **深浅两套，同一组颜色**，可以跟随系统外观自动切换
- **为 Markdown 优化**：标题每级一个颜色，加粗和列表符号一眼能看到
- **代码里一种颜色只管一件事**：关键词松针绿、函数湖水蓝、类型麦穗黄、字符串苔藓绿、数字树皮橙
- **看得清**：代码文字和编辑区背景的对比度不低于 4.5:1
- **当前位置很明显**：当前标签、选中的文件和输入框边框，用同一种嫩芽绿

![Pine Mist code colors](images/code.png)

## Usage

1. Install the extension.
2. Press `Cmd+K` then `Cmd+T` (`Ctrl+K` then `Ctrl+T` on Windows and Linux).
3. Choose **松雾 Pine Mist Light** or **松雾 Pine Mist Dark**.

To follow your system appearance, add this to your settings:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Pine Mist Light",
  "workbench.preferredDarkColorTheme": "Pine Mist"
}
```

## 使用方法

1. 安装插件
2. 按 `Cmd+K` 再按 `Cmd+T`（Windows 和 Linux 是 `Ctrl`）
3. 选「松雾 Pine Mist Light」或「松雾 Pine Mist Dark」

想让它跟随系统自动切换，把上面那段加进 VS Code 设置即可。

## Good to know

In the Claude Code panel, some modes use the theme's error color for the input outline and send button. Pine Mist sets that color to green, so error text in that panel is green too. Errors in the editor and file list stay red.

Claude Code 面板的部分模式会用「错误色」画输入框外圈和发送按钮，松雾把它设成了绿色，所以该面板里的报错文字也是绿色。编辑器和文件列表里的报错仍是红色。

## License

MIT
