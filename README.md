# auraltrail-site（AuralTrail 官网/隐私政策站）

发布到 GitHub Pages 的公开站点：隐私政策 + 支持页。
主仓库（AuralTrail）保持 private，本仓库单独公开。

> 2026-12-04 由 `speechmark-site` 改名而来（GitHub 仓库重命名，Pages 不重定向旧地址）。

## 首次发布步骤

1. 在 GitHub 上新建**公开**仓库，名称：`auraltrail-site`（不要勾选任何初始化文件）
2. 推送：
   ```bash
   cd auraltrail-site
   git init -b main
   git add .
   git commit -m "site: privacy policy + support"
   git remote add origin git@github.com:elizhang/auraltrail-site.git
   git push -u origin main
   ```
3. 开启 Pages：仓库 → Settings → Pages → Build and release →
   Source 选 `Deploy from a branch`，Branch 选 `main` / `/(root)` → Save
4. 约 1 分钟后站点生效：`https://elizhang.github.io/auraltrail-site/`
5. 验证两个页面都能打开（隐私浏览器或手机验证更接近审核环境）：
   - `.../auraltrail-site/`（支持页）
   - `.../auraltrail-site/privacy.html`（隐私政策）
6. 把这两个 URL 填入 App Store Connect：
   - Privacy Policy URL → `.../privacy.html`
   - Support URL → `.../auraltrail-site/`（本页根）
   - 支持邮箱 `auraltrail-support@lstart.net` 已写入支持页，无需额外配置

## 更新内容

直接改文件后 `git commit && git push`，Pages 自动重新部署（约 1 分钟）。
