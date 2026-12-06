<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Kurdish AI Avatar</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #09080c;
      font-family: system-ui, -apple-system, sans-serif;
    }

    .screen {
      position: relative;
      width: 100vw;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at 50% 25%, #2b1119 0%, #10090e 58%, #070609 100%);
      overflow: hidden;
    }

    @keyframes aliveMotion {
      0%, 100% { transform: scale(1.01) translateY(0px); }
      50% { transform: scale(1.022) translateY(-4px); }
    }

    @keyframes speakingPulse {
      0%, 100% { transform: scale(1.02) translateY(0px); filter: brightness(1.04); }
      50% { transform: scale(1.036) translateY(-3px); filter: brightness(1.09); }
    }

    @keyframes talkMouth {
      0%, 100% { ry: 2; rx: 8.5; }
      25% { ry: 8.2; rx: 11.5; }
      50% { ry: 4.5; rx: 10; }
      75% { ry: 9.2; rx: 12; }
    }

    @keyframes blinkEye {
      0%, 94%, 100% { transform: scaleY(1); }
      97% { transform: scaleY(0.08); }
    }

    .avatar-layer {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
    }

    .avatar-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center top;
      animation: aliveMotion 5s ease-in-out infinite;
    }

    .avatar-img.hidden {
      display: none;
    }

    svg#avatarSvg {
      width: 100%;
      height: 100%;
      max-width: 540px;
      object-fit: contain;
    }

    #bodyGroup {
      transform-origin: 200px 420px;
      animation: aliveMotion 4s ease-in-out infinite;
    }

    .speaking #bodyGroup,
    .avatar-img.speaking {
      animation: speakingPulse 0.65s ease-in-out infinite;
    }

    #eyesGroup {
      transform-box: fill-box;
      transform-origin: center;
      animation: blinkEye 4.5s infinite;
    }

    #mouthInner {
      transform-box: fill-box;
      transform-origin: center;
    }

    .speaking #mouthInner {
      animation: talkMouth 0.24s infinite ease-in-out;
    }

    .cam-preview {
      position: fixed;
      top: 16px;
      left: 16px;
      width: 108px;
      height: 146px;
      border-radius: 16px;
      overflow: hidden;
      border: 2px solid rgba(255, 224, 130, 0.55);
      background: rgba(0, 0, 0, 0.65);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
      display: none;
      z-index: 25;
    }

    .cam-preview.active {
      display: block;
    }

    .cam-preview video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scaleX(-1);
    }

    .controls {
      position: fixed;
      top: 58%;
      left: 50%;
      transform: translate(-50%, -50%);
      display: flex;
      align-items: center;
      gap: 28px;
      z-index: 20;
    }

    .icon-btn {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      border: 1.5px solid rgba(255, 255, 255, 0.45);
      background: rgba(20, 18, 24, 0.48);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      color: #ffffff;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 8px 22px rgba(0, 0, 0, 0.42);
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .icon-btn:active {
      transform: scale(0.92);
    }

    .icon-btn.active {
      background: rgba(212, 175, 55, 0.94);
      border-color: #ffe066;
      color: #111;
      box-shadow: 0 0 0 8px rgba(212, 175, 55, 0.24);
    }

    .icon-btn svg {
      width: 25px;
      height: 25px;
      fill: currentColor;
    }

    /* بەرسڤا دەقی یا کورت و ڕێک ل بنێ شاشێ */
    .reply-box {
      position: fixed;
      bottom: 26px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 32px);
      max-width: 460px;
      padding: 10px 14px;
      border-radius: 14px;
      background: rgba(12, 10, 15, 0.72);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 224, 130, 0.3);
      color: #fff5d6;
      font-size: 14px;
      line-height: 1.5;
      text-align: center;
      display: none;
      z-index: 25;
    }

    .reply-box.show {
      display: block;
    }
  </style>
