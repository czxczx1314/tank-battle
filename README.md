# 坦克大战 Tank Battle

一个基于 HTML5 Canvas 的网页版坦克大战游戏，纯前端实现，无任何依赖，打开浏览器即玩。

## 玩法

- 操控黄色坦克击退所有敌方坦克
- 守住屏幕底部的基地（金色鹰），基地被摧毁即失败
- 砖墙可被子弹打穿，钢墙不可破坏
- 击败当前关卡所有敌人即可进入下一关
- 共 3 个关卡，难度递增

## 控制

| 按键 | 功能 |
| --- | --- |
| `↑ ↓ ← →` 或 `W A S D` | 移动坦克 |
| `Space` | 射击 |
| `P` | 暂停 / 继续 |
| `R` | 重新开始 |

## 运行

直接用浏览器打开 `index.html` 即可，无需任何构建步骤。

```bash
# 任选一种方式
start index.html              # Windows
open index.html               # macOS
xdg-open index.html           # Linux
python -m http.server 8000    # 也可以本地起 HTTP 服务
```

## 在线试玩

如果你启用了 GitHub Pages，可在仓库 Settings → Pages 中将 `main` 分支根目录发布为静态站点。

## 技术栈

- 原生 HTML / CSS / JavaScript
- HTML5 Canvas 2D 渲染
- 单文件实现，方便分享
