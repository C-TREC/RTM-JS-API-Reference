# RTM JavaScript API 全面對照：1.12.2 AppleExtended 與 1.7.10 KaizPatchX

## 結論

兩版 RTM 的 JS 都不是封閉式沙箱。它們以 Nashorn 啟動腳本，沒有提供 `ClassFilter`，所以腳本可透過 `Packages`、`importPackage()` 或 `Java.type()` 存取執行環境中任何可見 Java 類別的 `public` 建構子、方法與欄位。

因此，「所有 JS 能呼叫的函數」若按 JVM 字面解讀，會包含 RTM、NGTLib、Minecraft、Forge、LWJGL、JRE 和其他已載入 Mod 的完整公開 API，沒有一份只屬於 RTM 且有限的全域清單。

本手冊採用可驗證的 RTM 腳本邊界：

1. RTM 主動尋找並呼叫的全部 JS 回呼函數。
2. RTM 注入的 `renderer` 及回呼參數所直接暴露的 RTM／NGTLib 公開方法。
3. 兩倉庫內建 JS 實際呼叫過的方法。
4. 上述物件相關類別中，原始碼實際宣告且未被註解的全部 `public` 函數簽章。

完整機械抽取結果附在本文件後半部，另有英文與繁體中文 CSV 可供篩選。每筆函數資料都包含用途說明及 `importPackage` 判定。

## 解析快照

