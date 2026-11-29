# 1. 心情大起大落・喜怒哀樂發洩區 😱

<style>
  /* ===== 卡片外框 ===== */
  .card {
    display: flex;
    align-items: stretch;
    gap: 15px;
    background-color: #f9f9f9;
    border-left: 5px solid #ff6b6b;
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
    <div class="card-title">🔥 1. ヤバい</div>
    <div class="card-hiragana">やばい</div>
    <div class="card-romaji">yabai</div>
    <div class="card-line"><strong>中文意思</strong>：糟了／超讚／太厲害了</div>
    <div class="card-line"><strong>使用場合</strong>：萬用感嘆詞，原本指「危險、不妙」，現在常表示「好吃到爆、超好玩、太扯了」。</div>
  </div>
  <div class="card-image">
    <img src="../images/yabai-scene.jpg" alt="ヤバい情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 2. マジで</div>
    <div class="card-hiragana">まじで</div>
    <div class="card-romaji">majide</div>
    <div class="card-line"><strong>中文意思</strong>：真的假的？／認真的</div>
    <div class="card-line"><strong>使用場合</strong>：聽到驚訝消息時確認真偽，或強調自己沒有在開玩笑（比「本当」更口語）。</div>
  </div>
  <div class="card-image">
    <img src="../images/majide.jpg" alt="マジで情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 3. 超〜</div>
    <div class="card-hiragana">ちょう〜</div>
    <div class="card-romaji">chou~</div>
    <div class="card-line"><strong>中文意思</strong>：超級〜／非常〜</div>
    <div class="card-line"><strong>使用場合</strong>：接在形容詞或動詞前加強語氣，如「超美味しい（超好吃）」、「超楽しい（超好玩）」。</div>
  </div>
  <div class="card-image">
    <img src="../images/chou.jpg" alt="超〜情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 4. めっちゃ</div>
    <div class="card-hiragana">めっちゃ</div>
    <div class="card-romaji">meccha</div>
    <div class="card-line"><strong>中文意思</strong>：非常／超級</div>
    <div class="card-line"><strong>使用場合</strong>：關西腔演變而來的全國通用流行語，用法同「超」，如「めっちゃ可愛い（超可愛）」。</div>
  </div>
  <div class="card-image">
    <img src="../images/meccha.jpg" alt="めっちゃ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 5. エモい</div>
    <div class="card-hiragana">えもい</div>
    <div class="card-romaji">emoi</div>
    <div class="card-line"><strong>中文意思</strong>：很有感覺／令人懷舊感動</div>
    <div class="card-line"><strong>使用場合</strong>：看到夕陽、老照片或聽老歌時，湧起難以言喻的感動、懷舊或浪漫情緒。</div>
  </div>
  <div class="card-image">
    <img src="../images/emoi.jpg" alt="エモい情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 6. 尊い</div>
    <div class="card-hiragana">とうとい</div>
    <div class="card-romaji">toutoi</div>
    <div class="card-line"><strong>中文意思</strong>：太神聖了／好感動／太美好了</div>
    <div class="card-line"><strong>使用場合</strong>：看到偶像、喜歡的角色或感人互動時，表達超越「喜歡」的崇敬與感動。</div>
  </div>
  <div class="card-image">
    <img src="../images/toutoi.jpg" alt="尊い情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 7. 最高</div>
    <div class="card-hiragana">さいこう</div>
    <div class="card-romaji">saikou</div>
    <div class="card-line"><strong>中文意思</strong>：最棒了／太爽了</div>
    <div class="card-line"><strong>使用場合</strong>：吃到美食、看到精彩表演或心情極好時的讚嘆。</div>
  </div>
  <div class="card-image">
    <img src="../images/saikou.jpg" alt="最高情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 8. 最悪</div>
    <div class="card-hiragana">さいあく</div>
    <div class="card-romaji">saiaku</div>
    <div class="card-line"><strong>中文意思</strong>：糟透了／真倒楣</div>
    <div class="card-line"><strong>使用場合</strong>：遇到下雨沒帶傘、錯過末班車等倒楣事時的抱怨。</div>
  </div>
  <div class="card-image">
    <img src="../images/saiaku.jpg" alt="最悪情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 9. ウケる</div>
    <div class="card-hiragana">うける</div>
    <div class="card-romaji">ukeru</div>
    <div class="card-line"><strong>中文意思</strong>：超好笑／笑死</div>
    <div class="card-line"><strong>使用場合</strong>：聽到好笑的笑話或看到滑稽的畫面時（年輕人常用來代替「面白い」）。</div>
  </div>
  <div class="card-image">
    <img src="../images/ukeru.jpg" alt="ウケる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 10. 草</div>
    <div class="card-hiragana">くさ</div>
    <div class="card-romaji">kusa</div>
    <div class="card-line"><strong>中文意思</strong>：笑死（哈哈哈）</div>
    <div class="card-line"><strong>使用場合</strong>：網路用語，因日文笑聲「wwww」長得像草地，口語也會直接說「草生える（長草了＝笑死）」。</div>
  </div>
  <div class="card-image">
    <img src="../images/kusa.jpg" alt="草情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 11. 萎える</div>
    <div class="card-hiragana">なえる</div>
    <div class="card-romaji">naeru</div>
    <div class="card-line"><strong>中文意思</strong>：掃興／沒勁／洩氣</div>
    <div class="card-line"><strong>使用場合</strong>：原本很期待某件事，卻因為突發狀況而瞬間失去興致或幹勁。</div>
  </div>
  <div class="card-image">
    <img src="../images/naeru.jpg" alt="萎える情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 12. 凹む</div>
    <div class="card-hiragana">へこむ</div>
    <div class="card-romaji">hekomu</div>
    <div class="card-line"><strong>中文意思</strong>：沮喪／受打擊／心情低落</div>
    <div class="card-line"><strong>使用場合</strong>：被罵、考試考差或工作出包後，心情像被撞凹一樣低落。</div>
  </div>
  <div class="card-image">
    <img src="../images/hekomu.jpg" alt="凹む情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 13. キレる</div>
    <div class="card-hiragana">きれる</div>
    <div class="card-romaji">kireru</div>
    <div class="card-line"><strong>中文意思</strong>：暴怒／發飆／理智線斷裂</div>
    <div class="card-line"><strong>使用場合</strong>：忍無可忍突然大發脾氣（如「マジギレ＝真發火」）。</div>
  </div>
  <div class="card-image">
    <img src="../images/kireru.jpg" alt="キレる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 14. ビビる</div>
    <div class="card-hiragana">びびる</div>
    <div class="card-romaji">bibiru</div>
    <div class="card-line"><strong>中文意思</strong>：嚇一跳／膽怯／畏縮</div>
    <div class="card-line"><strong>使用場合</strong>：被突如其來的聲音嚇到，或在強大對手面前感到害怕退縮。</div>
  </div>
  <div class="card-image">
    <img src="../images/bibiru.jpg" alt="ビビる情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 15. ドキドキ</div>
    <div class="card-hiragana">どきどき</div>
    <div class="card-romaji">dokidoki</div>
    <div class="card-line"><strong>中文意思</strong>：心跳加速／緊張又期待</div>
    <div class="card-line"><strong>使用場合</strong>：告白前、拆禮物前或遇到喜歡的人時，形容心臟噗通噗通跳。</div>
  </div>
  <div class="card-image">
    <img src="../images/dokidoki.jpg" alt="ドキドキ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 16. ワクワク</div>
    <div class="card-hiragana">わくわく</div>
    <div class="card-romaji">wakuwaku</div>
    <div class="card-line"><strong>中文意思</strong>：興奮期待</div>
    <div class="card-line"><strong>使用場合</strong>：出國旅行前夕、期待周末活動時，心情雀躍不已。</div>
  </div>
  <div class="card-image">
    <img src="../images/wakuwaku.jpg" alt="ワクワク情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 17. イライラ</div>
    <div class="card-hiragana">いらいら</div>
    <div class="card-romaji">iraira</div>
    <div class="card-line"><strong>中文意思</strong>：煩躁／焦躁不安</div>
    <div class="card-line"><strong>使用場合</strong>：塞車、等人遲到或事情不順遂時，心裡感到很煩躁。</div>
  </div>
  <div class="card-image">
    <img src="../images/iraira.jpg" alt="イライラ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 18. モヤモヤ</div>
    <div class="card-hiragana">もやもや</div>
    <div class="card-romaji">moyamoya</div>
    <div class="card-line"><strong>中文意思</strong>：悶悶不樂／心裡卡卡的</div>
    <div class="card-line"><strong>使用場合</strong>：事情沒解決或對某人的話耿耿於懷，心裡像起霧一樣不痛快。</div>
  </div>
  <div class="card-image">
    <img src="../images/moyamoya.jpg" alt="モヤモヤ情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 19. ほっとする</div>
    <div class="card-hiragana">ほっとする</div>
    <div class="card-romaji">hottosuru</div>
    <div class="card-line"><strong>中文意思</strong>：鬆一口氣／放心</div>
    <div class="card-line"><strong>使用場合</strong>：考試結束、確認家人平安後，緊張感解除的瞬間。</div>
  </div>
  <div class="card-image">
    <img src="../images/hottosuru.jpg" alt="ほっとする情境圖">
  </div>
</div>

<div class="card">
  <div class="card-content">
    <div class="card-title">🔥 20. むかつく</div>
    <div class="card-hiragana">むかつく</div>
    <div class="card-romaji">mukatsuku</div>
    <div class="card-line"><strong>中文意思</strong>：火大／讓人不爽</div>
    <div class="card-line"><strong>使用場合</strong>：被別人挑釁、遇到沒禮貌的人時，心裡湧起厭惡與憤怒（粗俗口語）。</div>
  </div>
  <div class="card-image">
    <img src="../images/mukatsuku.jpg" alt="むかつく情境圖">
  </div>
</div>