# 我们的小星球 · 恋爱纪念 & 宝宝成长

一个纯前端的纪念册站点：记录两个人从认识到结婚，以及孩子从出生到长大的每一个阶段。
无后端、无数据库、无登录，Vue 2 + Vite 打包成静态文件，手机自适应。

**在线地址：<https://guang-yyg.github.io/our-little-planet/>**

---

## 一、技术栈

| 项 | 选型 | 说明 |
|---|---|---|
| 框架 | Vue **2.7.16** | 选项式 API，单文件组件 |
| 构建 | Vite **5.4.10** + @vitejs/plugin-vue2 | 打包快，产物静态 |
| 路由 | vue-router **3.6.5** | **hash 模式**（GitHub Pages 无服务端重写） |
| 农历 | lunar-javascript **1.7.9** | 公历/农历互转、闰月处理 |
| UI | Vant **2.13.2**（仅按需引入 `image-preview`） | 只用于图片点击放大，未全局注册 |
| 样式 | 原生 CSS + CSS 变量 | 无 Sass 依赖 |
| 后端 | 无 | 所有数据写在 `src/data/*.js` 里 |

构建体积：JS 483 KB（gzip 169 KB）、CSS 24 KB（gzip 5.6 KB）。

---

## 二、本地启动

环境要求：Node 18 以上（实测 Node 22 正常），npm 随 Node 安装。

```bash
npm install      # 首次安装依赖（约 30 个包）
npm run dev      # 开发预览，默认 http://localhost:5173
npm run build    # 打包，产物输出到 dist/
npm run preview  # 本地预览打包结果，http://localhost:4173
```

Windows 上也可以直接双击脚本，不用敲命令：

| 脚本 | 作用 |
|---|---|
| `启动网站.bat` | 装依赖（首次）+ 启动 dev 服务并自动打开浏览器 |
| `第一步-生成令牌.bat` | 打开 GitHub 令牌创建页，并同时打开 `token.txt` 供粘贴 |
| `部署到GitHub.bat` | 一键把 `dist/` 发布到 GitHub Pages，最后打印线上地址 |

---

## 三、页面一览

| 路径 | 内容 |
|---|---|
| `/` | 封面、在一起第 N 天、最近的一个倒计时、时间轴预览、宝宝入口、更多 |
| `/story` | 恋爱时间轴（认识 / 恋爱 / 求婚 / 领证 / 婚礼，可按标签筛选） |
| `/wedding` | 领证与婚礼天数、誓词、婚纱照相册 |
| `/anniversaries` | 所有纪念日：已过天数、第 N 个周年、距下次还有几天 |
| `/countdown` | 倒计时中心（农历 / 公历 / 取较晚 三种模式可切换） |
| `/children` | 宝宝列表（只有一个孩子时自动跳转） |
| `/baby/:slug` | 成长页：出生 / 满月 / 百天 / 一岁 / 两岁…… |
| `/page/:slug` | 任意自定义页面（旅行、宠物、新家……） |
| `*` | 温柔版 404 |

线上链接形如 `https://guang-yyg.github.io/our-little-planet/#/countdown`，`#` 之后是前端路由，刷新不会 404。

---

## 四、怎么改成你们自己的

**几乎所有内容都在 `src/data/` 里，不用碰页面代码。** 日期统一写 `'YYYY-MM-DD'`。

| 想改什么 | 改哪个文件 |
|---|---|
| 站名、两人名字、头像、生日、主题色、婚礼誓词 | `src/data/site.config.js` |
| 恋爱时间轴（认识 / 恋爱 / 求婚 / 领证 / 婚礼） | `src/data/milestones.js` |
| 纪念日清单 | `src/data/anniversaries.js` |
| 孩子信息（可多个）、每个孩子有哪些成长页 | `src/data/children.js` |
| 每个成长页的图文内容 | `src/data/growth.js` |
| 任意新页面 | `src/data/pages.js` |
| 照片 | `public/images/` 下对应目录 |

> 目前站内的人名（阿川 / 小满 / 小柚子）、日期、插画**全部是演示占位数据**，换成真实信息后再重新发布即可。

### 新增一个成长页（比如「两岁半」）

1. `src/data/growth.js` 里加一个对象，key 是 `孩子id/slug`，例如 `'youzi/two-half'`；
2. `src/data/children.js` 里对应孩子的 `pages` 数组加 `'two-half'`；
3. 访问 `/baby/two-half` 即可，**不需要改路由**。

### 新增一个任意页面（比如「我们的家」）

在 `src/data/pages.js` 里 push 一个对象：

```js
{
  slug: 'our-home',            // 访问 /#/page/our-home
  title: '我们的家',
  subtitle: '第一套属于自己的房子',
  cover: '/images/cover/home.jpg',
  emoji: '🏡',
  showInMore: true,            // 是否出现在首页「更多」里
  blocks: [
    { type: 'text', title: '钥匙', text: '2025 年春天拿到钥匙……' },
    { type: 'gallery', images: ['/images/story/met-1.jpg'] }
  ]
}
```

`blocks` 支持 7 种区块：`text` / `stats` / `gallery` / `quote` / `timeline` / `video` / `note`。
类型写错会被自动跳过并在控制台提示，不会白屏。

### 换成真实照片

把照片放进 `public/images/` 对应目录，文件名与数据里的路径保持一致（建议宽度 900px、单张 < 300 KB）。
没放图时会显示柔和的渐变色块，不会出现裂图。