| 分支 | Minecraft | 分析提交 | 原始碼依據 |
|---|---:|---|---|
| AppleExtended | 1.12.2 | `425f08edd149965fce7b163ab68db7629cdb4d9c` | [`build.gradle`](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/build.gradle#L16-L37) |
| KaizPatchX | 1.7.10 | `4c8eb08fd0e067e31824726afa56c9226521a002` | [`build.gradle`](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/build.gradle#L30-L36) |

兩版都以 `-doe --language=es6` 建立 Nashorn 引擎：

- [AppleExtended `ScriptUtil.java`](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/io/ScriptUtil.java#L55-L75)
- [KaizPatchX `ScriptUtil.java`](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/io/ScriptUtil.java#L27-L48)

AppleExtended 額外支援 Groovy renderer，但 `.js` 路徑仍使用 Nashorn；本文件只列 JS。

## JS 執行環境

### 全域內容

| 名稱 | 類型 | 說明 |
|---|---|---|
| `renderer` | `PartsRenderer` 的實際子類實例 | renderer 腳本載入後由 RTM 注入。AppleExtended 注入點見 [`RTMRenderers.java`](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RTMRenderers.java#L26-L35)；KaizPatchX 見 [`PartsRenderer.java`](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L440-L449)。 |
| `renderClass` | JS 全域字串 | renderer 腳本必須提供的類別名稱；它不是函數。 |
| `Packages` | Nashorn Java interop | 可存取 Java package，例如 `Packages.jp.ngt.rtm.render`。 |
| `importPackage()` | Nashorn 函數 | 將 Java package 的類別匯入 JS 名稱空間。 |
| `Java.type()` | Nashorn 函數 | 以完整類名取得 Java 類別。兩版均可用。 |

`renderer` 只存在於 renderer 腳本。伺服器、音效、GUI、RailMap 腳本不會自動取得它；這些腳本依靠回呼參數。

## Import 標記的判讀方式

本手冊與 CSV 使用以下規則：

| 標記 | 意義 |
|---|---|
| `no` | JS 回呼函數本身，或 `renderer`、`entity`、`su`、`gui` 等已存在物件的方法呼叫，不需要 `importPackage()`。 |
| `no_if_instance_already_provided` | 已由 RTM 傳入、注入或由其他函數回傳該物件時，不需要 import；只有要用短類名直接引用該 Java 類別時才需要。 |
| `yes` | 建構子或 static 方法以短類名呼叫時，需要表列的 `importPackage(Packages....);`，或改用 `Java.type()`。 |

例如：

```javascript
// renderer 是注入實例，呼叫 instance 方法不需 import。
renderer.getModelName();

// Parts 是 Java 類別短名，new Parts() 需要以下 import。
importPackage(Packages.jp.ngt.rtm.render);
var body = new Parts("body");
```

等價的明確寫法：

```javascript
var Parts = Java.type("jp.ngt.rtm.render.Parts");
var body = new Parts("body");
```

## RTM 主動呼叫的全部 JS 回呼

### Renderer 腳本

| JS 函數 | 1.12.2 | 1.7.10 | 需要 `importPackage` | 何時呼叫／回傳 |
|---|:---:|:---:|:---:|---|
| `init(modelSet, modelObject)` | ✓ | ✓ | 不需要 | renderer 初始化時一次。一般 renderer、Rail、Wire 都使用。 |
| `render(entityOrTile, pass, partialTick)` | ✓ | ✓ | 不需要 | 一般 `PartsRenderer` 每個 render pass 呼叫。`pass` 是整數 ID。Rail／Wire 改用專用回呼。 |
| `onRightClick(entityOrTile, actionParts)` | ✓ | ✓ | 不需要 | 使用 `ActionParts` 且右鍵命中 `TOGGLE` 部件時呼叫。 |
| `onRightDrag(entityOrTile, actionParts, move)` | ✓ | ✓ | 不需要 | 使用 `DRAG_X`／`DRAG_Y` 部件時呼叫；`move` 是從拖曳起點算起的像素差。 |
| `renderRailStatic(tile, x, y, z, partialTick, pass)` | ✓ | ✓ | 不需要 | Rail 固定部分。內建實作傳入的 `pass` 為 `0`。 |
| `renderRailDynamic(tile, x, y, z, partialTick, pass)` | ✓ | ✓ | 不需要 | Rail 動態部分。內建實作傳入的 `pass` 為 `0`。 |
| `shouldRenderObject(tile, objectName, length, position)` | ✓ | ✓ | 不需要 | Rail 分段物件是否繪製；必須回傳布林值。 |
| `renderWireStatic(tile, connection, targetVec, partialTick, pass)` | ✓ | ✓ | 不需要 | Wire 固定部分；`pass` 是整數 ID。 |
| `renderWireDynamic(tile, connection, targetVec, partialTick, pass)` | ✓ | ✓ | 不需要 | Wire 動態部分；`pass` 是整數 ID。 |
| `shouldRenderObject(tile, length, position, pass)` | ✓ | ✓ | 不需要 | Wire 輔助 renderer 在分段繪製時詢問；必須回傳布林值。注意它與 Rail 的參數不同。 |

來源：

- 一般 renderer：[AppleExtended](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L69-L220)、[KaizPatchX](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L55-L188)
- Rail：[AppleExtended](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L46-L98)、[KaizPatchX](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L43-L105)
- Wire：[AppleExtended](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L35-L68)、[KaizPatchX](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L22-L54)

### 伺服器腳本

| JS 函數 | 1.12.2 | 1.7.10 | 需要 `importPackage` | 何時呼叫／回傳 |
|---|:---:|:---:|:---:|---|
| `onUpdate(selector, scriptExecuter)` | ✓ | ✓ | 不需要 | 伺服器更新週期。`selector` 是目前列車、車輛、機械、號誌或其他資源選擇器。 |
| `getAcceleration(train, previousSpeed)` | ✓ | ✓ | 不需要 | 僅當 TrainConfig 的 `useVariableAcceleration` 為 `true`；回傳數值。 |
| `getDeceleration(train, previousSpeed)` | ✓ | ✓ | 不需要 | 僅當 `useVariableDeceleration` 為 `true`；回傳負數減速度。 |

來源：[`ScriptExecuter` 1.12.2](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L34-L69)、[`ScriptExecuter` 1.7.10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L17-L40)、[`EnumNotch` 1.12.2](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/util/EnumNotch.java#L99-L135)、[`TrainSpeedManager` 1.7.10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/util/TrainSpeedManager.java#L13-L45)。

AppleExtended 的 `ScriptExecuterNPC` 內雖然出現 `onAttackedFrom` 與 `attackEntity` 字樣，真正的 `callMethod()` 已被註解，因此這兩個不是目前有效的 JS 回呼。

### 音效與 GUI 腳本

| JS 函數 | 1.12.2 | 1.7.10 | 需要 `importPackage` | 何時呼叫 |
|---|:---:|:---:|:---:|---|
| `onUpdate(soundUpdater)` | ✓ | ✓ | 不需要 | 客戶端車輛／列車音效更新。 |
| `renderGui(vehicle, gui)` | ✓ | ✓ | 不需要 | 駕駛中 HUD 繪製。 |

來源：[`SoundUpdaterVehicle` 1.12.2](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L44-L57)、[`SoundUpdaterVehicle` 1.7.10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L35-L48)、[`GuiIngameCustom` 1.12.2](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L84-L104)、[`GuiIngameCustom` 1.7.10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L108-L116)。

### 自訂 RailMap 腳本

以下八個函數兩版皆相同：

| JS 函數 | 需要 `importPackage` | 回傳 |
|---|:---:|---|
| `getDefaultArgs()` | 不需要 | `String` |
| `getLength()` | 不需要 | `double` |
| `getNearlestPoint(split, x, z)` | 不需要 | `int`；原始 API 拼字就是 `Nearlest`，不可自行改成 `Nearest`。 |
| `getPos(split, index)` | 不需要 | Java `double[]` |
| `getHeight(split, index)` | 不需要 | `double` |
| `getYaw(split, index)` | 不需要 | `float` |
| `getPitch(split, index)` | 不需要 | `float` |
| `getRoll(split, index)` | 不需要 | `float` |

來源：[`RailMapCustom` 1.12.2](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMapCustom.java#L48-L99)、[`RailMapCustom` 1.7.10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMapCustom.java#L35-L77)。

`LineArc.js` 中的 `getStepLength()`、`getSectionId()` 等是該腳本自己的內部輔助函數，不是 RTM 主動呼叫的 API。

### 不屬於 RTM 腳本面的函數

原始碼還會透過同一個 NGTLib `ScriptUtil` 呼叫 MCTE 的：

- `initFilter(filter)`
- `getFilterName()`
- `edit(editor, filter)`

它們屬於 MCTE 編輯器，不列入 RTM ModelPack JS API。

## `renderClass` 可用類別

`renderClass` 的值只是完整類名字串，因此設定它不需要 `importPackage()`。只有腳本正文以短類名直接操作該類別時才需要匯入。

### 兩版內建腳本共同使用

- `jp.ngt.rtm.render.MachinePartsRenderer`
- `jp.ngt.rtm.render.NPCPartsRenderer`
- `jp.ngt.rtm.render.OrnamentPartsRenderer`
- `jp.ngt.rtm.render.RailPartsRenderer`
- `jp.ngt.rtm.render.SignalPartsRenderer`
- `jp.ngt.rtm.render.VehiclePartsRenderer`
- `jp.ngt.rtm.render.WirePartsRenderer`

### 僅 AppleExtended 1.12.2 內建並由工廠明確支援

- `jp.ngt.rtm.render.FirearmPartsRenderer`
- `jp.ngt.rtm.render.MechanismPartsRenderer`

AppleExtended 的 renderer 工廠使用白名單式分支；無法任意填入其他 renderer 類名。KaizPatchX 則用 class loader 反射載入類名，因此載入策略不同。

## `renderer` 可呼叫函數

以下只列腳本實作者需要直接使用的公開 API；完整含建構子、覆寫方法和周邊型別的簽章位於後方附錄。

本章所有 `renderer.xxx()` 呼叫都不需要 `importPackage()`，因為 `renderer` 已由 RTM 注入。若改成直接使用 `PartsRenderer` 類別的 static 方法，才需要：

```javascript
importPackage(Packages.jp.ngt.rtm.render);
```

### 兩版共通的 `PartsRenderer` 基礎函數

- `getScript()`
- `setScript(scriptEngine, resourceLocation)`
- `registerParts(parts)`
- `init(modelSet, modelObject)`
- `preRender(target, smoothing, culling, partialTick)`
- `postRender(target, smoothing, culling, partialTick)`
- `render(target, pass, partialTick)`
- `getModelName()`
- `sigmoid(value)`
- `rotate(angle, axis, pivotX, pivotY, pivotZ)`
- `getMCTime()`、`getMCHour()`、`getMCMinute()`
- `getSystemTime()`、`getSystemTimeMillis()`
- `getSystemHour()`、`getSystemMinute()`、`getSystemSecond()`、`getSystemMillisecond()`
- `getData(id)`、`setData(id, value)`
- `getViewerVec(x, y, z)`
- `renderLightEffect(...)`、`renderLightEffectS(...)`
- `bindTexture(resourceLocation)`
- `getWorld(target)`
- `getColor(target)`
- `debug(message, args...)`
- `validPath(path)`

### AppleExtended 1.12.2 新增於 `PartsRenderer`

- `shouldRenderOutline(entity)`
- `getInventoryItem(entity, slotIndex)`
- `getStackSize(itemStack)`
- `renderItem(entity, itemStack)`
- `spawnParticle(entity, name, posX, posY, posZ, speedX, speedY, speedZ)`
- `playSound(entity, name, posX, posY, posZ, volume, pitch, distanceDelay)`

### Entity／TileEntity 共通輔助

`EntityPartsRenderer`：

- 兩版：`getTick(entity)`、`getWorld(entity)`
- 僅 1.12.2：`getYaw(entity)`、`getX(entity)`、`getY(entity)`、`getZ(entity)`、`onGround(entity)`

`TileEntityPartsRenderer` 兩版相同：

- `getMetadata(tile)`
- `getWorld(tile)`
- `getX(tile)`、`getY(tile)`、`getZ(tile)`

### `VehiclePartsRenderer`

兩版共通：

- `getWheelRotationR(entity)`、`getWheelRotationL(entity)`
- `getDoorMovementR(entity)`、`getDoorMovementL(entity)`
- `getPantographMovementFront(entity)`、`getPantographMovementBack(entity)`

僅 1.12.2：

- `getPlayerYaw(entity)`
- `isRidden(entity)`

### `MachinePartsRenderer`

兩版共通：

- `getMovingCount(tile)`
- `getLightState(tile)`
- `getLodState(tile)`
- `getTick(tile)`
- `getPitch(tile)`、`getYaw(tile)`
- `getNormal(tile, x, y, z, pitch, yaw)`
- `getLightPos(tile, x, y, z, pitch, yaw)`
- `rotateVec(vec, direction, pitch, yaw)`

差異：1.12.2 的 `rotateVec()` 回傳 `Vec3`；1.7.10 簽章回傳 `void` 並就地修改向量。

### `MechanismPartsRenderer`（僅 1.12.2）

- `getRotation(tileMechanism, axis)`
- `isPowered(tileMechanism)`

### `SignalPartsRenderer`

兩版共通：

- `getTick(tile)`
- `getBlockDirection(tile)`
- `getRotation(tile)`
- `getSignal(tile)`
- `getBlock(tile)`
- `isOpaqueCube(tile)`

僅 KaizPatchX 1.7.10：

- `getPitch(tile)`
- `getRoll(tile)`

### `NPCPartsRenderer`

兩版共同提供：

- `rotateAndRender(parts, x, y, z, rotationX, rotationY, rotationZ)`
- `setRotationAngles(entity, partialTicks)`
- `aimedBow(entity)`、`isRiding(entity)`、`isSneak(entity)`
- `heldItemLeft(entity)`、`heldItemRight(entity)`
- `getSwingProgress(entity, partialTicks)`
- `getRendererArg1(...)` 至 `getRendererArg5(...)`
- `interpolateRotation(previous, current, partialTicks)`
- `setupRotateCorpse(entity, partialTicks)`
- `rotateCorpse(entity, arg2, yaw, partialTicks)`
- `handleRotationFloat(entity, partialTicks)`
- `getDeathMaxRotation(entity)`

### `RailPartsRenderer`

兩版共同提供：

- `renderRail(...)`
- `renderStaticParts(...)`
- `getBrightness(world, x, y, z)`
- `getAllObjNames()`
- `isSwitchRail(tile)`
- `renderRailMapStatic(tile, railMap, max, startIndex, endIndex, parts...)`
- `getModelObject()`
- `setBrightness(value)`

僅 KaizPatchX 1.7.10：

- `getRailRenderOrigin(tile)`

### `WirePartsRenderer`

兩版共同提供：

- `renderWire(tile, connection, targetVec, partialTick, renderPass)`
- `renderWireStraight(tile, connection, targetVec, partialTick, pass, partsOrNull)`
- `renderWireDeflection(tile, connection, targetVec, partialTick, pass, partsOrNull)`

## 其他核心參數物件

### `Parts`

使用 `new Parts(...)` 需要：

```javascript
importPackage(Packages.jp.ngt.rtm.render);
```

兩版共同：

- `new Parts(names...)`
- `init(renderer)`
- `getObjects(model)`
- `containsName(name)`
- `render(renderer)`
- `ignoreMatId(renderer)`

僅 1.12.2：`ignoreCollision(boolean)`。

`ActionParts` 另外以 `new ActionParts(actionType, names...)` 建立可點擊或拖曳的部件，並繼承 `Parts` 的函數。`ActionParts`、`ActionType` 與 `RenderPass` 都位於同一個 `jp.ngt.rtm.render` package，上述一行 import 即可涵蓋。

### `SoundUpdaterVehicle`／`SoundUpdaterTrain`

`su.xxx()` 不需要 import，因為 `su` 是 `onUpdate(su)` 的回呼參數。

兩版共同可由 `onUpdate(su)` 使用：

- `getSpeed()`
- `inTunnel()`
- `playSound(domain, path, volume, pitch)`
- `playSound(domain, path, volume, pitch, repeat)`
- `stopSound(domain, path)`
- `stopAllSounds()`
- `getData(id)`、`setData(id, value)`
- `getEntity()`

列車用 `SoundUpdaterTrain` 再提供：

- `getMaxSpeed()`
- `getNotch()`
- `getState(id)`
- `isComplessorActive()`
- `complessorCount()`

API 原始拼字是 `Complessor`，不可改成 `Compressor`。

### `ScriptExecuter`

`scriptExecuter.xxx()` 不需要 import，因為它是伺服器 `onUpdate()` 的回呼參數。

腳本實用方法：

- 兩版：`execCommand(command)`
- 僅 1.12.2：`fireBullet(world, shooter, type, posX, posY, posZ, speedX, speedY, speedZ)`

KaizPatchX 原始碼中有一份 1.12 用 `fireBullet()` 實作，但整段被註解，因此 1.7.10 不可呼叫。

### `ResourceState` 與 `DataMap`

從 `entity.getResourceState()` 取得的 instance 方法不需要 import。只有直接引用 `DataMap.SYNC_FLAG`、`DataMap.SAVE_FLAG` 或其他 static 成員時需要：

```javascript
importPackage(Packages.jp.ngt.rtm.modelpack.state);
```

兩版共同基礎：

- `resourceState.getName()`／`setName(name)`
- `resourceState.getArg()`／`setArg(arg, overwrite)`
- `resourceState.getResourceName()`
- `resourceState.getResourceSet()`
- `resourceState.getDataMap()`
- `dataMap.contains(key)`
- `dataMap.getInt()`／`setInt()`
- `dataMap.getDouble()`／`setDouble()`
- `dataMap.getBoolean()`／`setBoolean()`
- `dataMap.getString()`／`setString()`
- `dataMap.getVec()`／`setVec()`
- `dataMap.getHex()`／`setHex()`
- `dataMap.getEntries()`
- `dataMap.getArg()`／`setArg()`
- `dataMap.set(key, encodedValue, flag)`

旗標共同為：

- `DataMap.SYNC_FLAG = 1`
- `DataMap.SAVE_FLAG = 2`
- 常用持久化同步：`DataMap.SYNC_FLAG | DataMap.SAVE_FLAG`

AppleExtended 1.12.2 的 `ResourceState` 額外提供：

- `setResourceName(name)`
- `setResourceToDefault()`
- `addExclusionParts(names...)`
- `removeExclusionParts(names...)`

KaizPatchX 1.7.10 的 Kotlin `DataMap` 反而擴充了：

- `remove(key, flag)`
- `namespace(namespace)` 與 `NamespaceView`
- `getList()`、`getArray()`、`getListElementType()`
- `setList()`、`setArray()`
- `setEntry()`
- `setArg(arg, overwrite, flag)` 三參數版本

### GUI 物件差異

`gui.xxx()` 不需要 import，因為 `gui` 是 `renderGui(vehicle, gui)` 的回呼參數。

AppleExtended 1.12.2 對 `renderGui(vehicle, gui)` 明確公開：

- `getWidth()`、`getHeight()`
- `getSpeed(vehicle)`
- `getBrake(train)`
- `getWorldTime()`、`getTime()`
- `drawTexturedModalRect(...)`
- `drawRectangle(...)` 兩個 overload
- `drawMeter(...)`

KaizPatchX 1.7.10 也會呼叫 `renderGui()`，但 `getSpeed()`、`getBrake()`、`getWorldTime()`、`getTime()` 在該版是 `private`，沒有 `getWidth()`、`getHeight()`、`drawRectangle()`、`drawMeter()` 這組公開腳本輔助。可用的主要是繼承自 Minecraft `Gui` 的公開方法，例如該類覆寫的 `drawTexturedModalRect(...)`。

## 內建 JS 實際使用過的 RTM 呼叫

以下是兩倉庫 `assets/minecraft/scripts/**/*.js` 的完整 receiver 層級掃描摘要。這不是理論上限，而是「官方內建範例已證實可工作的呼叫」。每一筆的出現次數與來源檔案在 `RTM-JS-bundled-observed-calls.csv`。

`renderer`、`entity`、`tileEntity`、`connection`、`vec`、`su`、`scriptExecuter`、`gui` 等 receiver 已是物件，不需要 import。

### `renderer.*`

AppleExtended 1.12.2：

`bindTexture`, `getBrightness`, `getColor`, `getDoorMovementL`, `getDoorMovementR`, `getInventoryItem`, `getLightPos`, `getLightState`, `getLodState`, `getMCHour`, `getMCMinute`, `getMetadata`, `getModelName`, `getModelObject`, `getMovingCount`, `getNormal`, `getPantographMovementBack`, `getPantographMovementFront`, `getPitch`, `getPlayerYaw`, `getRotation`, `getStackSize`, `getSystemHour`, `getSystemMinute`, `getSystemTimeMillis`, `getTick`, `getWheelRotationR`, `getWorld`, `getX`, `getY`, `getYaw`, `getZ`, `isOpaqueCube`, `isPowered`, `isRidden`, `isSwitchRail`, `registerParts`, `renderItem`, `renderLightEffect`, `renderRailMapStatic`, `renderStaticParts`, `renderWireDeflection`, `rotate`, `rotateAndRender`, `setBrightness`, `setRotationAngles`, `sigmoid`。

KaizPatchX 1.7.10：

`bindTexture`, `getBrightness`, `getColor`, `getDoorMovementL`, `getDoorMovementR`, `getLightPos`, `getLightState`, `getLodState`, `getMCHour`, `getMCMinute`, `getMetadata`, `getModelName`, `getModelObject`, `getMovingCount`, `getNormal`, `getPantographMovementFront`, `getPitch`, `getSystemHour`, `getSystemMinute`, `getSystemTimeMillis`, `getTick`, `getWheelRotationR`, `getWorld`, `getX`, `getY`, `getYaw`, `getZ`, `isOpaqueCube`, `isSwitchRail`, `registerParts`, `renderLightEffect`, `renderRailMapStatic`, `renderStaticParts`, `rotate`, `rotateAndRender`, `setBrightness`, `setRotationAngles`, `sigmoid`。

### 其他主要 receiver

| receiver | AppleExtended 1.12.2 內建腳本觀測值 | KaizPatchX 1.7.10 內建腳本觀測值 |
|---|---|---|
| `entity` | `getAccelerationForward`, `getAccelerationStrafe`, `getAttachedSide`, `getBarrelPitch`, `getBarrelYaw`, `getConnectedTrain`, `getCouplerYaw`, `getDir`, `getNotch`, `getRandomScale`, `getRecoil`, `getResourceState`, `getRollsignAnimation`, `getSeatRotation`, `getSpeed`, `getTrainDirection`, `getVehicleState`, `getX`, `getY`, `getZ`, `isConnected`, `isOnGround`, `syncNotch`, `syncVehicleState` | `getAttachedSide`, `getCabDirection`, `getConnectedTrain`, `getDir`, `getNotch`, `getRandomScale`, `getResourceState`, `getTrainDirection`, `getTrainStateData`, `getX`, `getY`, `getZ`, `isConnected`, `isControlCar`, `setTrainStateData`, `syncNotch`, `syncTrainStateData` |
| `tileEntity` | `getRailPositions`, `getResourceState`, `getStartPoint`, `getSwitch` | `getProperty`, `getRailPositions`, `getStartPoint`, `getSwitch` |
| `connection` | `getResourceState` | 內建腳本未直接呼叫 |
| `vec` | `add`, `getAngle`, `getX`, `getY`, `getZ`, `rotateAroundX`, `rotateAroundY`, `rotateAroundZ` | `getX`, `getY`, `getZ` |
| `su` | `complessorCount`, `getEntity`, `getNotch`, `getSpeed`, `inTunnel`, `isComplessorActive`, `playSound`, `stopSound` | `complessorCount`, `getNotch`, `getSpeed`, `inTunnel`, `isComplessorActive`, `playSound`, `stopSound` |
| `scriptExecuter` | `execCommand`, `fireBullet` | 內建腳本未直接呼叫 |
| `gui` | `drawRectangle`, `getHeight`, `getWidth` | 內建腳本沒有 GUI JS 範例呼叫 |

### 內建 JS 中需要 import 的 class receiver

| receiver | 需要的 import |
|---|---|
| `GL11`、`GL12` | `importPackage(Packages.org.lwjgl.opengl);` |
| `NGTMath` | `importPackage(Packages.jp.ngt.ngtlib.math);` |
| `NGTTessellator`、`GLHelper` | `importPackage(Packages.jp.ngt.ngtlib.renderer);` |
| JavaScript `Math` | 不需要；這是 JS 內建物件。 |

## 最小腳本骨架

```javascript
var renderClass = "jp.ngt.rtm.render.VehiclePartsRenderer";

importPackage(Packages.jp.ngt.rtm.render);

var body;

function init(modelSet, modelObject) {
    body = renderer.registerParts(new Parts("body"));
}

function render(entity, pass, partialTick) {
    if (pass === RenderPass.NORMAL.id) {
        body.render(renderer);
    }
}
```

若註冊 `ActionParts`，還必須實作對應的互動函數，否則使用者實際點擊時才會出錯：

```javascript
function onRightClick(entity, parts) {
    // 改變狀態
}

function onRightDrag(entity, parts, move) {
    // move 是像素差
}
```

## 移植時最重要的版本差異

1. 1.7.10 的列車狀態範例使用 `getTrainStateData()`／`syncTrainStateData()`；1.12.2 內建腳本主要改用 `getVehicleState()`／`syncVehicleState()` 與 `TrainState.TrainStateType`。
2. 1.12.2 `ResourceState` 支援 exclusion parts；1.7.10 此類本身沒有 `addExclusionParts()`／`removeExclusionParts()`。
3. 1.12.2 GUI 腳本輔助完整；1.7.10 的同名內部計算函數多為 `private`。
4. 1.12.2 `ScriptExecuter.fireBullet()` 可用；1.7.10 只有被註解的參考碼。
5. `SignalPartsRenderer.getPitch()`／`getRoll()` 是 KaizPatchX 1.7.10 特有；移到 AppleExtended 不能直接呼叫。
6. `MechanismPartsRenderer` 與 `FirearmPartsRenderer` 是 AppleExtended 明確支援的 renderer 類別，KaizPatchX 內建 renderer 集合沒有對應類別。
7. 兩版 Minecraft／Forge 型別名稱不同，例如 `Vec3`、`BlockPos`、`ResourceLocation` 周邊方法及實體欄位；直接呼叫 Minecraft 方法時仍需查對應版本 mappings。

## 完整簽章附錄的範圍

下方附錄機械列出：

- 所有 `*PartsRenderer*.java`
- `Parts`、`ActionParts`、`ModelObject`、`RenderPass`、`ActionType`
- `SoundUpdaterVehicle`、`SoundUpdaterTrain`
- `ScriptExecuter`、`GuiIngameCustom`
- `ResourceState`、`DataMap`
- 主要 Entity、TileEntity、Rail、Wire、ModelSet、`Vec3` 類別

已排除 Java／Kotlin 註解中的假方法。未列入繼承自 Minecraft、Forge、JRE 或其他 Mod 的方法；那些仍可經由 Nashorn 呼叫，但不屬於 RTM 自身有限 API。

---

# Appendix: all public method signatures

Active declarations: AppleExtended 570; KaizPatchX 563.

## AppleExtended - Minecraft 1.12.2

### Entity and TileEntity

#### `EntityInstalledObject`

- Java type: `jp.ngt.rtm.entity.EntityInstalledObject`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AxisAlignedBB getCollisionBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L75)
- `public boolean attackEntityFrom(DamageSource par1, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L115](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L115)
- `public boolean canBeCollidedWith() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L85](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L85)
- `public boolean canBePushed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L80](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L80)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L173](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L173)
- `public boolean processInitialInteract(EntityPlayer player, EnumHand hand) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L104](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L104)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L48](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L48)
- `public EntityInstalledObject(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity);`; [source L43](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L43)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L168](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L168)
- `public ResourceState<ModelSetMachine> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L156](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L156)
- `public void addVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L143](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L143)
- `public void move(MoverType type, double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L139)
- `public void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L95)
- `public void setPositionAndRotationDirect(double x, double y, double z, float yaw, float pitch, int par9, boolean par10) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L148](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L148)
- `public void syncData() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L58](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L58)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L161](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L161)

