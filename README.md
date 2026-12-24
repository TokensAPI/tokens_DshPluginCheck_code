# dsh-plugin-check

TokensCowork / DSH 插件合格性体检。给所有插件开发者的统一标准:一条命令,当场知道你的插件**能否安全装入宿主、会不会把用户的 Cowork 搞崩**。同一套规则同时用于:开发者本地自查、插件仓库 CI、插件市场上架门禁。

## 用法

```bash
# 在插件目录里
npx @tokensapi/dsh-plugin-check

# 指定目标运行时(启用兼容范围判定;当前产品运行时版本见市场公告)
npx @tokensapi/dsh-plugin-check --runtime 0.2.0-rc.2

# 只跑离线清单体检(秒级,无网络)
npx @tokensapi/dsh-plugin-check --skip-smoke

# 机器可读输出(CI / 市场门禁)
npx @tokensapi/dsh-plugin-check --json

# 体检一个已发布的 npm 包(市场上架审核用)
npx @tokensapi/dsh-plugin-check --package @scope/name@1.2.3 --runtime 0.2.0-rc.2
```

退出码:`0` 合格,`1` 存在 error(`--strict` 时 warning 也计入)。冒烟失败时加 `--keep-workspace` 保留临时工作区排查。

## 体检分两个阶段

**阶段① 清单体检**(纯静态、离线、秒级):检查 package.json 与 cordis 补丁的声明是否合规。
**阶段② 隔离启动冒烟**(联网、约 1–3 分钟):在临时工作区按你声明的 peer 范围装出真实运行时,然后逐补丁行做真实网关启动时做的事——解析入口 → `import` → `new Context()` + `ctx.plugin()` 应用。三段都过,你的插件就不会以"装上即崩"的方式杀死用户的 Cowork。全程 `--ignore-scripts`,你的代码只在一次性子进程里运行,超时即杀。

清单存在 error 时冒烟不执行——先修再跑。跳过冒烟时输出会说明**真实原因**(清单有 error / 补丁没有可用行 / 读不到 package.json / `--skip-smoke`),不会拿一个笼统的理由搪塞。

## 规则清单

每条规则都对应一种真实发生过的宿主故障。**每条规则在判什么、为什么是这个级别、锚在上游哪一段代码,完整写在 [`docs/CHECKS.md`](docs/CHECKS.md)。**

| 规则 | 级别 | 内容 | 拦的是什么事故 |
|---|---|---|---|
| C0-contract | warning | `--runtime` 不在本工具核对过的版本里时提示 | 拿过时的上游口径当结论 |
| M1-manifest | error/warning | package.json 合法,name/version 齐全且包名满足市场约束(不在上游黑名单里);预发布版本给出上架提示 | 无法入库 |
| M2-lifecycle | warning | 不要声明 `preinstall/install/postinstall/prepare`(构建用 `prepack`) | 受控安装未加 `--ignore-scripts`:脚本要么在用户机器上执行任意代码,要么被包管理器默认策略拦下、脚本产物缺失导致装完即坏 |
| M3-core-peer | error | `@deepseek-ai/cordis*`、`@deepseek-ai/dsh*` 只能是 peerDependencies | 双内核实例 → Symbol 不等 → 服务注册对不上 → **Cowork 启动失败** |
| M4-bundle | error | `dsh.bundle.patch` 必填、文件存在、能解析出插件行,且路径形状满足上游 `safeBundlePatch`(相对路径、无反斜杠、无 `..`、段内无冒号、≤512 字节) | 宿主无法把插件挂进加载树;形状不合规则受控安装验证器直接拒绝,用户端只剩手动命令 |
| M5-row-scope | error | 补丁行只能指向本包(或其子路径) | 插件行劫持挂载其他包 |
| M6-engine | error/warning | `dsh.engine` 声明目标运行时 SemVer 范围;与 `--runtime` 不相交为 error(未声明为 warning——这是插件自己的约定字段,上游任何版本都不读它) | 声明与目标运行时自相矛盾 |
| M7-peer-range | error/warning | 核心 peer(`@deepseek-ai/cordis*`、`@deepseek-ai/dsh*`)的范围必须合法;`dsh-*` 的范围应包含目标运行时;上界卡在 0.x 小版本上(如 `<0.3.0-0`)给 warning 提示放宽到 `<1.0.0-0` | 范围写坏则受控安装装不出来;不含目标运行时则宿主升级后接口错配;窄上界会在内核升小版本时把契约全绿的插件挡在加载前,只能为改一行声明重发一版 |
| M8-node-engines | warning | 建议声明 `engines.node`,且要与宿主的 `^24.22.3 \|\| >=26.13.1` 有交集 | 语法/API 不可用;无交集则安装阶段报 unsupported engine |
| M9-license | warning | 建议声明 license | 分发合规 |
| M10-secrets | error/warning | 发布内容不得包含 `.env`、私钥等凭据样式文件 | 凭据泄露 |
| M11-row-identity | error | 补丁行 `id` 同层不得重复、不得含 `:`、不得占用宿主保留 id(`settings`、`web-runtime` 等) | **重复 id 会让用户整个 Desktop 起不来**;而市场安装装完从不重新解析补丁、也没有回滚,一路绿灯装上、下次开机才炸 |
| M12-client | error/warning | 声明 `dsh.client` 时,字段形状与 `exports["./client"]` 必须成立 | 宿主构造期同步解析,一份写坏会让整个 client-modules 失败——**同宿主其他插件的前端模块一起挂** |
| M13-tests | warning | 仓库要有可跑的测试:`scripts.test` 非占位,且目录里确有测试文件 | 没有测试的仓库,改动是否弄坏了加载或清单只能靠断言;插件的失败面在宿主进程里,用户先于你发现 |
| M14-publish-target | warning | 声明了 `publishConfig.registry`,且是 https URL | 不声明时发布目标取决于执行机器的 npm 配置,私有插件会就这么发到公共源,而版本一旦发出不可撤回。**不断言**具体源:发到公共 npm 是合法选择 |
| M15-market-i18n | warning | `tokenscowork.displayName` / `summary` 两个 locale 都非空,且英文≠中文 | 市场从**已发布的包**里读这段,读不到才回退后台存的中文;把中文复制进 `en-US` 能骗过非空检查,英文 locale 下等于没填 |
| M16-license-file | warning | 声明了 `license` 就要有许可证正文文件 | 下游拿到包只看到一个 SPDX 标识,无法确认授权条款 |
| M17-engines-dsh | error/warning | `engines.dsh` 的形状与范围:**DSH 0.2.1 起它是宿主唯一看的兼容声明,dsh peer 完全不看**;不覆盖目标运行时、空范围、`workspace:*`、形状不对都判 error(目标运行时 < 0.2.1 时降为 warning,那些宿主不读这个字段) | 宿主启动时整行停用,用户装了也打不开;声明了它还会让同一个包在 0.6 与 0.7 上走两条判定 |
| S1-pack | error | `npm pack --ignore-scripts` 必须成功 | 包本身发布不出来 |
| S2-install | error/warning | 按你声明的依赖必须装得出来;宿主内核包(`@deepseek-ai/*`)的内部版本在公开源取不到时降级为 warning 并跳过冒烟 | 用户受控安装会同样失败 |
| S3/S4-apply | error | 每个补丁行:入口可解析、`import` 不抛、`ctx.plugin()` 应用不抛(声明 `inject` 等待服务注入属正常,不算失败) | **启动链击穿**——一行 import 失败会拖死整棵插件树 |

