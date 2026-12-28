<!--
  首页排版说明（改之前先读）：

  1. 块级 HTML 内部不能留空行 —— markdown 解析器一遇到空行就认为 HTML 块结束，
     后面的内容会重新按 markdown 解析，结构会散掉。
  2. 站内链接有两种写法，规则正好相反，别混：
     · HTML 块里的原生 <a> 要写 `#/features` —— 浏览器自己处理 hash 跳转，docsify 路由响应；
     · markdown 语法的 [文字](/features) 要写 `/features` —— 由 docsify 编译，
       写成 `#/` 开头会被它当成「当前页锚点」，点了原地不动。
  3. 按钮行故意写成 markdown 段落（不是 HTML 块），样式靠 `.cm-hero + p`
     相邻选择器挂上去，省掉一个容易写错的链接前缀。
  4. 图片一律用 <img> 标签，不用 markdown 的 ![]() —— 后者会被 docsify 按当前页面
     目录重写路径，英文站会变成 /en/images/... 直接 404。
-->

<div class="cm-hero">
  <img class="cm-hero-icon" src="images/hero-icon.png" alt="">
  <div class="cm-hero-body">
    <!-- ⚠ 这个 tabindex="-1" 别删：docsify 的无障碍焦点逻辑（#focusContent）会找
         「#main 里第一个标题」，自己给它补上 tabindex 后**平滑滚过去**
         （scrollIntoView({behavior:'smooth'})）。首页这个标题在封面之后，
         于是「点首页」会变成先滚到 hero（跳过封面）、再被拉回顶部，看起来就是
         "上移过多再下移"。预先写死 tabindex，它就不会自己补标记、也就不会滚
         （它只在「自己加过 tabindex」时才滚）。 -->
    <h1 tabindex="-1">CobbleMarket</h1>
    <p class="cm-hero-sub">面向 Cobblemon 服务器的玩家交易市场模组 —— 但不止于此，它同时也是一套面向服主的服务器经济运营工具。</p>
    <div class="cm-badges">
      <span class="cm-badge">Minecraft 1.21.1</span>
      <span class="cm-badge">Fabric</span>
      <span class="cm-badge">NeoForge</span>
      <span class="cm-badge gold">免费开源 · GPL-3.0</span>
    </div>
  </div>
</div>