#### `EntityNPC`

- Java type: `jp.ngt.rtm.entity.npc.EntityNPC`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.npc);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean attackEntityAsMob(Entity target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L276](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L276)
- `public boolean attackEntityFrom(DamageSource damageSource, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L258](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L258)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L431](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L431)
- `public boolean isMotorman() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L435](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L435)
- `public boolean isUsingItem() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L343](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L343)
- `public boolean processInteract(EntityPlayer player, EnumHand hand) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L336](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L336)
- `public double getYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L142](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L142)
- `public EntityAgeable createChild(EntityAgeable entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L132)
- `public EntityBullet getBullet(GunType type) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L448](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L448)
- `public EntityNPC(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.npc);`; [source L71](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L71)
- `public EntityNPC(World world, EntityPlayer player) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.npc);`; [source L77](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L77)
- `public int getItemUseCount() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L352](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L352)
- `public int getTotalArmorValue() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L370](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L370)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L426](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L426)
- `public ItemStack getHeldItem() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L390](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L390)
- `public ItemStack getItemStackFromSlot(EntityEquipmentSlot slot) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L375](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L375)
- `public Iterable<ItemStack> getArmorInventoryList() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L407](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L407)
- `public Iterable<ItemStack> getHeldEquipment() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L386](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L386)
- `public ResourceState<ModelSetNPC> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L456](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L456)
- `public Role getRole() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L221](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L221)
- `public String getMenu() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L356](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L356)
- `public String getName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L412](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L412)
- `public void addEntityCrashInfo(net.minecraft.crash.CrashReportCategory category) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L465](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L465)
- `public void addTrackingPlayer(EntityPlayerMP player) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L226](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L226)
- `public void attackEntityWithRangedAttack(EntityLivingBase target, float strength) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L321](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L321)
- `public void entityInit() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L92](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L92)
- `public void onDeath(DamageSource source) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L242](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L242)
- `public void onInventoryChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L439](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L439)
- `public void onLivingUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L196](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L196)
- `public void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L156](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L156)
- `public void readEntityFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L109](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L109)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L103](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L103)
- `public void setItemStackToSlot(EntityEquipmentSlot slot, ItemStack stack) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L395](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L395)
- `public void setMenu(String s) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L360](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L360)
- `public void setSwingingArms(boolean swingingArms) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L461](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L461)
- `public void setUseItem(boolean par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L347](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L347)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L417](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L417)
- `public void writeEntityToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L123)

#### `EntityTrainBase`

- Java type: `jp.ngt.rtm.entity.train.EntityTrainBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.train);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AxisAlignedBB getCollisionBox(Entity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L199](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L199)
- `public boolean addNotch(Entity driver, int par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L881](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L881)
- `public boolean attackEntityFrom(DamageSource par1, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L600](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L600)
- `public boolean existBogies() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L789](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L789)
- `public boolean inConnectableRange(EntityTrainBase par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L579](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L579)
- `public boolean isChunkLoaderEnable() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1001](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1001)
- `public boolean isControlCar() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L784](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L784)
- `public boolean processInitialInteract(EntityPlayer player, EnumHand hand) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L698](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L698)
- `public boolean setNotch(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L893](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L893)
- `public double getDefaultDistanceToConnectedTrain(EntityTrainBase par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L568](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L568)
- `public double getMountedYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L595](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L595)
- `public double getYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L204](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L204)
- `public Entity[] getParts() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L194](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L194)
- `public EntityBogie getBogie(int bogieId) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L803](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L803)
- `public EntityTrainBase getConnectedTrain(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L807](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L807)
- `public EntityTrainBase(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.train);`; [source L89](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L89)
- `public EntityTrainBase(World world, String s) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.train);`; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L95)
- `public float getCouplerYaw(int dir) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L461](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L461)
- `public float getMoveDir() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L963](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L963)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L760](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L760)
- `public float getVehicleYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L973](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L973)
- `public Formation getFormation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L831](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L831)
- `public int getBogieEntityId(int bogieId) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L793](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L793)
- `public int getCabDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L839](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L839)
- `public int getNotch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L871](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L871)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L921](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L921)
- `public int getTrainDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L847](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L847)
- `public ItemStack getPickedResult(RayTraceResult target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L978](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L978)
- `public Vec3 getRiderPos(Entity passenger) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L585](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L585)
- `public void addVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L565](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L565)
- `public void connectTrain(EntityBogie par1, EntityBogie par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L738](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L738)
- `public void forceChunkLoading() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1035](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1035)
- `public void forceChunkLoading(int x, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1040](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1040)
- `public void move(MoverType type, double x, double y, double z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L558](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L558)
- `public void onVehicleUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L225](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L225)
- `public void setBogieEntityId(int bogieId, int entityId) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L798](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L798)
- `public void setChunkTicket(Ticket par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1027](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1027)
- `public void setDead() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L209](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L209)
- `public void setEmergencyBrake() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L913](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L913)
- `public void setFormation(Formation par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L835](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L835)
- `public void setPositionAndRotation(double x, double y, double z, float yaw, float pitch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L546](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L546)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L925](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L925)
- `public void setSignal2(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L936](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L936)
- `public void setSpeed(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L765](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L765)
- `public void setSpeed_NoSync(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L771](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L771)
- `public void setTrainDirection(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L851](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L851)
- `public void setTrainDirection_NoSync(byte par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L860](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L860)
- `public void setTrainStateData_NoSync(TrainStateType type, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L952](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L952)
- `public void setVehicleState(TrainStateType type, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L945](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L945)
- `public void spawnTrain(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L99)
- `public void stopTrain(boolean changeSpeed) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L775](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L775)
- `public void syncNotch(int notchInc) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L876](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L876)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L716](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L716)
- `public void updateRoll(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L314](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L314)
- `public void updateTrainMovement(MotionState state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L262](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L262)

#### `EntityVehicleBase`

- Java type: `jp.ngt.rtm.entity.vehicle.EntityVehicleBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.vehicle);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract float getSpeed();` - call kind: **instance**; no importPackage needed on an existing instance; [source L516](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L516)
- `public abstract void setSpeed(float par1);` - call kind: **instance**; no importPackage needed on an existing instance; [source L518](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L518)
- `public AxisAlignedBB getCollisionBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L193](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L193)
- `public AxisAlignedBB getCollisionBox(Entity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L172](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L172)
- `public boolean canBeCollidedWith() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L162](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L162)
- `public boolean canBePushed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L200](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L200)
- `public boolean canPassengerSteer() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L371](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L371)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L669](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L669)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L157](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L157)
- `public boolean shouldRiderSit() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L383](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L383)
- `public byte getTrainStateData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L704](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L704)
- `public byte getVehicleState(TrainStateType type) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L713](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L713)
- `public Entity getControllingPassenger() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L376](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L376)
- `public EntityVehicleBase(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.vehicle);`; [source L118](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L118)
- `public final void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L233](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L233)
- `public float getMoveDir() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L613](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L613)
- `public float getRoll() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L512](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L512)
- `public float getRollsignAnimation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L570](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L570)
- `public float getSeatRotation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L583](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L583)
- `public float getVehicleYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L693](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L693)
- `public Formation getFormation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L698](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L698)
- `public int getBrightnessForRender() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L682](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L682)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L664](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L664)
- `public ResourceState<T> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L647](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L647)
- `public String getName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L642](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L642)
- `public Vec3 getRiderPos(Entity passenger) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L470](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L470)
- `public VehicleNGTO getNGTO() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L727](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L727)
- `public void addEntityCrashInfo(net.minecraft.crash.CrashReportCategory category) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L754](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L754)
- `public void applyOrientationToEntity(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L481](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L481)
- `public void fixRiderPosOnDismount(Entity passenger, Entity ridingEntity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L401](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L401)
- `public void onRemovedFromWorld() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L732](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L732)
- `public void setDead() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L215](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L215)
- `public void setFloor(EntityFloor par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L209](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L209)
- `public void setPositionAndRotationDirect(double x, double y, double z, float yaw, float pitch, int par6, boolean par10, long serverTick) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L493](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L493)
- `public void setPositionAndRotationDirect(double x, double y, double z, float yaw, float pitch, int posRotationIncrements, boolean teleport) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L488](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L488)
- `public void setRollAndSpeed(float speed, float roll) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L507](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L507)
- `public void setRollsignAnimation(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L575](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L575)
- `public void setTrainStateData(int id, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L709](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L709)
- `public void setVehicleState(TrainStateType type, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L717](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L717)
- `public void setVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L522](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L522)
- `public void syncData() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L205](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L205)
- `public void syncVehicleState(TrainStateType type, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L723](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L723)
- `public void updatePassenger(Entity passenger) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L453](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L453)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L652](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L652)

#### `TileEntityMachineBase`

- Java type: `jp.ngt.rtm.block.tileentity.TileEntityMachineBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.block.tileentity);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract ResourceType getSubType();` - call kind: **instance**; no importPackage needed on an existing instance; [source L146](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L146)
- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L117](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L117)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L142](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L142)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L111](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L111)
- `public float getPitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L89](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L89)
- `public float getRotationX() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L155](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L155)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L137](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L137)
- `public NBTTagCompound writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L61](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L61)
- `public ResourceState<ModelSetMachine> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L123)
- `public TileEntityMachineBase() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.block.tileentity);`; [source L47](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L47)
- `public Vec3 getNormal(float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L93](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L93)
- `public void addInfoToCrashReport(net.minecraft.crash.CrashReportCategory reportCategory) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L149](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L149)
- `public void onActivate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L103](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L103)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L52)
- `public void setRotation(EntityPlayer player, float rotationInterval, boolean synch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L166](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L166)
- `public void setRotation(float par1, boolean synch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L83](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L83)
- `public void setRotationXYZS(float x, float y, float z, float s, boolean sync) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L160)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L69](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L69)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L128](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L128)

### GUI

#### `GuiIngameCustom`

- Java type: `jp.ngt.rtm.gui.GuiIngameCustom`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.gui);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public GuiIngameCustom(Minecraft par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.gui);`; [source L51](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L51)
- `public int getBrake(EntityTrainBase train) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L203](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L203)
- `public int getHeight() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L195](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L195)
- `public int getSpeed(EntityVehicleBase train) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L199](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L199)
- `public int getWidth() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L191](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L191)
- `public int getWorldTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L207](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L207)
- `public String getTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L211](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L211)
- `public void drawMeter(int startX, int startY, int size, int u, int v, float rotation, int texSize) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L297](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L297)
- `public void drawRectangle(int startX, int startY, int offsetX, int offsetY, int w, int h, int u, int v, int texSize) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L282](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L282)
- `public void drawRectangle(int x, int y, int u, int v, int w, int h, int texSize) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L278](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L278)
- `public void drawTexturedModalRect(int x, int y, int u, int v, int w, int h) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L274](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L274)
- `public void onRenderGui(RenderGameOverlayEvent.Pre event) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L57)

### ModelSet

#### `ModelSetBase`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public CollisionObj getCollisionObj() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L105](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L105)
- `public ModelSetBase() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L47](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L47)
- `public ModelSetBase(T par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L51](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L51)
- `public T getConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L86](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L86)
- `public void addColFace(String partsName, ColFace face, byte status) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L95)
- `public void constructOnClient() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L64](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L64)
- `public void constructOnServer() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L56)
- `public void finishConstruct() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L79](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L79)
- `public void renderModelInGui(Minecraft mc) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L91](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L91)

#### `ModelSetRail`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetRail`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public CollisionObj getCollisionObj() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L67)
- `public ModelSetRail() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L29](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L29)
- `public ModelSetRail(RailConfig par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L33](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L33)
- `public RailConfig getDummyConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L54](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L54)
- `public void constructOnClient() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L39](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L39)
- `public void renderModelInGui(Minecraft par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L60](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L60)

#### `ModelSetVehicleBase`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetVehicleBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ModelSetVehicleBase() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L37](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L37)
- `public ModelSetVehicleBase(T par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L41)
- `public T getConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L73](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L73)
- `public void constructOnClient() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L52)
- `public void constructOnServer() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L46)
- `public void renderModelInGui(Minecraft par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L79](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L79)

### NGTLib math types

#### `Vec3`

