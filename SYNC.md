# Overleaf 同步

本仓库通过 [overleaf-git-sync](https://github.com/genggng/overleaf-git-sync) 的 `ol` 命令连接 [UCAS中期报告](https://cn.overleaf.com/project/6afb1e1e068f1d55d4fa0752)。线上主文档对应仓库根目录的 `Thesis.tex`。GitHub `origin` 与 Overleaf 分别同步，`git push origin main` 不会更新 Overleaf。

## 本地编译

用 VS Code 打开本仓库并安装 LaTeX Workshop 后，保存任意参与主文档的 `.tex` 文件就会用 XeLaTeX 自动编译，PDF 更新在 `Tmp/Thesis.pdf`。编译辅助文件和 PDF 均由 Git 忽略。首次可打开 VS Code 的 LaTeX 面板预览 PDF。

终端手动编译可运行 `latexmk -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -outdir=Tmp Thesis.tex`。

在本仓库根目录操作：

```bash
ol pull
git diff --cached          # 有远端变更时，检查并提交
# 编辑根目录中的论文文件并提交后：
ol push --dry-run
ol push
ol verify
```

本机的认证和项目配置保存在 `.ol-sync/`，不会提交到 Git。换电脑后，先按上游说明安装 `ol`，从浏览器复制 Cookie header，再运行：

```bash
pbpaste | ol auth login --host https://cn.overleaf.com --cookie-stdin
ol init --project-id 6afb1e1e068f1d55d4fa0752 --project-name UCAS中期报告
```

`pbpaste` 是 macOS 剪贴板命令。不要把 Cookie 写入仓库。初始化后需在 `.ol-sync/config.toml` 的 `[ignore].patterns` 中排除 `SYNC.md`、`src/`、根目录的两份参考 PDF、`修改记录.txt` 和 `封面.png`，以保持这些仓库资料不上传到 Overleaf。若 `ol push` 提示中断，先运行 `ol recover`。
