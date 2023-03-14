目前主要正執行的大更新計畫：
1. 規劃擴展 ILRuntime ([HybridCLR](https://github.com/focus-creative-games/hybridclr))。
2. 捨棄原有 Bundle 的熱更新方案 & 捨棄導入 Addressable, 僅保留原有的 CacheResource 並且結合 [YooAsset](https://github.com/tuyoogame/YooAsset) 作為 AssetBundle 跟 Addressable 的替代方案。

已完成的小更新 (小擴展)：
1. UIFrame 製作 UI 時, 指定的 Canvas 將會改為使用自定義名稱的查找方式 (find by name)。
2. GSFrame 分類也會改為自定義名稱方式, 創建 Container。
3. 綁定功能會擴展同名多綁定 (物件中如果同名綁定物件), 將返回物件陣列。