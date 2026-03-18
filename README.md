# 四象限待办 PWA

手机端任务管理 + 每日日记，可添加到 iPhone 主屏幕当 App 使用。

## 部署到 GitHub Pages（一次性操作，约 5 分钟）

### 第一步：在 GitHub 创建仓库

1. 打开 [github.com](https://github.com) 登录账号
2. 点击右上角 **+** → **New repository**
3. Repository name 填：`todo-pwa`
4. 选 **Public**（必须，Pages 免费版需要公开）
5. 点击 **Create repository**

### 第二步：上传文件（在电脑上操作）

打开终端，执行以下命令：

```bash
cd ~/AI_Work/todo-pwa
git init
git add .
git commit -m "init todo pwa"
git branch -M main
git remote add origin https://github.com/你的用户名/todo-pwa.git
git push -u origin main
```

> 把 `你的用户名` 替换成你的 GitHub 用户名

### 第三步：开启 GitHub Pages

1. 打开仓库页面 → 点击 **Settings**
2. 左侧菜单找 **Pages**
3. Source 选择 **Deploy from a branch**
4. Branch 选 **main**，目录选 **/ (root)**
5. 点击 **Save**
6. 等待约 1-2 分钟，页面会显示你的网址：
   `https://你的用户名.github.io/todo-pwa/`

### 第四步：添加到 iPhone 主屏幕

1. 用 **Safari** 打开上面的网址
2. 点底部中间的 **分享** 按钮（方块+箭头图标）
3. 滚动找到 **添加到主屏幕**
4. 名称改为「四象限」，点 **添加**
5. 回到主屏幕，找到图标点开即可 🎉

---

## 功能说明

| 功能 | 说明 |
|------|------|
| 📋 清单 | 按 P1→P4 优先级排列所有任务 |
| ⊞ 矩阵 | 四象限视图，全局掌控任务分布 |
| 📓 日记 | 每日感恩日记 + 四格复盘模板 |
| 左滑任务 | 显示编辑/删除按钮 |
| 顶部筛选 | 按工作/成长/家庭/生活维度过滤 |
| 离线可用 | 关闭网络也能正常使用 |

## 更新应用

修改代码后，重新提交：

```bash
cd ~/AI_Work/todo-pwa
git add .
git commit -m "update"
git push
```

约 1 分钟后 GitHub Pages 自动更新，手机刷新即可。

## 数据说明

- 数据存储在手机浏览器本地（localStorage）
- 换设备或清除浏览器数据会丢失
- 建议定期截图或导出备份
