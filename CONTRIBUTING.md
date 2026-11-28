# Contributing

- Update the English and Chinese pages together. Keep signatures, enum values, and examples consistent. Use relative links and store shared images under `Resource`.
- Check the Lua binding and implementation when changing an API entry. Include units, index ranges, return values, and differences between play and preview where they affect the call. Add a minimum client version when the release history establishes it.
- Check that both pages render, links and images open, and any bundled example has the files it needs. Run the changed example in the client and note which version was tested in the contribution.
- For a client release, update the affected references, guides, examples, and release notes together. Update the root README when adding an entry point.

## 中文版

- 中英文页面一起更新，保持签名、枚举和示例一致。链接使用相对路径，共用图片放在 `Resource`。
- 修改 API 条目前核对 Lua 绑定和实现。涉及单位、索引范围、返回值或游玩与预览差异时，在条目中写明。发布历史能确认引入版本时，标注最低客户端版本。
- 检查两种语言的 Markdown 渲染、链接及图片，确认示例包包含所需文件。在客户端运行改动后的示例，并在提交说明中注明验证版本。
- 随客户端发布同步更新相关参考、指南、示例和更新说明。新增入口时同步更新根 README。
