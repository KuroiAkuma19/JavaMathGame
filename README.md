# JavaMathGame

A fast-paced **Speed Math Challenge** desktop game built with **Java Swing**. Race against a 15-second per-question timer across three escalating levels of arithmetic challenges and see how high you can score.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java Swing" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

---

## Features

- **3 Progressive Levels** (3 questions per level, 9 total to win):
  - **Level 1:** Addition (`1`–`10`)
  - **Level 2:** Multiplication (`1`–`12`)
  - **Level 3:** Mixed Addition & Subtraction (`1`–`50`)
- **15-Second Countdown Timer:** Resets after every correct answer; running out of time ends the round.
- **Instant Scoring:** Earn `+10` points for every correct answer.
- **Keyboard-Driven Gameplay:** Type your answer and press `Enter` to submit immediately.
- **Input Safety:** Non-numeric entries are safely ignored instead of crashing the game.

---

## Getting Started

### Prerequisites
- **Java Development Kit (JDK)** 8 or higher (`javac` and `java` available on your `PATH`)

### Compile & Run

```bash
git clone https://github.com/KuroiAkuma19/JavaMathGame.git
cd JavaMathGame

javac MathGame.java
java MathGame
```

---

## How to Play

1. Launch the application — the first question starts immediately with a 15-second timer.
2. Type the integer answer in the text field and press **Enter**.
3. Clear 3 correct questions to advance to the next level.
4. Answer all 3 levels correctly to win, or see your final score dialog on a wrong answer or timeout.

---

## Project Structure

```text
JavaMathGame/
├── MathGame.java   # Complete Java Swing game logic and UI
└── LICENSE         # MIT License
```

---

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))
