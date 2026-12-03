# AGENTS.md

给 AI 协作者（以及隔了三个月回来的自己）的执行说明。

**产品定位、收录硬规则、部署细节、为什么这么设计，全在 `README.md`。这里不重复，只写三件事：动手前该知道的边界、已经踩过的坑、收工前怎么验。两边冲突时以 `README.md` 为准。**

`docs/2026-11-21-optimization-retro.md` 是**测量方法与口径复盘**：改前改后的实测数字、390px 溢出探针、无头 Chrome 屏蔽广告截图、内链扫描脚本、AdSense 站点级规则。要做「全站体检」或判断某处要不要改回去，先读它。

## 环境

- `hugo v0.166.0+extended`（CI / CF Pages 也锁这版，别升）
- `python3` + `PyYAML`（`tools/build_data.py` 依赖）
- 构建**不需要联网**：只读 `data/repo_stats.json` 与 `data/entry_updated.json` 两个快照

## 命令

```bash
./build.sh                                  # entry_updated → build_data → hugo
bash deploy/deploy.sh                       # 构建 + rsync + 线上校验（本机唯一上线路径）
bash deploy/deploy.sh --sync-only           # 产物已构建，只同步
python3 tools/fetch_repo_stats.py [--all]   # 刷 GitHub 快照，需联网
python3 tools/check_repos.py                # 巡检仓库是否改名/删除，不耗 API 额度
```

本地预览见 README「快速开始」（`baseURL "/"` + 子目录挂载，别直接开 `public/index.html`）。

## 文件边界

| 文件 | 规则 |
| --- | --- |
| `data/plugins.yaml` / `categories.yaml` / `sources.yaml` / `confusions.yaml` | **唯一内容源**，手写。`confusions.yaml` 只放同名消解与易错包名，引用的 id 必须已存在（构建会校验） |
| `content/plugins/*.md`、`static/search.json`、`data/derived.json`、`data/entry_updated.json`、`data/repo_stats.json` | 脚本产物：**要提交进 git，但绝不许手改**，下次 `build.sh` 全覆盖 |
| `assets/**`、`layouts/**`、`content/{about,privacy,guide,confusions,_index}.md`、`hugo.toml`、`build.sh`、`deploy/**` | 手写源 |
| `public/` | 不入库，不要 `git add` |

## 铁律

1. **不 push**。只 `git add` + `git commit`，用户自己在 GitHub Desktop 推。
2. **上线只走 `deploy/deploy.sh`**，不手 `scp`、不 `rsync` 到 `index/` 根。
3. 归类、改名、改简介 → 只改 `data/*.yaml`，永远不碰产物。
4. 主色 `#3C5DFF`（DeepSeek 鲸鱼蓝），别改回更早的紫色。
5. **来源信息已整体下线**（2026-11-18）：`derived.json`、`search.json`、任何页面都不许出现来源标题 / 链接 / 篇数。`refs` 只作内部去重台账。
6. 收录两条硬规则（见 README）：要能读到官方仓库 README、要能核实包名与安装命令。**找不到仓库就不建条目**，不留占位卡。**不要求本机实装**（2026-11-26 用户明确：这是插件图谱，不是实测站）。
7. **页头页脚归凌零集全站**（2026-12-03 起）：第一行是三个板块（AI 资源清单 / DSH 插件图谱 / 札记），品牌点回 `https://ai.limzero.com/`；第二行 `.subnav` 才是本板块页面（插件库 / 别装错 / 分类 / 怎么装 / 关于本站）。板块内新增页面加进 `.subnav`，别塞回第一行。面包屑第一级写「DSH 插件图谱」，不写「首页」。

## 已踩过的坑

