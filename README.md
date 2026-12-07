<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ミミッキュを さがせ！</title>
  <style>
    /* ==========================================================================
       ベーススタイル & iPad/タッチデバイス最適化
       ========================================================================== */
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      background-color: #2c243b;
      font-family: "Hiragino Maru Gothic ProN", "Rounded Mplus 1c", "Yu Gothic", "Meiryo", sans-serif;
      touch-action: manipulation;
    }

    #app {
      position: relative;
      width: 100%;
      height: 100dvh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    /* ==========================================================================
       上部HUDバー（見つけた数・ステージ名・ヒント・おとボタン）
       ========================================================================== */
    #hud {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 8px 14px;
      background: linear-gradient(180deg, #4b3869 0%, #372850 100%);
      border-bottom: 3px solid #f7d560;
      color: #fff9e6;
      z-index: 20;
      flex-shrink: 0;
      min-height: 62px;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.28);
    }

    .hud-group {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .stage-badge {
      background: #634a8a;
      border: 2px solid #f7d560;
      border-radius: 999px;
      padding: 5px 13px;
      font-size: clamp(13px, 2vw, 17px);
      font-weight: 800;
      color: #ffe98a;
      white-space: nowrap;
      box-shadow: inset 0 -2px 0 rgba(0,0,0,0.2);
    }

    .counter-box {
      display: flex;
      align-items: center;
      gap: 6px;
      background: rgba(255, 255, 255, 0.13);
      border-radius: 999px;
      padding: 4px 12px;
      border: 2px solid rgba(255, 233, 138, 0.45);
    }

    .counter-label {
      font-size: clamp(12px, 1.8vw, 15px);
      font-weight: 700;
      color: #fff6d1;
    }

    #target-icons {
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .mini-badge {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 17px;
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.3s;
    }

    .mini-badge.unfound {
      background: rgba(255, 255, 255, 0.16);
      border: 2px dashed rgba(255, 235, 160, 0.6);
      color: rgba(255, 255, 255, 0.55);
    }

    .mini-badge.found {
      background: linear-gradient(135deg, #ffe66d 0%, #ffb703 100%);
      border: 2px solid #fff;
      color: #4a2c00;
      transform: scale(1.12);
      box-shadow: 0 0 10px rgba(255, 224, 102, 0.85);
    }

    .hud-btn {
      appearance: none;
      border: none;
      border-radius: 999px;
      padding: 8px 14px;
      font-family: inherit;
      font-size: clamp(13px, 1.9vw, 16px);
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      transition: transform 0.12s ease, filter 0.15s ease;
      box-shadow: 0 3px 0 rgba(0, 0, 0, 0.3);
      white-space: nowrap;
    }

    .hud-btn:active {
      transform: translateY(2px) scale(0.97);
      box-shadow: 0 1px 0 rgba(0, 0, 0, 0.3);
    }

    #btn-hint {
      background: linear-gradient(180deg, #ffdf6b 0%, #f5b727 100%);
      color: #472d00;
      border: 2px solid #fff3b0;
    }

    #btn-sound {
      background: linear-gradient(180deg, #8ecae6 0%, #5fa8d3 100%);
      color: #102a43;
      border: 2px solid #d9f0ff;
    }

    #btn-zoom {
      background: linear-gradient(180deg, #b8f2e6 0%, #7bdff2 100%);
      color: #10373d;
      border: 2px solid #e6fcf5;
    }

    #btn-menu {
      background: linear-gradient(180deg, #e2d4f0 0%, #bfa6db 100%);
      color: #2f1c47;
      border: 2px solid #f7f0ff;
    }

    /* ==========================================================================
       ゲームキャンバス領域
       ========================================================================== */
    #canvas-container {
      position: relative;
      flex: 1;
      width: 100%;
      overflow: hidden;
      background: #8fd694;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }

    /* 見つけたときのやさしいメッセージポップ */
    #toast-banner {
      position: absolute;
      top: 16px;
      left: 50%;
      transform: translateX(-50%) translateY(-120%);
      background: linear-gradient(180deg, #fff9db 0%, #ffe066 100%);
      color: #4a2e00;
      border: 3px solid #ff922b;
      border-radius: 999px;
      padding: 8px 24px;
      font-size: clamp(16px, 2.5vw, 22px);
      font-weight: 900;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.25);
      pointer-events: none;
      opacity: 0;
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.25s ease;
      z-index: 15;
      white-space: nowrap;
    }

    #toast-banner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* ズーム操作ガイド（拡大モード時） */
    #zoom-tip {
      position: absolute;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(44, 36, 59, 0.84);
      color: #fff9db;
      padding: 6px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.25s;
      z-index: 12;
      white-space: nowrap;
    }

    #zoom-tip.show {
      opacity: 1;
    }

    /* ==========================================================================
       スタート画面・クリア画面オーバーレイ
       ========================================================================== */
    .overlay-screen {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, rgba(67, 50, 97, 0.92) 0%, rgba(35, 26, 52, 0.96) 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 30;
      transition: opacity 0.3s ease;
    }

    .overlay-screen.hidden {
      display: none;
    }

    .card-panel {
      background: linear-gradient(180deg, #fffdf5 0%, #fff3d1 100%);
      border: 5px solid #f5b727;
      border-radius: 32px;
      max-width: 640px;
      width: 100%;
      padding: 22px 24px 26px;
      text-align: center;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45), inset 0 4px 0 #ffffff;
      color: #3d2c1e;
      max-height: 94dvh;
      overflow-y: auto;
    }

    .title-logo {
      font-size: clamp(28px, 5vw, 44px);
      font-weight: 900;
      color: #5b3e82;
      text-shadow: 0 3px 0 #ffe066, 0 5px 10px rgba(91, 62, 130, 0.2);
      margin: 4px 0 8px;
      letter-spacing: 0.03em;
    }

    .subtitle {
      font-size: clamp(14px, 2.2vw, 18px);
      color: #6b5344;
      font-weight: 700;
      margin: 0 0 14px;
      line-height: 1.5;
    }

    /* タイトル画面のミミッキュ見本イラスト */
    .preview-box {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 16px;
      background: #f9edd0;
      border: 3px dashed #e0b354;
      border-radius: 22px;
      padding: 10px 16px;
      margin: 0 auto 18px;
      max-width: 480px;
    }

    #preview-canvas {
      width: 96px;
      height: 108px;
      flex-shrink: 0;
    }

    .mimikyu-tips {
      text-align: left;
      font-size: clamp(13px, 2vw, 15px);
      line-height: 1.6;
      color: #4f3928;
      font-weight: 700;
    }

    .mimikyu-tips span {
      display: inline-block;
      background: #ffe066;
      padding: 1px 8px;
      border-radius: 999px;
      margin-bottom: 3px;
      color: #4a2e00;
    }

    .difficulty-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-top: 8px;
    }

    @media (max-width: 540px) {
      .difficulty-grid {
        grid-template-columns: 1fr;
      }
      #hud {
        padding: 6px 8px;
        gap: 4px;
      }
      .hud-btn {
        padding: 7px 10px;
        font-size: 13px;
      }
    }

    .diff-btn {
      appearance: none;
      border: none;
      border-radius: 22px;
      padding: 14px 10px;
      cursor: pointer;
      font-family: inherit;
      transition: transform 0.14s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.14s;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
    }

    .diff-btn:hover {
      transform: translateY(-3px);
    }

    .diff-btn:active {
      transform: translateY(2px) scale(0.97);
    }

    .diff-easy {
      background: linear-gradient(180deg, #b2f2bb 0%, #69db7c 100%);
      color: #134e24;
      border: 3px solid #ebfbee;
      box-shadow: 0 5px 0 #37b24d;
    }

    .diff-normal {
      background: linear-gradient(180deg, #ffe066 0%, #fcc419 100%);
      color: #4d3200;
      border: 3px solid #fff9db;
      box-shadow: 0 5px 0 #e67700;
    }

    .diff-hard {
      background: linear-gradient(180deg, #ffc9c9 0%, #ff8787 100%);
      color: #5c1414;
      border: 3px solid #fff5f5;
      box-shadow: 0 5px 0 #e03131;
    }

    .diff-title {
      font-size: clamp(18px, 2.8vw, 23px);
      font-weight: 900;
    }

    .diff-desc {
      font-size: 12px;
      font-weight: 800;
      opacity: 0.9;
    }

    /* クリア画面用 */
    .clear-stars {
      font-size: 42px;
      letter-spacing: 6px;
      margin: 4px 0;
      animation: bounceStar 1.2s infinite ease-in-out;
    }

    @keyframes bounceStar {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }

    .clear-actions {
      display: flex;
      justify-content: center;
      gap: 14px;
      flex-wrap: wrap;
      margin-top: 18px;
    }

    .action-btn {
      appearance: none;
      border: none;
      border-radius: 999px;
      padding: 14px 26px;
      font-family: inherit;
      font-size: clamp(16px, 2.5vw, 20px);
      font-weight: 900;
      cursor: pointer;
      transition: transform 0.14s ease;
    }

    .action-btn:active {
      transform: translateY(2px) scale(0.97);
    }

    .btn-next {
      background: linear-gradient(180deg, #ffd43b 0%, #fab005 100%);
      color: #472d00;
      border: 3px solid #fff9db;
      box-shadow: 0 5px 0 #d97706;
    }

    .btn-retry {
      background: linear-gradient(180deg, #d0bfff 0%, #9775fa 100%);
      color: #25134d;
      border: 3px solid #f3f0ff;
      box-shadow: 0 5px 0 #6741d9;
    }
  </style>
</head>
<body>
  <div id="app">
    <!-- 上部HUD -->
    <header id="hud">
      <div class="hud-group">
        <div id="stage-label" class="stage-badge">ステージ 1：ピカチュウの広場</div>
        <div class="counter-box">
          <span class="counter-label">ミミッキュ：</span>
          <div id="target-icons"></div>
        </div>
      </div>

      <div class="hud-group">
        <button id="btn-hint" class="hud-btn" type="button" aria-label="ヒント">💡 ヒント</button>
        <button id="btn-zoom" class="hud-btn" type="button" aria-label="拡大切り替え">🔍 むしめがね</button>
        <button id="btn-sound" class="hud-btn" type="button" aria-label="おとのオンオフ">🔊 おと：ON</button>
        <button id="btn-menu" class="hud-btn" type="button" aria-label="もどる">🏠 もどる</button>
      </div>
    </header>

    <!-- メインゲームキャンバス -->
    <main id="canvas-container">
      <canvas id="game-canvas"></canvas>
      <div id="toast-banner">やったね！ミミッキュを みつけたよ！</div>
      <div id="zoom-tip">指1本で うごかせるよ！もう一度「むしめがね」で ぜんたい表示</div>
    </main>

    <!-- タイトル画面 -->
    <section id="title-screen" class="overlay-screen">
      <div class="card-panel">
        <div style="font-size: 15px; font-weight: 800; color: #8c6239;">👻 みんなと かくれんぼ！ 👻</div>
        <h1 class="title-logo">ミミッキュを さがせ！</h1>
        <p class="subtitle">
          たくさんの ピカチュウや なかまたちの なかに<br />
          <strong>ミミッキュ</strong>が かくれているよ！タップして みつけよう！
        </p>

        <div class="preview-box">
          <canvas id="preview-canvas" width="140" height="160"></canvas>
          <div class="mimikyu-tips">
            <span>みつける ポイント！</span><br />
            ・かたっぽの <strong>おみみが おれまがっている</strong>よ<br />
            ・クレヨンで かいた <strong>ぐるぐるおめめ</strong><br />
            ・おなかの ところに <strong>ほんとうの おめめ</strong><br />
            ・しっぽが <strong>木のえだ</strong>に なっているよ！
          </div>
        </div>

        <div style="font-size: 16px; font-weight: 900; color: #5b3e82; margin-bottom: 6px;">
          あそぶ むずかしさを えらんでね！
        </div>
        <div class="difficulty-grid">
          <button class="diff-btn diff-easy" type="button" data-diff="easy">
            <span class="diff-title">🌟 かんたん</span>
            <span class="diff-desc">ミミッキュ 1ぴき<br />おおきくて みつけやすい！</span>
          </button>
          <button class="diff-btn diff-normal" type="button" data-diff="normal">
            <span class="diff-title">⚡ ふつう</span>
            <span class="diff-desc">ミミッキュ 3びき<br />にぎやかな 広場！</span>
          </button>
          <button class="diff-btn diff-hard" type="button" data-diff="hard">
            <span class="diff-title">👑 むずかしい</span>
            <span class="diff-desc">ミミッキュ 5ひき<br />いっぱい かくれてるよ！</span>
          </button>
        </div>
      </div>
    </section>

    <!-- ステージクリア画面 -->
    <section id="clear-screen" class="overlay-screen hidden">
      <div class="card-panel">
        <div class="clear-stars">🌟 🎉 🌟</div>
        <h2 class="title-logo" style="font-size: clamp(26px, 4.5vw, 38px);">ステージ クリア！</h2>
        <p id="clear-message" class="subtitle">
          かくれんぼ していた ミミッキュを みんな みつけたよ！<br />
          とっても じょうずだね！
        </p>
        <div class="clear-actions">
          <button id="btn-next-stage" class="action-btn btn-next" type="button">つぎの ステージへ ▶</button>
          <button id="btn-back-title" class="action-btn btn-retry" type="button">むずかしさを えらぶ</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    /**
     * ============================================================================
     * ミミッキュを さがせ！ (Where's Mimikyu?)
     * HTML5 Canvas スタンドアロン・オフライン対応ゲーム
     * ============================================================================
     */

    // --------------------------------------------------------------------------
    // 1. Web Audio API 効果音エンジン（外部音声ファイル不要・iPad Safari対応）
    // --------------------------------------------------------------------------
    class SoundEngine {
      constructor() {
        this.ctx = null;
        this.enabled = true;
      }

      unlock() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) {
            this.ctx = new AudioCtx();
          }
        }
        if (this.ctx && this.ctx.state === "suspended") {
          this.ctx.resume().catch(() => {});
        }
      }

      playTone(freq, type, duration, delay = 0, volume = 0.16, slideTo = null) {
        if (!this.enabled) return;
        this.unlock();
        if (!this.ctx) return;

        const now = this.ctx.currentTime + delay;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideTo) {
          osc.frequency.exponentialRampToValueAtTime(slideTo, now + duration);
        }

        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.linearRampToValueAtTime(volume, now + 0.02);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.start(now);
        osc.stop(now + duration + 0.02);
      }

      // ミミッキュを見つけたときのキラキラ音
      playFound() {
        this.playTone(587.33, "triangle", 0.16, 0.0, 0.2);   // D5
        this.playTone(783.99, "triangle", 0.18, 0.09, 0.2);  // G5
        this.playTone(987.77, "triangle", 0.22, 0.18, 0.22); // B5
        this.playTone(1174.66, "sine", 0.35, 0.27, 0.22);    // D6
      }

      // ステージクリアのファンファーレ
      playClear() {
        const notes = [
          { f: 523.25, d: 0.14, t: 0.0 },
          { f: 659.25, d: 0.14, t: 0.13 },
          { f: 783.99, d: 0.14, t: 0.26 },
          { f: 1046.50, d: 0.35, t: 0.40 },
          { f: 880.00, d: 0.16, t: 0.62 },
          { f: 1046.50, d: 0.50, t: 0.78 }
        ];
        notes.forEach(n => {
          this.playTone(n.f, "triangle", n.d, n.t, 0.22);
          this.playTone(n.f * 0.5, "sine", n.d, n.t, 0.12);
        });
      }

      // ピカチュウや他のキャラをタップしたときの楽しい音
      playBoing(pitchFactor = 1.0) {
        const base = 360 * pitchFactor;
        this.playTone(base, "sine", 0.16, 0, 0.14, base * 1.45);
      }

      // ヒントボタンを押したときのやさしい音
      playHint() {
        this.playTone(659.25, "sine", 0.22, 0, 0.15);
        this.playTone(880.00, "sine", 0.32, 0.12, 0.15);
      }

      // UIボタンタップ音
      playClick() {
        this.playTone(520, "sine", 0.08, 0, 0.12, 680);
      }
    }

    const sound = new SoundEngine();

    // --------------------------------------------------------------------------
    // 2. ステージ設定と難易度パラメータ
    // --------------------------------------------------------------------------
    const STAGES = [
      {
        id: 1,
        name: "ステージ 1：ピカチュウの広場",
        bgTop: "#9be7ff",
        bgBottom: "#95e06c",
        groundAccent: "#7bc950",
        decorType: "plaza",
        praise: "ピカチュウたちの なかから ばっちり みつけたね！"
      },
      {
        id: 2,
        name: "ステージ 2：もりのおまつり",
        bgTop: "#ffe8a3",
        bgBottom: "#6ec47f",
        groundAccent: "#52a864",
        decorType: "forest",
        praise: "もりの きのこの おうちでも ミミッキュを はっけん！"
      },
      {
        id: 3,
        name: "ステージ 3：おもちゃのへや",
        bgTop: "#ffd6e7",
        bgBottom: "#ffeed6",
        groundAccent: "#f7d4a8",
        decorType: "toyroom",
        praise: "ぬいぐるみに まぎれた ミミッキュも おみとおしだね！"
      },
      {
        id: 4,
        name: "ステージ 4：ハロウィンのおしろ",
        bgTop: "#5c4d8a",
        bgBottom: "#8a75b8",
        groundAccent: "#735ea3",
        decorType: "castle",
        praise: "ハロウィンのおしろの ミミッキュたちも 大よろこび！"
      }
    ];

    const DIFFICULTIES = {
      easy: {
        label: "かんたん",
        mimikyuCount: 1,
        distractorCount: 18,
        scale: 1.32,
        pikachuRatio: 0.45
      },
      normal: {
        label: "ふつう",
        mimikyuCount: 3,
        distractorCount: 40,
        scale: 1.0,
        pikachuRatio: 0.50
      },
      hard: {
        label: "むずかしい",
        mimikyuCount: 5,
        distractorCount: 74,
        scale: 0.78,
        pikachuRatio: 0.56
      }
    };

    // --------------------------------------------------------------------------
    // 3. プロシージャル・キャラクター描画ライブラリ
    //    すべてのキャラクター・アイテムをベクター風イラストで丁寧に描画
    // --------------------------------------------------------------------------

    /**
     * 主役：ミミッキュ (Mimikyu)
     * - クリーム色〜淡い黄色の布
     * - 片方の耳がくったり折れ曲がっている
     * - クレヨンで手描きしたようなぐるぐる目とギザギザの口、オレンジ色のほっぺ
     * - 胸のあたりから覗く本物のつぶらな黒い目
     * - 稲妻型の木の枝のしっぽ
     */
    function drawMimikyu(ctx, time, state) {
      const { found, hopOffset, happyPhase } = state;
      ctx.save();
      ctx.translate(0, hopOffset);

      if (found) {
        const wobble = Math.sin(happyPhase * 8) * 0.08;
        ctx.rotate(wobble);
      }

      // 足元の影
      ctx.fillStyle = "rgba(35, 25, 45, 0.22)";
      ctx.beginPath();
      ctx.ellipse(0, 34, 24, 7, 0, 0, Math.PI * 2);
      ctx.fill();

      // --- 木の枝のしっぽ（右側） ---
      ctx.save();
      ctx.translate(18, 18);
      ctx.rotate(found ? Math.sin(time * 9) * 0.22 : Math.sin(time * 2.5) * 0.05);
      ctx.fillStyle = "#8d5b3c";
      ctx.strokeStyle = "#4a2c18";
      ctx.lineWidth = 2.2;
      ctx.lineJoin = "round";
      ctx.beginPath();
      ctx.moveTo(-2, 4);
      ctx.lineTo(10, -4);
      ctx.lineTo(7, -10);
      ctx.lineTo(22, -20);
      ctx.lineTo(25, -14);
      ctx.lineTo(14, -5);
      ctx.lineTo(17, 1);
      ctx.lineTo(2, 9);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
      // 木目の線
      ctx.strokeStyle = "#693e24";
      ctx.lineWidth = 1.3;
      ctx.beginPath();
      ctx.moveTo(4, 3);
      ctx.lineTo(18, -13);
      ctx.stroke();
      ctx.restore();

      // --- 体の布（ひらひら裾） ---
      const creamFill = "#f7efc8";
      const creamShade = "#e6da9e";
      const outline = "#463b32";

      ctx.fillStyle = creamFill;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.5;
      ctx.lineJoin = "round";

      ctx.beginPath();
      ctx.moveTo(-18, -2);
      ctx.quadraticCurveTo(-24, 16, -26, 29);
      // 裾のギザギザ布
      ctx.lineTo(-18, 25);
      ctx.lineTo(-11, 32);
      ctx.lineTo(-3, 26);
      ctx.lineTo(5, 32);
      ctx.lineTo(13, 25);
      ctx.lineTo(22, 30);
      ctx.quadraticCurveTo(21, 14, 17, -2);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 裾から少しのぞく影のモヤモヤ
      ctx.fillStyle = "#2b2233";
      ctx.beginPath();
      ctx.ellipse(-6, 30, 5, 3.2, 0.2, 0, Math.PI * 2);
      ctx.ellipse(6, 30, 5, 3.2, -0.2, 0, Math.PI * 2);
      ctx.fill();

      // --- 布のおなかの「本物の目」 ---
      ctx.fillStyle = "#1f1926";
      ctx.beginPath();
      ctx.ellipse(-7, 13, 3.3, 4.1, 0, 0, Math.PI * 2);
      ctx.ellipse(7, 13, 3.3, 4.1, 0, 0, Math.PI * 2);
      ctx.fill();
      // わずかなハイライト（見つけたときはキラキラ）
      ctx.fillStyle = found ? "#fff3a1" : "#9c8fb0";
      ctx.beginPath();
      ctx.arc(-8, 11.8, found ? 1.5 : 1.0, 0, Math.PI * 2);
      ctx.arc(6, 11.8, found ? 1.5 : 1.0, 0, Math.PI * 2);
      ctx.fill();

      // --- 首のくびれと傾いた頭＋折れ曲がった耳 ---
      ctx.save();
      ctx.translate(0, -4);
      const tilt = found ? Math.sin(time * 7) * 0.12 - 0.14 : -0.14;
      ctx.rotate(tilt);

      // 左耳（真っ直ぐめだけど少しヨレている）
      ctx.fillStyle = creamFill;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(-12, -16);
      ctx.quadraticCurveTo(-20, -36, -15, -49);
      ctx.quadraticCurveTo(-7, -37, -5, -18);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 左耳先の黒塗り（布の模様）
      ctx.fillStyle = "#362e2b";
      ctx.beginPath();
      ctx.moveTo(-16.5, -37);
      ctx.quadraticCurveTo(-18, -44, -15, -49);
      ctx.quadraticCurveTo(-10, -42, -9.5, -36);
      ctx.quadraticCurveTo(-13, -38, -16.5, -37);
      ctx.fill();

      // 右耳（ミミッキュ最大の特徴：途中からカクンと折れ曲がっている！）
      ctx.fillStyle = creamFill;
      ctx.beginPath();
      ctx.moveTo(6, -18);
      ctx.lineTo(13, -34);
      ctx.lineTo(29, -24);
      ctx.lineTo(24, -17);
      ctx.lineTo(13, -24);
      ctx.lineTo(12, -15);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 右耳先の黒塗り
      ctx.fillStyle = "#362e2b";
      ctx.beginPath();
      ctx.moveTo(21, -29);
      ctx.lineTo(29, -24);
      ctx.lineTo(24, -17);
      ctx.lineTo(18, -21);
      ctx.closePath();
      ctx.fill();

      // 頭の丸み（少しぼこぼこした布感）
      ctx.fillStyle = creamFill;
      ctx.beginPath();
      ctx.moveTo(-17, -4);
      ctx.quadraticCurveTo(-21, -18, -8, -21);
      ctx.quadraticCurveTo(0, -23, 9, -20);
      ctx.quadraticCurveTo(20, -17, 17, -3);
      ctx.quadraticCurveTo(15, 4, 0, 4);
      ctx.quadraticCurveTo(-15, 4, -17, -4);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // --- クレヨンで描いたラクガキ顔 ---
      // オレンジ色のぐるぐるほっぺ
      ctx.strokeStyle = "#f07c3e";
      ctx.lineWidth = 2.1;
      [-11, 11].forEach((cx) => {
        ctx.beginPath();
        ctx.arc(cx, -5, 3.2, 0, Math.PI * 1.8);
        ctx.arc(cx + 0.5, -5, 1.5, 0, Math.PI * 2);
        ctx.stroke();
      });

      // クレヨン風のぐるぐるおめめ
      ctx.strokeStyle = "#2b2420";
      ctx.lineWidth = 2.0;
      [-6.5, 6.5].forEach((ex) => {
        ctx.beginPath();
        ctx.arc(ex, -11, 3.0, 0.2, Math.PI * 1.9);
        ctx.moveTo(ex - 1.5, -11);
        ctx.arc(ex, -11, 1.3, 0, Math.PI * 1.7);
        ctx.stroke();
      });

      // ギザギザの手描きスマイル
      ctx.strokeStyle = "#2b2420";
      ctx.lineWidth = 1.9;
      ctx.beginPath();
      ctx.moveTo(-7, -2.5);
      ctx.lineTo(-4, -0.5);
      ctx.lineTo(-1.5, -3);
      ctx.lineTo(1.5, -0.5);
      ctx.lineTo(4, -3);
      ctx.lineTo(7, -1);
      ctx.stroke();

      ctx.restore(); // 頭ここまで

      // 見つけた後のハートエフェクト
      if (found) {
        const pulse = 1 + Math.sin(time * 8) * 0.15;
        drawMiniHeart(ctx, -24, -34, 6 * pulse, "#ff5c8a");
        drawMiniHeart(ctx, 25, -30, 5 * pulse, "#ff85a1");
      }

      ctx.restore();
    }

    /**
     * まぎらわしいお友達①：ピカチュウ (Pikachu)
     * 鮮やかな黄色、ピンと立った黒い先端の耳、丸い瞳と白いハイライト、赤いほっぺ、稲妻しっぽ
     */
    function drawPikachu(ctx, time, state) {
      const { hopOffset, variant = 0 } = state;
      ctx.save();
      ctx.translate(0, hopOffset);

      // 影
      ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
      ctx.beginPath();
      ctx.ellipse(0, 33, 22, 6.5, 0, 0, Math.PI * 2);
      ctx.fill();

      const bodyYellow = "#ffd426";
      const outline = "#3b2810";

      // 稲妻しっぽ（滑らかな黄色い稲妻）
      ctx.save();
      ctx.translate(15, 16);
      ctx.rotate(Math.sin(time * 3 + variant) * 0.08);
      ctx.fillStyle = bodyYellow;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.3;
      ctx.lineJoin = "round";
      ctx.beginPath();
      ctx.moveTo(0, 4);
      ctx.lineTo(12, -2);
      ctx.lineTo(8, -9);
      ctx.lineTo(24, -18);
      ctx.lineTo(27, -9);
      ctx.lineTo(15, -2);
      ctx.lineTo(18, 5);
      ctx.lineTo(2, 10);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();
      ctx.restore();

      // ピンと立った両耳
      [
        { angle: -0.36, x: -9 },
        { angle: 0.36, x: 9 }
      ].forEach((ear) => {
        ctx.save();
        ctx.translate(ear.x, -16);
        ctx.rotate(ear.angle);
        ctx.fillStyle = bodyYellow;
        ctx.strokeStyle = outline;
        ctx.lineWidth = 2.3;
        ctx.beginPath();
        ctx.ellipse(0, -14, 5.2, 16, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        // 耳先の黒
        ctx.fillStyle = "#241d18";
        ctx.beginPath();
        ctx.ellipse(0, -23, 4.1, 7.2, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });

      // ふっくらした体と頭
      ctx.fillStyle = bodyYellow;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.4;
      ctx.beginPath();
      ctx.moveTo(-16, -2);
      ctx.quadraticCurveTo(-22, 14, -16, 28);
      ctx.quadraticCurveTo(0, 32, 16, 28);
      ctx.quadraticCurveTo(22, 14, 16, -2);
      ctx.quadraticCurveTo(18, -18, 0, -19);
      ctx.quadraticCurveTo(-18, -18, -16, -2);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // ぱっちりした黒い瞳＋白いハイライト
      ctx.fillStyle = "#1f1916";
      ctx.beginPath();
      ctx.arc(-7.5, -7, 3.6, 0, Math.PI * 2);
      ctx.arc(7.5, -7, 3.6, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      ctx.arc(-8.5, -8.2, 1.4, 0, Math.PI * 2);
      ctx.arc(6.5, -8.2, 1.4, 0, Math.PI * 2);
      ctx.fill();

      // 真っ赤な丸いほっぺ
      ctx.fillStyle = "#ff4242";
      ctx.beginPath();
      ctx.arc(-12.5, -1.5, 4.3, 0, Math.PI * 2);
      ctx.arc(12.5, -1.5, 4.3, 0, Math.PI * 2);
      ctx.fill();

      // 小さな鼻とw字のお口
      ctx.fillStyle = "#2b1d12";
      ctx.beginPath();
      ctx.arc(0, -4.2, 1.3, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = "#2b1d12";
      ctx.lineWidth = 1.8;
      ctx.beginPath();
      ctx.moveTo(-4.5, -1);
      ctx.quadraticCurveTo(-2.2, 1.5, 0, -0.8);
      ctx.quadraticCurveTo(2.2, 1.5, 4.5, -1);
      ctx.stroke();

      // 小さな手
      ctx.fillStyle = bodyYellow;
      ctx.beginPath();
      ctx.ellipse(-11, 12, 4.5, 6, 0.3, 0, Math.PI * 2);
      ctx.ellipse(11, 12, 4.5, 6, -0.3, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      ctx.restore();
    }

    /**
     * まぎらわしいお友達②：ピチュー風ちびっこイエロー (Pichu-like)
     * 淡いレモンイエロー、ひし形っぽい大きな耳、ピンクのほっぺ、黒い首元のギザギザ
     */
    function drawPichu(ctx, time, state) {
      const { hopOffset } = state;
      ctx.save();
      ctx.translate(0, hopOffset + 4);
      ctx.scale(0.86, 0.86);

      ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
      ctx.beginPath();
      ctx.ellipse(0, 30, 19, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      const lemon = "#fff078";
      const outline = "#3b2c1a";

      // 大きなひし形耳
      [-1, 1].forEach((dir) => {
        ctx.save();
        ctx.translate(dir * 10, -14);
        ctx.rotate(dir * 0.42);
        ctx.fillStyle = "#2b2420";
        ctx.strokeStyle = outline;
        ctx.lineWidth = 2.4;
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.lineTo(dir * -9, -14);
        ctx.lineTo(0, -28);
        ctx.lineTo(dir * 9, -14);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = lemon;
        ctx.beginPath();
        ctx.moveTo(0, -4);
        ctx.lineTo(dir * -4.5, -14);
        ctx.lineTo(0, -21);
        ctx.lineTo(dir * 4.5, -14);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      });

      // 体
      ctx.fillStyle = lemon;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.4;
      ctx.beginPath();
      ctx.ellipse(0, 14, 14, 14, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 首のギザギザ襟
      ctx.fillStyle = "#2b2420";
      ctx.beginPath();
      ctx.moveTo(-11, 2);
      ctx.lineTo(-5, 9);
      ctx.lineTo(0, 4);
      ctx.lineTo(5, 9);
      ctx.lineTo(11, 2);
      ctx.closePath();
      ctx.fill();

      // 大きめの頭
      ctx.fillStyle = lemon;
      ctx.beginPath();
      ctx.ellipse(0, -7, 17, 14, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 瞳とピンクほっぺ
      ctx.fillStyle = "#211a16";
      ctx.beginPath();
      ctx.arc(-7, -8, 3.6, 0, Math.PI * 2);
      ctx.arc(7, -8, 3.6, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      ctx.arc(-8, -9.2, 1.4, 0, Math.PI * 2);
      ctx.arc(6, -9.2, 1.4, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#ff85a1";
      ctx.beginPath();
      ctx.arc(-11.5, -3, 3.8, 0, Math.PI * 2);
      ctx.arc(11.5, -3, 3.8, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();
    }

    /**
     * お友達③：イーブイ風もふもふキツネ (Eevee-like)
     */
    function drawEevee(ctx, time, state) {
      const { hopOffset } = state;
      ctx.save();
      ctx.translate(0, hopOffset + 2);

      ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
      ctx.beginPath();
      ctx.ellipse(0, 31, 21, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      const brown = "#c68b59";
      const cream = "#fff4d6";
      const outline = "#4a2e19";

      // ふさふさしっぽ
      ctx.fillStyle = brown;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.3;
      ctx.beginPath();
      ctx.ellipse(16, 14, 12, 8, -0.5, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 長いウサギ風の耳
      [-1, 1].forEach((dir) => {
        ctx.save();
        ctx.translate(dir * 8, -14);
        ctx.rotate(dir * 0.32);
        ctx.fillStyle = brown;
        ctx.beginPath();
        ctx.ellipse(0, -13, 5.5, 15, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = "#6e4226";
        ctx.beginPath();
        ctx.ellipse(0, -13, 2.6, 10, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });

      // 体と首のクリーム色もふもふ
      ctx.fillStyle = brown;
      ctx.beginPath();
      ctx.ellipse(0, 14, 14, 14, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = cream;
      ctx.beginPath();
      ctx.ellipse(0, 5, 16, 8, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 頭
      ctx.fillStyle = brown;
      ctx.beginPath();
      ctx.ellipse(0, -7, 16, 13.5, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 瞳
      ctx.fillStyle = "#2b190e";
      ctx.beginPath();
      ctx.arc(-6.5, -7, 3.4, 0, Math.PI * 2);
      ctx.arc(6.5, -7, 3.4, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      ctx.arc(-7.5, -8.2, 1.3, 0, Math.PI * 2);
      ctx.arc(5.5, -8.2, 1.3, 0, Math.PI * 2);
      ctx.fill();

      ctx.restore();
    }

    /**
     * お友達④：ゲンガー風ニコニコおばけ (Gengar-like)
     */
    function drawGhostFriend(ctx, time, state) {
      const { hopOffset } = state;
      ctx.save();
      ctx.translate(0, hopOffset);

      ctx.fillStyle = "rgba(35, 25, 45, 0.22)";
      ctx.beginPath();
      ctx.ellipse(0, 33, 23, 6.5, 0, 0, Math.PI * 2);
      ctx.fill();

      const purple = "#7950f2";
      const outline = "#2b1654";

      ctx.fillStyle = purple;
      ctx.strokeStyle = outline;
      ctx.lineWidth = 2.4;
      ctx.lineJoin = "round";

      // トゲトゲ耳と丸い体
      ctx.beginPath();
      ctx.moveTo(-22, 6);
      ctx.quadraticCurveTo(-24, -12, -16, -28);
      ctx.lineTo(-8, -19);
      ctx.lineTo(0, -25);
      ctx.lineTo(8, -19);
      ctx.lineTo(16, -28);
      ctx.quadraticCurveTo(24, -12, 22, 6);
      ctx.quadraticCurveTo(24, 24, 12, 28);
      ctx.lineTo(6, 23);
      ctx.lineTo(0, 28);
      ctx.lineTo(-6, 23);
      ctx.lineTo(-12, 28);
      ctx.quadraticCurveTo(-24, 24, -22, 6);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 赤いキリッとした目
      ctx.fillStyle = "#ff4d6d";
      ctx.beginPath();
      ctx.moveTo(-12, -6);
      ctx.lineTo(-4, -2);
      ctx.lineTo(-11, 1);
      ctx.closePath();
      ctx.moveTo(12, -6);
      ctx.lineTo(4, -2);
      ctx.lineTo(11, 1);
      ctx.closePath();
      ctx.fill();

      // ニカッと笑う白いお口
      ctx.fillStyle = "#ffffff";
      ctx.beginPath();
      ctx.arc(0, 6, 12, 0.1 * Math.PI, 0.9 * Math.PI);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      ctx.restore();
    }

    /**
     * お友達⑤：プリン風ピンクのまるっこキャラ (Jigglypuff-like)
     */
    function drawPinkPuff(ctx, time, state) {
      const { hopOffset } = state;
      ctx.save();
      ctx.translate(0, hopOffset + 2);

      ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
      ctx.beginPath();
      ctx.ellipse(0, 31, 20, 6, 0, 0, Math.PI * 2);
      ctx.fill();

      const pink = "#ff9ebb";
      const outline = "#5c273b";

      // 三角耳
      [-1, 1].forEach((dir) => {
        ctx.fillStyle = pink;
        ctx.strokeStyle = outline;
        ctx.lineWidth = 2.3;
        ctx.beginPath();
        ctx.moveTo(dir * 7, -14);
        ctx.lineTo(dir * 18, -26);
        ctx.lineTo(dir * 18, -8);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      });

      // まんまるボディ
      ctx.fillStyle = pink;
      ctx.beginPath();
      ctx.arc(0, 4, 22, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 前髪のくるん
      ctx.beginPath();
      ctx.arc(0, -13, 6.5, 0, Math.PI * 1.65);
      ctx.stroke();

      // 大きな青い瞳
      [-8, 8].forEach((ex) => {
        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.arc(ex, 2, 5.2, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#228be6";
        ctx.beginPath();
        ctx.arc(ex, 2, 3.6, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.arc(ex - 1.2, 0.8, 1.3, 0, Math.PI * 2);
        ctx.fill();
      });

      ctx.restore();
    }

    /**
     * 小道具：モンスターボール / オレンのみ / ちょうちん
     */
    function drawPropItem(ctx, time, state) {
      const { variant = 0, hopOffset } = state;
      ctx.save();
      ctx.translate(0, hopOffset + 8);

      if (variant % 3 === 0) {
        // モンスターボール風ボール
        ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
        ctx.beginPath();
        ctx.ellipse(0, 22, 16, 5, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.lineWidth = 2.4;
        ctx.strokeStyle = "#2b2420";
        ctx.fillStyle = "#ff4d4d";
        ctx.beginPath();
        ctx.arc(0, 6, 15, Math.PI, 0);
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.arc(0, 6, 15, 0, Math.PI);
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(-15, 6);
        ctx.lineTo(15, 6);
        ctx.stroke();

        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.arc(0, 6, 4.5, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
      } else if (variant % 3 === 1) {
        // オレンのみ風青い木の実
        ctx.fillStyle = "rgba(35, 25, 45, 0.2)";
        ctx.beginPath();
        ctx.ellipse(0, 22, 15, 5, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = "#339af0";
        ctx.strokeStyle = "#183153";
        ctx.lineWidth = 2.3;
        ctx.beginPath();
        ctx.arc(0, 7, 14, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        // 葉っぱ
        ctx.fillStyle = "#51cf66";
        ctx.beginPath();
        ctx.ellipse(5, -8, 7, 4, -0.4, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
      } else {
        // キラキラ星クッション
        ctx.fillStyle = "#ffd43b";
        ctx.strokeStyle = "#5c3c00";
        ctx.lineWidth = 2.2;
        ctx.beginPath();
        for (let i = 0; i < 10; i++) {
          const r = i % 2 === 0 ? 17 : 8;
          const a = (i * Math.PI) / 5 - Math.PI / 2;
          const px = Math.cos(a) * r;
          const py = Math.sin(a) * r + 6;
          if (i === 0) ctx.moveTo(px, py);
          else ctx.lineTo(px, py);
        }
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      }

      ctx.restore();
    }

    function drawMiniHeart(ctx, x, y, size, color) {
      ctx.save();
      ctx.translate(x, y);
      ctx.fillStyle = color;
      ctx.beginPath();
      ctx.moveTo(0, size * 0.35);
      ctx.bezierCurveTo(-size, -size * 0.4, -size * 0.5, -size * 1.1, 0, -size * 0.45);
      ctx.bezierCurveTo(size * 0.5, -size * 1.1, size, -size * 0.4, 0, size * 0.35);
      ctx.fill();
      ctx.restore();
    }

    // --------------------------------------------------------------------------
    // 4. メインゲーム状態管理クラス
    // --------------------------------------------------------------------------
    class WheresMimikyuGame {
      constructor() {
        this.canvas = document.getElementById("game-canvas");
        this.ctx = this.canvas.getContext("2d");

        this.previewCanvas = document.getElementById("preview-canvas");
        this.previewCtx = this.previewCanvas.getContext("2d");

        this.stageIndex = 0;
        this.difficultyKey = "easy";
        this.entities = [];
        this.particles = [];
        this.bgProps = [];

        this.foundCount = 0;
        this.totalTargets = 1;
        this.isPlaying = false;

        // ヒント用スポットライト
        this.hintTarget = null;
        this.hintTimer = 0;

        // ズーム＆パン（拡大むしめがねモード）
        this.zoomed = false;
        this.panX = 0;
        this.panY = 0;
        this.isDragging = false;
        this.dragMoved = false;
        this.lastPointer = { x: 0, y: 0 };

        // ワールド仮想解像度（レスポンシブにフィット）
        this.worldWidth = 1200;
        this.worldHeight = 800;

        this.toastTimeout = null;
        this.lastTime = 0;

        this.bindUI();
        this.resize();
        window.addEventListener("resize", () => this.resize());
      }

      bindUI() {
        // 難易度ボタン
        document.querySelectorAll(".diff-btn").forEach((btn) => {
          btn.addEventListener("click", () => {
            sound.unlock();
            sound.playClick();
            this.difficultyKey = btn.dataset.diff;
            this.stageIndex = 0;
            this.startStage();
          });
        });

        // ヒントボタン
        document.getElementById("btn-hint").addEventListener("click", () => {
          if (!this.isPlaying) return;
          sound.playHint();
          const unfound = this.entities.filter((e) => e.type === "mimikyu" && !e.found);
          if (unfound.length > 0) {
            this.hintTarget = unfound[Math.floor(Math.random() * unfound.length)];
            this.hintTimer = 4.2; // 4.2秒間やさしく光る
            // 拡大モード中ならヒント対象が見える位置へカメラを移動
            if (this.zoomed) {
              this.centerCameraOn(this.hintTarget.x, this.hintTarget.y);
            }
          }
        });

        // むしめがね（拡大）ボタン
        document.getElementById("btn-zoom").addEventListener("click", () => {
          if (!this.isPlaying) return;
          sound.playClick();
          this.zoomed = !this.zoomed;
          const btn = document.getElementById("btn-zoom");
          const tip = document.getElementById("zoom-tip");
          if (this.zoomed) {
            btn.textContent = "🔍 ぜんたい表示";
            tip.classList.add("show");
            this.panX = 0;
            this.panY = 0;
          } else {
            btn.textContent = "🔍 むしめがね";
            tip.classList.remove("show");
            this.panX = 0;
            this.panY = 0;
          }
        });

        // おとボタン
        document.getElementById("btn-sound").addEventListener("click", () => {
          sound.enabled = !sound.enabled;
          if (sound.enabled) {
            sound.unlock();
            sound.playClick();
          }
          document.getElementById("btn-sound").textContent = sound.enabled
            ? "🔊 おと：ON"
            : "🔇 おと：OFF";
        });

        // もどるボタン
        document.getElementById("btn-menu").addEventListener("click", () => {
          sound.playClick();
          this.isPlaying = false;
          document.getElementById("clear-screen").classList.add("hidden");
          document.getElementById("title-screen").classList.remove("hidden");
        });

        // クリア画面：つぎのステージへ
        document.getElementById("btn-next-stage").addEventListener("click", () => {
          sound.playClick();
          this.stageIndex = (this.stageIndex + 1) % STAGES.length;
          this.startStage();
        });

        // クリア画面：むずかしさをえらぶ
        document.getElementById("btn-back-title").addEventListener("click", () => {
          sound.playClick();
          document.getElementById("clear-screen").classList.add("hidden");
          document.getElementById("title-screen").classList.remove("hidden");
        });

        // ポインター入力（タッチ & マウス統合）
        this.canvas.addEventListener("pointerdown", (e) => this.onPointerDown(e));
        this.canvas.addEventListener("pointermove", (e) => this.onPointerMove(e));
        this.canvas.addEventListener("pointerup", (e) => this.onPointerUp(e));
        this.canvas.addEventListener("pointercancel", () => {
          this.isDragging = false;
        });
      }

      resize() {
        const container = document.getElementById("canvas-container");
        const rect = container.getBoundingClientRect();
        const dpr = Math.min(window.devicePixelRatio || 1, 2);

        this.canvas.width = Math.max(1, Math.floor(rect.width * dpr));
        this.canvas.height = Math.max(1, Math.floor(rect.height * dpr));
        this.ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        this.viewWidth = rect.width;
        this.viewHeight = rect.height;

        // 画面比率に合わせて仮想ワールドの縦横比も自然に合わせる
        const aspect = this.viewWidth / Math.max(1, this.viewHeight);
        if (aspect >= 1) {
          this.worldHeight = 760;
          this.worldWidth = Math.round(760 * aspect);
        } else {
          this.worldWidth = 760;
          this.worldHeight = Math.round(760 / aspect);
        }

        if (this.isPlaying) {
          this.clampPan();
        }
      }

      getTransform() {
        const baseScale = Math.min(
          this.viewWidth / this.worldWidth,
          this.viewHeight / this.worldHeight
        );
        const zoomFactor = this.zoomed ? 1.75 : 1.0;
        const scale = baseScale * zoomFactor;
        const offsetX = (this.viewWidth - this.worldWidth * scale) * 0.5 + this.panX;
        const offsetY = (this.viewHeight - this.worldHeight * scale) * 0.5 + this.panY;
        return { scale, offsetX, offsetY };
      }

      clampPan() {
        if (!this.zoomed) {
          this.panX = 0;
          this.panY = 0;
          return;
        }
        const baseScale = Math.min(
          this.viewWidth / this.worldWidth,
          this.viewHeight / this.worldHeight
        );
        const scale = baseScale * 1.75;
        const maxPanX = Math.max(0, (this.worldWidth * scale - this.viewWidth) * 0.5 + 20);
        const maxPanY = Math.max(0, (this.worldHeight * scale - this.viewHeight) * 0.5 + 20);
        this.panX = Math.max(-maxPanX, Math.min(maxPanX, this.panX));
        this.panY = Math.max(-maxPanY, Math.min(maxPanY, this.panY));
      }

      centerCameraOn(wx, wy) {
        const baseScale = Math.min(
          this.viewWidth / this.worldWidth,
          this.viewHeight / this.worldHeight
        );
        const scale = baseScale * 1.75;
        this.panX = (this.worldWidth * 0.5 - wx) * scale;
        this.panY = (this.worldHeight * 0.5 - wy) * scale;
        this.clampPan();
      }

      screenToWorld(sx, sy) {
        const { scale, offsetX, offsetY } = this.getTransform();
        return {
          x: (sx - offsetX) / scale,
          y: (sy - offsetY) / scale
        };
      }

      startStage() {
        this.resize();
        document.getElementById("title-screen").classList.add("hidden");
        document.getElementById("clear-screen").classList.add("hidden");

        // ズームリセット
        this.zoomed = false;
        this.panX = 0;
        this.panY = 0;
        document.getElementById("btn-zoom").textContent = "🔍 むしめがね";
        document.getElementById("zoom-tip").classList.remove("show");

        const stage = STAGES[this.stageIndex];
        const diff = DIFFICULTIES[this.difficultyKey];

        document.getElementById("stage-label").textContent = stage.name;

        this.totalTargets = diff.mimikyuCount;
        this.foundCount = 0;
        this.hintTarget = null;
        this.hintTimer = 0;
        this.particles = [];
        this.entities = [];

        this.updateHudBadges();
        this.generateScene(stage, diff);

        this.isPlaying = true;
      }

      updateHudBadges() {
        const container = document.getElementById("target-icons");
        container.innerHTML = "";
        for (let i = 0; i < this.totalTargets; i++) {
          const badge = document.createElement("span");
          const isFound = i < this.foundCount;
          badge.className = `mini-badge ${isFound ? "found" : "unfound"}`;
          badge.textContent = isFound ? "★" : "👻";
          container.appendChild(badge);
        }
      }

      generateScene(stage, diff) {
        const marginX = 68;
        const marginTop = 78;
        const marginBottom = 56;
        const usableW = Math.max(240, this.worldWidth - marginX * 2);
        const usableH = Math.max(240, this.worldHeight - marginTop - marginBottom);

        // 背景の装飾オブジェクト配置（木・きのこ・つみき・お城の塔など）
        this.bgProps = [];
        const propCount = 12;
        for (let i = 0; i < propCount; i++) {
          this.bgProps.push({
            x: marginX * 0.6 + ((i + 0.5) / propCount) * (this.worldWidth - marginX * 1.2) + (Math.random() - 0.5) * 40,
            y: marginTop * 0.75 + Math.random() * (usableH * 0.92),
            scale: 0.85 + Math.random() * 0.45,
            variant: i
          });
        }
        this.bgProps.sort((a, b) => a.y - b.y);

        // 配置候補ポイント（ポアソンディスク風の重なりすぎ防止グリッド＋ジッター）
        const totalChars = diff.mimikyuCount + diff.distractorCount;
        const cols = Math.ceil(Math.sqrt(totalChars * (usableW / usableH)));
        const rows = Math.ceil(totalChars / cols);
        const cellW = usableW / cols;
        const cellH = usableH / rows;

        const slots = [];
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            const jx = (Math.random() - 0.5) * cellW * 0.68;
            const jy = (Math.random() - 0.5) * cellH * 0.68;
            slots.push({
              x: marginX + (c + 0.5) * cellW + jx,
              y: marginTop + (r + 0.5) * cellH + jy
            });
          }
        }

        // スロットをシャッフル
        for (let i = slots.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [slots[i], slots[j]] = [slots[j], slots[i]];
        }

        // 1. まずミミッキュを配置（お互いが近づきすぎないように距離チェック）
        const placedMimikyus = [];
        const minTargetDist = Math.min(usableW, usableH) / (diff.mimikyuCount + 1.2);

        for (let i = 0; i < diff.mimikyuCount; i++) {
          let chosen = slots.pop() || {
            x: marginX + Math.random() * usableW,
            y: marginTop + Math.random() * usableH
          };

          // 他のミミッキュと少し離す
          for (let attempt = 0; attempt < slots.length; attempt++) {
            const candidate = slots[attempt];
            const tooClose = placedMimikyus.some(
              (m) => Math.hypot(m.x - candidate.x, m.y - candidate.y) < minTargetDist
            );
            if (!tooClose) {
              chosen = slots.splice(attempt, 1)[0];
              break;
            }
          }

          const entity = {
            id: `mimikyu-${i}`,
            type: "mimikyu",
            x: chosen.x,
            y: chosen.y,
            scale: diff.scale * (0.95 + Math.random() * 0.1),
            flipX: Math.random() < 0.5,
            found: false,
            hopVel: 0,
            hopOffset: 0,
            happyPhase: 0,
            variant: i
          };
          placedMimikyus.push(entity);
          this.entities.push(entity);
        }

        // 2. まぎらわしい仲間たち・小道具を配置
        const otherTypes = ["pichu", "eevee", "ghost", "pinkpuff", "prop"];
        for (let i = 0; i < diff.distractorCount; i++) {
          const pos = slots[i % slots.length] || {
            x: marginX + Math.random() * usableW,
            y: marginTop + Math.random() * usableH
          };
          // スロットを一周したら少しずらす
          const extraJitterX = i >= slots.length ? (Math.random() - 0.5) * 45 : 0;
          const extraJitterY = i >= slots.length ? (Math.random() - 0.5) * 45 : 0;

          const isPikachu = Math.random() < diff.pikachuRatio;
          const charType = isPikachu
            ? "pikachu"
            : otherTypes[Math.floor(Math.random() * otherTypes.length)];

          this.entities.push({
            id: `dist-${i}`,
            type: charType,
            x: Math.max(marginX * 0.7, Math.min(this.worldWidth - marginX * 0.7, pos.x + extraJitterX)),
            y: Math.max(marginTop * 0.8, Math.min(this.worldHeight - marginBottom * 0.6, pos.y + extraJitterY)),
            scale: diff.scale * (0.9 + Math.random() * 0.18),
            flipX: Math.random() < 0.5,
            found: false,
            hopVel: 0,
            hopOffset: 0,
            happyPhase: 0,
            variant: i
          });
        }

        // Y座標順にソートして奥行き（手前・奥の重なり）を表現
        this.entities.sort((a, b) => a.y - b.y);
      }

      onPointerDown(e) {
        if (!this.isPlaying) return;
        sound.unlock();
        const rect = this.canvas.getBoundingClientRect();
        const sx = e.clientX - rect.left;
        const sy = e.clientY - rect.top;

        this.isDragging = true;
        this.dragMoved = false;
        this.lastPointer = { x: sx, y: sy };
      }

      onPointerMove(e) {
        if (!this.isPlaying || !this.isDragging) return;
        const rect = this.canvas.getBoundingClientRect();
        const sx = e.clientX - rect.left;
        const sy = e.clientY - rect.top;

        const dx = sx - this.lastPointer.x;
        const dy = sy - this.lastPointer.y;

        if (Math.hypot(dx, dy) > 6) {
          this.dragMoved = true;
        }

        if (this.zoomed && this.dragMoved) {
          this.panX += dx;
          this.panY += dy;
          this.clampPan();
        }

        this.lastPointer = { x: sx, y: sy };
      }

      onPointerUp(e) {
        if (!this.isPlaying) return;
        const wasDrag = this.dragMoved;
        this.isDragging = false;

        // 拡大時の画面ドラッグ移動だった場合はタップ判定しない
        if (this.zoomed && wasDrag) return;

        const rect = this.canvas.getBoundingClientRect();
        const sx = e.clientX - rect.left;
        const sy = e.clientY - rect.top;
        const worldPt = this.screenToWorld(sx, sy);

        this.handleTap(worldPt.x, worldPt.y);
      }

      handleTap(wx, wy) {
        // 1. まず未発見のミミッキュに対して広めの優しいヒットボックスで判定（幼児・iPad向け配慮）
        let hitMimikyu = null;
        let bestMimikyuDist = Infinity;

        for (const ent of this.entities) {
          if (ent.type === "mimikyu" && !ent.found) {
            const hitRadius = 46 * ent.scale;
            const d = Math.hypot(wx - ent.x, wy - (ent.y - 6 * ent.scale));
            if (d <= hitRadius && d < bestMimikyuDist) {
              bestMimikyuDist = d;
              hitMimikyu = ent;
            }
          }
        }

        if (hitMimikyu) {
          this.discoverMimikyu(hitMimikyu);
          return;
        }

        // 2. 他のキャラクターをタップした場合（ペナルティなし！楽しくピョンと跳ねる）
        for (let i = this.entities.length - 1; i >= 0; i--) {
          const ent = this.entities[i];
          const r = 34 * ent.scale;
          const d = Math.hypot(wx - ent.x, wy - ent.y);
          if (d <= r) {
            ent.hopVel = -240;
            sound.playBoing(0.9 + Math.random() * 0.35);
            this.spawnSparkles(ent.x, ent.y - 20 * ent.scale, 6, "#ffffff");
            return;
          }
        }

        // 3. 地面タップでも小さな音符・きらめきが出る
        this.spawnSparkles(wx, wy, 4, "#fff3bf");
      }

      discoverMimikyu(mimikyu) {
        mimikyu.found = true;
        mimikyu.hopVel = -340;
        mimikyu.happyPhase = 0;

        if (this.hintTarget === mimikyu) {
          this.hintTarget = null;
          this.hintTimer = 0;
        }

        this.foundCount++;
        this.updateHudBadges();
        sound.playFound();

        // 派手なハート＆おほしさまパーティクル
        this.spawnSparkles(mimikyu.x, mimikyu.y - 16, 22, "#ffe066", true);

        const remaining = this.totalTargets - this.foundCount;
        if (remaining > 0) {
          this.showToast(`やったね！あと ${remaining}ひき だよ！`);
        } else {
          this.showToast("ぜんぶ みつけたよ！すごーい！");
          setTimeout(() => this.onStageClear(), 950);
        }
      }

      showToast(text) {
        const banner = document.getElementById("toast-banner");
        banner.textContent = text;
        banner.classList.add("show");
        clearTimeout(this.toastTimeout);
        this.toastTimeout = setTimeout(() => {
          banner.classList.remove("show");
        }, 2100);
      }

      onStageClear() {
        this.isPlaying = false;
        sound.playClear();
        const stage = STAGES[this.stageIndex];
        document.getElementById("clear-message").innerHTML =
          `「${stage.name}」の ミミッキュを みんな みつけたよ！<br />${stage.praise}`;
        document.getElementById("clear-screen").classList.remove("hidden");
      }

      spawnSparkles(x, y, count, color, includeHearts = false) {
        const colors = [color, "#ff8787", "#74c0fc", "#ffd43b", "#b197fc"];
        for (let i = 0; i < count; i++) {
          const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
          const speed = 60 + Math.random() * 140;
          this.particles.push({
            x,
            y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed - 50,
            life: 0.75 + Math.random() * 0.45,
            maxLife: 1.1,
            size: 5 + Math.random() * 6,
            color: colors[i % colors.length],
            isHeart: includeHearts && i % 3 === 0
          });
        }
      }

      update(dt, time) {
        // ヒントタイマー更新
        if (this.hintTimer > 0) {
          this.hintTimer = Math.max(0, this.hintTimer - dt);
          if (this.hintTimer === 0) {
            this.hintTarget = null;
          }
        }

        // エンティティのジャンプ物理更新
        for (const ent of this.entities) {
          if (ent.hopOffset < 0 || ent.hopVel !== 0) {
            ent.hopOffset += ent.hopVel * dt;
            ent.hopVel += 880 * dt;
            if (ent.hopOffset >= 0) {
              ent.hopOffset = 0;
              ent.hopVel = 0;
            }
          }
          if (ent.found) {
            ent.happyPhase += dt;
            // 見つけたミミッキュは嬉しそうに時々ピョンピョンする
            if (ent.hopOffset === 0 && Math.sin(time * 4 + ent.variant) > 0.96) {
              ent.hopVel = -160;
            }
          }
        }

        // パーティクル更新
        for (let i = this.particles.length - 1; i >= 0; i--) {
          const p = this.particles[i];
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.vy += 180 * dt;
          p.life -= dt;
          if (p.life <= 0) {
            this.particles.splice(i, 1);
          }
        }
      }

      drawBackground(ctx, stage, time) {
        const w = this.worldWidth;
        const h = this.worldHeight;

        // 空と地面のグラデーション
        const grad = ctx.createLinearGradient(0, 0, 0, h);
        grad.addColorStop(0, stage.bgTop);
        grad.addColorStop(0.24, stage.bgTop);
        grad.addColorStop(0.28, stage.bgBottom);
        grad.addColorStop(1, stage.groundAccent);
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, h);

        // 地面のやさしい模様（水玉や草むら）
        ctx.fillStyle = "rgba(255, 255, 255, 0.16)";
        for (let gx = 40; gx < w; gx += 120) {
          for (let gy = h * 0.3; gy < h; gy += 110) {
            ctx.beginPath();
            ctx.ellipse(gx + ((gy / 110) % 2) * 50, gy, 24, 9, 0, 0, Math.PI * 2);
            ctx.fill();
          }
        }

        // ステージ別の背景アクセント
        if (stage.decorType === "plaza") {
          // ふわふわ雲
          this.drawCloud(ctx, w * 0.18 + Math.sin(time * 0.3) * 12, 52, 1.0);
          this.drawCloud(ctx, w * 0.76 + Math.cos(time * 0.25) * 14, 46, 0.85);
        } else if (stage.decorType === "castle") {
          // 大きなお月さまとお星さま
          ctx.fillStyle = "#fff3bf";
          ctx.beginPath();
          ctx.arc(w * 0.84, 58, 30, 0, Math.PI * 2);
          ctx.fill();
        }

        // 背景プロップ（木・きのこ・つみき・ランタン）
        for (const prop of this.bgProps) {
          ctx.save();
          ctx.translate(prop.x, prop.y);
          ctx.scale(prop.scale, prop.scale);
          this.drawStageProp(ctx, stage.decorType, prop.variant);
          ctx.restore();
        }
      }

      drawCloud(ctx, x, y, scale) {
        ctx.save();
        ctx.translate(x, y);
        ctx.scale(scale, scale);
        ctx.fillStyle = "rgba(255, 255, 255, 0.85)";
        ctx.beginPath();
        ctx.arc(-22, 4, 16, 0, Math.PI * 2);
        ctx.arc(0, -4, 22, 0, Math.PI * 2);
        ctx.arc(24, 4, 17, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      drawStageProp(ctx, type, variant) {
        if (type === "plaza") {
          // まるい木とお花
          ctx.fillStyle = "#8d5b3c";
          ctx.fillRect(-6, -12, 12, 24);
          ctx.fillStyle = "#40c057";
          ctx.beginPath();
          ctx.arc(0, -24, 22, 0, Math.PI * 2);
          ctx.fill();
          ctx.fillStyle = "#69db7c";
          ctx.beginPath();
          ctx.arc(-7, -29, 12, 0, Math.PI * 2);
          ctx.fill();
        } else if (type === "forest") {
          // かわいい水玉きのこ
          ctx.fillStyle = "#fff3bf";
          ctx.fillRect(-7, -8, 14, 18);
          ctx.fillStyle = variant % 2 === 0 ? "#ff6b6b" : "#ffa94d";
          ctx.beginPath();
          ctx.arc(0, -10, 22, Math.PI, 0);
          ctx.closePath();
          ctx.fill();
          ctx.fillStyle = "#ffffff";
          ctx.beginPath();
          ctx.arc(-8, -18, 4, 0, Math.PI * 2);
          ctx.arc(7, -17, 3.5, 0, Math.PI * 2);
          ctx.fill();
        } else if (type === "toyroom") {
          // カラフルつみき
          ctx.fillStyle = variant % 2 === 0 ? "#74c0fc" : "#ff8787";
          ctx.strokeStyle = "#495057";
          ctx.lineWidth = 2;
          ctx.fillRect(-16, -16, 32, 26);
          ctx.strokeRect(-16, -16, 32, 26);
          ctx.fillStyle = "#ffe066";
          ctx.beginPath();
          ctx.moveTo(-18, -16);
          ctx.lineTo(0, -32);
          ctx.lineTo(18, -16);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        } else {
          // ハロウィンかぼちゃランタン
          ctx.fillStyle = "#ff922b";
          ctx.strokeStyle = "#4a2500";
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.ellipse(0, -4, 19, 15, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
          ctx.fillStyle = "#fff3bf";
          ctx.beginPath();
          ctx.arc(-6, -6, 2.5, 0, Math.PI * 2);
          ctx.arc(6, -6, 2.5, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      render(time) {
        const ctx = this.ctx;
        ctx.clearRect(0, 0, this.viewWidth, this.viewHeight);

        const stage = STAGES[this.stageIndex];
        const { scale, offsetX, offsetY } = this.getTransform();

        ctx.save();
        ctx.translate(offsetX, offsetY);
        ctx.scale(scale, scale);

        // 1. 背景描画
        this.drawBackground(ctx, stage, time);

        // 2. キャラクター群描画
        for (const ent of this.entities) {
          ctx.save();
          ctx.translate(ent.x, ent.y);
          ctx.scale(ent.flipX ? -ent.scale : ent.scale, ent.scale);

          switch (ent.type) {
            case "mimikyu":
              drawMimikyu(ctx, time, ent);
              break;
            case "pikachu":
              drawPikachu(ctx, time, ent);
              break;
            case "pichu":
              drawPichu(ctx, time, ent);
              break;
            case "eevee":
              drawEevee(ctx, time, ent);
              break;
            case "ghost":
              drawGhostFriend(ctx, time, ent);
              break;
            case "pinkpuff":
              drawPinkPuff(ctx, time, ent);
              break;
            default:
              drawPropItem(ctx, time, ent);
              break;
          }
          ctx.restore();

          // 見つけたミミッキュにキラキラのリングバッジを表示
          if (ent.type === "mimikyu" && ent.found) {
            ctx.save();
            ctx.translate(ent.x, ent.y - 4 * ent.scale);
            const ringScale = 1 + Math.sin(time * 5) * 0.06;
            ctx.scale(ringScale, ringScale);
            ctx.strokeStyle = "#ffd43b";
            ctx.lineWidth = 4;
            ctx.setLineDash([8, 6]);
            ctx.beginPath();
            ctx.arc(0, 0, 42 * ent.scale, 0, Math.PI * 2);
            ctx.stroke();
            ctx.restore();
          }
        }

        // 3. ヒントの金色のやさしいスポットライトリング
        if (this.hintTarget && !this.hintTarget.found && this.hintTimer > 0) {
          const hx = this.hintTarget.x;
          const hy = this.hintTarget.y - 6;
          const pulse = 54 + Math.sin(time * 7) * 12;

          ctx.save();
          const radial = ctx.createRadialGradient(hx, hy, 10, hx, hy, pulse + 16);
          radial.addColorStop(0, "rgba(255, 243, 191, 0.15)");
          radial.addColorStop(0.75, "rgba(255, 212, 59, 0.42)");
          radial.addColorStop(1, "rgba(255, 212, 59, 0)");
          ctx.fillStyle = radial;
          ctx.beginPath();
          ctx.arc(hx, hy, pulse + 16, 0, Math.PI * 2);
          ctx.fill();

          ctx.strokeStyle = "#fff9db";
          ctx.lineWidth = 4;
          ctx.beginPath();
          ctx.arc(hx, hy, pulse, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }

        // 4. パーティクル（星・ハート）描画
        for (const p of this.particles) {
          const alpha = Math.max(0, p.life / p.maxLife);
          ctx.save();
          ctx.globalAlpha = alpha;
          if (p.isHeart) {
            drawMiniHeart(ctx, p.x, p.y, p.size * 1.4, p.color);
          } else {
            ctx.fillStyle = p.color;
            ctx.beginPath();
            ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
            ctx.fill();
          }
          ctx.restore();
        }

        ctx.restore();
      }

      renderPreview(time) {
        const ctx = this.previewCtx;
        ctx.clearRect(0, 0, this.previewCanvas.width, this.previewCanvas.height);
        ctx.save();
        ctx.translate(70, 96);
        ctx.scale(1.45, 1.45);
        drawMimikyu(ctx, time, {
          found: true,
          hopOffset: Math.sin(time * 4) * -3,
          happyPhase: time * 0.5
        });
        ctx.restore();
      }
    }

    // --------------------------------------------------------------------------
    // 5. メインアニメーションループ起動
    // --------------------------------------------------------------------------
    window.addEventListener("load", () => {
      const game = new WheresMimikyuGame();

      function loop(nowMs) {
        const time = nowMs * 0.001;
        const dt = Math.min(0.05, game.lastTime ? (nowMs - game.lastTime) * 0.001 : 0.016);
        game.lastTime = nowMs;

        if (game.isPlaying) {
          game.update(dt, time);
          game.render(time);
        } else {
          // タイトル画面表示中は見本ミミッキュを可愛く動かす
          game.renderPreview(time);
        }

        requestAnimationFrame(loop);
      }

      requestAnimationFrame(loop);
    });
  </script>
</body>
</html>
