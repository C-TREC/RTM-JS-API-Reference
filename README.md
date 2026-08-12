# RTM JavaScript API Reference

RealTrainMod 非官方分支的 JavaScript API 原始碼對照資料。

目前涵蓋：

- Minecraft 1.12.2：[ringo-1234/AppleExtended](https://github.com/ringo-1234/AppleExtended)，分析提交 `425f08edd149965fce7b163ab68db7629cdb4d9c`
- Minecraft 1.7.10：[Kai-Z-JP/KaizPatchX](https://github.com/Kai-Z-JP/KaizPatchX)，分析提交 `4c8eb08fd0e067e31824726afa56c9226521a002`

## 內容

- [完整 API 對照手冊](docs/RTM-JS-API-Comparison.md)
- [RTM／NGTLib 相關公開函數簽章（英文 CSV）](data/RTM-JS-public-signatures.csv)
- [RTM／NGTLib 相關公開函數簽章（繁體中文 CSV）](data/RTM-JS-public-signatures.zh-TW.csv)
- [兩個分支內建 JS 的實際呼叫紀錄（英文 CSV）](data/RTM-JS-bundled-observed-calls.csv)
- [兩個分支內建 JS 的實際呼叫紀錄（繁體中文 CSV）](data/RTM-JS-bundled-observed-calls.zh-TW.csv)

公開函數資料包含：

- `call_kind`：`instance`、`static` 或 `constructor`
- `import_package_needed`：是否需要 `importPackage`
- `import_package_statement`：可直接使用的匯入語句
- `java_type`：完整 Java 類別名稱
- `purpose`：函數用途說明
- 原始碼檔案與行號

繁體中文版使用中文欄名，並將 API 分類、呼叫類型、import 判定、判定原因及函數用途翻譯為繁體中文；Java 類別名、函數簽章、程式碼與來源路徑則保留原文，便於直接搜尋原始碼。

## `importPackage` 判定

RTM 注入或傳入的物件不需要 import：

```javascript
renderer.getModelName();
entity.getResourceState();
su.getSpeed();
```

直接使用 Java 類別短名時需要 import：

```javascript
importPackage(Packages.jp.ngt.rtm.render);

var body = new Parts("body");
```

也可以改用 Nashorn 的 `Java.type()`：

```javascript
var Parts = Java.type("jp.ngt.rtm.render.Parts");
var body = new Parts("body");
```

## 範圍說明

兩個分支均使用未提供 `ClassFilter` 的 Nashorn，因此 JS 理論上可以存取執行環境中所有可見 Java 公開 API。本資料聚焦於 RTM 主動呼叫的 JS 回呼、注入物件、回呼參數，以及相關 RTM／NGTLib 類別；不嘗試列出 Minecraft、Forge、LWJGL、JRE 或其他 Mod 的完整公開 API。

## 免責聲明

本倉庫是供開發與研究使用的非官方參考資料，與 RealTrainMod、AppleExtended、KaizPatchX 及其作者沒有官方從屬或認可關係。原始專案的程式碼與名稱權利屬於各自作者，請遵守其授權條款。
