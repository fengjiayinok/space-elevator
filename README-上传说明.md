# 流浪地球 · 太空电梯 — GitHub Pages 上传说明

这个文件夹里的就是**完整的可部署文件**，不需要 npm、不需要构建，直接上传到 GitHub 即可。

```
太空电梯-GitHub上线包/
├─ index.html          ← 页面入口
├─ .nojekyll           ← 告诉 GitHub 跳过 Jekyll 处理（务必一起上传）
└─ assets/             ← 所有 JS / CSS / 字体 / 贴图
```

> ⚠️ 上传时请把 **整个文件夹里的内容** 传上去（index.html + .nojekyll + assets 文件夹三者都要），
> 不能只传 index.html。`.nojekyll` 是隐藏文件，在 Windows 资源管理器里默认看不到，
> 用压缩软件或命令行上传时可以正常带上。

---

## 方式一：网页拖拽上传（最简单，推荐）

1. 登录 GitHub，点右上角 **+ → New repository**
2. Repository name 填一个名字，例如 `space-elevator`
   - ⚠️ 如果想用 `https://你的用户名.github.io/` 作为主页地址，仓库名必须叫 `用户名.github.io`
3. 勾选 **Public**（GitHub Pages 免费版要求公开仓库）
4. **不要**勾选 "Add a README file" 等任何初始化选项 —— 要保持空仓库
5. 点 **Create repository**
6. 在下一页找到 **"uploading an existing file"** 链接点进去
7. 把本文件夹里的 **全部内容**（index.html、.nojekyll、assets 文件夹）拖进上传框
   - 或者全选后拖入；确保 assets 文件夹是作为文件夹上传，不是散开的文件
8. 底部点 **Commit changes**

## 方式二：Git 命令行上传

```bash
# 1. 在桌面空白处打开 Git Bash，进入本文件夹
cd ~/Desktop/太空电梯-GitHub上线包

# 2. 初始化并指向你的仓库（把地址换成你自己的）
git init
git add -A
git commit -m "deploy space elevator"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

---

## 开启 GitHub Pages

上传完成后：

1. 进入你的仓库页面 → 点顶部 **Settings**
2. 左侧栏点 **Pages**
3. Build and deployment 区域：
   - **Source** 选 **Deploy from a branch**
   - **Branch** 选 `main`，右边的文件夹选 **`/ (root)`**
4. 点 **Save**
5. 等 1–2 分钟刷新，页面顶部会出现访问地址：

```
https://你的用户名.github.io/仓库名/
```

如果仓库名是 `用户名.github.io`，地址就是 `https://你的用户名.github.io/`

---

## 常见问题

**Q：打开是 404？**
- 确认 Pages 的 Source 选的是 `main` + `/ (root)`
- 确认 index.html 在仓库根目录，不是套在子文件夹里
- 刚开启时等 1-2 分钟再试

**Q：页面出来了但样式/图片全丢？**
- 说明 assets 文件夹没传上去，或没作为文件夹上传。检查仓库里有没有 `assets/` 目录

**Q：想直接访问某个高度？**
- 在网址后面加参数，例如 `?h=12000` 直接跳到 12000 km
- 支持 `?h=高度(km)` 和 `?t=播放时间(秒)` 两种

**Q：交互怎么操作？**
- 桌面：点"进入升降舱"后，长按按钮或按空格键上升，松手悬停
- 拖动画面环视，滚轮缩放，点击进度条或左侧刻度尺跳段
- 手机：长按底部按钮即可

---

## 技术说明（给好奇的人）

- 页面为纯静态，所有资源用**相对路径**引用（Vite `base: './'`），
  因此在 `用户名.github.io/仓库名/` 这种子路径下也能正确加载，无需改配置。
- `.nojekyll` 已包含，避免 GitHub Pages 的 Jekyll 构建干扰。
- 已移除 WorkBuddy 平台专用的访问统计脚本，仓库里不带任何外部依赖。
- 字体为开源替代方案（寒蝉无机体 OFL-1.1 / 点阵宋体圆 GPL-2.0 / Montserrat OFL-1.1），
  已按用字裁剪为 woff2 子集，字体家族名按 OFL 保留字体名条款做了改名。
