# Resource-Involve

Minecraft **Fabric** 客户端模组：在原版「材质包 / 资源包」选择界面的右上方加一个 **『混搭组合』** 按钮，
点进去可以按 **方块 / 物品 / 生物 / GUI** 四个分页，逐个（或整页）指定某个条目要从哪个材质包里取贴图，
最后把这份"混搭方案"烘焙成一个真正的材质包并应用。

## 产物矩阵

一份代码，五个产物。**只装匹配你游戏版本的那一个**（模组 id 都是 `resource_involve`，同时装会撞车）：

| jar | 覆盖的正式版 | 运行时要求 |
|---|---|---|
| `resource-involve-1.20.1-1.0.0.jar` | **1.20.1**（声明 1.20.1 ~ 1.20.4，按 1.20.1 编译） | Java 17+ |
| `resource-involve-1.21-1.0.0.jar` | **1.21 ~ 1.21.5** | Java 21+ |
| `resource-involve-1.21.6-1.0.0.jar` | **1.21.6 ~ 1.21.8** | Java 21+ |
| `resource-involve-1.21.11-1.0.0.jar` | **1.21.9 ~ 1.21.11** | Java 21+ |
| `resource-involve-26.x-1.0.0.jar` | **26.1 / 26.1.1 / 26.1.2 / 26.2 / 26.3** | **Java 25+**，Fabric Loader 0.20.x |

所有 jar 都必须搭配 **Fabric API** 使用；除此之外**不需要任何前置**（不装 Architectury、不装 Cloth Config）。

---

## 一、实现路线：为什么选"重新生成材质包"

需求里提到的两条路径，本项目选**路线 A**：

| | 路线 A：生成混搭包后应用（本项目） | 路线 B：运行时读多个包再渲染 |
|---|---|---|
| 开发量 | 小：只做"读文件 → 复制 → 打包" | 大：要接管 ResourceManager / 模型加载 / 贴图绑定 |
| 版本稳定性 | 高：不碰渲染管线，升级基本无痛 | 低：`TextureManager`、`ModelLoader`、`RenderLayer` 每个小版本都可能变 |
| 其它模组兼容 | 好：结果就是普通材质包，排在最上层 | 差：容易和 OptiFine/Continuity/Sodium 的贴图逻辑打架 |
| 用户可回退 | 好：删掉 zip 就恢复 | 需要另做一套开关 |
| 缺点 | 需要一次资源重载（F3+T 或重启）才能看到效果 | 改完即时生效 |

结论：路线 A 的开发难度低一个数量级，且产物可分享。本项目按路线 A 实现。

---

## 二、界面与交互

**入口**：材质包选择界面（选项 → 材质包…）右上方 `混搭组合` 按钮。
按钮是用 Fabric API 的 `screen-events` 追加的，**不需要 mixin**。

**主界面 `MixScreen`**

- 顶部四个分页标签：`方块` `物品` `生物` `GUI`，当前页有 `▶` 标记。
- 每个分页上方一条工具行：
  - 搜索框（按中文名 / 注册名过滤，分页内实时过滤）
  - `全选本页` —— 勾选/取消勾选当前列表所有行
  - `整页指定材质包` —— 给"已勾选的行"统一指定材质包；一行都没勾就理解为整页
- 列表每行从左到右：勾选框 · **大缩略图**（默认 40px，可调 16~64）· 名称与 ID · 右侧 `材质包 ▼` 按钮
  - 缩略图直接读材质包里的 PNG 画出来，选不同包时缩略图立刻跟着变
  - 没有指定材质包时，会拿"任意一个含有该贴图的包"先显示出来，避免一片空白
- 底部：`设置` `取消` `确认应用`

**选包弹窗 `PackSelectScreen`**

- 列出 `resourcepacks/` 下所有材质包（zip 与文件夹都支持），**本模组自己生成的预测包会被自动排除**（防止自己套自己）
- 可多选，勾选后左侧显示数字 **①②③**：**数字就是优先级，前面的赢**
- `全部清空` = 该条目/该页恢复"不覆盖"（保持游戏原本的样子）
- `确定` 把结果回写到主界面，`取消` 丢弃

**确认 / 取消的语义**

- 所有编辑都发生在一个 `working` 副本上，打开界面时从磁盘已有的方案拷贝一份。
- `取消` → 直接丢弃副本、回到材质包界面，**磁盘和游戏状态一个字节都没变**。
- `确认应用` → 保存方案到 `config/resource_involve_mix.json`，生成一个新编号的预测包
  （`resourcepacks/Resource-Involve-Predict-N.zip`），写进 `options.txt` 的 `resourcePacks` 列表（追加在最后 = 最高优先级），
  然后尝试自动重载资源；失败就按 `F3+T`。

