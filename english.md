<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>英単語フラッシュカード</title>
  <style>
    body {
      font-family: sans-serif;
      background: #f4f6f9;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      padding: 16px;
    }
    .card {
      background: #ffffff;
      width: 100%;
      max-width: 360px;
      height: 220px;
      border-radius: 16px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.08);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      cursor: pointer;
      user-select: none;
      transition: transform 0.1s;
    }
    .card:active {
      transform: scale(0.98);
    }
    .label {
      font-size: 13px;
      color: #6b7280;
      margin-bottom: 12px;
    }
    .text {
      font-size: 28px;
      font-weight: bold;
      color: #111827;
    }
    .controls {
      margin-top: 24px;
      display: flex;
      gap: 12px;
    }
    button {
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      background: #2563eb;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #1d4ed8;
    }
    .progress {
      margin-top: 12px;
      font-size: 14px;
      color: #4b5563;
    }
  </style>
</head>
<body>

  <div class="card" onclick="flipCard()">
    <div class="label" id="side-label">タップして答えを表示</div>
    <div class="text" id="card-text">ubiquitous</div>
  </div>

  <div class="progress" id="progress">1 / 5</div>

  <div class="controls">
    <button onclick="prevCard()">前へ</button>
    <button onclick="flipCard()">めくる</button>
    <button onclick="nextCard()">次へ</button>
  </div>

  <script>
    // ここを増やしたり書き換えたりすればカードを変更できます
    const cards = [
      { q: "ubiquitous", a: "どこにでもある、遍在する" },
      { q: "ephemeral", a: "短命な、はかない" },
      { q: "pragmatic", a: "実用的な、現実主義的な" },
      { q: "ambiguous", a: "あいまいな、多義的な" },
      { q: "resilient", a: "回復力のある、弾力のある" }
    ];

    let currentIndex = 0;
    let isFlipped = false;

    function updateCard() {
      const card = cards[currentIndex];
      document.getElementById("card-text").textContent = isFlipped ? card.a : card.q;
      document.getElementById("side-label").textContent = isFlipped ? "答え（タップで表に戻る）" : "問題（タップして答えを表示）";
      document.getElementById("progress").textContent = `${currentIndex + 1} / ${cards.length}`;
    }

    function flipCard() {
      isFlipped = !isFlipped;
      updateCard();
    }

    function nextCard() {
      currentIndex = (currentIndex + 1) % cards.length;
      isFlipped = false;
      updateCard();
    }

    function prevCard() {
      currentIndex = (currentIndex - 1 + cards.length) % cards.length;
      isFlipped = false;
      updateCard();
    }

    updateCard();
  </script>

</body>
</html>
