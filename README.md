# Belisarius Cawl Theme — Warhammer 40,000 for Antigravity

> *"The Omnissiah cogitates. Praise the Machine God."*

一套纯原生的 **Google Antigravity** 战锤 40k（机械修会大贤者 · 贝利撒留·考尔）动态 UI 主题插件包，包含两套风格迥异的暗色预设与复古 CRT 沉思者显像管聊天栏：

1. **`Cawl: Cogitator`（认知机圣堂）**
   - **主屏**：机械修会玫瑰窗大圣殿（体积光束缓扫、颅骨义眼呼吸、两侧暖琥珀火盆）
   - **对话页**：墨绿黑曜石机械圣堂 + 右下角 Q 版贝利撒留·考尔（动态主/副复眼、万机神巨斧电弧、背部双排气管蒸汽、联动机械伺服头骨）
   - **聊天栏**：《秘密关卡：无所畏惧》风格古早暖金黄 CRT 荧光显像管（柔和扫描纹、慢速刷新光带、四角黄铜准星与帝国状态栏）
2. **`Cawl: Mars Forge`（火星铸造厂）**
   - **主屏**：火星轨道观景穹顶与钢铁之环（火星大气辉光、丁达尔阳光缓扫、停泊信标闪烁、双侧纯洁印章与蒸汽火星）
   - **对话页**：深焦铁暖红火星锻炉 + 发明家形态考尔（三管连排蒸汽、古代科技水晶灯、金色机械全息图、左侧香炉暖光与旗帜）
   - **聊天栏**：金琥珀 + 赤红双内框锻炉 CRT 显像管

---

## 快速安装（任意 Antigravity 客户端通用）

### 方式一：一行命令直接拉取安装（推荐）

**Windows (PowerShell)**：
```powershell
git clone https://github.com/moyu-wu/Antigravity-Cawl-theme.git "$env:USERPROFILE\.gemini\config\plugins\belisarius-cawl-theme"
```

**macOS / Linux**：
```bash
git clone https://github.com/moyu-wu/Antigravity-Cawl-theme.git ~/.gemini/config/plugins/belisarius-cawl-theme
```

拉取完成后：
1. 打开（或重启）**Antigravity**；
2. 在左侧栏 **Plugins** 确认 **Belisarius Cawl Theme (WH40K)** 已开启；
3. 打开 **Settings > Appearance > Preset**，选择 **`Cawl: Cogitator`** 或 **`Cawl: Mars Forge`** 即可生效！

### 方式二：直接让 Antigravity 帮你自动装

把下面这句话发给任意一台电脑上的 Antigravity：
> 帮我把 `https://github.com/moyu-wu/Antigravity-Cawl-theme.git` 克隆安装到本机 Antigravity 的原生插件目录 `~/.gemini/config/plugins/belisarius-cawl-theme` 里。

---

## 更新主题

在已安装的插件目录里执行一次 `git pull` 即可同步最新版本：
```bash
git -C ~/.gemini/config/plugins/belisarius-cawl-theme pull
```
然后在 **Settings > Appearance > Preset** 重新切换/应用一次预设刷新缓存。