---

## 三、预测包：命名、识别、黄色高亮

每点一次 `确认应用` 都生成一个新包，编号接着往下排：`预测1`、`预测2` … `预测X`。
编号取自"扫一遍 `resourcepacks/` 里已有预测包的最大编号 + 1"，所以删了中间的包也不会重复占用编号。

原版材质包列表里显示的其实只有 `pack.mcmeta` 的 `description`，没有"自定义显示名"这个字段。
所以标记和编号都写进 description：

```
§e«预测3» §7Resource-Involve
```

拆开看：

- `«` `»` 是给程序看的**识别符**。扫描 `resourcepacks/` 时只要 description 能匹配 `«预测N»`，
  就认定这是本模组生成的包 → 不进"可选素材"列表、可被设置页一键清理、可自动按数量淘汰。
  （用 `«»` 而不是普通括号，是因为它足够罕见，不会被正常材质包的描述误命中，也不依赖字体扩展。）
- `§e` 是给玩家看的：**原版材质包列表本来就支持 § 颜色代码**，于是这一行在原生窗口里直接显示成黄色，
  和普通材质包的白色描述一眼就能区分。这条路径不需要 mixin、不需要改 `PackListWidget` 的渲染，跨版本最稳。
- `§7Resource-Involve` 是灰色尾巴，鼠标悬停/看描述时能知道它从哪来。

**上下拖动优先级**：这是原版材质包界面的自带能力。我们只负责把预测包放进"已选"列表（`options.txt` 的
`resourcePacks`），拖动排序、启用/禁用全部交给原版，`options.txt` 会照常被写入。

**数量管理**（设置页）：

- `旧预测包保留数量`：生成新包后只保留编号最大的 N 个（0 = 全部保留，默认 10）。
  被淘汰的包会同时从 `resourcePacks` 列表里摘掉，不会留下"缺失材质包"的黄色警告。
- `清理全部预测包`：一次性删掉所有识别出来的预测包并清掉对应的启用记录。

---

## 四、混搭是怎么"合成"的

`AssetResolver` 负责把「条目 + 材质包」解析成要复制的文件集合：

- **方块**：`blockstates/<名>.json` → 收集所有 model（含 `variants` / `multipart`）→
  逐个 model 沿 `parent` 链找到底 → 收集 `textures` 里引用的贴图 → 把这些 json / png / `.mcmeta` 一起复制。
  这样出来的包不会出现"模型是 A 包的、贴图是 B 包的"错位。
- **物品**：`models/item/<名>.json` 同理解析（顺带兼容 1.21.4+ 的 `items/<名>.json` 定义文件）。
- **生物**：直接整段复制 `textures/entity/<组>/` 下的所有 png（生物贴图路径没法从注册表推导，所以条目是扫描出来的）。
- **GUI**：按单个 png 复制（`textures/gui/xxx.png`）。
- 优先级：某个条目选了多个包时，**列表里第一个能提供该资产的包胜出**，后面的只作为后备。

`pack.mcmeta` 的 `pack_format` 不写死：优先复用你已有材质包的 `pack.mcmeta`（只把 description 换成预测包标记），
没有就按当前世代的版本区间写一个 `supported_formats`。

---

## 五、目录结构（多版本工程）

```
common/src/main/java/com/resourceinvolve/      ← 1.20.1 / 1.21 三代共用的逻辑（yarn 名）
common-mojmap/src/main/java/com/resourceinvolve/ ← 26.x 专用（Mojang 官方名）
├── ResourceInvolveClient.java     入口：注册「混搭组合」按钮
├── config/RIConfig.java           模组设置（自己写的 JSON，不依赖 Cloth Config）
├── pack/                          材质包抽象：目录包 / zip 包 / 扫描（排除预测包）
├── catalog/                       四个分页的条目来源
├── asset/                         blockstate→model→texture 解析
├── mix/
│   ├── MixState / MixStateStore   方案模型与持久化
│   ├── MixPackWriter              烘焙成 zip（编号命名 + description 标记）
│   ├── PresetNaming               预测包命名 / 识别 / 下一个编号
│   ├── PresetManager              按数量淘汰、一键清理
│   └── PackActivator              改 options.txt + 尝试重载
├── tex/Thumbnails.java            PNG → 动态贴图缩略图（最近邻放大 + LRU 淘汰）
└── ui/
    ├── MixScreen.java             主界面
    ├── PackSelectScreen.java      多选材质包弹窗
    └── SettingsScreen.java        设置页（含预测包数量与清理）

compat/1_20_1、1_21_0、1_21_6、1_21_9、26_x/   ← 每个世代的 5 个差异实现
├── ClickScreen.java    鼠标点击 / 滚轮入口（1.20.1 的滚轮只有 3 个参数、26.x 的点击是 MouseButtonEvent）
├── GuiDraw.java        贴图绘制（是否必须显式传 RenderPipeline）
├── ImageOps.java       像素读写（getColor vs getColorArgb）
├── RegistryCompat.java 注册表查表（getOrEmpty vs getEntry vs BuiltInRegistries）
└── ThumbFactory.java   动态贴图构造差异（NativeImageBackedTexture vs DynamicTexture）
```