## 适配的上游版本(契约基线)

规则不是写法偏好,是照着**某个上游版本的真实行为**写下的判定。上游一变,这个检查器
可能要改,也可能完全不用改 —— 所以基线是机器可读的,写在 `lib/contract.mjs`,并跟着
每次体检结果一起输出:CLI 抬头一行、`--json` 的 `contract` 字段、会话内工具结果的
`contract` 字段。

```
契约基线 2026-10-20 · desktop 2.0.18 / market 0.1.0-dev.0 · 已核对运行时 0.1.0-rc.8、0.1.3-alpha.1、0.1.5-rc.2、0.2.0-rc.2、0.2.1-rc.2
```

`--runtime` 传了核对范围之外的版本,会多一条 **C0-contract** warning,明说"这个版本
没核对过,结论可能过时或过严",不假装照样有效。

每条规则锚在上游哪个文件/符号、上游升级后逐条怎么复核,见
[`docs/CHECKS.md` §6](docs/CHECKS.md)。

## 会话内体检(装进 Cowork)

本包同时是一个 Cowork 插件。装进宿主后会注册 `plugin_check` 工具,在会话里直接问"这个插件能装吗",不必记命令行:

```
# 正在开发、还没发布的插件 —— 直接读工作区
plugin_check(path="D:/code/my-plugin")

# 已经发布到 npm 的包
plugin_check(package="@scope/name", version="1.2.3")
```

**发版前用 `path`**:读的是你本地的 `package.json` 与 `cordis.patch.yml`,不需要先 `npm publish`,改一行问一次都行。已发布的包用 `package`,跑的是**清单规则 + 包内补丁行检查**:工具会把已发布的 tarball 取下来,解出 `cordis.patch.yml` 真读补丁行——只看 registry 清单会漏掉"补丁行 `name` 写成 cordis 插件名而不是 npm 包名"这类装上即让整棵插件树崩溃的缺陷。取不到包时如实标注补丁未检查(warning),不会因网络问题把插件判成不合格。

隔离启动冒烟要装依赖、起子进程,不在宿主进程里执行;完整体检仍走 CLI 或 Plugin Check workflow。

## `dsh.engine` 字段

在 package.json 声明你适配的 DSH 运行时范围:

```json
{
  "dsh": {
    "engine": ">=0.1.0-rc.8 <1.0.0-0",
    "bundle": { "patch": "./cordis.patch.yml" }
  }
}
```

