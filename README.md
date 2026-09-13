# 用 VPS 自建统一身份认证与密码管理（SSO / OIDC / 2FA 实战）

> 把散落在十几个 SaaS、内网面板、NAS 里的账号，收敛成一套自己掌控的身份体系：单点登录（SSO）、多因素认证（2FA）、密码保险箱、细粒度权限。本文给出从选型到部署到运维的完整落地方案。

当你的自建服务越来越多（Nextcloud、Gitea、Jellyfin、路由器面板、各种后台……），每套都记一个密码不仅是负担，更是安全黑洞。**统一身份认证（IAM）的价值**在于：一次登录、处处通行、集中管控、随时吊销。跑这套体系不需要昂贵的云服务，一台 VPS + 几个容器即可。承载它的服务器建议选线路稳定、延迟低的服务商，例如 [VPSVIP](https://vpsvip.net) 的优化线路，认证服务一旦不可用会牵连所有下游应用，稳定性是第一位的。

---

## 目录

- [一、为什么要自建身份认证](#一为什么要自建身份认证)
- [二、核心概念：SSO / OAuth2 / OIDC / SAML / LDAP](#二核心概念)
- [三、选型横评：Keycloak / Authentik / Authelia / Zitadel](#三选型横评)
- [四、架构设计：认证中心 + 反向代理 + 应用](#四架构设计)
- [五、部署实战：Authentik + Docker Compose](#五部署实战)
- [六、接入第一个应用：OIDC 单点登录](#六接入应用)
- [七、强制 2FA 与 WebAuthn 无密码登录](#七强制2fa)
- [八、密码保险箱：Vaultwarden 自托管](#八密码保险箱)
- [九、反向代理集成：Authelia 保护无认证应用](#九反向代理集成)
- [十、权限、组与审计](#十权限组与审计)
- [十一、备份、高可用与安全加固](#十一备份高可用与安全加固)
- [十二、常见问题 FAQ](#十二常见问题-faq)
- [十三、相关资源](#十三相关资源)

---

## 一、为什么要自建身份认证

| 痛点 | 自建 IAM 的解法 |
|------|-----------------|
| 每个服务一套密码，弱密码复用 | 一个主账号 + SSO，密码只存一处 |
| 员工/家人离职后忘了删账号 | 中心化吊销，一键禁用全部权限 |
| 账号被盗无感知 | 集中日志 + 异地登录告警 |
| 第三方 SSO（Google/微信）依赖外部 | 数据完全自主，无供应商锁定 |
| 无 2FA，撞库即失守 | 强制 TOTP / WebAuthn |

**一句话**：自建 IAM 是把「安全性」从一个分散的、靠自觉的状态，变成集中、可审计、可强制的体系。

---

## 二、核心概念：SSO / OAuth2 / OIDC / SAML / LDAP

先厘清这几个天天被混用的词：

| 概念 | 是什么 | 一句话记忆 |
|------|--------|-----------|
| **SSO** | 单点登录，一种**效果** | 登录一次，全站通行 |
| **OAuth2** | 授权框架，解决「授权第三方访问」 | 我用微信登录某 App 的「授权」 |
| **OIDC** | 构建在 OAuth2 上的**身份层** | 在授权之上，多了「你是谁」（ID Token） |
| **SAML** | 企业级 SSO 协议（XML） | 老牌大企业常用，配置较重 |
| **LDAP** | 目录服务协议 | 存储用户/组的「数据库协议」 |
| **CAS** | 老牌 SSO 协议 | 高校常用 |

**实践结论**：
- 新应用优先接 **OIDC**（现代、JSON、SDK 多）。
- 传统企业系统（如某些 ERP/老 NAS）只支持 **SAML**，需要认证中心同时提供 SAML。
- 需要给 Linux/SSH 做统一账号时用 **LDAP**。

---

## 三、选型横评：Keycloak / Authentik / Authelia / Zitadel

| 产品 | 语言 | OIDC | SAML | LDAP | 反向代理鉴权 | 资源占用 | 适合 |
|------|------|------|------|------|--------------|----------|------|
| **Keycloak** | Java | ✅ | ✅ | ✅ | ❌(需搭配) | 高(1–2GB) | 企业级、功能最全 |
| **Authentik** | Python/Go | ✅ | ✅ | ✅ | ✅(Proxy/Forward) | 中(500MB+) | **自建首选**，界面现代 |
| **Authelia** | Go | ✅ | ✅ | ✅ | ✅(Forward Auth) | 低(<100MB) | 轻量、专注保护反向代理 |
| **Zitadel** | Go | ✅ | ✅ | ✅ | 部分 | 中 | 云原生、多租户 |
| **Dex** | Go | ✅ | ✅ | ✅ | ❌ | 低 | 轻量 OIDC 连接器 |

**结论**：
- 想要「一个平台搞定 SSO + 代理保护 + 用户管理」→ **Authentik**。
- 只想要一个轻量网关保护 Nginx/Traefik 后面的服务 → **Authelia**。
- 大型组织、需要复杂策略/多租户 → **Keycloak**。

下面以 **Authentik** 为主线（综合最优），Authelia 作为互补方案。

---

## 四、架构设计：认证中心 + 反向代理 + 应用

```
                    ┌──────────────────────┐
   浏览器 ──HTTPS──▶│  反向代理 (Traefik)   │
                    │  TLS 终止 + 路由      │
                    └───────┬──────────────┘
                            │ forward-auth / OIDC
                    ┌───────▼──────────────┐
                    │   Authentik 认证中心  │◀── 2FA / WebAuthn
                    │  (server+worker+DB)   │◀── Vaultwarden(可选)
                    └───────┬──────────────┘
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   ┌─────────┐        ┌─────────┐        ┌─────────┐
   │Nextcloud│        │ Gitea   │        │ Jellyfin│
   │ (OIDC)  │        │ (OIDC)  │        │ (proxy) │
   └─────────┘        └─────────┘        └─────────┘
```

### 4.1 两条集成路线

1. **OIDC 集成**：应用原生支持 OIDC → 直接配 Client ID/Secret，体验最顺。
2. **反向代理鉴权（Forward Auth）**：应用不支持 OIDC → 由代理在入口拦截，未登录跳转到认证中心。适合老服务、无认证的仪表盘。

### 4.2 组件清单

| 组件 | 作用 |
|------|------|
| Authentik server | 处理登录、OIDC/SAML 端点 |
| Authentik worker | 后台任务、目录同步 |
| PostgreSQL | 存储配置与用户 |
| Redis | 缓存与队列 |
| Traefik/Nginx | TLS + 路由 + forward-auth |
| Vaultwarden | 可选，密码库 |

---

## 五、部署实战：Authentik + Docker Compose

### 5.1 环境准备

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# 生成随机密钥（务必保存）
openssl rand -base64 60 | tr -d '\n' > ./ak_secret.txt
openssl rand -base64 40 | tr -d '\n' > ./pg_pass.txt
```

### 5.2 docker-compose.yml

```yaml
version: "3.8"
services:
  postgresql:
    image: docker.io/library/postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: authentik
      POSTGRES_USER: authentik
      POSTGRES_PASSWORD: ${PG_PASS}
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d authentik -U authentik"]
      interval: 10s

  redis:
    image: docker.io/library/redis:alpine
    restart: unless-stopped
    command: --save 60 1 --loglevel warning
    volumes:
      - ./data/redis:/data
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep PONG"]

  server:
    image: ghcr.io/goauthentik/server:2024.10
    restart: unless-stopped
    command: server
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
      AUTHENTIK_SECRET_KEY: ${AK_SECRET}
      AUTHENTIK_ERROR_REPORTING__ENABLED: "true"
    volumes:
      - ./data/media:/media
      - ./data/certs:/certs
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "9000:9000"
      - "9443:9443"
    depends_on:
      postgresql: { condition: service_healthy }
      redis: { condition: service_healthy }

  worker:
    image: ghcr.io/goauthentik/server:2024.10
    restart: unless-stopped
    command: worker
    environment:
      AUTHENTIK_REDIS__HOST: redis
      AUTHENTIK_POSTGRESQL__HOST: postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: ${PG_PASS}
      AUTHENTIK_SECRET_KEY: ${AK_SECRET}
    user: root
    volumes:
      - ./data/media:/media
      - ./data/certs:/certs
      - /var/run/docker.sock:/var/run/docker.sock
    depends_on:
      postgresql: { condition: service_healthy }
      redis: { condition: service_healthy }
```

配套 `.env`：

```
PG_PASS=把pg_pass.txt内容粘这里
AK_SECRET=把ak_secret.txt内容粘这里
```

### 5.3 初始化

```bash
docker compose up -d
docker compose logs -f server   # 等待 migrations 完成
# 首次访问 https://你的域名:9443/if/flow/initial-setup/
# 设置 akadmin 超级管理员密码
```

> 生产环境务必在 Authentik 前面挂 Traefik/Nginx 做 TLS 与域名，不要直接暴露 9443。

---

## 六、接入第一个应用：OIDC 单点登录

以 Gitea 为例：

### 6.1 在 Authentik 中创建 Provider

1. 后台 → **Applications → Providers → Create**
2. 类型选 **OAuth2/OpenID Provider**
3. 记录：
   - Client ID：`gitea`
   - Client Secret：`自动生成`
   - Redirect URI：`https://git.你的域名/user/oauth2/authentik/callback`
   - Scopes：`openid`、`email`、`profile`
4. 创建 **Application** 并关联该 Provider，slug 设为 `gitea`。

### 6.2 在 Gitea 中配置

```ini
# app.ini
[oauth2_client]
ENABLE_AUTO_REGISTER = true
REGISTER_EMAIL_CONFIRM = false
OPENID_CONNECT_SCOPES = openid email profile
```

后台 → 认证源 → 添加 OAuth2：
- 认证名称：`authentik`
- OAuth2 提供程序：`OpenID Connect`
- 客户端 ID：`gitea`
- 客户端密钥：`<上一步的 secret>`
- OpenID Connect 自动发现 URL：`https://auth.你的域名/application/o/gitea/.well-known/openid-configuration`

保存后即可用 Authentik 账号登录 Gitea。

### 6.3 其他常见应用的回调地址

| 应用 | Redirect URI 形态 |
|------|-------------------|
| Nextcloud | `https://cloud.域名/apps/user_oidc/code` |
| Grafana | `https://grafana.域名/login/generic_oauth` |
| Portainer | `https://portainer.域名/` |
| Proxmox | `https://pve.域名/` |

---

## 七、强制 2FA 与 WebAuthn 无密码登录

### 7.1 TOTP（动态口令）

Authentik 内置 OTP Stage，可创建 Flow「登录含 2FA」，或对用户组强制绑定。用户用 Google Authenticator / Aegis / 1Password 扫码即可。

### 7.2 WebAuthn / Passkey（更安全，防钓鱼）

WebAuthn 用硬件密钥（YubiKey）或设备生物识别，**天然防钓鱼**，因为它绑定域名。配置要点：

1. 创建 **WebAuthn Authenticator Stage**；
2. 绑定到登录 Flow；
3. 用户注册 Passkey（指纹 / 人脸 / 安全密钥）；
4. 建议对 `admin` 组**强制要求 WebAuthn**。

### 7.3 恢复码

无论用哪种 2FA，都要生成并离线保存**恢复码**，否则手机丢失会把自己锁在门外。

---

## 八、密码保险箱：Vaultwarden 自托管

Bitwarden 客户端 + Vaultwarden 服务端 = 自托管密码库，全平台同步。

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: unless-stopped
    environment:
      SIGNUPS_ALLOWED: "false"          # 建好账号后关闭注册
      ADMIN_TOKEN: "换成强随机串"        # 管理面板令牌
      WEBSOCKET_ENABLED: "true"
      DOMAIN: "https://vault.你的域名"
    volumes:
      - ./vw-data:/data
    ports:
      - "8081:80"
```

要点：
1. 用 Nginx/Traefik 加 TLS（客户端强制 HTTPS）。
2. 建好自己账号后把 `SIGNUPS_ALLOWED=false`，防陌生人注册。
3. **定期备份 `vw-data`**（含加密数据库）。
4. 可开启 SMTP 支持邮箱验证与密码提示。

---

## 九、反向代理集成：Authelia 保护无认证应用

对于没有 OIDC 的老服务，用 **Authelia** 做 Forward Auth 最轻量。Traefik 中间件示例：

```yaml
http:
  middlewares:
    authelia:
      forwardAuth:
        address: "http://authelia:9091/api/verify?rd=https://auth.你的域名"
        trustForwardHeader: true
        authResponseHeaders:
          - "Remote-User"
          - "Remote-Groups"
          - "Remote-Email"

  routers:
    dashboard:
      rule: "Host(`dash.你的域名`)"
      middlewares: ["authelia"]
      service: dashboard
```

Authelia 的 `configuration.yml` 核心片段：

```yaml
access_control:
  default_policy: deny
  rules:
    - domain: "dash.你的域名"
      policy: one_factor
    - domain: "admin.你的域名"
      policy: two_factor
      subject: "group:admins"
```

> 这样未登录用户访问 `dash.域名` 会被拦到认证中心，登录后自动跳回；管理员域强制两步验证。

---

## 十、权限、组与审计

### 10.1 用「组」而不是「单用户」授权

- 建组：`admins`、`family`、`dev`、`guest`。
- 应用授权绑定到组，人员变动只改组，不动应用。
- 优先**最小权限**：默认无权限，按需加入。

### 10.2 审计与告警

| 关注点 | 做法 |
|--------|------|
| 登录事件 | Authentik 事件日志 + 失败告警 |
| 异地登录 | 导出日志到 Loki/ELK，GeoIP 标记 |
| 权限变更 | 所有 IAM 变更走 Git 记录（如配置即代码） |
| 会话吊销 | 管理后台一键登出指定用户全部会话 |

一条简易告警（登录失败 > 5 次触发）：

```bash
# 伪代码：轮询 Authentik 事件 API，超阈值时发通知
curl -s -H "Authorization: Bearer $AK_TOKEN" \
  "https://auth.域名/api/v3/events/events/?action=login_failed&ordering=-created" \
  | jq '.results | length'
```

---

## 十一、备份、高可用与安全加固

### 11.1 备份清单

| 数据 | 位置 | 频率 |
|------|------|------|
| PostgreSQL | `./data/postgres` | 每日 |
| media/certs | `./data/media` | 每日 |
| .env（含密钥） | 离线加密保存 | 变更时 |
| Vaultwarden | `./vw-data` | 每日 |

```bash
# 逻辑备份示例
docker compose exec -T postgresql pg_dump -U authentik authentik \
  | gzip > /backup/authentik_$(date +%F).sql.gz
```

### 11.2 高可用要点

1. Authentik server 可多副本（无状态），DB 与 Redis 为单点，需重点保护。
2. 把数据库放到独立机器或用云数据库，避免与应用抢资源。
3. 反向代理层多副本 + Keepalived/VIP。

### 11.3 安全加固清单

- [ ] 全站 HTTPS，启用 HSTS。
- [ ] 关闭注册，用户由管理员创建。
- [ ] 管理员账号强制 WebAuthn。
- [ ] 限制 `/if/admin/` 只对内网/白名单 IP 开放。
- [ ] 定期轮换 `AK_SECRET`（注意会影响已签发会话）。
- [ ] 数据库不对公网暴露端口。
- [ ] 开启失败登录锁定与速率限制。

---

## 十二、常见问题 FAQ

**Q1：认证中心挂了，是不是所有服务都登录不了？**
A：已登录的会话通常还能维持一段时间，但新登录会失败。所以认证服务要选稳定线路（如 [VPSVIP](https://vpsvip.net) 优化线路），并做好备份与快速恢复。

**Q2：一台 1 核 1G 的 VPS 能跑吗？**
A：Authelia 可以，但 Keycloak/Authentik 建议至少 2 核 2G，生产 2 核 4G 更稳。数据库单独放更好。

**Q3：OIDC 和反向代理鉴权该选哪个？**
A：应用支持 OIDC 就用 OIDC（体验最好）；不支持的老服务用反向代理 Forward Auth 兜底。两者可共存。

**Q4：2FA 会不会太麻烦？**
A：可以用 WebAuthn/Passkey，指纹一按即过，比输密码还快，且更安全。只在敏感操作（改密、提权）时再叠加确认。

**Q5：如何平滑迁移既有账号？**
A：Authentik 支持从 LDAP 同步用户，也可批量导入 CSV；先「影子运行」，验证无误再切换应用登录方式。

**Q6：会不会被供应商锁定？**
A：不会。OIDC/SAML/LDAP 都是开放标准，数据在你自己的 Postgres 里，随时可导出。

**Q7：家人/团队怎么用？**
A：给每人独立账号（不要共用），按组授权。家人用 `family` 组，成员用 `dev` 组，权限清晰。

**Q8：SSH 登录也能统一吗？**
A：可以。Authentik 提供 LDAP Provider，配合 `sssd` 或 `pam_ldap`，让 Linux 账号走统一目录，支持集中禁用。

---

## 十三、相关资源

- [VPSVIP 官网](https://vpsvip.net) —— 稳定优化线路 VPS，适合承载认证中心
- [ClashVIP](https://clashvip.net) —— 网络与节点资源
- [nav.clashvip.net](https://nav.clashvip.net) —— 导航与工具集合
- [clashhub.net](https://clashhub.net) —— 教程与文档
- [bbs.clashhub.net](https://bbs.clashhub.net) —— 社区讨论
- [clash-for-windows.net](https://clash-for-windows.net) —— 客户端下载
- [Authentik 官方文档](https://docs.goauthentik.io)
- [Authelia 官方文档](https://www.authelia.com)
- [Keycloak 官网](https://www.keycloak.org)
- [Vaultwarden 项目](https://github.com/dani-garcia/vaultwarden)
- [WebAuthn 指南](https://webauthn.guide)

---

## 免责声明

1. 本仓库内容仅供技术学习与参考；
2. 请遵守所在国家/地区法律法规，合法合规地部署与使用；
3. 请妥善保管密钥、证书与备份，防止数据泄露；
4. 生产环境请做好安全审计与访问控制。

## 许可证

MIT License

---
更新时间：2026-09-13
