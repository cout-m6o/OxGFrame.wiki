主要計畫：
1. 規劃擴展 ILRuntime ([HybridCLR](https://github.com/focus-creative-games/hybridclr)) 或 [toLua](https://github.com/topameng/tolua) 則一 (目前模塊皆為拆分, 如果要先行導入自行運用也可)。
2. 規劃 AssetBundle 分組式下載 & AssetBundle 如果加載時, 找不到資源會自動請求並且詢問是否下載該資源 (主資源需要詢問, 依賴資源會自動下載)【變相可以不用一次下載下來】(將參考 [YooAsset](https://github.com/orgs/tuyoogame/repositories?q=&type=source&language=&sort=) 跟 [URS](https://github.com/killop/UnityResourceSolution))。

預計小更新 (小擴展)：
1. UIFrame 製作 UI 時, 指定的 Canvas 將會改為使用自定義名稱的查找方式 (find by name)。
2. GSFrame 分類也會改為自定義名稱方式, 創建 Container (如果空字串則預設)。
3. 綁定功能會擴展同名多綁定 (物件中如果同名綁定物件), 將返回物件陣列。