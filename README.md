# 智客电子官网

官网域名：**http://zkelectron.com**

智客电子公司官方网站，用于展示产品、使用说明，并引导用户关注 B站、抖音、微信客服与 QQ 交流群。

> 完整需求与维护指南见 **[docs/需求与维护说明.md](docs/需求与维护说明.md)**

## 项目结构

```
zk/
├── website/              # 网站静态文件（部署此目录）
│   ├── index.html        # 首页
│   ├── products.html     # 产品中心
│   ├── docs.html         # 使用说明
│   ├── contact.html      # 联系我们
│   ├── assets/           # 图片等资源
│   ├── css/style.css     # 样式
│   └── js/
│       ├── site-config.js  # 站点配置（社交链接、产品、文档）
│       └── main.js         # 交互逻辑
└── nginx/zhike.conf      # Nginx 配置模板
```

## 本地预览

直接用浏览器打开 `website/index.html`，或使用本地服务器：

```bash
# Python
cd website
python -m http.server 8080

# 或使用 npx
npx serve website -p 8080
```

访问 http://localhost:8080

## Nginx 部署

### 1. 上传网站文件

将 `website/` 目录上传到服务器，例如 `/var/www/zhike/`。

### 2. 配置 Nginx

```bash
# 复制配置文件
sudo cp nginx/zhike.conf /etc/nginx/sites-available/zhike.conf

# 编辑配置（域名已设为 zkelectron.com，确认 root 路径正确）
sudo nano /etc/nginx/sites-available/zhike.conf

# 启用站点
sudo ln -s /etc/nginx/sites-available/zhike.conf /etc/nginx/sites-enabled/

# 测试并重载
sudo nginx -t
sudo systemctl reload nginx
```

### Windows Nginx 部署

1. 将 `website` 目录放到固定路径，如 `C:\nginx\html\zhike\`
2. 在 `nginx.conf` 的 `http` 块中添加：

```nginx
include C:/Users/mengqh/Desktop/hqt/code/zk/nginx/zhike.conf;
```

3. 修改 `zhike.conf` 中的 `root` 为实际路径
4. 运行 `nginx -s reload`

## 配置社交链接

编辑 `website/js/site-config.js`：

```javascript
social: {
  bilibili: {
    url: "https://space.bilibili.com/你的UID",
    // ...
  },
  douyin: {
    url: "https://www.douyin.com/user/你的ID",
  },
  wechat: {
    wechatId: "你的微信号",
    qrcode: "assets/wechat-qrcode.png",  // 上传二维码图片
  },
  qq: {
    url: "https://qm.qq.com/q/群邀请链接",
    groupNumber: "123456789",
  },
}
```

## 添加产品与文档

在 `site-config.js` 中添加：

```javascript
products: [
  {
    title: "产品名称",
    description: "产品简介",
    link: "products/product-a.html",  // 可选，详情页链接
  },
],

docs: [
  {
    title: "快速入门",
    description: "产品安装与基本使用",
    link: "docs/getting-started.html",
  },
],
```

## 品牌色

- 主色紫：`#7B42BC`
- 强调橙：`#FF7E47`

与 Logo 配色一致，已在 CSS 变量中定义。
