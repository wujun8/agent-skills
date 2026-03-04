# my-agent-skills

个人维护的 Agent Skills 集合，供 Cursor / Claude Code 等 AI 助手在编码与自动化场景下使用。

## Skills 列表

| Skill | 说明 |
|-------|------|
| **wechat-minitest-ui** | 使用微信 MiniTest 与开发者工具 CLI 进行小程序自动化：运行 minitest、自动截图、通过图片对比校验 UI。适用于 Minium Python 脚本、录制回放、云测图片对比等场景。 |

## 目录结构

```
skills/
  wechat-minitest-ui/   # 微信 MiniTest 自动化与 UI 校验
    SKILL.md            # Skill 主文档（何时用、流程、CLI/Minium/截图/校验）
    reference.md        # 速查与参考
```

## 使用方式

将需要的 skill 目录软链或复制到你的 Cursor/Claude 技能目录（如 `~/.cursor/skills/` 或项目内 `.cursor/skills/`），以便 Agent 在相关任务时自动加载对应技能说明。

## License

MIT © Winston
