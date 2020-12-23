即時訊息協定（英語：Real-Time Messaging Protocol，縮寫RTMP）也稱即時訊息傳輸協定，是最初由Macromedia為通過網際網路在Flash播放器與一個伺服器之間傳輸串流媒體音訊、影片和資料而開發的一個專有協定。Macromedia後被Adobe Systems收購，該協定也已發布了不完整的規範供公眾使用。

RTMP協定有許多變種：

1. 預設使用TCP埠1935的純粹（plain）協定。 
2. RTMPS，通過一個TLS/SSL連接傳輸RTMP。  
3. RTMPE，使用Adobe自有安全機制加密的RTMP。雖然實現的細節為專有，但該機制使用行業標準的密碼學原函式。  
4. RTMPT，用HTTP封裝以穿透防火牆。RTMPT通常在TCP通訊埠80和443上使用明文請求來繞過大多數的公司流量過濾。封裝的對談中可能攜帶純粹的RTMP、RTMPS或RTMPE封包。    
5. RTMFP, 使用UDP而非TCP的RTMP，取代RTMP Chunk Stream。Adobe Systems開發了安全的即時媒體流協定套件，可以讓終端使用者直接地相互連接（P2P）。  

雖然RTMP的主要動機是成為一個播放Flash影片的協定，但它也用於其他一些應用程式，如Adobe LiveCycle Data Services ES。

[wiki - 即時訊息協定
](https://zh.wikipedia.org/wiki/%E5%AE%9E%E6%97%B6%E6%B6%88%E6%81%AF%E5%8D%8F%E8%AE%AE)