| 症状 | 原因 |
| --- | --- |
| 只改了 `refs`，详情页「条目更新于」却跳到今天 | `entry_updated.py` 切出的块以 `- id:` 开头，`yaml.safe_load` 得到的是**只含一个 dict 的 list**，不解包 `data = data[0]` 则 `refs` 过滤静默失效 |
| 抓线上 `title="…"` 校验失败，但页面明明有 | `hugo --minify` 会把**不含空格的属性值去掉引号**（`title=本站这条…`），别拿带引号的字符串当判据 |
| 分类页 H1 显示成 `Tool` 而不是「工具」 | Hugo 把 taxonomy term 首字母大写了，查映射要用 `.Data.Term`（模板里）或 `Data.Terms` 原始键 |
| 部署 abort：产物里没有 `/dsh/` 前缀 | `baseURL` 漏了 `/dsh/`；`deploy.sh` 的守卫匹配的是指纹文件名 `css/main\.` |
| 主站部署时 `/dsh/` 整个消失 | 主站 `deploy.sh` 的 rsync 带 `--delete --delete-excluded`，必须给 `--filter='P dsh/'` |
| 薄标签页进 sitemap 拖累收录 | `layouts/sitemap.xml` 是自写的：`count<3` 的标签不建索引、页面 `noindex,follow`，别改回 Hugo 默认 |
| 390px 下整页右侧被裁掉、还滚不动 | `html,body{overflow-x:clip}` 只兜底不治病：卡片里 `flag` 之类长文案必须允许换行 |
| 嘴上「390px 通过」，一量发现 `innerWidth=500` | macOS 的 Chrome `--headless --window-size=390,844` 会被钳到 500；真 390 只能走 CDP `Emulation.setDeviceMetricsOverride(390×844, mobile)`，否则测的是 500 宽布局。**免装依赖的替代**：起本地服务后做一个 `probe.html`，里面放一个 `width:390px` 的同源 `<iframe>` 指目标页，截图那个 iframe 区域就是真 390 布局；同一份还在 `contentDocument` 里量 `scrollWidth`，能顺带报出所有 `right > innerWidth` 的元素 |
| 四列数据表在 390px 下变成一堆竖条碎片 | 表格 `table-layout:auto` + `overflow-wrap:anywhere` 会把代码列压到 40px 以内，`dsh-codex-ui` 被拆成三行。窄屏必须放弃表格：`/confusions/` 的做法是 `display:block` + `td::before{content:attr(data-label)}` 改成竖排小卡 |
| 改了 CSS 但测出来样式没变 | `ln -sfn 目标 已存在的目录` 会在这个目录里再建一层同名链接，预览服务指到旧 `public/`；换干净目录名再挂 |
| 每次构建 git 里都有几十个 md「改了」，其实一个字没动 | 产物里曾经写入「今天 / 2 天前有提交」这种**相对当前时钟**的文案，只要某个仓库的提交时刻一过，标签就翻页。2026-11-27 已改成：产物只存绝对 `pushed_date`，相对天数由 `assets/js/site.js` 按 `data-pushed` 现算。新加任何随「现在」变的字段前先想清楚这一点 |
| `write_if_changed()` 明明写了却不生效 | 上层先把产物 `unlink()` 再重建，`path.exists()` 恒为 False，比对形同虚设。`build_data.py` 现在只删「没有对应条目」的孤儿 md，其余交给比对；写这类「没变就不落盘」的函数，先看调用方有没有先删文件 |
| 每次部署把 7.5MB 全站重传一遍 | Hugo 每次都会重写全部 HTML，mtime 全变；rsync 默认按「大小 + mtime」判，于是内容没改也重传（实测 523/531）。`deploy.sh` 已加 `--checksum`，只传内容真变了的几页 |

## 收工前

```bash
./build.sh 2>&1 | grep -E "ERROR|校验通过|条目 "          # 构建无 Error、条目数对得上
grep -o "<loc>" public/sitemap.xml | wc -l               # 当前 203（151 plugins + 13 categories + 31 tags + 8 静态页）；暴涨=薄标签页又进索引
grep -o 'css/main\.min\.[a-f0-9]*\.css' public/index.html | head -1   # 指纹文件名（每次构建只变 hash 不变格式）
git status --short                                      # 未改数据时重复构建应当「零新增改动」，有漂移说明产物带了随「现在」变的东西
```

> `sitemap.xml` 与 HTML 都是压缩成单行的，`grep -c` 只会返回 1，必须用 `grep -o … | wc -l`。

再加两项手测（脚本没法替）：

- **390px 无横向溢出**：`document.documentElement.scrollWidth === innerWidth`（`overflow-x:clip` 会把溢出藏起来，肉眼看不出来，必须量）
- **全站内链 0 死链**：遍历 `public/**/*.html` 里的 `href`，去掉 `/dsh/` 前缀后逐个查文件是否存在（外链、`mailto:`、`#` 锚点跳过）
