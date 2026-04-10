# bt-edgeone-ssl-sync

宝塔续签 SSL 证书后，自动同步更新腾讯云 EdgeOne（国际站）HTTPS 配置的脚本。

> 作者：[漫蓝梦坤](https://blog.ieacg.com/archives/1686)  
> 博客教程：https://blog.ieacg.com/archives/1686

---

## 功能

- 检测宝塔证书目录下的证书是否已更新（SHA-256 哈希对比）
- 若有更新，自动上传新证书至腾讯云 SSL（国际站）
- 通知 EdgeOne 对指定加速域名切换至新证书
- 延迟 60 秒后，自动删除旧证书，避免 EdgeOne 切换未完成时删除失败
- 支持多个域名/站点同时配置，泛域名和单域名证书均可

## 工作流程

```
宝塔续签证书
     ↓
检测证书哈希是否变化
     ↓（有变化）
上传新证书 → 腾讯云 SSL（国际站）
     ↓
通知 EdgeOne 更新 HTTPS 配置
     ↓
等待 60 秒
     ↓
删除旧证书
```

## 环境要求

- Python 3.6+（宝塔自带 Python 环境即可）
- 无需第三方库，仅使用标准库

## 使用方法

### 1. 获取腾讯云 API 密钥

前往 [腾讯云 API 密钥管理](https://console.tencentcloud.com/cam/capi) 获取 `SecretId` 和 `SecretKey`。

> ⚠️ 主账号密钥拥有完全控制权，建议创建有限权限子账号。

### 2. 获取 EdgeOne 站点 ID

前往 [EdgeOne 控制台](https://edgeone.ai/) → 选择站点 → 记录 `zone-xxxxxx` 格式的站点 ID。

### 3. 配置脚本

编辑 `update_ssl.py`，填写配置区：

```python
SECRET_ID  = os.getenv("TENCENTCLOUD_SECRET_ID",  "你的SecretId")
SECRET_KEY = os.getenv("TENCENTCLOUD_SECRET_KEY", "你的SecretKey")

DOMAINS = [
    {
        "name":     "example.com",
        # 泛域名证书路径：/www/server/panel/vhost/ssl/<domain>
        # 单域名证书路径：/www/server/panel/vhost/cert/<domain>
        "cert_dir": "/www/server/panel/vhost/ssl/example.com",
        "zone_id":  "zone-xxxxxx",
        "subdomains": ["example.com", "www.example.com", "api.example.com"]
    },
]
```

**推荐**：通过环境变量传入密钥，避免明文写入脚本：

```bash
export TENCENTCLOUD_SECRET_ID="your_secret_id"
export TENCENTCLOUD_SECRET_KEY="your_secret_key"
```

### 4. 手动测试运行

```bash
python3 update_ssl.py
```

### 5. 配置宝塔计划任务

在宝塔面板 → 计划任务 → 找到已有的「续签 Let's Encrypt 证书」任务，在其命令末尾追加：

```bash
cd /www/update_ssl
/www/server/pyporject_evn/versions/3.13.7/bin/python3 update_ssl.py
```

> 根据你的 Python 路径调整，可通过 `which python3` 或宝塔环境管理查看。

## 证书目录说明

| 证书类型 | 宝塔默认路径 |
|---------|------------|
| 泛域名证书（`*.example.com`） | `/www/server/panel/vhost/ssl/example.com/` |
| 单域名证书（`www.example.com`） | `/www/server/panel/vhost/cert/www.example.com/` |

脚本读取目录下的以下两个文件：

- `fullchain.pem` — 公钥证书链
- `privkey.pem` — 私钥

## 多域名配置示例

```python
DOMAINS = [
    # 泛域名证书
    {
        "name":     "example.com",
        "cert_dir": "/www/server/panel/vhost/ssl/example.com",
        "zone_id":  "zone-aaaaaa",
        "subdomains": ["example.com", "www.example.com", "api.example.com"]
    },
    # 另一个站点
    {
        "name":     "mysite.com",
        "cert_dir": "/www/server/panel/vhost/ssl/mysite.com",
        "zone_id":  "zone-bbbbbb",
        "subdomains": ["mysite.com", "blog.mysite.com"]
    },
    # 单域名证书
    {
        "name":     "sub.example.com",
        "cert_dir": "/www/server/panel/vhost/cert/sub.example.com",
        "zone_id":  "zone-aaaaaa",
        "subdomains": ["sub.example.com"]
    },
]
```

## 状态文件

脚本运行后会在同目录生成 `.cert_sync_state.json`，用于记录每个域名的证书哈希和证书 ID，下次运行时对比哈希判断是否需要更新。

```json
{
  "example.com": {
    "hash": "abc123...",
    "cert_id": "7dxxxxxx"
  }
}
```

> 此文件已加入 `.gitignore`，不会被提交到版本库。

## 参考文档

- [Tencent EdgeOne API 文档](https://edgeone.ai/zh/document/50539?product=api)
- [Tencent Cloud SSL API 文档](https://www.tencentcloud.com/zh/document/product/1007/36571)

## License

MIT
