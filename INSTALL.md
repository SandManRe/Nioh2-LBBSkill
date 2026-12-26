# LBBSkill 0.2.6 安装指南

适用于 Windows x64、Steam《仁王 2》1.28.8.0。先安装兼容的 [Musubi Loader](https://github.com/SandManRe/Musubi-Loader)，并确认能正常启动游戏。安装前退出游戏，备份存档和现有 Mod 配置。

## 首次安装

1. 从 [Releases](https://github.com/SandManRe/Nioh2-LBBSkill/releases) 下载 **LBBSkill-0.2.6-Builder-r1.zip**。在下载目录用 PowerShell 运行 `Get-FileHash .\LBBSkill-0.2.6-Builder-r1.zip`，与同页 SHA256SUMS.txt 中的 ZIP 摘要核对。若不一致，请停止安装。
2. 将整个 ZIP 解压到游戏目录外一个新的可写文件夹。保留 Files 子目录。构建器未签名，请核实来源并保留系统安全防护。
3. 双击 LBBSkill-Builder.exe，选择 Steam 安装目录中的 nioh2.exe。可在 Steam 游戏属性的「已安装文件」中浏览目录。构建器离线读取本机原版文件，在自身旁边创建 ReadyToInstall，不会启动游戏或自动部署。
4. 将旧 LB+B、Nioh2LBBOnlyMod 系列、Nioh2SkillExt 等同类槽位扩展移出 mods。将 **ReadyToInstall 里面的 mods** 合并到 nioh2.exe 所在目录。不要复制构建器、Files 或 ReadyToInstall 外层目录。切勿覆盖游戏根目录中的 archive。
5. 检查以下层级，然后启动游戏，在武技自定义中为当前武器和段位配置已习得的武技。按住 LB 再按 B 测试。

~~~text
nioh2.exe
mods/
  LBBSkill/
    LBBSkill.musubi.ini
    LBBSkill.dll
    LBBSkill.Execution.dll
    MinHook-LICENSE.txt
    archive/    （三份本机生成的文件）
~~~

## 升级和卸载

已有正常运行的 0.2.6 可跳过本次安装。升级时先把旧 mods/LBBSkill 整个移到游戏目录外，再安装新目录。若有自定义 LBBInput.ini，可单独恢复。卸载时退出游戏并移出 mods/LBBSkill 即可。其他 Mod 可能仍需 Musubi Loader。

## 常见问题

- **校验失败**　确认选中正确版本的游戏程序和未经替换的原版资源。若 Files 损坏，请重新完整解压。请勿混用其他版本的 DLL 或 archive。
- **已有 ReadyToInstall**　换一个空目录重新解压并生成，保留原输出以便回退。
- **没有新增槽位**　确认安装层级没有多套一层 mods，检查 Musubi 加载记录和冲突 Mod。自定义闪避键可能影响短按判断。
- **仍有问题**　向 [Issues](https://github.com/SandManRe/Nioh2-LBBSkill/issues) 提交版本、错误提示和复现步骤。不要上传游戏资源、生成目录、存档或含个人路径的日志。
