# 班级图书角借阅管理系统

《低代码开发实践》课程结项作品（项目5）。纯前端单页应用，只有一个 `index.html`，不依赖任何框架、不需要后端和数据库，双击就能打开，也可以直接部署到 GitHub Pages 或 Vercel。

## 功能

| 功能 | 说明 |
| --- | --- |
| 添加图书 | 填书名（必填）、作者、编号、分类，点“添加图书”后出现在列表最上面 |
| 借出 | 点行内“借出”，填借书人和借出日期，状态变为“借出（借书人，日期）” |
| 归还 | 点行内“归还”，状态回到“在馆”，并记录归还日期 |
| 查找筛选 | 按书名 / 作者 / 编号搜索；“全部 / 在馆 / 借出 / 超期”四个筛选按钮上带数量 |
| 超期提示 | 借出超过 30 天的整行标红，状态显示“超期 N 天” |
| 编辑删除 | 录错的书可以改，重复录入的可以删 |
| 数据保存 | 存在浏览器 localStorage，刷新、关掉浏览器再打开都不丢 |

## 目录结构

```
Djianan-123456/
├── index.html    # 全部页面、样式和脚本都在这一个文件里
└── README.md
```

仓库地址：<https://github.com/Xiaoxing-123456/Djianan-123456>

## 一、本地预览

直接双击 `index.html`，用 Chrome 或 Edge 打开即可。
如果想让手机也能访问，可以在本机起一个静态服务：

```bash
# 任意一种都行，需要本机装了 Python 或 Node
python -m http.server 8000
# 然后浏览器打开 http://localhost:8000
```

## 二、上传到 GitHub

### 方法 A：网页上传（不用装 Git）

1. 登录 GitHub，点右上角 **+** → **New repository**。
2. Repository name 填 `Djianan-123456`，选 **Public**，不要勾选任何初始化文件，点 **Create repository**。
3. 在新仓库页面点 **uploading an existing file**，把 `index.html` 和 `README.md` 拖进去。
4. 下方 Commit changes 里随便写一句（例如 `first commit`），点 **Commit changes**。

### 方法 B：命令行（已装 Git）

```bash
cd Djianan-123456
git init
git add .
git commit -m "图书借阅管理系统：首版"
git branch -M main
git remote add origin https://github.com/Xiaoxing-123456/Djianan-123456.git
git push -u origin main
```

## 三、部署到 Vercel

1. 打开 <https://vercel.com>，用 GitHub 账号登录。
2. 点 **Add New… → Project**，在列表里找到 `Djianan-123456`，点 **Import**。
3. Framework Preset 选 **Other**，Build Command、Output Directory 都留空（这是纯静态页面，不需要构建）。
4. 点 **Deploy**，等十几秒，页面会给出形如 `https://djianan-123456-xxxx.vercel.app` 的访问地址。
5. 把这个地址填到结课报告 4.3 的“访问地址”处；以后每次 push 到 GitHub，Vercel 会自动重新部署。

## 四、备选：GitHub Pages

不想用 Vercel 的话，用 GitHub 自带的 Pages 也可以：

仓库 **Settings → Pages → Source 选 Deploy from a branch → Branch 选 main、(root) → Save**，等一分钟，地址是
`https://xiaoxing-123456.github.io/Djianan-123456/`。

## 五、数据说明

- 数据只存在**当前这台电脑的这个浏览器**里（localStorage），换电脑、换浏览器、清理浏览器数据都会看不到，两个人不能共用一份数据。这一条和报告 5.2 里“还没做好的地方”一致。
- 想换一份干净数据：浏览器开发者工具 → Application → Local Storage，删掉 `lib_books_v1` 这一项。

## 六、已知限制（与报告 5.2 对应）

1. 数据不跨设备，没有登录和权限。
2. 删除直接生效，没有二次确认。
3. 列表按录入顺序倒序排列，没有排序和分页。
4. “编辑”保存后只刷新列表，底部统计数字要刷新页面才更新（`index.html` 里 `btn-edit-ok` 事件末尾有注释，把 `renderList()` 改成 `renderAll()` 即可修好）。

## 七、常见改动

- 超期天数：改 `index.html` 里的 `const OVERDUE_DAYS = 30;`。
- 页头标题：改 `<h1>班级<span>图书角</span>借阅管理</h1>`。
- 主题色：改 `:root` 里的 `--blue`、`--blue-dark`。
