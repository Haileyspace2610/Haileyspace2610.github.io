# 4. 瘋狂Shopping・買買買專用 🛍️

<style>
  /* ===== 卡片外框 ===== */
  .card {
    display: flex;
    align-items: stretch;
    gap: 15px;
    background-color: #f9f9f9;
    border-left: 5px solid #4CAF50;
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
    <div class="card-title">🛍️ 61. いらっしゃいませ</div>
    <div class="card-hiragana">いらっしゃいませ</div>
    <div class="card-romaji">irasshaimase</div>
    <div class="card-line"><strong>中文意思</strong>：歡迎光臨</div>
    <div class="card-line"><strong>使用場合</strong>：店員迎接客人進店時的招呼語（客人不需特別回覆）。</div>
  </div>
  <div class="card-image">
    <img src="../images/irasshaimase.jpg" alt="いらっしゃいませ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 62. 見ているだけです</div>
    <div class="card-hiragana">みているだけです</div>
    <div class="card-romaji">miteiru dake desu</div>
    <div class="card-line"><strong>中文意思</strong>：我只是看看而已</div>
    <div class="card-line"><strong>使用場合</strong>：店員上前推銷詢問時，禮貌表示自己先隨意逛逛。</div>
  </div>
  <div class="card-image">
    <img src="../images/miteirudakedesu.jpg" alt="見ているだけです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 63. これは幾らですか</div>
    <div class="card-hiragana">これはいくらですか</div>
    <div class="card-romaji">kore wa ikura desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：這個多少錢？</div>
    <div class="card-line"><strong>使用場合</strong>：詢問商品價格時。</div>
  </div>
  <div class="card-image">
    <img src="../images/korewaikuradesuka.jpg" alt="これは幾らですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 64. 試着してもいいですか</div>
    <div class="card-hiragana">しちゃくしてもいいですか</div>
    <div class="card-romaji">shichaku shite mo ii desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以試穿嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：在服飾店想試穿衣服時。</div>
  </div>
  <div class="card-image">
    <img src="../images/shichakushitemoiidesuka.jpg" alt="試着してもいいですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 65. 試着室はどこですか</div>
    <div class="card-hiragana">しちゃくしつはどこですか</div>
    <div class="card-romaji">shichakushitsu wa doko desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：試衣間在哪裡？</div>
    <div class="card-line"><strong>使用場合</strong>：尋找更衣室位置時。</div>
  </div>
  <div class="card-image">
    <img src="../images/shichakushitsuhadokodesuka.jpg" alt="試着室はどこですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 66. もっと大きいサイズはありますか</div>
    <div class="card-hiragana">もっとおおきいさいずはありますか</div>
    <div class="card-romaji">motto ookii saizu wa arimasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：有更大一點的尺寸嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：衣服或鞋子太小，詢問是否有大一號的尺寸時。</div>
  </div>
  <div class="card-image">
    <img src="../images/mottoookiisaizuwaarimasuka.jpg" alt="もっと大きいサイズはありますか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 67. 他の色はありますか</div>
    <div class="card-hiragana">ほかのいろはありますか</div>
    <div class="card-romaji">hoka no iro wa arimasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：有其他顏色嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：詢問同款商品是否有別的顏色可選。</div>
  </div>
  <div class="card-image">
    <img src="../images/hokanoirohaarimasuka.jpg" alt="他の色はありますか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 68. 新しいのをください</div>
    <div class="card-hiragana">あたらしいのをください</div>
    <div class="card-romaji">atarashii no o kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請給我新的</div>
    <div class="card-line"><strong>使用場合</strong>：不想買展示品，請店員拿庫存新品時。</div>
  </div>
  <div class="card-image">
    <img src="../images/atarashiinookudasai.jpg" alt="新しいのをください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 69. 免税できますか</div>
    <div class="card-hiragana">めんぜいできますか</div>
    <div class="card-romaji">menzei dekimasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以退稅嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：在藥妝店、百貨公司購物達到退稅門檻時詢問。</div>
  </div>
  <div class="card-image">
    <img src="../images/menzeidekimasuka.jpg" alt="免税できますか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 70. 袋はいりません</div>
    <div class="card-hiragana">ふくろはいりません</div>
    <div class="card-romaji">fukuro wa irimasen</div>
    <div class="card-line"><strong>中文意思</strong>：不需要袋子</div>
    <div class="card-line"><strong>使用場合</strong>：結帳時自備購物袋，不需加購塑膠袋或紙袋。</div>
  </div>
  <div class="card-image">
    <img src="../images/fukurohairimasen.jpg" alt="袋はいりません情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 71. 袋をお願いします</div>
    <div class="card-hiragana">ふくろをおねがいします</div>
    <div class="card-romaji">fukuro o onegaishimasu</div>
    <div class="card-line"><strong>中文意思</strong>：請給我袋子</div>
    <div class="card-line"><strong>使用場合</strong>：結帳時需要加購購物袋。</div>
  </div>
  <div class="card-image">
    <img src="../images/fukurowoonegaishimasu.jpg" alt="袋をお願いします情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 72. カードで払えますか</div>
    <div class="card-hiragana">かーどではらえますか</div>
    <div class="card-romaji">kaado de haraemasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以刷卡嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：確認店家是否接受信用卡付款。</div>
  </div>
  <div class="card-image">
    <img src="../images/kaadodeharaemasuka.jpg" alt="カードで払えますか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 73. 現金で払います</div>
    <div class="card-hiragana">げんきんではらいます</div>
    <div class="card-romaji">genkin de haraimasu</div>
    <div class="card-line"><strong>中文意思</strong>：我用現金付款</div>
    <div class="card-line"><strong>使用場合</strong>：告知店員要使用紙鈔或硬幣結帳。</div>
  </div>
  <div class="card-image">
    <img src="../images/genkindeharaimasu.jpg" alt="現金で払います情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 74. レシートをください</div>
    <div class="card-hiragana">れしーとをください</div>
    <div class="card-romaji">reshiito o kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請給我收據</div>
    <div class="card-line"><strong>使用場合</strong>：結帳後索取購物明細或發票時。</div>
  </div>
  <div class="card-image">
    <img src="../images/reshiitowokudasai.jpg" alt="レシートをください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🛍️ 75. 返品できますか</div>
    <div class="card-hiragana">へんぴんできますか</div>
    <div class="card-romaji">henpin dekimasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以退貨嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：購買的商品有瑕疵或買錯，詢問能否退貨時。</div>
  </div>
  <div class="card-image">
    <img src="../images/henpindekimasuka.jpg" alt="返品できますか情境圖">
  </div>
</div>