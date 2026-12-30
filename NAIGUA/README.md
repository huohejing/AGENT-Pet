# NAIGUA 🐸🧪

> NAIGUA 是我自己做的 [@nai-gua-cpu](https://github.com/nai-gua-cpu) 的形象桌宠。桌宠图片为 AI 生成素材，按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 协议共享（署名、禁止商用、相同方式共享）；原始奶蛙角色版权归原权利人所有。

![NAIGUA Preview](preview.png)

## 用法

### 1. Codex 桌面端（`codex/`）
将 `codex/milk-frog-plain/` 复制到 Codex 桌宠目录：
```powershell
# Windows
Copy-Item -Recurse codex\milk-frog-plain "$env:USERPROFILE\.codex\pets\"
```
```bash
# macOS / Linux
mkdir -p ~/.codex/pets && cp -r codex/milk-frog-plain ~/.codex/pets/
```
在 Codex 中打开 **Settings → Appearance → Pets → Refresh**（或托盘退出重开）选择启用。

### 2. 豆包桌宠（`doubao/`）
- **PetAgent**：将 `doubao/pet-agent/nai-gua-plain/` 复制到 PetAgent 的 `assets/skin/`，点击 **刷新列表** 切换（支持自动眨眼）。
- **通用桌宠**：直接使用 `doubao/animations/` 中的透明 `pet.png` 和各状态 `.gif`。

### 3. Claude 桌宠（`claude/`）
直接使用 `claude/` 下的透明 `pet.png`、`spritesheet.webp` 及常用状态 `.gif`，按所用 Claude 桌宠工具的资源目录替换即可。
