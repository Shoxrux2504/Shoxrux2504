<svg width="1000" height="220" viewBox="0 0 1000 220" xmlns="http://w3.org">
  <defs>
    <linearGradient id="shootGold" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#f59e0b" stop-opacity="0"/>
      <stop offset="100%" stop-color="#fde047" stop-opacity="0.95"/>
    </linearGradient>
    <linearGradient id="shootWhite" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#ffffff" stop-opacity="0"/>
      <stop offset="100%" stop-color="#ffffff" stop-opacity="0.9"/>
    </linearGradient>
    <linearGradient id="shootBlue" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38bdf8" stop-opacity="0"/>
      <stop offset="100%" stop-color="#93c5fd" stop-opacity="0.9"/>
    </linearGradient>
  </defs>

  <!-- Orqa fon -->
  <rect x="1" y="1" width="998" height="218" fill="#0d1117" stroke="#30363d" stroke-width="1.5" rx="12"/>

  <!-- Uchayotgan yulduz 1 (Oltin meteor) -->
  <g>
    <rect x="0" y="0" width="95" height="2" fill="url(#shootGold)" rx="1"/>
    <circle cx="95" cy="1" r="2.4" fill="#fde047"/>
    <animateTransform attributeName="transform" type="translate" from="-150 -40" to="750 240" dur="4.5s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.1;0.35;0.45;1" dur="4.5s" repeatCount="indefinite"/>
  </g>

  <!-- Uchayotgan yulduz 2 (Oq meteor) -->
  <g>
    <rect x="0" y="0" width="110" height="2" fill="url(#shootWhite)" rx="1"/>
    <circle cx="110" cy="1" r="2.2" fill="#ffffff"/>
    <animateTransform attributeName="transform" type="translate" from="200 -50" to="1050 240" dur="6s" begin="2s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.1;0.35;0.45;1" dur="6s" begin="2s" repeatCount="indefinite"/>
  </g>

  <!-- Uchayotgan yulduz 3 (Ko'k meteor) -->
  <g>
    <rect x="0" y="0" width="80" height="1.5" fill="url(#shootBlue)" rx="1"/>
    <circle cx="80" cy="0.75" r="2" fill="#93c5fd"/>
    <animateTransform attributeName="transform" type="translate" from="420 -30" to="1150 180" dur="5.5s" begin="3.5s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.1;0.35;0.45;1" dur="5.5s" begin="3.5s" repeatCount="indefinite"/>
  </g>

  <!-- Kosmos bo'ylab uchib yuruvchi yulduzlar -->
  <circle cx="0" cy="40" r="1.8" fill="#f59e0b">
    <animateTransform attributeName="transform" type="translate" from="-20 0" to="1020 0" dur="14s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;0.9;0.9;0" dur="14s" repeatCount="indefinite"/>
  </circle>
  <circle cx="0" cy="175" r="2" fill="#38bdf8">
    <animateTransform attributeName="transform" type="translate" from="-20 0" to="1020 0" dur="19s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;0.9;0.9;0" dur="19s" repeatCount="indefinite"/>
  </circle>
  <circle cx="220" cy="0" r="1.6" fill="#fde047">
    <animateTransform attributeName="transform" type="translate" from="0 230" to="0 -20" dur="15s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;0.85;0.85;0" dur="15s" repeatCount="indefinite"/>
  </circle>
  <circle cx="780" cy="0" r="1.8" fill="#3fb950">
    <animateTransform attributeName="transform" type="translate" from="0 230" to="0 -20" dur="17s" repeatCount="indefinite"/>
    <animate attributeName="opacity" values="0;0.85;0.85;0" dur="17s" repeatCount="indefinite"/>
  </circle>

  <!-- Miltillovchi yulduzlar -->
  <circle cx="65" cy="35" r="1.6" fill="#ffffff">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="2.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="190" cy="180" r="2" fill="#f59e0b">
    <animate attributeName="opacity" values="1;0.2;1" dur="3.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="260" cy="45" r="1.8" fill="#ffffff">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="4.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="320" cy="150" r="1.6" fill="#38bdf8">
    <animate attributeName="opacity" values="1;0.15;1" dur="2.8s" repeatCount="indefinite"/>
  </circle>
  <circle cx="410" cy="30" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="3.8s" repeatCount="indefinite"/>
  </circle>
  <circle cx="580" cy="25" r="1.7" fill="#fde047">
    <animate attributeName="opacity" values="1;0.2;1" dur="2.4s" repeatCount="indefinite"/>
  </circle>
  <circle cx="640" cy="185" r="2" fill="#ffffff">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="710" cy="40" r="1.6" fill="#f59e0b">
    <animate attributeName="opacity" values="1;0.2;1" dur="3.6s" repeatCount="indefinite"/>
  </circle>
  <circle cx="830" cy="170" r="2" fill="#a78bfa">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="2.6s" repeatCount="indefinite"/>
  </circle>
  <circle cx="945" cy="45" r="1.8" fill="#ffffff">
    <animate attributeName="opacity" values="1;0.2;1" dur="4.8s" repeatCount="indefinite"/>
  </circle>

  <!-- Chap tarafdagi yulduzlar turkumi -->
  <g>
    <polygon points="90,120 135,45 170,105 140,160" fill="none" stroke="rgba(245, 158, 11, 0.25)" stroke-width="1"/>
    <line x1="135" y1="45" x2="140" y2="160" stroke="rgba(255, 255, 255, 0.15)" stroke-width="1"/>
    <line x1="90" y1="120" x2="170" y2="105" stroke="rgba(245, 158, 11, 0.25)" stroke-width="1"/>
    <circle cx="90" cy="120" r="2.5" fill="#9ca3af"/>
    <circle cx="135" cy="45" r="2.5" fill="#ffffff"/>
    <circle cx="170" cy="105" r="2.5" fill="#3fb950"/>
    <circle cx="140" cy="160" r="3" fill="#f59e0b"/>
    <animateTransform attributeName="transform" type="translate" values="0 0; 15 -10; 0 0" dur="9s" repeatCount="indefinite"/>
  </g>

  <!-- O'ng tarafdagi yulduzlar turkumi -->
  <g>
    <polygon points="830,105 885,85 925,125 875,115" fill="none" stroke="rgba(245, 158, 11, 0.25)" stroke-width="1"/>
    <line x1="885" y1="85" x2="875" y2="115" stroke="rgba(255, 255, 255, 0.15)" stroke-width="1"/>
    <circle cx="830" cy="105" r="2" fill="#9ca3af"/>
    <circle cx="885" cy="85" r="2.5" fill="#ffffff"/>
    <circle cx="925" cy="125" r="2" fill="#f59e0b"/>
    <circle cx="875" cy="115" r="2.5" fill="#38bdf8"/>
    <animateTransform attributeName="transform" type="translate" values="0 0; -16 12; 0 0" dur="11s" repeatCount="indefinite"/>
  </g>

  <!-- Asosiy Matn -->
  <text x="500" y="102" font-family="Segoe UI, Roboto, Helvetica, Arial, sans-serif" font-size="36" font-weight="700" fill="#ffffff" text-anchor="middle" letter-spacing="3">
    BAKHTIYOROV SHOKHRUKH
    <animate attributeName="opacity" values="0.88;1;0.88" dur="4s" repeatCount="indefinite"/>
  </text>
  <text x="500" y="148" font-family="Segoe UI, Roboto, Helvetica, Arial, sans-serif" font-size="18" font-weight="400" fill="#f59e0b" text-anchor="middle" letter-spacing="1.5">
    Frontend Developer • Uzbekistan
  </text>
</svg>





## 👨‍💻 About me

```js
const developer = {
  name: "Shokhrukh Bakhtiyorov",
  role: "Frontend Developer",
  skills: ["HTML", "CSS", "JavaScript", "Git"],
  learning: "Webflow",
  location: "Samarkand, Uzbekistan",
  languages: ["Uzbek", "Русский", "English"],
  openToFreelance: true,
};
```

## 🛠 Tech I use

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Webflow](https://img.shields.io/badge/Webflow-146EF5?style=for-the-badge&logo=webflow&logoColor=white)

## 🚀 Featured projects

| Project | Description | Stack |
|---|---|---|
| [hisoblagich](https://github.com/Shoxrux2504/hisoblagich) | Personal sales calculator | CSS |
| [Shoxrux-Front-Course](https://github.com/Shoxrux2504/Shoxrux-Front-Course) | Frontend course practice | HTML |

## 💼 Let's work together

[Upwork](https://www.upwork.com/freelancers/YOUR-LINK) · [GitHub](https://github.com/Shoxrux2504) · [Telegram](https://t.me/shokhrukh2504)

## 💼 Let's work together

[Upwork](https://www.upwork.com/freelancers/YOUR-LINK) · [GitHub](https://github.com/Shoxrux2504)
