# 介紹
[SQLite][SQLite]是一個開源(MIT Licensed)的關係數據庫(Relational Database)  
[SQLite][SQLite]使用emscripten編譯成Wasm (WebAssembly)，可以經由SQL.js引入SQLite使用  
數據庫由於使用瀏覽器的內存，所有對數據庫作出的改動若沒有導出將會失去  
導出的數據庫文件應為`.sqlite`檔案，當然SQLite可以導入`.sqlite`檔案，這個`.sqlite`檔案應該是一個JavaScript typed array  
`sql.js`可以作為傳統的JS Library使用，如果你正在建設原生(Native)/`node.js`的網站，你可以使用Native Binding去載入`sql.js`  

# 例子參考
如想知道更多可看[例子參考](SQLite/Sample_01.html)，以了解如何在HTML中使用`SQLite`  
`sql.js`已供在`cdnjs`上存取，你可以加上`<script>`來引用相關的JS  
``` HTML
<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.8.0/sql-wasm.js"></script>
```



[SQLite]: https://github.com/sql-js/sql.js/