- Java type: `jp.ngt.ngtlib.math.Vec3`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.ngtlib.math);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L179](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L179)
- `public double dotProduct(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L150](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L150)
- `public double getAngle(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L191](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L191)
- `public double getAngleCos(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L195](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L195)
- `public double getX() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L41)
- `public double getY() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L45](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L45)
- `public double getZ() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L49)
- `public double length() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L53](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L53)
- `public double lengthSq(double px, double py, double pz) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L62](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L62)
- `public float getAngle360(Vec3 vec, Vec3 normal) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L208](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L208)
- `public float getPitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L173](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L173)
- `public float getYaw() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L166](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L166)
- `public Vec3 add(double x, double y, double z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L120](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L120)
- `public Vec3 add(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L124](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L124)
- `public Vec3 crossProduct(Vec3 par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L139)
- `public Vec3 multi(double num) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L132)
- `public Vec3 normalize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L154](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L154)
- `public Vec3 rotateAroundVec(Vec3 axis, float rotation) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L109](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L109)
- `public Vec3 rotateAroundX(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L72](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L72)
- `public Vec3 rotateAroundY(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L85](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L85)
- `public Vec3 rotateAroundZ(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L98](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L98)
- `public Vec3 sub(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L128](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L128)
- `public Vec3(double x, double y, double z) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.ngtlib.math);`; [source L31](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L31)

### Rail

#### `RailMap`

- Java type: `jp.ngt.rtm.rail.util.RailMap`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail.util);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract double getLength();` - call kind: **instance**; no importPackage needed on an existing instance; [source L59](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L59)
- `public abstract double getRailHeight(int split, int index);` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L75)
- `public abstract double[] getRailPos(int split, int index);` - call kind: **instance**; no importPackage needed on an existing instance; [source L68](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L68)
- `public abstract float getRailPitch(int split, int index);` - call kind: **instance**; no importPackage needed on an existing instance; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L95)
- `public abstract float getRailRoll(int split, int index);` - call kind: **instance**; no importPackage needed on an existing instance; [source L97](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L97)
- `public abstract float getRailYaw(int split, int index);` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L82)
- `public abstract int getNearlestPoint(int split, double x, double z);` - call kind: **instance**; no importPackage needed on an existing instance; [source L61](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L61)
- `public abstract RailPosition getEndRP();` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L57)
- `public abstract RailPosition getStartRP();` - call kind: **instance**; no importPackage needed on an existing instance; [source L55](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L55)
- `public boolean canConnect(RailMap railMap) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L113](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L113)
- `public boolean canPlaceRail(World world, boolean isCreative, ResourceStateRail prop) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L287](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L287)
- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L45](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L45)
- `public List<int[]> getRailBlockList(ResourceStateRail prop, boolean regenerate) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L306](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L306)
- `public RailMap() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L40](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L40)
- `public void breakRail(World world, ResourceStateRail prop, TileEntityLargeRailCore core) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L263](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L263)
- `public void setRail(World world, Block block, int x0, int y0, int z0, ResourceStateRail prop) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L194](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L194)
- `public void showRailProp() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L313](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L313)

#### `RailPosition`

- Java type: `jp.ngt.rtm.rail.util.RailPosition`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail.util);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BlockPos getNeighborBlockPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L176)
- `public boolean checkRSInput(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L172](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L172)
- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L188](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L188)
- `public boolean hasScript() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L183](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L183)
- `public NBTTagCompound writeToNBT() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L122](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L122)
- `public RailDir getDir(RailPosition p1, RailPosition p2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L163](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L163)
- `public RailPosition(int x, int y, int z, int dir, int type) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L50](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L50)
- `public static RailPosition readFromNBT(NBTTagCompound nbt) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L95)
- `public static RailPosition readFromNBT(NBTTagCompound nbt, RailPosition base) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L80](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L80)
- `public void addHeight(double par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L75)
- `public void init() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L69](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L69)
- `public void movePos(int x, int y, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L154](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L154)
- `public void setHeight(byte par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L149](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L149)

#### `TileEntityLargeRailCore`

- Java type: `jp.ngt.rtm.rail.TileEntityLargeRailCore`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AABBInt getRailSize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L317](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L317)
- `public abstract String getRailShapeName();` - call kind: **instance**; no importPackage needed on an existing instance; [source L369](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L369)
- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L293](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L293)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L360](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L360)
- `public boolean isLoaded() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L148](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L148)
- `public byte getPacketType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L180](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L180)
- `public double getMaxRenderDistanceSquared() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L287](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L287)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L160)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L355](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L355)
- `public NBTTagCompound writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L108](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L108)
- `public RailMap getRailMap(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L272](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L272)
- `public RailMap[] getAllRailMaps() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L280](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L280)
- `public RailPosition[] getRailPositions() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L152](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L152)
- `public ResourceStateRail getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L365](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L365)
- `public TileEntityLargeRailCore getRailCore() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L169](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L169)
- `public void addSubRail(ResourceStateRail state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L216](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L216)
- `public void createRailMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L137](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L137)
- `public void invalidate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L192](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L192)
- `public void onChunkUnload() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L185](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L185)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L74)
- `public void readRailStates(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L82)
- `public void replaceRail(ResourceStateRail state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L210](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L210)
- `public void sendPacket() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L174](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L174)
- `public void setPos(int x, int y, int z, int prevX, int prevY, int prevZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L335](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L335)
- `public void setRailPositions(RailPosition[] par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L156](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L156)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L164](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L164)
- `public void setStartPoint(int x, int y, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L131](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L131)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L239](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L239)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L346](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L346)
- `public void writeRailStates(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L115](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L115)

#### `TileEntityLargeRailSwitchCore`

- Java type: `jp.ngt.rtm.rail.TileEntityLargeRailSwitchCore`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AABBInt getRailSize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L141](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L141)
- `public byte getPacketType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L89](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L89)
- `public RailMap getRailMap(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L110](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L110)
- `public RailMapSwitch[] getAllRailMaps() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L124](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L124)
- `public String getRailShapeName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L158](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L158)
- `public SwitchType getSwitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L81](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L81)
- `public TileEntityLargeRailSwitchCore() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail);`; [source L35](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L35)
- `public void createRailMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L75)
- `public void onBlockChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L102](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L102)
- `public void setRailPositions(RailPosition[] par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L69](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L69)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L94](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L94)

### Renderer and model parts

#### `ActionParts`

- Java type: `jp.ngt.rtm.render.ActionParts`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ActionParts(ActionType par1, String... par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L32](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ActionParts.java#L32)
- `public boolean ignoreMatId(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L100](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ActionParts.java#L100)
- `public void init(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L38](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ActionParts.java#L38)
- `public void render(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L63](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ActionParts.java#L63)

#### `BasicPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L32](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L32)
- `public void init(MS par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L37)
- `public void render(T entity, RenderPass pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L49)
- `public World getWorld(T entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L58](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L58)

#### `BasicRailPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicRailPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public void init(ModelSetRail par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L25](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicRailPartsRenderer.java#L25)

#### `BasicSignalPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicSignalPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicSignalPartsRenderer(SignalConfig cfg, String... args) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L35](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L35)
- `public void init(ModelSetSignal par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L41)
- `public void render(TileEntity entity, RenderPass pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L46)

#### `BasicVehiclePartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicVehiclePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicVehiclePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L41)
- `public void init(ModelSetVehicleBase par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L46)
- `public void render(Entity entity, RenderPass pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L91](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L91)

#### `EntityPartsRenderer`

- Java type: `jp.ngt.rtm.render.EntityPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean onGround(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L54](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L54)
- `public double getX(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L42)
- `public double getY(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L46)
- `public double getZ(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L50)
- `public EntityPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L25](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L25)
- `public float getYaw(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L38](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L38)
- `public int getTick(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L29)
- `public World getWorld(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L34)

#### `FirearmPartsRenderer`

- Java type: `jp.ngt.rtm.render.FirearmPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public FirearmPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L23](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/FirearmPartsRenderer.java#L23)

#### `MachinePartsRenderer`

- Java type: `jp.ngt.rtm.render.MachinePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public double[] getLightPos(TileEntity par1, float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L110](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L110)
- `public float getMovingCount(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L34)
- `public float getPitch(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L80](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L80)
- `public float getYaw(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L88](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L88)
- `public int getLightState(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L53](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L53)
- `public int getLodState(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L66](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L66)
- `public int getTick(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L76)
- `public MachinePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L30](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L30)
- `public static Vec3 rotateVec(Vec3 vec, int dir, float pitch, float yaw) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L129](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L129)
- `public Vector3f getNormal(TileEntity par1, float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L98](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L98)

#### `MechanismPartsRenderer`

- Java type: `jp.ngt.rtm.render.MechanismPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isPowered(TileEntityMechanism entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L40](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MechanismPartsRenderer.java#L40)
- `public float getRotation(TileEntityMechanism entity, Axis axis) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L26](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MechanismPartsRenderer.java#L26)
- `public MechanismPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L22](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/MechanismPartsRenderer.java#L22)

#### `ModelObject`

- Java type: `jp.ngt.rtm.render.ModelObject`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public Material[] getMaterials(Map<String, String> map, boolean objMtlCompatibilityMode) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L279](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L279)
- `public ModelObject(IModelNGT par1, TextureSet[] par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L102](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L102)
- `public ModelObject(IModelNGT par1, TextureSet[] par2, PartsRenderer<?, ?> par3) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L111](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L111)
- `public ModelObject(ModelSource par1, ModelSetBase par2, PartsRenderer par3, Object... args) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L57](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L57)
- `public static ModelObject getDummy() {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L120](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L120)
- `public void postRender() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L230](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L230)
- `public void preRender() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L220](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L220)
- `public void render(Object entity, ModelConfig cfg, int pass, float partialTick) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L158](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L158)
- `public void renderWithTexture(Object entity, RenderPass pass, float partialTick) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L236](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/ModelObject.java#L236)

#### `NPCPartsRenderer`

- Java type: `jp.ngt.rtm.render.NPCPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean aimedBow(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L218](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L218)
- `public boolean isRiding(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L225](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L225)
- `public boolean isSneak(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L255](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L255)
- `public float getDeathMaxRotation(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L341](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L341)
- `public float getRendererArg1(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L264](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L264)
- `public float getRendererArg2(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L271](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L271)
- `public float getRendererArg3(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L278](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L278)
- `public float getRendererArg4(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L285](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L285)
- `public float getRendererArg5(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L301](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L301)
- `public float getSwingProgress(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L251](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L251)
- `public float handleRotationFloat(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L337](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L337)
- `public float interpolateRotation(float par1, float par2, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L305](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L305)
- `public int heldItemLeft(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L233](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L233)
- `public int heldItemRight(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L241](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L241)
- `public NPCPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L47](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L47)
- `public void init(ModelSetNPC par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L52)
- `public void rotateAndRender(Parts parts, float x, float y, float z, float rotationX, float rotationY, float rotationZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L56)
- `public void rotateCorpse(EntityLivingBase entity, float p_77043_2_, float yaw, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L325](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L325)
- `public void setRotationAngles(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L67)
- `public void setupRotateCorpse(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L319](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L319)

#### `OrnamentPartsRenderer`

- Java type: `jp.ngt.rtm.render.OrnamentPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public OrnamentPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L20](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/OrnamentPartsRenderer.java#L20)

#### `Parts`

- Java type: `jp.ngt.rtm.render.Parts`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean containsName(String name) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L57)
- `public boolean ignoreMatId(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L94](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L94)
- `public GroupObject[] getObjects(IModelNGT model) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L42)
- `public Parts(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L34](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L34)
- `public void ignoreCollision(boolean par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L98](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L98)
- `public void init(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L38](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L38)
- `public void render(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L61](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/Parts.java#L61)

#### `PartsRenderer`

- Java type: `jp.ngt.rtm.render.PartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract World getWorld(T entity);` - call kind: **instance**; no importPackage needed on an existing instance; [source L440](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L440)
- `public boolean shouldRenderOutline(Object entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L221](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L221)
- `public float sigmoid(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L230](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L230)
- `public int getColor(T entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L442](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L442)
- `public int getMCHour() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L254](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L254)
- `public int getMCMinute() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L259](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L259)
- `public int getMCTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L250](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L250)
- `public int getStackSize(ItemStack stack) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L459](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L459)
- `public int getSystemHour() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L272](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L272)
- `public int getSystemMillisecond() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L284](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L284)
- `public int getSystemMinute() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L276](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L276)
- `public int getSystemSecond() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L280](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L280)
- `public int getSystemTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L264](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L264)
- `public ItemStack getInventoryItem(T entity, int slotIndex) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L449](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L449)
- `public long getSystemTimeMillis() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L268](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L268)
- `public Object getData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L288](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L288)
- `public Parts registerParts(Parts par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L97](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L97)
- `public PartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L66](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L66)
- `public ScriptEngine getScript() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L73](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L73)
- `public static boolean validPath(String par1) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L485](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L485)
- `public static Vector3f getViewerVec(double x, double y, double z) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L299](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L299)
- `public static void renderLightEffectS(Vector3f normal, double x, double y, double z, float rL, float rS, float length, int color, int type, boolean reverse) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L337](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L337)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L225](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L225)
- `public void bindTexture(ResourceLocation texture) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L436](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L436)
- `public void debug(String msg, Object... args) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L481](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L481)
- `public void init(MS par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L107](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L107)
- `public void playSound(T entity, String name, double posX, double posY, double posZ, float volume, float pitch, boolean distanceDelay) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L477](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L477)
- `public void postRender(T t, boolean smoothing, boolean culling, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L123)
- `public void preRender(T t, boolean smoothing, boolean culling, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L120](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L120)
- `public void render(T t, RenderPass pass, float partialTick) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L182](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L182)
- `public void renderItem(T entity, ItemStack stack) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L463](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L463)
- `public void renderLightEffect(Vector3f normal, double[] pos, float rL, float rS, float length, int color, int type, boolean reverse) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L307](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L307)
- `public void rotate(float angle, char axis, float x, float y, float z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L234](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L234)
- `public void setData(int id, Object value) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L295](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L295)
- `public void setScript(ScriptEngine se, ResourceLocation rl) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L69](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L69)
- `public void spawnParticle(T entity, String name, double posX, double posY, double posZ, double speedX, double speedY, double speedZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L472](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L472)

#### `RailPartsRenderer`

- Java type: `jp.ngt.rtm.render.RailPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public RailPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L33](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L33)

