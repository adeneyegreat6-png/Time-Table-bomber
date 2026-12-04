# Times Table Towers 🧱

A colourful, 3D, browser-based game that **teaches** multiplication tables and then **tests** them, one module at a time.

**To play:** open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). No install, no internet needed, no accounts.

## How the game works

1. **Choose a module.** Each module is one times table. They unlock in order from easiest to hardest: 1, 2, 10, 5, 11, 3, 4, 9, 6, 8, 7, 12, then a **Mixed Challenge**.
2. **Learn** (7 short steps, all animated in 3D):
   - **Groups:** "×" means "groups of". Coloured blocks drop in group by group while number chips count along (4… 8… 12).
   - **Towers:** the same blocks jump into towers. Same amount, new shape.
   - **Turn it around:** the grid spins 90° to show that 3 × 4 = 4 × 3.
   - **Skip counting:** press *Hop!* and a ball bounces along a number line while a new tower drops in.
   - **Explorer:** press any fact (e.g. 7 × 5) to build it with blocks.
   - **Top tip:** a strategy for that table (doubling, the 9s trick, "write the digit twice" for 11s…).
3. **Quiz:** 10 random questions in five styles: multiple choice, type the answer, count the blocks, find the missing number, and true or false.
   - Wrong answer: the blocks appear as a hint and you get a second try.
   - Still wrong: the answer is shown and that fact comes back later as **bonus practice**.
   - Every first-try correct answer drops a block onto your **win tower**.
4. **Celebrate:** confetti, fanfare, stars (3 stars for 10/10, 2 for 8+, 1 for 6+), a spinning trophy tower, and a list of facts to practise. **6/10 unlocks the next module.**

## Coming back every day: streak + robot

**Daily streak (forgiving by design)**
- **Daily goal:** finish 1 lesson or 1 quiz. Any score counts, because effort counts.
- The home screen shows the streak, a flame (grey until today's goal is done) and the last 7 days (🔥 played, 💤 rest day).
- **Rest days 💤:** if a day is missed, a saved rest day keeps the streak going automatically. Kids start with 1, earn another every 7 days, and can hold up to 2.
- **No punishment:** if the streak does end, the robot says "Welcome back! I missed you" and gives a rest day back. It never says "you lost your streak". Anxious children quit games that make them feel they failed.

**My robot (avatar)**
- The robot buddy belongs to the child: they choose its name, colour, eyes, mouth, hat and extra (cape, bow tie, medal…). It appears on every screen and jumps for joy at right answers.
- New items unlock from **stars** won in quizzes and from the child's **best-ever streak**. Unlocked items are **never taken away**, even if the streak ends.
- The first rewards come fast: the party hat unlocks after the first day, the cap after the first star. The crown needs 30 stars.

## Accessibility and learning differences

| Need | What the game does |
|---|---|
| Maths anxiety, dyscalculia, ADHD | **No timers anywhere.** Mistakes are safe and get a second try. Everything is shown with real blocks first, then numbers. |
| Dyslexia and reading difficulties | **Read aloud** (on by default) for every lesson and question, an **easy-read text** option, short sentences. |
| Visual needs | **High contrast** mode, **bigger text**, feedback never relies on colour alone (✓ / ✗ always shown). |
| Motion sensitivity, autism | **Calm mode** removes movement and confetti. It switches on automatically if the device asks for reduced motion. |
| Working memory | **Fewer choices** mode: 3 answers instead of 4 and no typing questions. One task on screen at a time. |
| Motor and keyboard users | Big buttons (56px+), full keyboard play (Tab, Enter, number keys), visible focus outlines, screen-reader labels. |
| Teachers and parents | "Unlock all modules" option, plus a "For grown-ups" explainer inside Settings. |

Progress, streak and robot are saved in the browser on that device only (`localStorage`). Nothing is sent anywhere.

## Tech

One file (`index.html`): plain HTML, CSS and JavaScript.
- The 3D blocks are **CSS 3D transforms** (no WebGL library), so the game stays light and works on school Chromebooks.
- Sounds are generated with the **Web Audio API** (no audio files).
- Voice uses the browser's built-in **Speech Synthesis**.
