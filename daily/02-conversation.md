# 2. 吹水應對・唔會Dead Air指南 💬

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
    <div class="card-title">💬 21. はい</div>
    <div class="card-hiragana">はい</div>
    <div class="card-romaji">hai</div>
    <div class="card-line"><strong>中文意思</strong>：是／好的</div>
    <div class="card-line"><strong>使用場合</strong>：肯定回答、點名答到，或表示正在聆聽對方說話。</div>
  </div>
  <div class="card-image">
    <img src="../images/hai.jpg" alt="はい情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 22. いいえ</div>
    <div class="card-hiragana">いいえ</div>
    <div class="card-romaji">iie</div>
    <div class="card-line"><strong>中文意思</strong>：不是／不用了</div>
    <div class="card-line"><strong>使用場合</strong>：禮貌地否定，或婉拒別人的好意與道謝。</div>
  </div>
  <div class="card-image">
    <img src="../images/iie.jpg" alt="いいえ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 23. 分かりました</div>
    <div class="card-hiragana">わかりました</div>
    <div class="card-romaji">wakarimashita</div>
    <div class="card-line"><strong>中文意思</strong>：我明白了／知道了</div>
    <div class="card-line"><strong>使用場合</strong>：理解對方的說明或指示時（商務對上司常用「承知しました」）。</div>
  </div>
  <div class="card-image">
    <img src="../images/wakarimashita.jpg" alt="わかりました情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 24. 分かりません</div>
    <div class="card-hiragana">わかりません</div>
    <div class="card-romaji">wakarimasen</div>
    <div class="card-line"><strong>中文意思</strong>：我不知道／不明白</div>
    <div class="card-line"><strong>使用場合</strong>：聽不懂對方說的話，或不清楚某件事的答案時。</div>
  </div>
  <div class="card-image">
    <img src="../images/wakarimasen.jpg" alt="わかりません情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 25. 大丈夫です</div>
    <div class="card-hiragana">だいじょうぶです</div>
    <div class="card-romaji">daijoubu desu</div>
    <div class="card-line"><strong>中文意思</strong>：沒關係／不要緊／不需要</div>
    <div class="card-line"><strong>使用場合</strong>：確認自己沒事，或在超商拒絕店員問「需要袋子嗎」時。</div>
  </div>
  <div class="card-image">
    <img src="../images/daijoubudesu.jpg" alt="だいじょうぶです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 26. 結構です</div>
    <div class="card-hiragana">けっこうです</div>
    <div class="card-romaji">kekkou desu</div>
    <div class="card-line"><strong>中文意思</strong>：不用了／已經足夠</div>
    <div class="card-line"><strong>使用場合</strong>：禮貌且明確地拒絕店家的推銷或追加服務。</div>
  </div>
  <div class="card-image">
    <img src="../images/kekkoudesu.jpg" alt="けっこうです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 27. お願いします</div>
    <div class="card-hiragana">おねがいします</div>
    <div class="card-romaji">onegaishimasu</div>
    <div class="card-line"><strong>中文意思</strong>：拜託了／麻煩你了</div>
    <div class="card-line"><strong>使用場合</strong>：點餐、結帳、請人幫忙或遞交物品時。</div>
  </div>
  <div class="card-image">
    <img src="../images/onegaishimasu.jpg" alt="おねがいします情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 28. 少々お待ちください</div>
    <div class="card-hiragana">しょうしょうおまちください</div>
    <div class="card-romaji">shoushou omachi kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請稍等一下</div>
    <div class="card-line"><strong>使用場合</strong>：請對方稍微等待時（店員或商務場合常用）。</div>
  </div>
  <div class="card-image">
    <img src="../images/shoushouomachikudasai.jpg" alt="しょうしょうおまちください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 29. ちょっと待ってください</div>
    <div class="card-hiragana">ちょっとまってください</div>
    <div class="card-romaji">chotto matte kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：等一下</div>
    <div class="card-line"><strong>使用場合</strong>：日常生活中請朋友或熟人稍等片刻。</div>
  </div>
  <div class="card-image">
    <img src="../images/chottomattekudasai.jpg" alt="ちょっとまってください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 30. もう一度お願いします</div>
    <div class="card-hiragana">もういちどおねがいします</div>
    <div class="card-romaji">mou ichido onegaishimasu</div>
    <div class="card-line"><strong>中文意思</strong>：請再說一次</div>
    <div class="card-line"><strong>使用場合</strong>：沒聽清楚對方說的話，請對方重複一遍時。</div>
  </div>
  <div class="card-image">
    <img src="../images/mouichidoonegaishimasu.jpg" alt="もういちどおねがいします情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 31. ゆっくり話してください</div>
    <div class="card-hiragana">ゆっくりはなしてください</div>
    <div class="card-romaji">yukkuri hanashite kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請說慢一點</div>
    <div class="card-line"><strong>使用場合</strong>：覺得對方語速太快、跟不上理解速度時。</div>
  </div>
  <div class="card-image">
    <img src="../images/yukkurihanashitekudasai.jpg" alt="ゆっくりはなしてください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 32. どういう意味ですか</div>
    <div class="card-hiragana">どういういみですか</div>
    <div class="card-romaji">dou iu imi desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：是什麼意思？</div>
    <div class="card-line"><strong>使用場合</strong>：遇到不懂的日文單字或對方的話語含意不明時。</div>
  </div>
  <div class="card-image">
    <img src="../images/douiuimidesuka.jpg" alt="どういういみですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 33. そうですね</div>
    <div class="card-hiragana">そうですね</div>
    <div class="card-romaji">sou desu ne</div>
    <div class="card-line"><strong>中文意思</strong>：是啊／讓我想想</div>
    <div class="card-line"><strong>使用場合</strong>：贊同對方的看法，或在回答問題前思考時的緩衝語。</div>
  </div>
  <div class="card-image">
    <img src="../images/soudesune.jpg" alt="そうですね情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 34. 本当ですか</div>
    <div class="card-hiragana">ほんとうですか</div>
    <div class="card-romaji">hontou desu ka</div>
    <div class="card-line"><strong>中文意思</strong>：真的嗎？</div>
    <div class="card-line"><strong>使用場合</strong>：聽到令人驚訝或意外的消息時確認真偽。</div>
  </div>
  <div class="card-image">
    <img src="../images/hontoudesuka.jpg" alt="ほんとうですか情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 35. 勿論です</div>
    <div class="card-hiragana">もちろんです</div>
    <div class="card-romaji">mochiron desu</div>
    <div class="card-line"><strong>中文意思</strong>：當然</div>
    <div class="card-line"><strong>使用場合</strong>：非常肯定地答應請求或同意對方的說法時。</div>
  </div>
  <div class="card-image">
    <img src="../images/mochirondesu.jpg" alt="もちろんです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 36. 残念です</div>
    <div class="card-hiragana">ざんねんです</div>
    <div class="card-romaji">zannen desu</div>
    <div class="card-line"><strong>中文意思</strong>：真可惜</div>
    <div class="card-line"><strong>使用場合</strong>：聽到不好的消息，或無法參與某項活動表示遺憾時。</div>
  </div>
  <div class="card-image">
    <img src="../images/zannendesu.jpg" alt="ざんねんです情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 37. おめでとうございます</div>
    <div class="card-hiragana">おめでとうございます</div>
    <div class="card-romaji">omedetou gozaimasu</div>
    <div class="card-line"><strong>中文意思</strong>：恭喜</div>
    <div class="card-line"><strong>使用場合</strong>：祝賀生日、結婚、畢業、升遷或新年等喜事。</div>
  </div>
  <div class="card-image">
    <img src="../images/omedetougozaimasu.jpg" alt="おめでとうございます情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 38. 頑張ってください</div>
    <div class="card-hiragana">がんばってください</div>
    <div class="card-romaji">ganbatte kudasai</div>
    <div class="card-line"><strong>中文意思</strong>：請加油</div>
    <div class="card-line"><strong>使用場合</strong>：鼓勵即將考試、比賽或面對挑戰的人。</div>
  </div>
  <div class="card-image">
    <img src="../images/ganbattekudasai.jpg" alt="がんばってください情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 39. 気をつけて</div>
    <div class="card-hiragana">きをつけて</div>
    <div class="card-romaji">ki o tsukete</div>
    <div class="card-line"><strong>中文意思</strong>：小心／保重</div>
    <div class="card-line"><strong>使用場合</strong>：提醒他人注意安全，或在道別時叮嚀路上小心。</div>
  </div>
  <div class="card-image">
    <img src="../images/kiotsukete.jpg" alt="きをつけて情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">💬 40. また今度</div>
    <div class="card-hiragana">またこんど</div>
    <div class="card-romaji">mata kondo</div>
    <div class="card-line"><strong>中文意思</strong>：下次再說／下次見</div>
    <div class="card-line"><strong>使用場合</strong>：道別時約定下次再見，或委婉推辭當下的邀約。</div>
  </div>
  <div class="card-image">
    <img src="../images/matakondo.jpg" alt="またこんど情境圖">
  </div>
</div>