</head>
<body>
  <div id="screen" class="screen">
    <div class="avatar-layer">
      <!-- ئەگەر avatar.jpg هەبیت دێ دیار بیت، هەکە نەبیت SVG یێ کچکێ دێ بێ کێماسی دیار بیت -->
      <img id="photoAvatar" class="avatar-img hidden" src="./avatar.jpg" alt="" />

      <svg id="avatarSvg" viewBox="0 0 400 760" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="satinRed" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#c41227"/>
            <stop offset="50%" stop-color="#7c0615"/>
            <stop offset="100%" stop-color="#45020a"/>
          </linearGradient>
          <linearGradient id="laceRed" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#e5243b" stop-opacity="0.78"/>
            <stop offset="100%" stop-color="#6b0512" stop-opacity="0.88"/>
          </linearGradient>
          <linearGradient id="goldGrad" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#fff1a6"/>
            <stop offset="45%" stop-color="#d4af37"/>
            <stop offset="100%" stop-color="#87610d"/>
          </linearGradient>
          <linearGradient id="skinGrad" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#f8d6be"/>
            <stop offset="100%" stop-color="#e5b393"/>
          </linearGradient>
        </defs>

        <g id="bodyGroup">
          <path d="M132 135 C110 240, 106 385, 124 510 C148 520, 165 498, 172 442 L228 442 C235 498, 252 520, 276 510 C294 385, 290 240, 268 135 Z" fill="#151116"/>
          <rect x="182" y="172" width="36" height="44" rx="14" fill="url(#skinGrad)"/>
          <path d="M130 215 Q200 198 270 215 L292 735 L108 735 Z" fill="url(#satinRed)"/>
          <path d="M168 212 L232 212 L244 735 L156 735 Z" fill="#ffffff" opacity="0.08"/>
          <path d="M132 218 L96 420 L118 425 L150 250 Z" fill="url(#skinGrad)"/>
          <path d="M268 218 L304 420 L282 425 L250 250 Z" fill="url(#skinGrad)"/>
          <path d="M126 212 L78 430 L84 745 L154 745 L144 370 L165 215 Z" fill="url(#laceRed)"/>
          <path d="M274 212 L322 430 L316 745 L246 745 L256 370 L235 215 Z" fill="url(#laceRed)"/>

          <g stroke="#ffb3c1" stroke-width="1.2" fill="none" opacity="0.55">
            <path d="M110 280 Q95 340 105 420"/>
            <path d="M290 280 Q305 340 295 420"/>
            <path d="M96 480 L138 480 M262 480 L304 480"/>
            <path d="M92 560 L142 560 M258 560 L308 560"/>
          </g>

          <rect x="146" y="344" width="108" height="36" rx="6" fill="url(#goldGrad)" stroke="#7c5a0b" stroke-width="1.5"/>
          <g fill="#fff3b0" opacity="0.65">
            <rect x="154" y="349" width="10" height="26" rx="2"/>
            <rect x="170" y="349" width="10" height="26" rx="2"/>
            <rect x="186" y="349" width="10" height="26" rx="2"/>
            <rect x="202" y="349" width="10" height="26" rx="2"/>
            <rect x="218" y="349" width="10" height="26" rx="2"/>
            <rect x="234" y="349" width="10" height="26" rx="2"/>
          </g>

          <g stroke="url(#goldGrad)" stroke-width="1.5">
            <line x1="172" y1="380" x2="172" y2="412"/>
            <line x1="200" y1="380" x2="200" y2="424"/>
            <line x1="228" y1="380" x2="228" y2="412"/>
          </g>
          <circle cx="172" cy="418" r="7" fill="url(#goldGrad)"/>
          <circle cx="200" cy="431" r="8.5" fill="url(#goldGrad)"/>
          <circle cx="228" cy="418" r="7" fill="url(#goldGrad)"/>

          <path d="M162 208 Q200 236 238 208" fill="none" stroke="url(#goldGrad)" stroke-width="5" stroke-linecap="round"/>
          <circle cx="200" cy="228" r="6" fill="url(#goldGrad)"/>
          <ellipse cx="106" cy="422" rx="12" ry="5" fill="none" stroke="url(#goldGrad)" stroke-width="3.5"/>
          <ellipse cx="294" cy="422" rx="12" ry="5" fill="none" stroke="url(#goldGrad)" stroke-width="3.5"/>

          <ellipse cx="200" cy="128" rx="46" ry="58" fill="url(#skinGrad)"/>
          <path d="M162 112 Q178 103 192 111" fill="none" stroke="#241816" stroke-width="3.2" stroke-linecap="round"/>
          <path d="M208 111 Q222 103 238 112" fill="none" stroke="#241816" stroke-width="3.2" stroke-linecap="round"/>

          <g id="eyesGroup">
            <ellipse cx="178" cy="124" rx="9" ry="5.5" fill="#ffffff"/>
            <circle cx="178" cy="124" r="4.2" fill="#3b2314"/>
            <circle cx="179.5" cy="122.5" r="1.4" fill="#ffffff"/>

            <ellipse cx="222" cy="124" rx="9" ry="5.5" fill="#ffffff"/>
            <circle cx="222" cy="124" r="4.2" fill="#3b2314"/>
            <circle cx="223.5" cy="122.5" r="1.4" fill="#ffffff"/>
          </g>

          <path d="M200 124 L197 142 L203 144" fill="none" stroke="#c98e6b" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
          <ellipse id="mouthInner" cx="200" cy="158" rx="9" ry="2.2" fill="#9e1b32"/>
          <path d="M190 158 Q200 164 210 158" fill="none" stroke="#7d1124" stroke-width="1.8" stroke-linecap="round"/>
          <path d="M153 118 C150 72, 250 72, 247 118 C242 98, 215 92, 200 96 C185 92, 158 98, 153 118 Z" fill="#151116"/>
        </g>
      </svg>
    </div>

    <div id="camBox" class="cam-preview">
      <video id="video" autoplay playsinline muted></video>
    </div>

    <div class="controls">
      <button id="micBtn" class="icon-btn" type="button" aria-label="Voice">
        <svg viewBox="0 0 24 24">
          <path d="M12 14a3 3 0 0 0 3-3V5a3 3 0 0 0-6 0v6a3 3 0 0 0 3 3zm5-3a5 5 0 0 1-10 0H5a7 7 0 0 0 6 6.92V21h2v-3.08A7 7 0 0 0 19 11h-2z"/>
        </svg>
      </button>

      <button id="camBtn" class="icon-btn" type="button" aria-label="Camera">
        <svg viewBox="0 0 24 24">
          <path d="M4 7h3l1.4-2h7.2L17 7h3a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2zm8 3a4 4 0 1 0 0 8 4 4 0 0 0 0-8z"/>
        </svg>
      </button>
    </div>

    <div id="replyBox" class="reply-box"></div>
  </div>

  <script>
    const screen = document.getElementById("screen");
    const photoAvatar = document.getElementById("photoAvatar");
    const avatarSvg = document.getElementById("avatarSvg");
    const micBtn = document.getElementById("micBtn");
    const camBtn = document.getElementById("camBtn");
    const camBox = document.getElementById("camBox");
    const video = document.getElementById("video");
    const replyBox = document.getElementById("replyBox");

    // پشکنینا وێنەیێ avatar.jpg: ئەگەر هەبیت دێ ڤەکەت، هەکە نەبیت SVG دێ بمینیت بێی وێنەیێ شکاو
    photoAvatar.onload = () => {
      photoAvatar.classList.remove("hidden");
      avatarSvg.style.display = "none";
    };
    photoAvatar.onerror = () => {
      photoAvatar.classList.add("hidden");
      avatarSvg.style.display = "block";
    };

    let micStream = null;
    let camStream = null;
    let isMicOn = false;
    let recognition = null;
    let speakTimer = null;

    function showReply(text) {
      replyBox.textContent = text;
      replyBox.classList.add("show");
    }

    function speakText(text) {
      showReply(text);
      screen.classList.add("speaking");
      photoAvatar.classList.add("speaking");

      clearTimeout(speakTimer);
      speakTimer = setTimeout(() => {
        screen.classList.remove("speaking");
        photoAvatar.classList.remove("speaking");
      }, 3200);

      if ("speechSynthesis" in window) {
        try {
          window.speechSynthesis.cancel();
          const utter = new SpeechSynthesisUtterance(text);
          utter.lang = "ckb";
          utter.rate = 1.0;
          utter.pitch = 1.08;
          utter.onend = () => {
            clearTimeout(speakTimer);
            screen.classList.remove("speaking");
            photoAvatar.classList.remove("speaking");
          };
          window.speechSynthesis.speak(utter);
        } catch (_) {}
      }
    }

    function makeReply(heard) {
      const t = (heard || "").trim();
      const camPart = camStream ? " کامیرە یا چالاکە و ئەز تە دبینم." : "";
      if (!t) return `ئەز یێ ل ڤێرەم و دگەل تە دئاخڤم.${camPart}`;
      if (t.includes("سڵاڤ") || t.includes("سلاڤ") || t.includes("مەرحەبا")) {
        return `سڵاڤ، گەلەک بخێر هاتی! ئەز یێ ئامادەمە دگەل تە باخڤم.${camPart}`;
      }
      if (t.includes("چاوا") || t.includes("چۆنی") || t.includes("حال")) {
        return `زۆر سوپاس، ئەز یا باشم. تو چاوایی؟${camPart}`;
      }
      return `من گوهـ ل تە بوو کو گۆت: ${t}.${camPart}`;
    }

    micBtn.addEventListener("click", async () => {
      if (!isMicOn) {
        try {
          micStream = await navigator.mediaDevices.getUserMedia({
            audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
            video: false
          });

          isMicOn = true;
          micBtn.classList.add("active");
          speakText("مایک هاتە چالاککرن، بفەرموو باخڤە.");

          const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
          if (SpeechRecognition) {
            recognition = new SpeechRecognition();
            recognition.lang = "ar-IQ";
            recognition.interimResults = false;

            recognition.onresult = (event) => {
              const spoken = event.results[0][0].transcript;
              speakText(makeReply(spoken));
            };

            recognition.onend = () => {
              if (isMicOn) {
                try { recognition.start(); } catch (_) {}
              }
            };

            recognition.start();
          }
        } catch (err) {
          showReply("مۆڵەتا مایکێ نەهاتە دان.");
        }
      } else {
        isMicOn = false;
        micBtn.classList.remove("active");
        screen.classList.remove("speaking");
        photoAvatar.classList.remove("speaking");
        if (recognition) {
          try { recognition.stop(); } catch (_) {}
        }
        if (micStream) {
          micStream.getTracks().forEach(t => t.stop());
          micStream = null;
        }
      }
    });

    camBtn.addEventListener("click", async () => {
      if (!camStream) {
        try {
          camStream = await navigator.mediaDevices.getUserMedia({
            video: { facingMode: "user" },
            audio: false
          });
          video.srcObject = camStream;
          camBox.classList.add("active");
          camBtn.classList.add("active");
        } catch (err) {
          showReply("مۆڵەتا کامیرێ نەهاتە دان.");
        }
      } else {
        camStream.getTracks().forEach(t => t.stop());
        camStream = null;
        video.srcObject = null;
        camBox.classList.remove("active");
        camBtn.classList.remove("active");
      }
    });
  </script>
</body>
</html>