#### `RailPartsRenderer2`

- Java type: `jp.ngt.rtm.render.RailPartsRenderer2`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public RailPartsRenderer2(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L44](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRenderer2.java#L44)
- `public void renderRail(TileEntityLargeRailCore tileEntity, int index, double par2, double par4, double par6, float par8) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRenderer2.java#L52)
- `public void renderStaticParts(TileEntityLargeRailCore rail, double par2, double par4, double par6) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L59](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRenderer2.java#L59)

#### `RailPartsRendererBase`

- Java type: `jp.ngt.rtm.render.RailPartsRendererBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isSwitchRail(TileEntityLargeRailCore tileEntity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L306](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L306)
- `public int getBrightness(World world, int x, int y, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L247](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L247)
- `public ModelObject getModelObject() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L342](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L342)
- `public RailPartsRendererBase(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L46)
- `public String[] getAllObjNames() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L297](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L297)
- `public void init(ModelSetRail par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L51](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L51)
- `public void renderRail(TileEntityLargeRailCore tileEntity, int index, double par2, double par4, double par6, float par8) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L58](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L58)
- `public void renderRailMapStatic(TileEntityLargeRailSwitchCore tileEntity, RailMap rm, int max, int startIndex, int endIndex, Parts... pArray) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L310](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L310)
- `public void renderStaticParts(TileEntityLargeRailCore rail, double par2, double par4, double par6) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L99)
- `public void setBrightness(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L346](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/RailPartsRendererBase.java#L346)

#### `SignalPartsRenderer`

- Java type: `jp.ngt.rtm.render.SignalPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public Block getBlock(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L56)
- `public boolean isOpaqueCube(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L63](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L63)
- `public float getBlockDirection(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L35)
- `public float getRotation(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L42)
- `public int getSignal(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L49)
- `public int getTick(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L31](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L31)
- `public SignalPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L27](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L27)

#### `TileEntityPartsRenderer`

- Java type: `jp.ngt.rtm.render.TileEntityPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public int getMetadata(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L29)
- `public int getX(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L38](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L38)
- `public int getY(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L42)
- `public int getZ(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L46)
- `public TileEntityPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L25](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L25)
- `public World getWorld(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L34)

#### `VehiclePartsRenderer`

- Java type: `jp.ngt.rtm.render.VehiclePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isRidden(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L127](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L127)
- `public float getDoorMovementL(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L80](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L80)
- `public float getDoorMovementR(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L76)
- `public float getPantographMovementBack(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L100](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L100)
- `public float getPantographMovementFront(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L96)
- `public float getPlayerYaw(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L116](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L116)
- `public float getWheelRotationL(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L54](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L54)
- `public float getWheelRotationR(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L50)
- `public VehiclePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L33](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L33)
- `public void init(ModelSetVehicleBase par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L46)

#### `WirePartsRenderer`

- Java type: `jp.ngt.rtm.render.WirePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public void renderWire(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, RenderPass pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L47](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L47)
- `public void renderWireDeflection(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, int pass, @Nullable Parts parts) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L157](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L157)
- `public void renderWireStraight(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, int pass, @Nullable Parts parts) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L86](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L86)
- `public WirePartsRenderer(boolean par1, String... par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L41)
- `public WirePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L35](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L35)

### Server ScriptExecuter

#### `ScriptExecuter`

- Java type: `jp.ngt.rtm.modelpack.ScriptExecuter`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BlockPos getPosition() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L86](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L86)
- `public boolean canUseCommand(int permLevel, String commandName) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L81](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L81)
- `public boolean sendCommandFeedback() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L120](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L120)
- `public Entity getCommandSenderEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L112](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L112)
- `public ITextComponent getDisplayName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L76)
- `public MinecraftServer getServer() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L129](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L129)
- `public String getName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L71](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L71)
- `public Vec3d getPositionVector() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L91](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L91)
- `public void execCommand(String command) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L52)
- `public void execScript(IResourceSelector selector) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L46)
- `public void fireBullet(World world, Entity shooter, String type, double posX, double posY, double posZ, double speedX, double speedY, double speedZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L65](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L65)
- `public void setCommandStat(Type type, int amount) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L125](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L125)
- `public World getEntityWorld() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L102](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L102)

### Sound updaters

#### `SoundUpdaterTrain`

- Java type: `jp.ngt.rtm.sound.SoundUpdaterTrain`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.sound);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isComplessorActive() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L133](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L133)
- `public byte getState(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L129](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L129)
- `public float getMaxSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L120](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L120)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L116](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L116)
- `public int complessorCount() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L137](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L137)
- `public int getNotch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L124](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L124)
- `public SoundUpdaterTrain(SoundHandler par1, EntityTrainBase par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.sound);`; [source L37](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L37)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L42)

#### `SoundUpdaterVehicle`

- Java type: `jp.ngt.rtm.sound.SoundUpdaterVehicle`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.sound);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean inTunnel() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L99)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L95](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L95)
- `public Object getData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L176)
- `public SoundUpdaterVehicle(SoundHandler par1, T par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.sound);`; [source L44](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L44)
- `public T getEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L191](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L191)
- `public void onModelChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L171](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L171)
- `public void playSound(String domain, String path, float volume, float pitch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L114](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L114)
- `public void playSound(String domain, String path, float volume, float pitch, boolean repeat) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L119](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L119)
- `public void setData(int id, Object value) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L181](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L181)
- `public void stopAllSounds() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L146](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L146)
- `public void stopSound(String domain, String path) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L138](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L138)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L50)

### ResourceState and DataMap

#### `DataMap`

- Java type: `jp.ngt.rtm.modelpack.state.DataMap`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean contains(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L154](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L154)
- `public boolean getBoolean(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L280](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L280)
- `public boolean set(String key, String value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L179](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L179)
- `public double getDouble(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L265](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L265)
- `public int getHex(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L322](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L322)
- `public int getInt(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L251](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L251)
- `public Map<String, DataEntry> getEntries() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L200](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L200)
- `public NBTTagCompound writeToNBT() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L67)
- `public static String[][] convertArg(String par1) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`; [source L231](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L231)
- `public static void receivePacket(String msg, PacketNotice packet, World world, boolean onClient) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`; [source L121](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L121)
- `public String getArg() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L204](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L204)
- `public String getString(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L294](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L294)
- `public Vec3 getVec(String key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L308](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L308)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L54](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L54)
- `public void setArg(String par1, boolean overwrite) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L222](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L222)
- `public void setBoolean(String key, boolean value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L290](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L290)
- `public void setDouble(String key, double value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L276](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L276)
- `public void setEntity(Object par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L46](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L46)
- `public void setFormatter(DataFormatter formatter) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L50)
- `public void setHex(String key, int value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L332](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L332)
- `public void setInt(String key, int value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L261](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L261)
- `public void setString(String key, String value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L304](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L304)
- `public void setVec(String key, Vec3 value, int flag) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L318](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.java#L318)

#### `ResourceState`

- Java type: `jp.ngt.rtm.modelpack.state.ResourceState`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public DataMap getDataMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L112](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L112)
- `public NBTTagCompound writeToNBT() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L57)
- `public ResourceState(ResourceType type, @Nullable Object entity) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`; [source L42](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L42)
- `public String getArg() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L79](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L79)
- `public String getName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L67)
- `public String getResourceName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L87](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L87)
- `public T getResourceSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L102](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L102)
- `public void addExclusionParts(String... names) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L126](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L126)
- `public void applyCollison(Entity target, Entity myself, AxisAlignedBB playerAABB, List<AxisAlignedBB> list) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L117](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L117)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L48](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L48)
- `public void removeExclusionParts(String... names) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L134](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L134)
- `public void setArg(String par1, boolean overwrite) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L83](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L83)
- `public void setName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L72](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L72)
- `public void setResourceName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L91](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L91)
- `public void setResourceToDefault() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L98](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L98)

### Wire and Signal

#### `Connection`

- Java type: `jp.ngt.rtm.electric.Connection`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L207](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L207)
- `public boolean isAvailable(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L172](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L172)
- `public Connection() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L41](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L41)
- `public Connection(boolean b, int x2, int y2, int z2, ConnectionType type2, ResourceState par6) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L44](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L44)
- `public EntityPlayer getPlayer(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L160)
- `public int hashCode() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L218](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L218)
- `public IProvideElectricity getIProvideElectricity(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L150](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L150)
- `public ResourceState<ModelSetWire> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L125](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L125)
- `public static ConnectionType getType(int par1) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L244](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L244)
- `public static List<Connection> readListFromNBT(NBTTagCompound nbt) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L56](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L56)
- `public static void writeListToNBT(NBTTagCompound nbt, List<Connection> list) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L115](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L115)
- `public TileEntityElectricalWiring getElectricalWiring(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L129](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L129)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L68](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L68)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L106](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/Connection.java#L106)

#### `TileEntityElectricalWiring`

- Java type: `jp.ngt.rtm.electric.TileEntityElectricalWiring`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isBlockTile() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L393](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L393)
- `public boolean onRightClick(EntityPlayer player) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L245](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L245)
- `public boolean setConnectionTo(int x, int y, int z, ConnectionType type, ResourceState state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L101](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L101)
- `public jp.ngt.ngtlib.math.Vec3 getWirePos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L94](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L94)
- `public List<Connection> getConnnectionList() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L90](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L90)
- `public NBTTagCompound writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L69](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L69)
- `public static ResourceState getWireType(EntityPlayer player) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L234](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L234)
- `public static TileEntityElectricalWiring getWireEntity(World world, int x, int y, int z) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L384](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L384)
- `public void onBlockBreaked() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L400](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L400)
- `public void onGetElectricity(int x, int y, int z, int level, int counter) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L167](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L167)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L47](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L47)
- `public void sendPacket() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L407](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L407)
- `public void setPos(int x, int y, int z, int prevX, int prevY, int prevZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L419](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L419)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L202](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L202)

#### `TileEntitySignal`

- Java type: `jp.ngt.rtm.electric.TileEntitySignal`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L166](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L166)
- `public Block getRenderBlock() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L142](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L142)
- `public boolean closeGui(ResourceState par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L188](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L188)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L160)
- `public float getBlockDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L128](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L128)
- `public int getElectricity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L96)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L133](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L133)
- `public int[] getSelectorPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L183](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L183)
- `public NBTTagCompound writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L66](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L66)
- `public ResourceStateWithBlock<ModelSetSignal> getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L193](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L193)
- `public TileEntity getOrigTileEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L123)
- `public TileEntitySignal() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L44](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L44)
- `public void addInfoToCrashReport(net.minecraft.crash.CrashReportCategory reportCategory) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L198](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L198)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L49)
- `public void setElectricity(int x, int y, int z, int level) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L101](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L101)
- `public void setOrigBlock() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L146](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L146)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L138](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L138)
- `public void setSignalProperty(String name, Block par1, int par2, EntityPlayer player, TileEntity tile) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L113](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L113)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L82)
- `public void updateResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L175](https://github.com/ringo-1234/AppleExtended/blob/425f08edd149965fce7b163ab68db7629cdb4d9c/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L175)

## KaizPatchX - Minecraft 1.7.10

### Entity and TileEntity

#### `EntityInstalledObject`

- Java type: `jp.ngt.rtm.entity.EntityInstalledObject`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean attackEntityFrom(DamageSource par1, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L106](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L106)
- `public boolean canBeCollidedWith() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L87](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L87)
- `public boolean canBePushed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L82)
- `public boolean closeGui(String par1, ResourceState par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L181](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L181)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L40](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L40)
- `public EntityInstalledObject(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity);`; [source L33](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L33)
- `public int[] getPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L176)
- `public ItemStack getPickedResult(MovingObjectPosition target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L194](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L194)
- `public ModelSetMachine getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L146](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L146)
- `public ResourceState getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L187](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L187)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L165](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L165)
- `public String getModelType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L160)
- `public void addVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L134](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L134)
- `public void moveEntity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L130](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L130)
- `public void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L97](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L97)
- `public void readSpawnData(ByteBuf additionalData) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L70](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L70)
- `public void setModelName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L170](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L170)
- `public void setPositionAndRotation2(double x, double y, double z, float yaw, float pitch, int p_70056_9_) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L139)
- `public void writeSpawnData(ByteBuf buffer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/EntityInstalledObject.java#L75)

#### `EntityNPC`

- Java type: `jp.ngt.rtm.entity.npc.EntityNPC`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.npc);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean attackEntityAsMob(Entity target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L240](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L240)
- `public boolean attackEntityFrom(DamageSource damageSource, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L227](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L227)
- `public boolean closeGui(String par1, ResourceState par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L396](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L396)
- `public boolean interact(EntityPlayer player) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L289](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L289)
- `public boolean isAIEnabled() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L105](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L105)
- `public boolean isMotorman() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L405](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L405)
- `public boolean isUsingItem() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L296](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L296)
- `public double getYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L317](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L317)
- `public EntityAgeable createChild(EntityAgeable entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L110](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L110)
- `public EntityBullet getBullet(GunType type) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L418](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L418)
- `public EntityNPC(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.npc);`; [source L46](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L46)
- `public EntityNPC(World world, EntityPlayer player) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.npc);`; [source L54](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L54)
- `public int getItemUseCount() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L304](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L304)
- `public int getTotalArmorValue() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L327](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L327)
- `public int[] getPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L391](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L391)
- `public ItemStack func_130225_q(int index) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L356](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L356)
- `public ItemStack getEquipmentInSlot(int index) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L332](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L332)
- `public ItemStack getHeldItem() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L337](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L337)
- `public ItemStack getPickedResult(MovingObjectPosition target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L426](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L426)
- `public ItemStack[] getLastActiveItems() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L351](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L351)
- `public ModelSetNPC getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L378](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L378)
- `public ResourceState getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L401](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L401)
- `public Role getRole() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L197](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L197)
- `public String getMenu() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L308](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L308)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L366](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L366)
- `public String getModelType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L361](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L361)
- `public void attackEntityWithRangedAttack(EntityLivingBase target, float strength) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L278](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L278)
- `public void entityInit() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L74)
- `public void onDeath(DamageSource source) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L216](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L216)
- `public void onInventoryChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L409](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L409)
- `public void onLivingUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L176)
- `public void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L139)
- `public void readEntityFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L92](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L92)
- `public void setCurrentItemOrArmor(int index, ItemStack item) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L342](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L342)
- `public void setMenu(String s) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L312](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L312)
- `public void setModelName(String name) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L371](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L371)
- `public void setUseItem(boolean par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L300](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L300)
- `public void writeEntityToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/npc/EntityNPC.java#L82)