这个字段**上游任何版本都不读**(2026-10-20 核对,DSH 0.2.1 仍然如此),它是插件圈自己的
约定,作用是让体检能判断你与目标运行时是否相容:声明了,`--runtime` 越出范围时会直接报
error;不声明,这一层就判不了。

> **注意别写混**:宿主 DSH 0.2.1 起真正会读的字段是 **`engines.dsh`**,跟这里的
> `dsh.engine` 是两个字段。写对 `dsh.engine` 不会让宿主放行;写坏 `engines.dsh` 才会让
> 插件装了打不开。

**真正决定插件能不能加载的是 `peerDependencies`** —— 除非你声明了 `engines.dsh`:

- **DSH 0.2.0 及以下**:宿主启动时只按 `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 的 peer
  范围判兼容,`engines.dsh` 完全不读。不满足就把插件停用,而且原因只打在 Desktop 的标准
  错误输出里。
- **DSH 0.2.1 起**:清单里只要有 `engines.dsh`,宿主**只按它判、dsh peer 一个都不看**;
  没有这个字段才退回比对 peer。所以声明它意味着同一个包在 0.6 和 0.7 上走两条不同的判定,
  两处都得写对(M17 会提示这件事)。**不想处理这个分叉,就别声明 `engines.dsh`**,让 peer
  做唯一裁判 —— 本工具自己的清单就是这么写的。

怎么写这个范围(2026-10-22 起的口径):

- **下界取你真实验证过的那个内核**,别替没验证过的更老运行时背书。
- **上界只挡大版本**,写 `<1.0.0-0`。例:`">=0.1.0-rc.8 <1.0.0-0"`。
- 写死几个精确版本,宿主升一个补丁版就会把插件挡在外面(M7 会在目标运行时 ≥ 0.2 时
  直接报 error);上界卡在 `<0.3.0-0` 这类 0.x 小版本上,M7 会给一条 warning 提示放宽。

为什么上界只挡大版本:版本号预测不了兼容性。DSH 0.2.0 → 0.2.1 这个 rc 小版本就把一个
插件的网关调用全打坏了,而 0.2.1 → 0.2.2 完全可能什么都不影响。窄上界的实际效果是
「内核每升一个小版本,所有契约全绿的插件都得为改一行声明重发一版」。真正的守门人是
**对真实宿主跑一遍契约用例**(见下一节),不是声明里的上界;「这个运行时没核对过」
由 C0-contract 的 warning 负责说,不靠 peer 上界堵。

## 真实宿主契约:`npm run check:host`

本包自己也有一套「装进真实宿主再调一遍」的常驻用例 —— 插件自己的用例把宿主打桩时,
宿主换了形状是测不出来的(DSH 0.2.1 把网关 `peer` 改必填,一个插件因此在四个产品版本上
全坏,而它三千多条打桩用例一路全绿)。

```bash
# 单个宿主:DSH_HOST_ROOT 指向 staged 宿主的 dsh-plugin-desktop 目录
DSH_HOST_ROOT=<...>/.build/desktop/dsh-plugin-desktop npm run check:host

# 一次跑完三条产品线
DSH_HOST_ROOTS="<0.7 的>;<0.6 的>;<0.5 的>" npm run check:host

# 有效性复核:把被测路径按名字弄坏,要求指定的用例必须红
npm run check:host -- --list-mutations
npm run check:host -- --mutate peer-0.1-only
```

**没有宿主时它逐条打印 NOT EXECUTED 并以非 0 退出**,不伪造通过。`npm test` 里这些用例
照样在,只是记为未执行、不让 CI 变红 —— 「没跑」和「跑过了」的区别由 `check:host` 的
退出码负责。用例清单、断言的是什么、以及每条的变异对照见
[docs/CHECKS.md §3](docs/CHECKS.md)。

## CI 集成示例

```yaml
# .github/workflows/check.yml
- run: npx @tokensapi/dsh-plugin-check --runtime 0.2.1-rc.2 --strict
```

## 上架流程中的位置

1. 开发者:发布 npm 版本前本地跑体检,全绿再发。
2. npm 发布:发布流程自动调用 **检查 · 插件发布包**（[check-plugin-package.yml](.github/workflows/check-plugin-package.yml)），下载刚发布的精确版本，执行清单检查和隔离冒烟，保存 Summary 与 JSON。自动检查读取当前产品固定的 DSH 版本并记录产品提交；检查器源码固定到调用的 SHA。失败会使发布流程失败，已发布版本不会撤销或覆盖；仅重跑失败的包检查任务即可。
3. 补查:管理员可在同一工作流填写「包名@版本」和目标运行时手动检查。检查需要 `market` 只读账号的 Secret `PLUGIN_CHECK_REGISTRY_TOKEN`：未配置时发布前给出警告并跳过包检查，不阻断发布；已配置但账号不符则在发布前失败；可以配置为组织共享 Secret，个人仓库须分别配置。发布凭证只用于发布。
4. 上架:报告可作为后台「检查记录链接」的审核证据；后台没有自动上架门禁。包检查不替代插件功能回归，也不操作上架。冒烟跳过、契约基线未核对等 warning 均保留在报告中。
