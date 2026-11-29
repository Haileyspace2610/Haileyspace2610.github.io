# 4. 雜物、數字同交通工具大暴走 🚃

<style>
  /* ===== 卡片外框 ===== */
  .card {
    display: flex;
    align-items: stretch;
    gap: 15px;
    background-color: #f9f9f9;
    border-left: 5px solid #2196F3;
    padding: 15px;
    margin-bottom: 25px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
    font-family: system-ui, -apple-system, "Segoe UI", "Noto Sans JP",
                 "Microsoft JhengHei", "PingFang TC", sans-serif;
    line-height: 1.6;
    color: #333;
  }

  /* ===== 左側文字區 ===== */
  .card-content {
    flex: 1 1 auto;
    min-width: 0;
  }

  /* 第 1 行：標題加粗 */
  .card-title {
    font-weight: 700;
    font-size: 1.1em;
    margin-bottom: 4px;
  }

  /* 第 2 行：平假名，普通字體 */
  .card-hiragana {
    font-weight: 400;
    font-size: 12pt;
    line-height: 1.5;
  }

  /* 第 3 行：羅馬音，普通字體，比平假名細 2pt */
  .card-romaji {
    font-weight: 400;
    font-size: 10pt;
    line-height: 1.5;
  }

  /* 第 4、5 行：標籤加粗、內容普通 */
  .card-line {
    margin-top: 4px;
  }

  .card-line strong {
    font-weight: 700;
  }

  /* ===== 右側圖片框 ===== */
  .card-image {
    flex: 0 0 auto;
    width: 160px;
    border-radius: 5px;
    overflow: hidden;
    background-color: #eee;
  }

  .card-image img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
  }

  /* ===== 小螢幕微調 ===== */
  @media (max-width: 480px) {
    .card {
      gap: 10px;
      padding: 12px;
    }

    .card-image {
      width: 100px;
    }
  }