五个 Loom 子工程：`fabric-1.20.1`、`fabric-1.21`、`fabric-1.21.6`、`fabric-1.21.11`（这四个由根 `settings.gradle` include），
以及**独立工程** `fabric-26`。公共代码只调上面 5 个接口，所以同一套界面/合成逻辑能编过全部世代。

---

## 六、构建

### 1.20.1 / 1.21.x 四代（Gradle 8.14.3 + Loom 1.13.3 + JDK 21）

```bash
./gradlew build              # 四个 yarn 世代全部编译 + remap
./gradlew collectJars        # 汇总到 dist/
./gradlew :v1_21_6:build     # 只编某一代（v1_20_1 / v1_21 / v1_21_6 / v1_21_11）
```

### 26.x 一代（Gradle 9.8 + Loom 1.19.6 + **JDK 25**）

26.x 与上面四个世代**不能共用同一个 Gradle**，所以 `fabric-26` 是独立工程，要单独构建：

```bash
cd fabric-26
$GRADLE98 build              # Gradle 9.8.0 + JAVA_HOME 指向 JDK 25
$GRADLE98 copyToDist         # jar 汇总到 ../dist/
```

Gradle 9.x 与 8.x 不能共用一个 `GRADLE_USER_HOME`（会报 `Unexpected lock protocol … Expected 3, found 0`），
26.x 构建请加 `-g <独立缓存目录>`。

> 本工程已实际跑通：四个 yarn 世代在 **Loom 1.13.3 + Gradle 8.14.3 + JDK 21** 下 `build` 成功（含 remap），
> 26.x 在 **Loom 1.19.6 + Gradle 9.8.0 + JDK 25** 下 `build` 成功（无 remap，见第七节）。

**使用流程**

1. 进游戏 → 选项 → 材质包… → 右上角 `混搭组合`
2. 切到某个分页，搜索/滚动找到目标条目，点右侧 `材质包 ▼` 选包（可多选，顺序即优先级）
3. 想批量改：先 `全选本页`，再 `整页指定材质包`
4. `确认应用` → 绿色提示里会写出生成的名字（如 `«预测3»`），按 `F3+T`
5. 回到原版材质包界面，`预测3` 会以**黄色文字**出现在已选列表里，可以上下拖动改优先级
6. 生成的包在 `resourcepacks/Resource-Involve-Predict-N.zip`，可以单独发给别人

---

## 七、26.x 为什么是另一套工程（以及 26.1~26.3 共用一份 jar 的依据）

1. **版本号改制**：Minecraft 从 2026 年起改用日历版本号，`26.3`「Wilderness Bound」（2026-09-15）就是真实正式版，
   不是材质包的版本号。正式版序列为 26.1 → 26.1.1 → 26.1.2 → 26.2 → 26.3。
2. **Yarn 停更**：yarn 最后停在 `1.21.11+build.6`，`26.1/26.2/26.3` 在 yarn 仓库里都是空的。
3. **Mojang 从 26.1 起直接发未混淆的游戏**，Fabric 也不再维护第三方映射，**Intermediary 一并取消**。
   于是 26.x 的 jar 里就是 Mojang 官方名字（`Minecraft`、`GuiGraphicsExtractor`、`net.minecraft.world.item.Item` …），
   **不需要 remap**。
4. 因此 26.x 工程用新版插件 id `net.fabricmc.fabric-loom`（1.19.6），**不声明 mappings**，
   依赖用 `implementation` 而不是 `modImplementation`。
