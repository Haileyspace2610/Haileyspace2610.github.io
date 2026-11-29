# 6. 救命求救・突發狀況應對 🚨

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
    <div class="card-title">🚨 91. 助けてください</div>
    <div class="card-hiragana">たすけてください</div>
    <div class="card-romaji">tasukete kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請救救我／幫幫我</div>
    <div class="card-line"><strong>使用場合</strong>：遇到危險、突發狀況或急需他人援手時。</div>
  </div>
  <div class="card-image">
    <img src="../images/help.jpg" alt="助けてください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 92. 警察を呼んでください</div>
    <div class="card-hiragana">けいさつをよんでください</div>
    <div class="card-romaji">keisatsu o yonde kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請幫我叫警察</div>
    <div class="card-line"><strong>使用場合</strong>：遇到犯罪、交通事故或遺失重要財物時。</div>
  </div>
  <div class="card-image">
    <img src="../images/keisatsuwoyondekudasai.jpg" alt="警察を呼んでください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 93. 救急車を呼んでください</div>
    <div class="card-hiragana">きゅうきゅうしゃをよんでください</div>
    <div class="card-romaji">kyuukyuusha o yonde kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請幫我叫救護車</div>
    <div class="card-line"><strong>使用場合</strong>：自己或身邊的人突發重病、受重傷時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kyuukyuushawowoyondekudasai.jpg" alt="救急車を呼んでください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 94. 気分が悪いです</div>
    <div class="card-hiragana">きぶんがわるいです</div>
    <div class="card-romaji">kibun ga warui desu</div>
    <div class="card-line"><strong>中文意思</strong>：我身體不舒服／想吐</div>
    <div class="card-line"><strong>使用場合</strong>：感到頭暈、噁心或身體不適時。</div>
  </div>
  <div class="card-image">
    <img src="../images/kibungawaruidessu.jpg" alt="気分が悪いです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 95. 病院に行きたいです</div>
    <div class="card-hiragana">びょういんにいきたいです</div>
    <div class="card-romaji">byouin ni ikitai desu</div>
    <div class="card-line"><strong>中文意思</strong>：我想去醫院</div>
    <div class="card-line"><strong>使用場合</strong>：生病或受傷需要就醫，向飯店人員或路人求助時。</div>
  </div>
  <div class="card-image">
    <img src="../images/byouinnniikitaiidesu.jpg" alt="病院に行きたいです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 96. パスポートをなくしました</div>
    <div class="card-hiragana">ぱすぽーとをなくしました</div>
    <div class="card-romaji">pasupooto o nakushimashita</div>
    <div class="card-line"><strong>中文意思</strong>：我把護照弄丟了</div>
    <div class="card-line"><strong>使用場合</strong>：在海外遺失護照，向警察局報案時。</div>
  </div>
  <div class="card-image">
    <img src="../images/pasupootowonakushimashita.jpg" alt="パスポートをなくしました情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 97. 写真を撮ってもいいですか</div>
    <div class="card-hiragana">しゃしんをとってもいいですか</div>
    <div class="card-romaji">shashin o totte mo ii desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以拍照嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：在神社、美術館、商店或對著人物拍照前徵求同意。</div>
  </div>
  <div class="card-image">
    <img src="../images/shashinotottemoiidesuka.jpg" alt="写真を撮ってもいいですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 98. 写真を撮ってもらえますか</div>
    <div class="card-hiragana">しゃしんをとってもらえますか</div>
    <div class="card-romaji">shashin o totte moraemasu ka</div>
    <div class="card-line"><strong>中文意思</strong>：可以幫我拍照嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：在觀光景點請路人幫忙拍合照或獨照時。</div>
  </div>
  <div class="card-image">
    <img src="../images/shashinotottemoraemasuka.jpg" alt="写真を撮ってもらえますか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 99. トイレはどこですか</div>
    <div class="card-hiragana">といれはどこですか</div>
    <div class="card-romaji">toire wa doko desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：洗手間在哪裡？</div>
    <div class="card-line"><strong>使用場合</strong>：在商場、車站或餐廳詢問廁所位置時。</div>
  </div>
  <div class="card-image">
    <img src="../images/toirehadokodesuka.jpg" alt="トイレはどこですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🚨 100. 楽しかったです</div>
    <div class="card-hiragana">たのしかったです</div>
    <div class="card-romaji">tanoshikatta desu</div>
    <div class="card-line"><strong>中文意思</strong>：很開心／很好玩</div>
    <div class="card-line"><strong>使用場合</strong>：聚會、旅行或活動結束道別時，表達今天過得很愉快。</div>
  </div>
  <div class="card-image">
    <img src="../images/tanoshikattadesu.jpg" alt="楽しかったです情境圖">
  </div>
</div>