</style>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 76. 自転車が自爆する</div>
    <div class="card-hiragana">じてんしゃがじばくする</div>
    <div class="card-romaji">jitensha ga jibaku suru</div>
    <div class="card-line"><strong>中文意思</strong>：腳踏車自爆了（「自転車じてんしゃ」頭韻接「自爆じばく」）</div>
    <div class="card-line"><strong>使用場合</strong>：腳踏車爆胎或騎車跌倒時。</div>
  </div>
  <div class="card-image">
    <img src="../images/jitensha.jpg" alt="自転車が自爆する情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 77. 車が来るまで待とう</div>
    <div class="card-hiragana">くるまがくるまでまとう</div>
    <div class="card-romaji">kuruma ga kuru made matou</div>
    <div class="card-line"><strong>中文意思</strong>：等到車子來為止吧（「車くるま」諧音「来るまでくるまで」）</div>
    <div class="card-line"><strong>使用場合</strong>：在路邊等計程車或等人開車來接時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kuruma.jpg" alt="車が来るまで待とう情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 78. 電車に出んしゃ</div>
    <div class="card-hiragana">でんしゃにでんしゃ</div>
    <div class="card-romaji">densha ni densha</div>
    <div class="card-line"><strong>中文意思</strong>：不搭這班電車呀（「電車でんしゃ」諧音「出んしゃでんしゃ」）</div>
    <div class="card-line"><strong>使用場合</strong>：決定不搭這班車改搭下一班時。</div>
  </div>
  <div class="card-image">
    <img src="../images/densha.jpg" alt="電車に出んしゃ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 79. バスが爆発</div>
    <div class="card-hiragana">ばすがばくはつ</div>
    <div class="card-romaji">basu ga bakuhatsu</div>
    <div class="card-line"><strong>中文意思</strong>：公車爆炸（「バスばす」頭韻接「爆発ばくはつ」）</div>
    <div class="card-line"><strong>使用場合</strong>：等公車等太久快氣炸時。</div>
  </div>
  <div class="card-image">
    <img src="../images/basu.jpg" alt="バスが爆発情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 80. 飛行機が非公式</div>
    <div class="card-hiragana">ひこうきがひこうしき</div>
    <div class="card-romaji">hikouki ga hikoushiki</div>
    <div class="card-line"><strong>中文意思</strong>：飛機是非官方的（「飛行機ひこうき」諧音「非公式ひこうしき」）</div>
    <div class="card-line"><strong>使用場合</strong>：搭飛機旅行時。</div>
  </div>
  <div class="card-image">
    <img src="../images/hikouki.jpg" alt="飛行機が非公式情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 81. 船がふにゃふにゃ</div>
    <div class="card-hiragana">ふねがふにゃふにゃ</div>
    <div class="card-romaji">fune ga funyafunya</div>
    <div class="card-line"><strong>中文意思</strong>：船軟綿綿的（「船ふね」諧音「ふにゃふにゃふにゃふにゃ（軟趴趴）」）</div>
    <div class="card-line"><strong>使用場合</strong>：搭船暈船頭昏眼花時。</div>
  </div>
  <div class="card-image">
    <img src="../images/fune.jpg" alt="船がふにゃふにゃ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 82. 新幹線が進行中</div>
    <div class="card-hiragana">しんかんせんがしんこうちゅう</div>
    <div class="card-romaji">shinkansen ga shinkou chuu</div>
    <div class="card-line"><strong>中文意思</strong>：新幹線正在行駛中（「新幹線しんかんせん」頭韻接「進行しんこう」）</div>
    <div class="card-line"><strong>使用場合</strong>：搭新幹線出遊報平安時。</div>
  </div>
  <div class="card-image">
    <img src="../images/shinkansen.jpg" alt="新幹線が進行中情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 83. 傘が重なる</div>
    <div class="card-hiragana">かさがかさなる</div>
    <div class="card-romaji">kasa ga kasanaru</div>
    <div class="card-line"><strong>中文意思</strong>：雨傘重疊在一起（「傘かさ」諧音「重なるかさなる（重疊）」）</div>
    <div class="card-line"><strong>使用場合</strong>：下雨天傘架上雨傘塞滿時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kasa.jpg" alt="傘が重なる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 84. 時計をほっとけい</div>
    <div class="card-hiragana">とけいをほっとけい</div>
    <div class="card-romaji">tokei o hottokei</div>
    <div class="card-line"><strong>中文意思</strong>：別管那個時鐘了（「時計とけい」諧音「ほっとけいほっとけい（別管它）」）</div>
    <div class="card-line"><strong>使用場合</strong>：休假不想看時間、想睡到自然醒時。</div>
  </div>
  <div class="card-image">
    <img src="../images/tokei.jpg" alt="時計をほっとけい情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 85. 机につくえ！</div>
    <div class="card-hiragana">つくえにつくえ！</div>
    <div class="card-romaji">tsukue ni tsukue!</div>
    <div class="card-line"><strong>中文意思</strong>：坐到書桌前去！（「机つくえ（書桌）」諧音命令句「着けつくえ」）</div>
    <div class="card-line"><strong>使用場合</strong>：催促小孩或自己乖乖坐下念書時。</div>
  </div>
  <div class="card-image">
    <img src="../images/tsukue.jpg" alt="机につくえ！情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 86. 椅子にいいっすか？</div>
    <div class="card-hiragana">いすにいいっすか？</div>
    <div class="card-romaji">isu ni iissuka?</div>
    <div class="card-line"><strong>中文意思</strong>：可以坐這張椅子嗎？（「椅子いす」諧音年輕人口語「いいっすかいいっすか（可以嗎）」）</div>
    <div class="card-line"><strong>使用場合</strong>：問朋友旁邊的空位能不能坐時。</div>
  </div>
  <div class="card-image">
    <img src="../images/isu.jpg" alt="椅子にいいっすか？情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 87. 鍵が限られる</div>
    <div class="card-hiragana">かぎがかぎられる</div>
    <div class="card-romaji">kagi ga kagirareru</div>
    <div class="card-line"><strong>中文意思</strong>：鑰匙數量有限（「鍵かぎ」諧音「限られるかぎられる（受限）」）</div>
    <div class="card-line"><strong>使用場合</strong>：只有一把備份鑰匙時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kagi.jpg" alt="鍵が限られる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 88. 鏡にかがみ込む</div>
    <div class="card-hiragana">かがみにかがみこむ</div>
    <div class="card-romaji">kagami ni kagamikomu</div>
    <div class="card-line"><strong>中文意思</strong>：彎腰蹲在鏡子前（「鏡かがみ（鏡子）」同音「屈みかがみ（彎腰）」）</div>
    <div class="card-line"><strong>使用場合</strong>：蹲下來照全身鏡時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kagami.jpg" alt="鏡にかがみ込む情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 89. 紙が神になる</div>
    <div class="card-hiragana">かみがかみになる</div>
    <div class="card-romaji">kami ga kami ni naru</div>
    <div class="card-line"><strong>中文意思</strong>：紙張變成神了（「紙かみ（紙）」同音「神かみ（神明）」）</div>
    <div class="card-line"><strong>使用場合</strong>：考卷滿分或畫出神作時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kami.jpg" alt="紙が神になる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">❄️ 90. 本が本当に面白い</div>
    <div class="card-hiragana">ほんがほんとうにおもしろい</div>
    <div class="card-romaji">hon ga hontou ni omoshiroi</div>
    <div class="card-line"><strong>中文意思</strong>：這本書真的很有趣（「本ほん」同音「本当ほんとう」的字首）</div>
    <div class="card-line"><strong>使用場合</strong>：推薦別人看書時。</div>
  </div>
  <div class="card-image">
    <img src="../images/hon.jpg" alt="本が本当に面白い情境圖">
  </div>
</div>