5. **26.1 ~ 26.3 共用一份 jar 的依据**：本工程以世代**最低版本 26.1** 编译，
   同一份源码在 26.1 与 26.3 的客户端 API 上都能编过 —— 说明本模组用到的类与签名在这三代里是连续的，
   由低版本编出来的字节码不会引用高版本才有的方法签名。`fabric.mod.json` 里声明 `minecraft: >=26.1 <26.4`。

---

## 八、四个世代的 API 差异（为什么必须拆 compat）

| 变化 | 从哪一代开始 | 影响 |
|---|---|---|
| 滚轮 `mouseScrolled` 从 3 参数变 4 参数 | 1.21 | 1.20.1 需要单独实现 `onScreenScroll` |
| 鼠标点击从 `(double,double,int)` 变 `Click` 对象 | 1.21.9 | `ClickScreen` 两套签名 |
| `DrawContext` 贴图必须显式传 `RenderPipeline` | 1.21.6 | `GuiDraw` 分代 |
| `NativeImage.getColor` 转私有、改用 `getColorArgb` | 1.21.6 | `ImageOps` 分代 |
| `Registries.getOrEmpty` 消失，改 `getEntry(...).value()` | 1.21.6 | `RegistryCompat` 分代 |
| `NativeImageBackedTexture` 构造加名字 Supplier | 1.21.6 | `ThumbFactory` 分代 |
| GUI 整体重构：`GuiGraphics` → `GuiGraphicsExtractor`；`render` → `extractRenderState`；`ButtonWidget` → `Button`；`TextFieldWidget` → `EditBox`；`Text` → `Component`；`TextRenderer` → `Font`；`PackScreen` → `PackSelectionScreen`；`client.setScreen` → `setScreenAndShow`；`Screens.getButtons` → `getWidgets` | 26.x（26.1 起即为此形态） | `common-mojmap` 单独一份源码 + `compat/26_x` |
| 需要 **Java 25** 运行与编译 | 26.x | 工具链与 jar 的 class 版本都不同 |

26.x 的源码不是手写改出来的：先用 Loom 的 `migrateMappings` 把 yarn 名整树迁到 Mojang 官方名，
再按上表的类名/签名批量改名，最后 `compileJava` 逐个消错。这样 `common-mojmap` 与 `common/` 保持同一套逻辑，
后续改功能要两边同步（这是"无映射"时代的必要代价）。

---

## 九、已知限制（有意为之，不是 bug）

1. **只覆盖"被指定"的条目**，没指定的保持原样——所以这个包通常很小，不会把整套材质包复制一遍。
2. **黄色高亮是"描述文字变黄"，不是整行背景涂色**。后者要 mixin 进 `PackListWidget$ResourcePackEntry`
   自己画背景，而这个内部类在 1.21.9 与 26.x 都改过渲染入口，做整行底色意味着再维护多套 mixin，
   收益（一眼可辨）还不如 § 颜色直接。
3. **方块缩略图显示的是主贴图**（优先 `particle` / `all` / `side` / `top`），不是 3D 渲染预览。
4. **生物 / GUI 的条目来自"扫目录"**：只有你装的材质包里真的存在的贴图才会出现在列表里；
   方块 / 物品则是完整注册表。
5. 极少数方块的模型引用了别的方块模型做父级（比如 `_inventory` 模型），解析链最多走 16 层，超出按找不到处理。
6. 引用 `#变量` 形式的贴图会被跳过（它们由父模型提供，正常链式解析能覆盖到）。
7. 五份产物都**只在编译/打包层面验证通过**（构建环境没有显示器），界面没有在真实客户端里跑过。
   第一次进游戏建议先拿两三个方块试链路：选包 → 确认 → F3+T，确认缩略图和效果都对再批量改。
8. 同时装两个 jar 会因模组 id 相同而报错，只装匹配你游戏版本的那个。

---

## 十、为什么没有引入 Architectury API / Cloth Config

- **Architectury** 的价值是"一套代码同时出 Fabric + Forge/NeoForge"。本模组是纯客户端 UI + 文件操作，
  没有跨加载器的必要；引入它只会多一层抽象和一份依赖。
- **Cloth Config** 的价值是复杂配置的图形界面。这里只有 5 个开关（入口按钮、缩略图大小、自动重载、
  预测包保留数量、清理），用原版按钮拼一个设置页就够了。
  如果之后要做几十项配置，把 `SettingsScreen` 换成 Cloth 的 `ConfigBuilder` 即可，其它代码不用动。

---

## License

MIT
