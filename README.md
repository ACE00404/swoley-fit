# 💪 Swolenormous (swoley-fit)

**The ultimate gym training app** — a random workout generator built with React, Vite, and Tailwind CSS. Pick a split, target your muscles, choose a training goal, and get an instant, structured workout with sets, reps, tempo, and rest times.



## ✨ Features

- **Workout split selection** — Choose between an *individual* muscle picker, or pre-built splits: **Bro Split** (push/pull/legs), **Bodybuilder Split**, and **Upper/Lower**.
- **Target muscle groups** — Select up to 3 muscle groups to train (biceps, chest, back, quads, glutes, and more).
- **Training goals** — Generate a workout tuned for **Strength & Power**, **Growth & Hypertrophy**, or **Cardiovascular Endurance**, each with its own rep ranges, compound/accessory set ratios, and rest periods.
- **Smart workout engine** — Randomly selects compound and accessory exercises for the chosen muscles, avoids repeats, and calculates rep counts and tempo so time-under-tension stays within a sensible range.
- **Exercise variants** — Many exercises (e.g. bench press, flyes) include position variants (incline/flat/decline, etc.) that are automatically expanded into distinct exercise entries with their own substitutes.
- **Detailed exercise cards** — Each generated exercise shows its muscle groups, description/cues, unit (reps or duration), rest time, and tempo, plus a tap-to-track "sets completed" counter.
- **Large built-in exercise library** — A hand-curated database of gym exercises with cues, tempos, and substitutes, defined in `src/utils/swoldier.js`.

## 🛠️ Tech Stack

- **React 18** — UI components and state management
- **Vite 5** — build tool and dev server
- **Tailwind CSS 3** — utility-first styling
- **Font Awesome** & **Google Fonts (Poppins)** — icons and typography
- **ESLint** — linting

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/swoley-fit.git
cd swoley-fit

# Install dependencies
npm install
```

### Development

```bash
npm run dev
```

Then open the local URL Vite prints (typically `http://localhost:5173`).

### Build for production

```bash
npm run build
npm run preview   # preview the production build locally
```

### Linting

```bash
npm run lint
```

## 📁 Project Structure

```
swoley-fit/
├── src/
│   ├── components/
│   │   ├── Hero.jsx            # Landing section
│   │   ├── Generator.jsx       # Split / muscle / goal selection UI
│   │   ├── Workout.jsx         # Renders the generated workout
│   │   ├── ExerciseCard.jsx    # Individual exercise display + set tracker
│   │   ├── Button.jsx          # Reusable styled button
│   │   └── SectionWrapper.jsx  # Shared section layout
│   ├── utils/
│   │   ├── functions.js        # Core workout-generation logic
│   │   └── swoldier.js         # Exercise database, schemes, splits, tempos
│   ├── App.jsx                 # App state and layout
│   ├── main.jsx                # React entry point
│   └── index.css               # Tailwind + global styles
├── index.html
├── tailwind.config.js
├── vite.config.js
└── package.json
```

## 🧠 How Workout Generation Works

1. You pick a **split** (`individual`, `bro_split`, `bodybuilder_split`, or `upper_lower`) and then the **muscle group(s)** to target.
2. You pick a **goal**, which maps to a scheme (`strength_power`, `growth_hypertrophy`, `cardiovascular_endurance`) defining the compound-to-accessory set ratio, rep ranges, and rest periods.
3. `generateWorkout()` in `src/utils/functions.js` filters the exercise library down to gym exercises matching your target muscles, builds a list of compound and accessory sets based on the scheme's ratio, and randomly assigns exercises to each set — avoiding duplicates and falling back to the opposite exercise type if needed.
4. Reps (or duration, for timed exercises) and tempo are calculated per set, keeping total time-under-tension within a reasonable range.

## 🗺️ Roadmap Ideas

- [ ] Home workout mode (currently gym-only exercises are used)
- [ ] Persist workout history / progress tracking
- [ ] Export or share generated workouts
- [ ] Add exercise demonstration images or videos