#### `EntityTrainBase`

- Java type: `jp.ngt.rtm.entity.train.EntityTrainBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.train);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AxisAlignedBB getCollisionBox(Entity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L124](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L124)
- `public boolean addNotch(Entity driver, int par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1020](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1020)
- `public boolean attackEntityFrom(DamageSource par1, float par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L670](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L670)
- `public boolean existBogies() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L878](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L878)
- `public boolean inConnectableRange(EntityTrainBase par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L641](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L641)
- `public boolean interactFirst(EntityPlayer player) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L763](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L763)
- `public boolean isChunkLoaderEnable() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1179](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1179)
- `public boolean isControlCar() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L873](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L873)
- `public boolean setNotch(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1032](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1032)
- `public byte getCabDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L976](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L976)
- `public byte getTrainStateData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1098](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1098)
- `public double getDefaultDistanceToConnectedTrain(EntityTrainBase par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L627](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L627)
- `public double getMountedYOffset() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L665](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L665)
- `public EntityBogie getBogie(int bogieId) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L883](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L883)
- `public EntityTrainBase getConnectedTrain(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L906](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L906)
- `public EntityTrainBase(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.train);`; [source L75](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L75)
- `public EntityTrainBase(World world, String s) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.train);`; [source L85](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L85)
- `public float getRollsignAnimation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1132](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1132)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L845](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L845)
- `public Formation getFormation() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L929](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L929)
- `public int getNotch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1013](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1013)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1062](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1062)
- `public int getTrainDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L983](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L983)
- `public ItemStack getPickedResult(MovingObjectPosition target) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L573](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L573)
- `public String getDefaultName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L840](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L840)
- `public String getModelType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L830](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L830)
- `public String getSubType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L835](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L835)
- `public TrainState getTrainState(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1102](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1102)
- `public void addVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L621](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L621)
- `public void connectTrain(EntityBogie par1, EntityBogie par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L807](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L807)
- `public void forceChunkLoading() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1214](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1214)
- `public void forceChunkLoading(int x, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1219](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1219)
- `public void func_145781_i(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1124](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1124)
- `public void moveEntity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L617](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L617)
- `public void onModelChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L782](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L782)
- `public void onVehicleUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L202](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L202)
- `public void setBogie(int id, EntityBogie bogie) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L897](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L897)
- `public void setChunkTicket(Ticket par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1206](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1206)
- `public void setDead() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L186](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L186)
- `public void setEBNotch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1051](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1051)
- `public void setFormation(Formation par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L933](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L933)
- `public void setPositionAndRotation(double x, double y, double z, float yaw, float pitch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L600](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L600)
- `public void setRollsignAnimation(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1137](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1137)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1066](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1066)
- `public void setSignal2(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1077](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1077)
- `public void setSpeed(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L849](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L849)
- `public void setSpeed_NoSync(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L857](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L857)
- `public void setTrainDirection(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L987](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L987)
- `public void setTrainDirection_NoSync(byte par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L995](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L995)
- `public void setTrainStateData(int id, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1106](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1106)
- `public void setTrainStateData_NoSync(int id, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1112](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1112)
- `public void setVelocity(double par1, double par3, double par5) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L613](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L613)
- `public void spawnTrain(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L90](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L90)
- `public void stopTrain(boolean changeSpeed) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L864](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L864)
- `public void syncNotch(int notchInc) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1007](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1007)
- `public void syncTrainStateData(int id, byte data) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L1116](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L1116)
- `public void updateRiderPosition() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L647](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L647)
- `public void updateRoll(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L414](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/train/EntityTrainBase.java#L414)

#### `EntityVehicleBase`

- Java type: `jp.ngt.rtm.entity.vehicle.EntityVehicleBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.entity.vehicle);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract float getSpeed();` - call kind: **instance**; no importPackage needed on an existing instance; [source L328](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L328)
- `public abstract String getDefaultName();` - call kind: **instance**; no importPackage needed on an existing instance; [source L415](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L415)
- `public abstract void setSpeed(float par1);` - call kind: **instance**; no importPackage needed on an existing instance; [source L330](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L330)
- `public AxisAlignedBB getBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L112](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L112)
- `public AxisAlignedBB getCollisionBox(Entity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L117](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L117)
- `public boolean canBeCollidedWith() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L102](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L102)
- `public boolean canBePushed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L131](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L131)
- `public boolean closeGui(String par1, ResourceState par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L406](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L406)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L96)
- `public boolean shouldUseInteriorLight() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L418](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L418)
- `public EntityVehicleBase(World world) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.vehicle);`; [source L82](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L82)
- `public final void onUpdate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L167](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L167)
- `public float getRoll() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L317](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L317)
- `public int getBrightnessForRender(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L436](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L436)
- `public int[] getPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L401](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L401)
- `public ModelSetVehicleBase<T> getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L333](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L333)
- `public ResourceState getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L411](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L411)
- `public static void fixRiderPos(EntityLivingBase entity, Entity vehicle) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.entity.vehicle);`; [source L260](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L260)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L388](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L388)
- `public void setDead() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L158](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L158)
- `public void setFloor(EntityFloor par1)` - call kind: **instance**; no importPackage needed on an existing instance; [source L151](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L151)
- `public void setModelName(String name) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L393](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L393)
- `public void setPositionAndRotation2(double x, double y, double z, float yaw, float pitch, int par6) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L300](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L300)
- `public void setRollAndSpeed(float speed, float roll) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L312](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/entity/vehicle/EntityVehicleBase.java#L312)

#### `TileEntityMachineBase`

- Java type: `jp.ngt.rtm.block.tileentity.TileEntityMachineBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.block.tileentity);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract MachineType getMachineType();` - call kind: **instance**; no importPackage needed on an existing instance; [source L115](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L115)
- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L132)
- `public boolean closeGui(String par1, ResourceState par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L201](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L201)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L119](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L119)
- `public double getMaxRenderDistanceSquared() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L126](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L126)
- `public float getPitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L95](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L95)
- `public int[] getPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L196](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L196)
- `public ModelSetMachine getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L161](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L161)
- `public ResourceState getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L211](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L211)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L181](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L181)
- `public String getModelType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L176)
- `public String getSubType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L206](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L206)
- `public Vec3 getNormal(float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L99)
- `public void onActivate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L109](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L109)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L37)
- `public void setGettingPower(boolean par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L76)
- `public void setModelName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L186](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L186)
- `public void setRotation(EntityPlayer player, float rotationInterval, boolean synch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L85](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L85)
- `public void setRotation(float par1, boolean synch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L91](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L91)
- `public void updateEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L65](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L65)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/block/tileentity/TileEntityMachineBase.java#L57)

### GUI

#### `GuiIngameCustom`

- Java type: `jp.ngt.rtm.gui.GuiIngameCustom`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.gui);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public GuiIngameCustom(Minecraft par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.gui);`; [source L34](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L34)
- `public void drawTexturedModalRect(int p_73729_1_, int p_73729_2_, int p_73729_3_, int p_73729_4_, int p_73729_5_, int p_73729_6_) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L273](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L273)
- `public void onRenderGui(RenderGameOverlayEvent.Pre event) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L39](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/gui/GuiIngameCustom.java#L39)

### ModelSet

#### `ModelSetBase`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract T getDummyConfig();` - call kind: **instance**; no importPackage needed on an existing instance; [source L54](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L54)
- `public boolean isDummy() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L56)
- `public ModelSetBase() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L29)
- `public ModelSetBase(T par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L35)
- `public T getConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetBase.java#L50)

