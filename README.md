# 焦虑速记表（静态托管版）

伯恩斯《焦虑自助疗法》每日情绪日志的手机速记工具。纯静态、无后端，数据只存在浏览器 localStorage 里。

## 部署到 GitHub Pages

1. 新建仓库（Public 或 Private 都行，Pages 对私有仓库需要 Pro；Public 最省事）。
2. 把本目录 8 个文件传到仓库根目录（**不要**多套一层文件夹）。
3. Settings → Pages → Source 选 `Deploy from a branch` → Branch `main` / 目录 `/ (root)` → Save。
4. 等 1 分钟左右，访问 `https://<用户名>.github.io/<仓库名>/`。

## 文件

| 文件 | 作用 |
|---|---|
| `index.html` | 入口，跳到主页面 |
| `anxiety-quicklog.html` | 主程序 |
| `manifest.webmanifest` | PWA 清单 |
| `sw.js` | 离线缓存 |
| `icon-180/192/512.png` | 图标 |
| `.nojekyll` | 让 Pages 原样输出，不走 Jekyll |

## 注意

- 页面里没有任何上传逻辑，记录不会离开手机浏览器。
- 换设备：电脑端点「导出全部」，手机端「导入合并」。
- 更新程序时，把 `sw.js` 里的 `CACHE` 版本号改一下，否则手机会一直用旧缓存。