---

## 五、农历与「过得慢的那个」

- 生日同时计算**公历下一次**和**农历下一次**，默认取**日期更晚（剩余天数更多）**的那天作为生效日，
  另一个显示在卡片下方；倒计时页可以切换成「全按农历 / 全按公历」，选择会记在 localStorage。
- 已处理三种边界：某年该农历月只有 29 天（自动退到廿九）、闰月出生（按常规月算）、跨年顺延。
- 当天到期显示「就是今天！」并有撒花动效。
- 农历换算在 `src/utils/lunar.js`，倒计时逻辑在 `src/utils/countdown.js`，均带中文注释。

---

## 六、部署（GitHub Pages）

线上发布的是 `dist/` 的**打包产物**，不是源码：

- 仓库：`guang-yyg/our-little-planet`（**公开**仓库，免费版 Pages 只支持公开仓库）
- Pages 来源：`main` 分支根目录，仓库里只有 `index.html`、`assets/`、`images/`、`.nojekyll`
- 访问地址：<https://guang-yyg.github.io/our-little-planet/>
- 你账号里原有的私有仓库 `love-story`（这套项目的源码备份）没有被动过，本地 `.git` 仍指向它。

因为站点在 `/our-little-planet/` 子路径下，有两处配置是绑定的，**改仓库名必须同步改**：

| 配置 | 位置 | 当前值 |
|---|---|---|
| 资源基础路径 | `vite.config.js` → `base` | `'/our-little-planet/'` |
| 路由模式 | `src/router/index.js` → `mode` | `'hash'`（纯静态托管必需） |

### 更新内容的标准流程

```bash
npm run build          # 1. 重新打包
# 2. 双击「部署到GitHub.bat」，或执行：
pwsh -NoProfile -ExecutionPolicy Bypass -File .\deploy-github.ps1
```

`deploy-github.ps1` 做的事：验证令牌 → 建仓库（已存在则复用）→ 逐个上传 `dist/` 里的文件 →
开启/更新 Pages → 等待构建完成 → 打印网址。全部走 GitHub API，**本机不需要安装 git**。

### 令牌

部署需要一枚 GitHub 个人访问令牌（classic，勾 `repo` 权限），放在同目录 `token.txt` 里。
生成地址：<https://github.com/settings/tokens/new?scopes=repo&description=our-little-planet-deploy>

`token.txt` 已在 `.gitignore` 里，不会被提交。**用完建议回该页面 Revoke**；下次要更新时再生成一枚即可。

> 注意：如果令牌泄露（例如发到聊天里），务必先 Revoke 再重新生成。

---

## 七、目录结构

```
our-little-planet/
├─ index.html               # Vite 入口
├─ vite.config.js           # base: '/our-little-planet/'
├─ package.json             # 依赖与 npm 脚本
├─ deploy-github.ps1        # GitHub API 部署脚本（无需 git）
├─ 启动网站.bat              # 本地预览
├─ 第一步-生成令牌.bat        # 生成 GitHub 令牌
├─ 部署到GitHub.bat          # 一键发布
├─ public/
│  ├─ .nojekyll             # 阻止 GitHub 用 Jekyll 处理静态文件
│  └─ images/               # 所有照片（cover / story / wedding / baby）
├─ dist/                    # 打包产物（npm run build 生成）
└─ src/
   ├─ main.js               # 入口：注册指令、引入全局样式
   ├─ App.vue               # 页面容器 + 底部导航
   ├─ store.js              # 倒计时模式等少量全局状态
   ├─ router/index.js       # 路由表（/baby/:slug、/page/:slug 为通配）
   ├─ data/                 # ★ 所有内容都在这里
   ├─ utils/                # date / lunar / countdown / anniversary / storage
   ├─ directives/reveal.js  # 滚动淡入指令
   ├─ styles/global.css     # 设计变量与通用样式
   ├─ components/           # 底部导航、卡片、时间轴、相册、区块渲染器…
   └─ views/                # 9 个页面
```

`src/components/`：`AppTabbar`（底部导航）、`PageHeader`、`SectionTitle`、`LoveDays`、
`TimelineItem`、`CountdownCard`、`PhotoGrid`、`BlockRenderer`（7 种区块渲染）、`StatBar`、`EmptyState`。

---

## 八、常见问题

**Q：线上打开是 404？**
Pages 首次构建要 30~90 秒，稍等刷新。持续 404 就去仓库 Settings → Pages 看构建状态。

**Q：链接里为什么有 `#`？**
GitHub Pages 是纯静态托管，没有服务端重写，只能用 hash 路由。功能不受影响。

**Q：页面样式全丢、图片不显示？**
多半是 `vite.config.js` 的 `base` 与仓库名不一致，改完必须重新 `npm run build` 再发布。

**Q：部署脚本报「令牌无效」？**
令牌过期或被 Revoke 了，重新生成一枚覆盖 `token.txt`。

**Q：部署脚本报「仓库是私有的」？**
免费版 Pages 只发布公开仓库；把仓库改成 Public，或换一个新仓库名部署。

**Q：手机上怎么像 App 一样用？**
浏览器打开线上地址 → 菜单里选「添加到主屏幕」，会带 💗 图标全屏打开。

---

插画为演示用占位图，换成真实照片效果最好。祝纪念册写得长长的。