[下载模组](https://www.curseforge.com/minecraft/mc-mods/cobblemarket)
[功能特色](/features)
[☕ 支持开发](/support)

<div class="cm-stats">
  <div class="cm-stat"><span class="cm-stat-num">4</span><span class="cm-stat-label">大交易玩法</span></div>
  <div class="cm-stat"><span class="cm-stat-num">4</span><span class="cm-stat-label">种货币模式</span></div>
  <div class="cm-stat"><span class="cm-stat-num">2</span><span class="cm-stat-label">平台版本</span></div>
  <div class="cm-stat"><span class="cm-stat-num">0</span><span class="cm-stat-label">功能限制</span></div>
</div>

<img src="images/entry.jpg" class="shot" loading="lazy" alt="市场入口界面" onerror="this.onerror=null;this.src='images/placeholder.svg'">

## 四大交易玩法

<div class="cm-grid">
  <div class="cm-card">
    <span class="cm-card-icon cm-card-icon--sprite" aria-hidden="true"></span>
    <div class="cm-card-title">精灵市场</div>
    <p class="cm-card-desc">从队伍或 PC 上架精灵，浏览并购买全服挂单。可按属性、特性、性格、个体值、闪光、特训等条件筛选。</p>
  </div>
  <div class="cm-card">
    <img class="cm-card-icon" src="images/entry-item.png" alt="">
    <div class="cm-card-title">物品市场</div>
    <p class="cm-card-desc">背包物品上架，买家可购买任意数量。搜索支持按招式名与附魔名直达具体变体。</p>
  </div>
  <div class="cm-card">
    <img class="cm-card-icon" src="images/entry-auction.png" alt="">
    <div class="cm-card-title">拍卖场</div>
    <p class="cm-card-desc">限时拍卖，实时倒计时与竞价、反狙击自动延长、到期自动结算，上架与成交全服播报。</p>
  </div>
  <div class="cm-card">
    <img class="cm-card-icon" src="images/entry-buy-order.png" alt="">
    <div class="cm-card-title">求购单</div>
    <p class="cm-card-desc">挂出你想要的东西与价格，其他玩家交付、你确认后成交。支持精灵与物品，可附带附魔等组件要求。</p>
  </div>
</div>

所有交易由服务端校验、客户端仅负责显示，客户端作弊无法凭空获得货币或物品。

## 更多能力

- **喵喵银行**（可选，默认关闭）—— 信用借贷、3/6 / 12 期分期还款、活期存款、逾期三档制裁，以及额度凭证「喵·紫电卡/喵·金轮卡」；服主可在「金融管理」界面禁止借款、禁止申请卡片、调整玩家额度并查账；卡片持有者在官方商店购买商品享受折扣
- **RP 系统**（可选高级货币）—— 与主货币并行的第二货币：**不可兑换、不可转让、不参与金融**；支持 RP 商城（服主经营的精灵 / 物品商品区）、兑换码（本地 / 外部签名）、游戏内充值与数据包奖励规则；余额 HUD / ID 卡 / 玩家总览都能看，总览还可按 RP 余额排序。详见 [RP 系统](/points)
- **市场 ID 卡** —— 人人可看的卡片式个人主页（挂单 / 余额 / 额度 / 借款 / 存款 / 图鉴等），3D 形象带**装备栏与经验等级**、可切换原地旋转，服主可换背景图；管理面板另有「玩家总览」，可按任一字段排序全服玩家、悬停看完整信息卡，按名字排序时还能对在线玩家点「监视」进入旁观视角（目标切换维度自动跟随）
- **展示到聊天框** —— 把精灵 / 物品 / 自己的 ID 卡发到全服聊天，别人悬停就能看完整详情；**多功能按键**（默认 `X`）按住展示、按一下打开浮层，持「玩家总览」权限时浮层右侧还有「在线玩家」窗口可一键监视；冷却可配
- **位置传送** —— 快速功能界面左上角的传送面板：维度传送、自定义传送点（坐标或指令）、分类与维度限制、分类共用冷却 + 单点局部冷却、自定义图标；玩家可提交新传送点 / 修改申请，由有传送权限的管理者审核（页签红点 + 上线提醒 + 提交时即时提醒）
- **照片分享与相册** —— 相机按钮取景拍照（可编辑：画笔 / 贴图 / 调色盘等），照片可署名、发送到聊天（可打赏主货币或 RP），并自动存入本地相册；相册按账号分开存放、不限张数、纯客户端
- **抽奖店** —— 自定义 NPC 商店的第三种模式：档位奖池、单抽 / 十连、CSGO 式滚动动画与庆祝动画、闪光与档位播报，奖品在滚动播完后自动发放
- **在线时长** —— 在线玩家面板与玩家总览显示本服累计游戏时长（原版统计，历史数据都在，按小时 / 分钟显示），玩家总览可按时长排序
- **服务器列表** —— 装了本模组的服务器可提交到[官网服务器列表](/servers)，玩家能按平台 / 语言 / 玩法筛选
- **交易历史与账本** —— 游戏内历史界面，外加面向服主的 CSV 账本（交易账本回答「货去哪了」，信用账本回答「钱怎么走的」）
- **管理工具** —— 黑名单、价格限制、封禁、强制下架、市场总开关，**权限节点**（共十五个，含 RP 的四个；谁能管哪一块由服主分配，见[权限节点](/permission)），以及游戏内可视化服务器配置（服主专属）
- **个性化显示** —— 精灵 3D 图标与动画（会眨眼、做小动作，点击随机播放叫声 / 战吼 / 战斗入场）、证章与体型徽章、上架通知气泡、余额 HUD 位置自定义、**界面尺寸缩放**、庆祝动画、自定义鼠标光标等玩家侧开关（设置里按「精灵 / 物品」分组）；出价被超越、贷款划扣、逾期提醒、卖出到账等事件都有专属音效
- **精灵信息更全** —— 交易界面直接显示这只精灵的四个技能（按属性着色），以及**太晶属性、超极巨化、初始训练家和昵称**；列表行悬停可看完整信息，聊天播报悬停时**大图在屏幕正中**、右侧就是完整详情

完整功能清单见 [功能特色](/features)，历次改动见 [更新日志](/changelog)。

## 快速上手

1. 装好模组与依赖（见 [安装与快速上手](/install)），启动服务器或进入单人世界
2. 按 `K`、输入 `/market gui`，或从 Cobblemon Smartphone 应用进入市场
3. 在市场里上架你的精灵或物品，或直接购买别人的挂单

> 服主第一次使用建议先看 [配置参考](/config) 与 [货币系统](/currency)，确认货币模式后再开放给玩家。

## 安装要求

| 项目 | 要求 |
|---|---|
| Minecraft | 1.21.1 |
| Cobblemon | **1.8.0 及以上、1.9 以下** |
| Fabric | Fabric API + Fabric Language Kotlin |
| NeoForge | Kotlin for Forge + Cobblemon（NeoForge 版），**无需** Architectury API |

**同时提供 Fabric 与 NeoForge 两个版本**，功能一致、存档互通。

虚拟货币可选配 [Cobblemon Economy](https://modrinth.com/mod/cobblemon-economy)（仅 Fabric 平台）、[CobbleDollars](https://modrinth.com/mod/cobbledollars) 或 [Impactor](https://modrinth.com/mod/impactor)；不装则使用物品货币（默认钻石），详见 [货币系统](/currency)。

## 安全与下载

**请仅从 CurseForge 官方页面下载。** 来自其他渠道的 jar（QQ 群、他人转发、第三方下载站）无法保证安全。官方文件均可与 CurseForge 页面显示的 SHA-256 哈希核对。

本模组采用服务端权威架构，客户端作弊无法凭空获得货币或物品。完整防御设计见 [安全设计](/security)。

## 支持开发

CobbleMarket 完全免费、没有任何功能限制 —— 所有功能对所有人开放，赞助与否都一样用。

如果它帮到了你的服务器，可以请作者喝杯咖啡 ☕

[☕ 请我喝咖啡](/support)

## 支持与反馈

- 问题反馈与功能建议：[GitHub Issues](https://github.com/ShuShengA/cobblemarket/issues)
- 更新内容见 [更新日志](/changelog)

## 许可证

**GPL-3.0** —— 分发修改后的版本时必须以同样的许可证开源，并保留原版权声明。
Copyright (C) 2026 Shu_ShengA.

> 1.0.1 及更早版本以 MIT 许可证发布，1.1.0 起改用 GPL-3.0。
