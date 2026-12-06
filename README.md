# Second Sense

A timer challenge game built with **React 19** and **Vite**, with the in-game title *"The Almost Final Countdown"*. Choose a difficulty, start the countdown, and stop the timer as close to zero as you can without letting it run out. The closer you stop, the higher your score.

🎮 **Live demo:** [khin-second-sense-react.vercel.app](https://khin-second-sense-react.vercel.app)

### Home
![Home screenshot](./screenshots/START.png)
<br><br>

### You Won
![Win screenshot](./screenshots/WON.png)
<br><br>

### You Lost
![Lost screenshot](./screenshots/LOST.png)

## Features

- **Four challenge levels**: Easy (1 second), Medium (5 seconds), Hard (15 seconds) and Pros (20 seconds)
- **Editable player name**: type a name and click **Set Name** to replace the default "unknown entity" greeting
- **Independent timers**: each challenge card runs its own countdown and shows its status (inactive or running)
- **Win result**: stop the timer in time and a dialog shows your **score**, the target time and how many seconds were left
- **Lose result**: if the timer reaches 0.00 before you stop it, a **You Lost** dialog appears
- **Result modal**: built with the native `<dialog>` element and rendered through a React portal, with a **Close** button to play again
- **Themed UI**: dark teal and aqua design with a pixel-style "The Almost Final Countdown" heading

## Tech Stack

- [React 19](https://react.dev/): UI and state management with hooks
- [Vite 4](https://vitejs.dev/) with `@vitejs/plugin-react`: dev server and build tool
- [ESLint](https://eslint.org/) with the React, React Hooks, and React Refresh plugins: linting
- CSS: custom styling

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm (included with Node.js)

### Installation

```bash
# Clone the repository
git clone https://github.com/KhinMyatMon13/second-sense-react.git

# Move into the project folder
cd second-sense-react

# Install dependencies
npm install
```

### Run locally

```bash
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint on all `.js` and `.jsx` files |

## How to Play

1. (Optional) Type your name and click **Set Name**.
2. Pick a challenge: Easy, Medium, Hard or Pros.
3. Click **Start Challenge** to start the countdown.
4. Click **Stop** when you think the time is almost up.
5. If you stop in time, you get a score based on how close you were to zero. If the timer runs out first, you lose.
6. Click **Close** on the result dialog and try another challenge.

## Scoring

The closer you stop to zero, the higher your score. For example, stopping the 5-second challenge with 1.12 seconds left gives a score of 78.

## Project Structure

```
src/
├── components/
│   ├── Player.jsx             # Player name input and greeting
│   ├── TimerChallenge.jsx     # Timer logic and Start / Stop button
│   └── ResultModal.jsx        # Win / lose dialog rendered with a portal
├── App.jsx                    # Root component
├── index.css                  # Global styles
└── main.jsx                   # App entry point
```

## What I Learned

- Using `useRef` to hold timer IDs and DOM elements without triggering re-renders
- Using `useImperativeHandle` to expose an `open()` method from the modal, so the parent can open it without knowing about the `<dialog>` internals
- Using `createPortal` to render the modal at the top level of the DOM instead of inside the challenge card
- Combining `useState` and `setInterval` to run a countdown and clean it up correctly
- Splitting the app into small, reusable components

## Future Improvements

- [ ] High-score leaderboard
- [ ] Sound effects
- [ ] Custom challenge durations
- [ ] Mobile-friendly layout

---

Built by **Khin Myat Mon**. Feel free to connect on [LinkedIn](https://www.linkedin.com/in/khin-myat-mon).
