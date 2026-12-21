# Trivia
It is a trivia game that you could challenge yourself and make your own trivia 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Quiz Quest</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0; min-height: 100vh; padding: 24px;
      display: grid; place-items: center;
      font-family: Arial, sans-serif; color: #202044;
      background: #f1efff;
    }
    main {
      width: min(650px, 100%); padding: 32px;
      background: #fffdf8; border: 3px solid #202044;
      border-radius: 24px; box-shadow: 8px 8px #202044;
    }
    h1 { font-size: 2.5rem; margin: 8px 0; }
    p { color: #66657d; line-height: 1.5; }
    button, input {
      font: inherit; border: 2px solid #202044;
      border-radius: 12px; padding: 13px; margin: 5px 0;
    }
    button { background: white; font-weight: bold; cursor: pointer; }
    button:hover { background: #e5e1ff; }
    .choices, .answers { display: grid; gap: 10px; margin-top: 18px; }
    .primary { background: #6558e8; color: white; width: 100%; }
    .back { border: 0; color: #6558e8; padding-left: 0; }
    .correct { background: #baf5da; }
    .wrong { background: #ffd4d4; }
    .notice { min-height: 25px; font-weight: bold; color: #6558e8; }
    .badge { float: right; background: #d9fff0; padding: 8px 12px; border-radius: 20px; }
    input { display: block; width: 100%; }
    @media (max-width: 500px) {
      main { padding: 22px; }
      h1 { font-size: 2rem; }
    }
  </style>
</head>
<body>
<main>
  <div class="badge" id="badge">Let’s play!</div>
  <h2>✨ Quiz Quest</h2>
  <section id="app"></section>
</main>

<script>
const app = document.querySelector("#app");
const badge = document.querySelector("#badge");

const topics = ["Geography", "Video Games", "Animals", "Sports", "Custom Made"];
const levels = ["Easy", "Medium", "Hard", "Impossible"];

const geography = {
  Easy: [
    { q: "What is the capital of Japan?", a: ["Tokyo", "Seoul", "Beijing", "Bangkok"], c: 0 },
    { q: "What is the largest ocean?", a: ["Atlantic", "Indian", "Pacific", "Arctic"], c: 2 },
    { q: "What is the capital of Canada?", a: ["Toronto", "Ottawa", "Vancouver", "Montreal"], c: 1 },
    { q: "The Sahara Desert is in which continent?", a: ["Asia", "Africa", "Europe", "Australia"], c: 1 }
  ],
  Medium: [
    { q: "What is the capital of New Zealand?", a: ["Auckland", "Wellington", "Dunedin", "Hamilton"], c: 1 },
    { q: "Which river flows through Egypt?", a: ["Nile", "Congo", "Niger", "Zambezi"], c: 0 },
    { q: "Which country has the city of Marrakech?", a: ["Morocco", "Tunisia", "Algeria", "Egypt"], c: 0 },
    { q: "Which mountain range includes Mount Everest?", a: ["Andes", "Alps", "Himalayas", "Rockies"], c: 2 }
  ],
  Hard: [
    { q: "Which country is completely surrounded by South Africa?", a: ["Eswatini", "Lesotho", "Botswana", "Namibia"], c: 1 },
    { q: "Which sea is bordered by Romania and Ukraine?", a: ["Baltic Sea", "Black Sea", "Caspian Sea", "Red Sea"], c: 1 },
    { q: "What is the capital of Bhutan?", a: ["Thimphu", "Kathmandu", "Dhaka", "Paro"], c: 0 },
    { q: "Which country contains the region of Transylvania?", a: ["Serbia", "Romania", "Bulgaria", "Hungary"], c: 1 }
  ],
  Impossible: [
    { q: "Which country contains the autonomous exclave of Nakhchivan?", a: ["Armenia", "Azerbaijan", "Georgia", "Turkey"], c: 1 },
    { q: "Which major river crosses the Equator twice?", a: ["Niger", "Zambezi", "Congo", "Orange"], c: 2 },
    { q: "Which country has the coastal exclave of Cabinda?", a: ["Angola", "Gabon", "Cameroon", "Namibia"], c: 0 },
    { q: "Which strait connects the Persian Gulf to the Gulf of Oman?", a: ["Bab-el-Mandeb", "Dardanelles", "Hormuz", "Malacca"], c: 2 },
    { q: "The Oecusse exclave belongs to which country?", a: ["Indonesia", "Timor-Leste", "Brunei", "Malaysia"], c: 1 },
    { q: "The Okavango Delta lies mainly in which country?", a: ["Namibia", "Botswana", "Zambia", "Zimbabwe"], c: 1 },
    { q: "Which sea has no coastline and is bounded by ocean currents?", a: ["Coral Sea", "Sargasso Sea", "Arabian Sea", "Bering Sea"], c: 1 },
    { q: "Where do the Blue Nile and White Nile meet?", a: ["Cairo", "Juba", "Khartoum", "Aswan"], c: 2 }
  ]
};

const otherQuestions = {
  "Video Games": [
    { q: "What is Mario’s brother called?", a: ["Wario", "Luigi", "Toad", "Yoshi"], c: 1 },
    { q: "What type of Pokémon is Pikachu?", a: ["Fire", "Water", "Electric", "Grass"], c: 2 },
    { q: "What do you need to make a torch in Minecraft?", a: ["Coal and a stick", "Sand and a stick", "Iron and wood", "A diamond"], c: 0 }
  ],
  Animals: [
    { q: "What is the tallest animal?", a: ["Elephant", "Giraffe", "Ostrich", "Camel"], c: 1 },
    { q: "How many legs does a spider have?", a: ["Six", "Eight", "Ten", "Twelve"], c: 1 },
    { q: "What is a baby frog called?", a: ["Cub", "Joey", "Tadpole", "Kit"], c: 2 }
  ],
  Sports: [
    { q: "How many players are on a soccer team on the field?", a: ["9", "10", "11", "12"], c: 2 },
    { q: "How many points is a basketball free throw?", a: ["1", "2", "3", "4"], c: 0 },
    { q: "Which sport uses a puck?", a: ["Tennis", "Ice hockey", "Golf", "Baseball"], c: 1 }
  ]
};

let topic = "";
let level = "";
let questions = [];
let customQuestions = [];
let position = 0;
let score = 0;

function showTopics() {
  badge.textContent = "Pick a topic";
  app.innerHTML = `<h1>What trivia do you want?</h1>
    <p>Choose a topic to get started.</p>
    <div class="choices">
      ${topics.map(t => `<button data-topic="${t}">${t}</button>`).join("")}
    </div>`;

  document.querySelectorAll("[data-topic]").forEach(button => {
    button.onclick = () => {
      topic = button.dataset.topic;
      if (topic === "Custom Made") showCustom();
      else showLevels();
    };
  });
}

function showLevels() {
  badge.textContent = topic;
  app.innerHTML = `<button class="back" id="back">← Change topic</button>
    <h1>How hard should it be?</h1>
    <div class="choices">
      ${levels.map(levelName => `<button data-level="${levelName}">${levelName}</button>`).join("")}
    </div>`;

  document.querySelector("#back").onclick = showTopics;
  document.querySelectorAll("[data-level]").forEach(button => {
    button.onclick = () => {
      level = button.dataset.level;
      startQuiz();
    };
  });
}

function showCustom() {
  badge.textContent = "Make your own";
  app.innerHTML = `<button class="back" id="back">← Change topic</button>
    <h1>Make your trivia!</h1>
    <p>Choice 1 is the correct answer. Add as many questions as you like.</p>
    <input id="question" placeholder="Type your question">
    <input class="choice" placeholder="Choice 1 (correct answer)">
    <input class="choice" placeholder="Choice 2">
    <input class="choice" placeholder="Choice 3">
    <input class="choice" placeholder="Choice 4">
    <button class="primary" id="add">Add question</button>
    <p id="count">${customQuestions.length} questions added</p>
    <button class="primary" id="play" ${customQuestions.length ? "" : "disabled"}>Play my trivia</button>`;

  document.querySelector("#back").onclick = showTopics;
  document.querySelector("#add").onclick = () => {
    const q = document.querySelector("#question").value.trim();
    const answers = [...document.querySelectorAll(".choice")].map(input => input.value.trim());
    if (!q || answers.some(answer => !answer)) {
      document.querySelector("#count").textContent = "Fill in the question and all 4 choices first.";
      return;
    }
    customQuestions.push({ q, a: answers, c: 0 });
    showCustom();
  };
  document.querySelector("#play").onclick = () => {
    questions = [...customQuestions];
    level = "Custom";
    position = 0;
    score = 0;
    showQuestion();
  };
}

function startQuiz() {
  if (topic === "Geography") {
    questions = [...geography[level]];
  } else {
    questions = [...otherQuestions[topic]];
  }
  questions.sort(() => Math.random() - 0.5);
  position = 0;
  score = 0;
  showQuestion();
}

function showQuestion() {
  badge.textContent = level === "Custom" ? "Custom Made" : `${topic} · ${level}`;

  if (position >= questions.length) {
    showResults();
    return;
  }

  const item = questions[position];
  app.innerHTML = `<button class="back" id="quit">← Start over</button>
    <p>Question ${position + 1} of ${questions.length} · ⭐ ${score} points</p>
    <h1>${item.q}</h1>
    <div class="answers">
      ${item.a.map((answer, i) => `<button data-answer="${i}">${answer}</button>`).join("")}
    </div>
    <p class="notice" id="notice"></p>
    <button class="primary" id="next" hidden>Next question →</button>`;

  document.querySelector("#quit").onclick = showTopics;
  document.querySelectorAll("[data-answer]").forEach(button => {
    button.onclick = () => checkAnswer(Number(button.dataset.answer));
  });
}

function checkAnswer(choice) {
  const item = questions[position];
  document.querySelectorAll("[data-answer]").forEach((button, i) => {
    button.disabled = true;
    if (i === item.c) button.classList.add("correct");
    if (i === choice && choice !== item.c) button.classList.add("wrong");
  });

  if (choice === item.c) {
    score++;
    document.querySelector("#notice").textContent = "✅ Correct! Nice one!";
  } else {
    document.querySelector("#notice").textContent = `The answer was ${item.a[item.c]}.`;
  }

  const next = document.querySelector("#next");
  next.hidden = false;
  next.onclick = () => {
    position++;
    showQuestion();
  };
}

function showResults() {
  badge.textContent = "Round complete";
  app.innerHTML = `<h1>Quiz complete! 🎉</h1>
    <p>You got <strong>${score} out of ${questions.length}</strong> right.</p>
    <button class="primary" id="again">Play again</button>
    <button id="home">Choose another topic</button>`;

  document.querySelector("#again").onclick = () => {
    if (level === "Custom") {
      position = 0;
      score = 0;
      showQuestion();
    } else {
      showLevels();
    }
  };
  document.querySelector("#home").onclick = showTopics;
}

showTopics();
</script>
</body>
</html>