#### `ModelSetRail`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetRail`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ModelSetRail() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L6](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L6)
- `public ModelSetRail(RailConfig par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L10)
- `public RailConfig getDummyConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L15](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRail.java#L15)

#### `ModelSetRailClient`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetRailClient`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ModelSetRailClient() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L26](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRailClient.java#L26)
- `public ModelSetRailClient(RailConfig par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L36](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRailClient.java#L36)
- `public void renderModelInGui(Minecraft par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L80](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRailClient.java#L80)
- `public void renderSelectButton(GuiButtonSelectModel par1, Minecraft par2, int par3, int par4) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L45](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetRailClient.java#L45)

#### `ModelSetVehicleBase`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetVehicleBase`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ModelSetVehicleBase() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L10](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L10)
- `public ModelSetVehicleBase(VehicleBaseConfig par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L16](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L16)
- `public T getConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L23](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBase.java#L23)

#### `ModelSetVehicleBaseClient`

- Java type: `jp.ngt.rtm.modelpack.modelset.ModelSetVehicleBaseClient`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ModelSetVehicleBaseClient() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L39](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBaseClient.java#L39)
- `public ModelSetVehicleBaseClient(VehicleBaseConfig cfg) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.modelset);`; [source L57](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBaseClient.java#L57)
- `public void renderModelInGui(Minecraft par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBaseClient.java#L132)
- `public void renderSelectButton(GuiButtonSelectModel par1, Minecraft par2, int par3, int par4) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L81](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/modelset/ModelSetVehicleBaseClient.java#L81)

### NGTLib math types

#### `Vec3`

- Java type: `jp.ngt.ngtlib.math.Vec3`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.ngtlib.math);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L138](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L138)
- `public double dotProduct(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L119](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L119)
- `public double getAngle(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L146](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L146)
- `public double getAngleCos(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L150](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L150)
- `public double getX() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L27](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L27)
- `public double getY() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L31](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L31)
- `public double getZ() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L35)
- `public double length() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L39](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L39)
- `public double lengthSq(double px, double py, double pz) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L43](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L43)
- `public float getPitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L132)
- `public float getYaw() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L128](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L128)
- `public NGTVec toNGTVec() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L155](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L155)
- `public Vec3 add(double x, double y, double z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L89](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L89)
- `public Vec3 add(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L93](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L93)
- `public Vec3 crossProduct(Vec3 par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L108](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L108)
- `public Vec3 multi(double num) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L101](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L101)
- `public Vec3 normalize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L123)
- `public Vec3 rotateAroundX(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L53](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L53)
- `public Vec3 rotateAroundY(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L66](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L66)
- `public Vec3 rotateAroundZ(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L79](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L79)
- `public Vec3 sub(Vec3 vec) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L97](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L97)
- `public Vec3(double x, double y, double z) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.ngtlib.math);`; [source L17](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/ngtlib/math/Vec3.java#L17)

### Rail

#### `RailMap`

- Java type: `jp.ngt.rtm.rail.util.RailMap`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail.util);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract double getLength();` - call kind: **instance**; no importPackage needed on an existing instance; [source L33](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L33)
- `public abstract double getRailHeight(int paramInt1, int paramInt2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L39](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L39)
- `public abstract double[] getRailPos(int paramInt1, int paramInt2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L37)
- `public abstract float getRailPitch(int paramInt1, int paramInt2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L48](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L48)
- `public abstract float getRailRoll(int paramInt1, int paramInt2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L50)
- `public abstract float getRailYaw(int paramInt1, int paramInt2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L41](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L41)
- `public abstract int getNearlestPoint(int paramInt, double paramDouble1, double paramDouble2);` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L35)
- `public abstract RailPosition getEndRP();` - call kind: **instance**; no importPackage needed on an existing instance; [source L31](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L31)
- `public abstract RailPosition getStartRP();` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L29)
- `public boolean canConnect(RailMap railMap) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L64](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L64)
- `public boolean canPlaceRail(World world, boolean isCreative, RailProperty prop) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L246](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L246)
- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L21](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L21)
- `public final float getCant(int split, int index) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L53](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L53)
- `public final float getRailRotation(int split, int index) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L44](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L44)
- `public List<int[]> getRailBlockList(RailProperty prop) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L264](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L264)
- `public void breakRail(World world, RailProperty prop, TileEntityLargeRailCore core) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L210](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L210)
- `public void setRail(World world, Block block, int x0, int y0, int z0, RailProperty prop) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L145](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L145)
- `public void showRailProp() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L269](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailMap.java#L269)

#### `RailPosition`

- Java type: `jp.ngt.rtm.rail.util.RailPosition`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail.util);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean checkRSInput(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L181](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L181)
- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L192](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L192)
- `public int[] getNeighborPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L185](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L185)
- `public NBTTagCompound writeToNBT() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L132](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L132)
- `public RailDir getDir(RailPosition p1, RailPosition p2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L174](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L174)
- `public RailPosition(int x, int y, int z, byte dir) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L77](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L77)
- `public RailPosition(int x, int y, int z, byte dir, byte type) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L81](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L81)
- `public static RailPosition readFromNBT(NBTTagCompound nbt) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail.util);`; [source L111](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L111)
- `public void addHeight(double par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L106](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L106)
- `public void init() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L100](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L100)
- `public void movePos(int x, int y, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L162](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L162)
- `public void setHeight(byte par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L154](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/util/RailPosition.java#L154)

#### `TileEntityLargeRailCore`

- Java type: `jp.ngt.rtm.rail.TileEntityLargeRailCore`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract String getRailShapeName();` - call kind: **instance**; no importPackage needed on an existing instance; [source L397](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L397)
- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L311](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L311)
- `public boolean isLoaded() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L152](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L152)
- `public double getMaxRenderDistanceSquared() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L305](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L305)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L176](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L176)
- `public int getStaticRenderKey(int index) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L227](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L227)
- `public int[] getRailSize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L343](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L343)
- `public RailMap getRailMap(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L291](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L291)
- `public RailMap[] getAllRailMaps() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L298](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L298)
- `public RailPosition[] getRailPositions() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L156](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L156)
- `public RailProperty getProperty() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L164](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L164)
- `public TileEntityLargeRailCore getRailCore() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L185](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L185)
- `public void addSubRail(RailProperty state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L248](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L248)
- `public void createRailMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L142](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L142)
- `public void ensureRenderCacheCapacity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L216](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L216)
- `public void invalidate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L265](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L265)
- `public void onChunkUnload() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L200](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L200)
- `public void onDataPacket(NetworkManager net, S35PacketUpdateTileEntity pkt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L190](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L190)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L57)
- `public void readRailProperties(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L74)
- `public void replaceRail(RailProperty state) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L239](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L239)
- `public void setPos(int x, int y, int z, int prevX, int prevY, int prevZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L386](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L386)
- `public void setProperty(RailProperty p1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L172](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L172)
- `public void setProperty(String s, Block block, int p3, float p4) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L168](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L168)
- `public void setRailPositions(RailPosition[] par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L160)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L180](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L180)
- `public void setStaticRenderKey(int index, int key) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L233](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L233)
- `public void updateEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L272](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L272)
- `public void writeRailProperties(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L123)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L115](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailCore.java#L115)

#### `TileEntityLargeRailSwitchCore`

- Java type: `jp.ngt.rtm.rail.TileEntityLargeRailSwitchCore`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.rail);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public int[] getRailSize() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L147](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L147)
- `public RailMap getRailMap(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L124](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L124)
- `public RailMapSwitch[] getAllRailMaps() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L138](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L138)
- `public String getRailShapeName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L164](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L164)
- `public SwitchType getSwitch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L96)
- `public TileEntityLargeRailSwitchCore() {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.rail);`; [source L19](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L19)
- `public void createRailMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L90](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L90)
- `public void onBlockChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L115](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L115)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L24](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L24)
- `public void setRailPositions(RailPosition[] par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L84](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L84)
- `public void updateEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L104](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L104)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L71](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/rail/TileEntityLargeRailSwitchCore.java#L71)

### Renderer and model parts

#### `ActionParts`

- Java type: `jp.ngt.rtm.render.ActionParts`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public ActionParts(ActionType par1, String... par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L27](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ActionParts.java#L27)
- `public boolean ignoreMatId(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L86](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ActionParts.java#L86)
- `public void init(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L32](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ActionParts.java#L32)
- `public void render(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ActionParts.java#L56)

#### `BasicPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L18](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L18)
- `public void init(MS par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L23](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L23)
- `public void render(T entity, int pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L32](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L32)
- `public World getWorld(T entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicPartsRenderer.java#L37)

#### `BasicRailPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicRailPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public void init(ModelSetRailClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L11](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicRailPartsRenderer.java#L11)

#### `BasicSignalPartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicSignalPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicSignalPartsRenderer(SignalConfig cfg, String... args) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L23](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L23)
- `public void init(ModelSetSignalClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L29)
- `public void render(TileEntity entity, int pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicSignalPartsRenderer.java#L34)

#### `BasicVehiclePartsRenderer`

- Java type: `jp.ngt.rtm.render.BasicVehiclePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public BasicVehiclePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L29)
- `public void init(ModelSetVehicleBaseClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L34)
- `public void render(Entity entity, int pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/BasicVehiclePartsRenderer.java#L74)

#### `DynamicRailPartsRenderer`

- Java type: `jp.ngt.rtm.render.DynamicRailPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public void init(ModelSetRailClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L43](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/DynamicRailPartsRenderer.java#L43)

#### `EntityPartsRenderer`

- Java type: `jp.ngt.rtm.render.EntityPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public EntityPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L11](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L11)
- `public int getTick(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L15](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L15)
- `public World getWorld(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L20](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/EntityPartsRenderer.java#L20)

#### `MachinePartsRenderer`

- Java type: `jp.ngt.rtm.render.MachinePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public double[] getLightPos(TileEntity par1, float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L94](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L94)
- `public float getMovingCount(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L20](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L20)
- `public float getPitch(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L66](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L66)
- `public float getYaw(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L74)
- `public int getLightState(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L39](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L39)
- `public int getLodState(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L52)
- `public int getTick(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L62](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L62)
- `public MachinePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L16](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L16)
- `public static void rotateVec(Vec3 vec, int dir, float pitch, float yaw) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L108](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L108)
- `public Vector3f getNormal(TileEntity par1, float x, float y, float z, float pitch, float yaw) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L85](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/MachinePartsRenderer.java#L85)

#### `ModelObject`

- Java type: `jp.ngt.rtm.render.ModelObject`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public Material[] getMaterials(Map<String, String> map) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L221](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ModelObject.java#L221)
- `public ModelObject(IModelNGT par1, TextureSet[] par2, ModelSetBase par3) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L94](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ModelObject.java#L94)
- `public void render(Object entity, ModelConfig cfg, int pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L151](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ModelObject.java#L151)
- `public void renderWithTexture(Object entity, int pass, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L199](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/ModelObject.java#L199)

#### `NPCPartsRenderer`

- Java type: `jp.ngt.rtm.render.NPCPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean aimedBow(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L171](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L171)
- `public boolean isRiding(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L178](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L178)
- `public boolean isSneak(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L195](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L195)
- `public float getDeathMaxRotation(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L255](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L255)
- `public float getRendererArg1(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L199](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L199)
- `public float getRendererArg2(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L203](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L203)
- `public float getRendererArg3(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L207](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L207)
- `public float getRendererArg4(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L211](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L211)
- `public float getRendererArg5(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L223](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L223)
- `public float getSwingProgress(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L191](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L191)
- `public float handleRotationFloat(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L251](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L251)
- `public float interpolateRotation(float par1, float par2, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L227](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L227)
- `public int heldItemLeft(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L182](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L182)
- `public int heldItemRight(EntityLivingBase entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L186](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L186)
- `public NPCPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L48](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L48)
- `public void init(ModelSetNPCClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L52](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L52)
- `public void rotateAndRender(Parts parts, float x, float y, float z, float rotationX, float rotationY, float rotationZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L56)
- `public void rotateCorpse(EntityLivingBase entity, float p_77043_2_, float yaw, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L241](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L241)
- `public void setRotationAngles(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L67)
- `public void setupRotateCorpse(EntityLivingBase entity, float partialTicks) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L235](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/NPCPartsRenderer.java#L235)

#### `OrnamentPartsRenderer`

- Java type: `jp.ngt.rtm.render.OrnamentPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public OrnamentPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L6](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/OrnamentPartsRenderer.java#L6)

#### `Parts`

- Java type: `jp.ngt.rtm.render.Parts`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean containsName(String name) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L44](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L44)
- `public boolean ignoreMatId(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L76)
- `public GroupObject[] getObjects(IModelNGT model) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L29)
- `public Parts(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L21](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L21)
- `public void init(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L25](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L25)
- `public void render(PartsRenderer renderer) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L48](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/Parts.java#L48)

#### `PartsRenderer`

- Java type: `jp.ngt.rtm.render.PartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract World getWorld(T entity);` - call kind: **instance**; no importPackage needed on an existing instance; [source L429](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L429)
- `public float sigmoid(float par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L192](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L192)
- `public int getColor(T entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L431](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L431)
- `public int getMCHour() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L226](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L226)
- `public int getMCMinute() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L231](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L231)
- `public int getMCTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L222](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L222)
- `public int getSystemHour() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L247](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L247)
- `public int getSystemMillisecond() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L259](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L259)
- `public int getSystemMinute() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L251](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L251)
- `public int getSystemSecond() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L255](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L255)
- `public int getSystemTime() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L236](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L236)
- `public long getSystemTimeMillis() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L240](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L240)
- `public Object getData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L263](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L263)
- `public Parts registerParts(Parts par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L71](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L71)
- `public PartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L52](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L52)
- `public ScriptEngine getScript() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L59](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L59)
- `public static <R extends PartsRenderer> R getRendererWithScript(ResourceLocation par1, String... args) throws ReflectiveOperationException {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L440](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L440)
- `public static boolean validPath(String par1) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L493](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L493)
- `public static Vector3f getViewerVec(double x, double y, double z) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L274](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L274)
- `public static void renderLightEffectS(Vector3f normal, double x, double y, double z, float rL, float rS, float length, int color, int type, boolean reverse) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L313](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L313)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L188](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L188)
- `public void bindTexture(ResourceLocation texture) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L425](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L425)
- `public void debug(String msg, Object... args) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L489](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L489)
- `public void init(MS par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L81](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L81)
- `public void postRender(T t, boolean smoothing, boolean culling, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L96)
- `public void preRender(T t, boolean smoothing, boolean culling, float par3) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L93](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L93)
- `public void render(T t, int pass, float partialTick) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L162](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L162)
- `public void renderLightEffect(Vector3f normal, double[] pos, float rL, float rS, float length, int color, int type, boolean reverse) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L282](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L282)
- `public void rotate(float angle, char axis, float x, float y, float z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L206](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L206)
- `public void setData(int id, Object value) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L270](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L270)
- `public void setScript(ScriptEngine se, ResourceLocation rl) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L55](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/PartsRenderer.java#L55)

#### `RailPartsRenderer`

- Java type: `jp.ngt.rtm.render.RailPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isSwitchRail(TileEntityLargeRailCore tileEntity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L369](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L369)
- `public double[] getRailRenderOrigin(TileEntityLargeRailCore tileEntity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L234](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L234)
- `public int getBrightness(World world, int x, int y, int z) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L317](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L317)
- `public ModelObject getModelObject() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L402](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L402)
- `public RailPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L35)
- `public String[] getAllObjNames() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L364](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L364)
- `public void init(ModelSetRailClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L43](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L43)
- `public void renderRail(TileEntityLargeRailCore tileEntity, int index, double par2, double par4, double par6, float par8) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L50)
- `public void renderRailMapStatic(TileEntityLargeRailSwitchCore tileEntity, RailMap rm, int max, int startIndex, int endIndex, Parts... pArray) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L373](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L373)
- `public void renderStaticParts(TileEntityLargeRailCore tileEntity, double par2, double par4, double par6) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L106](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L106)
- `public void setBrightness(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L406](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/RailPartsRenderer.java#L406)

#### `SignalPartsRenderer`

- Java type: `jp.ngt.rtm.render.SignalPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public Block getBlock(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L56](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L56)
- `public boolean isOpaqueCube(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L63](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L63)
- `public float getBlockDirection(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L21](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L21)
- `public float getPitch(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L28](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L28)
- `public float getRoll(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L35)
- `public float getRotation(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L42)
- `public int getSignal(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L49)
- `public int getTick(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L17](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L17)
- `public SignalPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L13](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/SignalPartsRenderer.java#L13)

#### `TileEntityPartsRenderer`

- Java type: `jp.ngt.rtm.render.TileEntityPartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public int getMetadata(TileEntity par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L15](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L15)
- `public int getX(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L24](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L24)
- `public int getY(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L28](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L28)
- `public int getZ(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L32](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L32)
- `public TileEntityPartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L11](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L11)
- `public World getWorld(TileEntity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L20](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/TileEntityPartsRenderer.java#L20)

#### `VehiclePartsRenderer`

- Java type: `jp.ngt.rtm.render.VehiclePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public float getDoorMovementL(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L68](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L68)
- `public float getDoorMovementR(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L61](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L61)
- `public float getPantographMovementBack(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L82](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L82)
- `public float getPantographMovementFront(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L75](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L75)
- `public float getWheelRotationL(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L48](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L48)
- `public float getWheelRotationR(Entity entity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L35)
- `public VehiclePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L18](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L18)
- `public void init(ModelSetVehicleBaseClient par1, ModelObject par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L31](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/VehiclePartsRenderer.java#L31)

#### `WirePartsRenderer`

- Java type: `jp.ngt.rtm.render.WirePartsRenderer`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.render);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public void renderWire(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, RenderPass pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L34](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L34)
- `public void renderWireDeflection(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, int pass, @Nullable Parts parts) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L130](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L130)
- `public void renderWireStraight(TileEntityElectricalWiring tileEntity, Connection connection, Vec3 target, float par8, int pass, @Nullable Parts parts) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L62](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L62)
- `public WirePartsRenderer(boolean par1, String... par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L28](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L28)
- `public WirePartsRenderer(String... par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.render);`; [source L22](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/render/WirePartsRenderer.java#L22)

### Server ScriptExecuter

#### `ScriptExecuter`

- Java type: `jp.ngt.rtm.modelpack.ScriptExecuter`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean canCommandSenderUseCommand(int permLevel, String commandName) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L83](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L83)
- `public ChunkCoordinates getPlayerCoordinates() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L88](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L88)
- `public IChatComponent func_145748_c_() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L72](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L72)
- `public String getCommandSenderName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L67](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L67)
- `public void addChatMessage(IChatComponent p_145747_1_) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L77](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L77)
- `public void execCommand(String command) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L35)
- `public void execScript(IModelSelector selector) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L29)
- `public World getEntityWorld() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/ScriptExecuter.java#L57)

### Sound updaters

#### `SoundUpdaterTrain`

- Java type: `jp.ngt.rtm.sound.SoundUpdaterTrain`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.sound);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean isComplessorActive() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L123](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L123)
- `public byte getState(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L119](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L119)
- `public float getMaxSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L109](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L109)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L105](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L105)
- `public int complessorCount() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L127](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L127)
- `public int getNotch() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L114](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L114)
- `public SoundUpdaterTrain(SoundHandler par1, EntityTrainBase par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.sound);`; [source L25](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L25)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L31](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterTrain.java#L31)

#### `SoundUpdaterVehicle`

- Java type: `jp.ngt.rtm.sound.SoundUpdaterVehicle`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.sound);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean inTunnel() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L96](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L96)
- `public Entity getEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L179](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L179)
- `public float getSpeed() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L92](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L92)
- `public Object getData(int id) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L161](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L161)
- `public SoundUpdaterVehicle(SoundHandler par1, EntityVehicleBase par2) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.sound);`; [source L35](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L35)
- `public void onModelChanged() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L157](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L157)
- `public void playSound(String domain, String path, float volume, float pitch) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L110](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L110)
- `public void playSound(String domain, String path, float volume, float pitch, boolean repeat) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L114](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L114)
- `public void setData(int id, Object value) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L172](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L172)
- `public void stopAllSounds() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L138](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L138)
- `public void stopSound(String domain, String path) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L130](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L130)
- `public void update() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L41](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/sound/SoundUpdaterVehicle.java#L41)

### ResourceState and DataMap

#### `DataMap`

- Java type: `jp.ngt.rtm.modelpack.state.DataMap`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `fun clear(flag: Int): Int {` - call kind: **instance**; no importPackage needed on an existing instance; [source L274](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L274)
- `fun contains(key: String) = dataMap.map.containsKey(keyOf(key))` - call kind: **instance**; no importPackage needed on an existing instance; [source L272](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L272)
- `fun contains(key: String) = rootNamespace().contains(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L131](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L131)
- `fun convertArg(par1: String?): Array<Array<String>> {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`; [source L392](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L392)
- `fun getArg() =` - call kind: **instance**; no importPackage needed on an existing instance; [source L218](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L218)
- `fun getArray(key: String) = rootNamespace().getArray(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L245](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L245)
- `fun getArray(key: String): Array<Any> = getList(key).toTypedArray()` - call kind: **instance**; no importPackage needed on an existing instance; [source L312](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L312)
- `fun getBoolean(key: String) = rootNamespace().getBoolean(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L236](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L236)
- `fun getBoolean(key: String): Boolean = getValue<DataEntryBoolean, Boolean>(key, false)` - call kind: **instance**; no importPackage needed on an existing instance; [source L301](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L301)
- `fun getDouble(key: String) = rootNamespace().getDouble(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L234](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L234)
- `fun getDouble(key: String): Double = getValue<DataEntryDouble, Double>(key, 0.0)` - call kind: **instance**; no importPackage needed on an existing instance; [source L299](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L299)
- `fun getEntries(): MutableMap<String, DataEntry<*>> {` - call kind: **instance**; no importPackage needed on an existing instance; [source L212](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L212)
- `fun getHex(key: String) = rootNamespace().getHex(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L242](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L242)
- `fun getHex(key: String): Int = getValue<DataEntryHex, Int>(key, 0)` - call kind: **instance**; no importPackage needed on an existing instance; [source L307](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L307)
- `fun getInt(key: String) = rootNamespace().getInt(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L232](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L232)
- `fun getInt(key: String): Int = getValue<DataEntryInt, Int>(key, 0)` - call kind: **instance**; no importPackage needed on an existing instance; [source L297](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L297)
- `fun getKey(key: String) = keyOf(key).toCompatKey()` - call kind: **instance**; no importPackage needed on an existing instance; [source L270](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L270)
- `fun getList(key: String) = rootNamespace().getList(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L244](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L244)
- `fun getList(key: String): List<Any> =` - call kind: **instance**; no importPackage needed on an existing instance; [source L309](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L309)
- `fun getListElementType(key: String) = rootNamespace().getListElementType(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L246](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L246)
- `fun getListElementType(key: String): DataType? = dataMap.get<DataEntryList>(keyOf(key))?.elementType` - call kind: **instance**; no importPackage needed on an existing instance; [source L313](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L313)
- `fun getNamespacedKey(namespace: String, key: String): String {` - call kind: **instance**; no importPackage needed on an existing instance; [source L370](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L370)
- `fun getString(key: String) = rootNamespace().getString(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L238](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L238)
- `fun getString(key: String): String = getValue<DataEntryString, String>(key, "")` - call kind: **instance**; no importPackage needed on an existing instance; [source L303](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L303)
- `fun getVec(key: String) = rootNamespace().getVec(key)` - call kind: **instance**; no importPackage needed on an existing instance; [source L240](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L240)
- `fun getVec(key: String): Vec3 = getValue<DataEntryVec, Vec3>(key, Vec3.ZERO)` - call kind: **instance**; no importPackage needed on an existing instance; [source L305](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L305)
- `fun namespace(namespace: String) = NamespaceView(this, namespace)` - call kind: **instance**; no importPackage needed on an existing instance; [source L175](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L175)
- `fun of(namespace: String = "", name: String) = DataKey(normalizeNamespace(namespace), name)` - call kind: **instance**; no importPackage needed on an existing instance; [source L351](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L351)
- `fun parseCompatKey(key: String): DataKey {` - call kind: **instance**; no importPackage needed on an existing instance; [source L353](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L353)
- `fun readFromNBT(nbt: NBTTagCompound) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L30](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L30)
- `fun remove(key: String, flag: Int) = dataMap.remove(keyOf(key), flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L284](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L284)
- `fun remove(key: String, flag: Int) = rootNamespace().remove(key, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L159](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L159)
- `fun set(key: String, value: String, flag: Int) = dataMap.set(keyOf(key), value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L286](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L286)
- `fun set(key: String, value: String, flag: Int) = rootNamespace().set(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L186](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L186)
- `fun setArg(par1: String?, overwrite: Boolean) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L221](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L221)
- `fun setArg(par1: String?, overwrite: Boolean, flag: Int) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L225](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L225)
- `fun setArray(key: String, value: Array<*>, dataType: DataType, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L254](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L254)
- `fun setArray(key: String, value: Array<*>, dataType: DataType, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L321](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L321)
- `fun setBoolean(key: String, value: Boolean, flag: Int) = dataMap.set(keyOf(key), DataEntryBoolean(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L302](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L302)
- `fun setBoolean(key: String, value: Boolean, flag: Int) = rootNamespace().setBoolean(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L237](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L237)
- `fun setDouble(key: String, value: Double, flag: Int) = dataMap.set(keyOf(key), DataEntryDouble(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L300](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L300)
- `fun setDouble(key: String, value: Double, flag: Int) = rootNamespace().setDouble(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L235](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L235)
- `fun setEntity(par1: Any?) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L22](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L22)
- `fun setEntry(key: String, value: DataEntry<*>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L139)
- `fun setEntry(namespace: String, key: String, value: DataEntry<*>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L136](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L136)
- `fun setFormatter(formatter: DataFormatter?) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L26](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L26)
- `fun setHex(key: String, value: Int, flag: Int) = dataMap.set(keyOf(key), DataEntryHex(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L308](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L308)
- `fun setHex(key: String, value: Int, flag: Int) = rootNamespace().setHex(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L243](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L243)
- `fun setInt(key: String, value: Int, flag: Int) = dataMap.set(keyOf(key), DataEntryInt(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L298](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L298)
- `fun setInt(key: String, value: Int, flag: Int) = rootNamespace().setInt(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L233](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L233)
- `fun setList(key: String, value: Collection<*>, dataType: DataType, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L248](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L248)
- `fun setList(key: String, value: Collection<*>, dataType: DataType, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L315](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L315)
- `fun setString(key: String, value: String, flag: Int) = dataMap.set(keyOf(key), DataEntryString(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L304](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L304)
- `fun setString(key: String, value: String, flag: Int) = rootNamespace().setString(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L239](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L239)
- `fun setVec(key: String, value: Vec3, flag: Int) = dataMap.set(keyOf(key), DataEntryVec(value, flag))` - call kind: **instance**; no importPackage needed on an existing instance; [source L306](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L306)
- `fun setVec(key: String, value: Vec3, flag: Int) = rootNamespace().setVec(key, value, flag)` - call kind: **instance**; no importPackage needed on an existing instance; [source L241](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L241)
- `fun toCompatKey() = getNamespacedKey(namespace, name)` - call kind: **instance**; no importPackage needed on an existing instance; [source L348](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L348)
- `fun writeToNBT(): NBTTagCompound {` - call kind: **instance**; no importPackage needed on an existing instance; [source L51](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L51)
- `inline fun <reified T> setArray(key: String, value: Array<T>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L257](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L257)
- `inline fun <reified T> setArray(key: String, value: Array<T>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L324](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L324)
- `inline fun <reified T> setList(key: String, value: Collection<T>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L251](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L251)
- `inline fun <reified T> setList(key: String, value: Collection<T>, flag: Int) =` - call kind: **instance**; no importPackage needed on an existing instance; [source L318](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L318)
- `override fun equals(other: Any?): Boolean {` - call kind: **instance**; no importPackage needed on an existing instance; [source L332](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L332)
- `override fun hashCode(): Int {` - call kind: **instance**; no importPackage needed on an existing instance; [source L342](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/DataMap.kt#L342)

#### `ResourceState`

- Java type: `jp.ngt.rtm.modelpack.state.ResourceState`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public DataMap getDataMap() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L65](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L65)
- `public ModelSetBase getResourceSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L61](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L61)
- `public NBTTagCompound writeToNBT() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L29](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L29)
- `public ResourceState(IModelSelector par1) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.modelpack.state);`; [source L17](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L17)
- `public String getArg() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L49](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L49)
- `public String getName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L37)
- `public String getResourceName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L57](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L57)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L22](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L22)
- `public void setArg(String par1, boolean overwrite) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L53](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L53)
- `public void setName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L42](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/modelpack/state/ResourceState.java#L42)

### Wire and Signal

#### `Connection`

- Java type: `jp.ngt.rtm.electric.Connection`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public boolean equals(Object obj) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L189](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L189)
- `public boolean isAvailable(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L154](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L154)
- `public Connection(boolean par0, int par1, int par2, int par3, ConnectionType par4, String par5) {` - call kind: **constructor**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L28](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L28)
- `public EntityPlayer getPlayer(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L142](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L142)
- `public int hashCode() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L200](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L200)
- `public IProvideElectricity getIProvideElectricity(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L117](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L117)
- `public ModelSetWire getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L92](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L92)
- `public static Connection readFromNBT(NBTTagCompound nbt) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L42](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L42)
- `public static ConnectionType getType(int par1) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L228](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L228)
- `public static List<Connection> readListFromNBT(NBTTagCompound nbt) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L37)
- `public static void writeListToNBT(NBTTagCompound nbt, List<Connection> list) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L82](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L82)
- `public TileEntityElectricalWiring getElectricalWiring(World world) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L99)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L73](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/Connection.java#L73)

#### `TileEntityElectricalWiring`

- Java type: `jp.ngt.rtm.electric.TileEntityElectricalWiring`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public abstract Vec3 getWirePos();` - call kind: **instance**; no importPackage needed on an existing instance; [source L74](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L74)
- `public boolean isBlockTile() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L359](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L359)
- `public boolean onRightClick(EntityPlayer player) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L218](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L218)
- `public boolean setConnectionTo(int x, int y, int z, ConnectionType type, String name) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L79](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L79)
- `public List<Connection> getConnectionList() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L70](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L70)
- `public List<Connection> getConnnectionList() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L66](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L66)
- `public Packet getDescriptionPacket() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L373](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L373)
- `public static String getWireType(EntityPlayer player) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L207](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L207)
- `public static TileEntityElectricalWiring getWireEntity(World world, int x, int y, int z) {` - call kind: **static**; importPackage required for short class reference: `importPackage(Packages.jp.ngt.rtm.electric);`; [source L348](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L348)
- `public void invalidate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L174](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L174)
- `public void onBlockBreaked() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L366](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L366)
- `public void onChunkUnload() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L182](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L182)
- `public void onDataPacket(NetworkManager net, S35PacketUpdateTileEntity pkt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L381](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L381)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L33](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L33)
- `public void setPos(int x, int y, int z, int prevX, int prevY, int prevZ) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L387](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L387)
- `public void updateEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L190](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L190)
- `public void validate() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L166](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L166)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L50](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntityElectricalWiring.java#L50)

#### `TileEntitySignal`

- Java type: `jp.ngt.rtm.electric.TileEntitySignal`
- Import when the class is referenced by short name: `importPackage(Packages.jp.ngt.rtm.electric);`
- Existing injected/callback/returned instances do not need an import for instance method calls.

- `public AxisAlignedBB getRenderBoundingBox() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L201](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L201)
- `public Block getRenderBlock()` - call kind: **instance**; no importPackage needed on an existing instance; [source L149](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L149)
- `public boolean closeGui(String par1, ResourceState par2) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L243](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L243)
- `public boolean shouldRenderInPass(int pass) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L188](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L188)
- `public DataFormConfig getDataFormConfig() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L208](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L208)
- `public double getMaxRenderDistanceSquared() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L195](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L195)
- `public float getBlockDirection() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L135](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L135)
- `public int getElectricity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L99](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L99)
- `public int getSignal() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L139](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L139)
- `public int[] getPos() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L238](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L238)
- `public ModelSetSignal getModelSet() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L173](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L173)
- `public ResourceState getResourceState() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L248](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L248)
- `public String getDataFormPermission() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L213](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L213)
- `public String getModelName() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L223](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L223)
- `public String getModelType() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L218](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L218)
- `public TileEntity getOrigTileEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L130](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L130)
- `public void readFromNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L37](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L37)
- `public void setElectricity(int x, int y, int z, int level) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L104](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L104)
- `public void setModelName(String par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L228](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L228)
- `public void setOrigBlock() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L160](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L160)
- `public void setSignal(int par1) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L145](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L145)
- `public void setSignalProperty(String name, Block par1, int par2, EntityPlayer player, TileEntity tileEntity) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L120](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L120)
- `public void updateEntity() {` - call kind: **instance**; no importPackage needed on an existing instance; [source L76](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L76)
- `public void writeToNBT(NBTTagCompound nbt) {` - call kind: **instance**; no importPackage needed on an existing instance; [source L59](https://github.com/Kai-Z-JP/KaizPatchX/blob/4c8eb08fd0e067e31824726afa56c9226521a002/src/main/java/jp/ngt/rtm/electric/TileEntitySignal.java#L59)
