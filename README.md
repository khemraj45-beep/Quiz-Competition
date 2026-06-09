# 🎮 Quiz Competition

A competitive, multiplayer-ready quiz application built with React and TypeScript. Test your knowledge with timed questions, track scores, and compete with friends!

## 🌟 Features

- **Multiple Choice Questions**: 10 challenging questions across various categories
- **Timed Rounds**: 60 seconds per question to keep the pace intense
- **Multiplayer Mode**: Up to 6 players can compete in the same session
- **Live Scoring**: Real-time score tracking during the quiz
- **Leaderboard**: Comprehensive results showing final rankings
- **Difficulty Levels**: Questions marked as easy, medium, or hard
- **Categories**: Questions span geography, science, history, literature, and more
- **Beautiful UI**: Modern gradient design with smooth animations
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices

## 📋 Quiz Structure

- **10 Questions** per round
- **60 seconds** time limit per question
- **10 points** awarded for correct answers
- **0 points** for incorrect or timed-out answers

## 🎯 How to Play

1. **Setup**: Enter player names (single player or multiplayer)
2. **Select Mode**: Choose between single player or competitive multiplayer
3. **Answer**: Select the correct option for each question within the time limit
4. **Score**: Earn points for correct answers
5. **Results**: View final scores and leaderboard rankings

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
# Clone or navigate to the project directory
cd quiz-competition

# Install dependencies
npm install

# Start the development server
npm start

# The app will open at http://localhost:3000
```

### Build for Production

```bash
npm run build
```

## 📁 Project Structure

```
quiz-competition/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── PlayerSetup.tsx      # Player selection screen
│   │   ├── PlayerSetup.css
│   │   ├── QuestionCard.tsx     # Question display component
│   │   ├── QuestionCard.css
│   │   ├── Results.tsx          # Results and leaderboard
│   │   └── Results.css
│   ├── App.tsx                  # Main app component
│   ├── App.css
│   ├── index.tsx                # Entry point
│   ├── index.css
│   ├── quizData.ts              # Quiz questions database
│   └── types.ts                 # TypeScript interfaces
├── package.json
├── tsconfig.json
└── README.md
```

## 🎨 Key Components

### PlayerSetup
Allows users to enter player names and select game mode (single/multiplayer)

### QuestionCard
Displays individual quiz questions with:
- Progress bar
- Timer with warning state
- Difficulty badge
- Category tag
- Multiple choice options

### Results
Shows final scores, rankings, and statistics:
- Winner announcement with medal emoji
- Leaderboard with rankings
- Score summaries
- Play again button

## 🛠️ Technologies Used

- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **CSS3** - Modern styling with gradients and animations
- **React Hooks** - State management (useState, useEffect, useRef)

## 📊 Quiz Categories

- Geography
- Science
- History
- Literature
- Chemistry
- Mathematics
- Physics
- Art

## 🎮 Game Modes

### Single Player
- Test your knowledge alone
- See your final score and percentage

### Multiplayer
- Compete with up to 6 players
- Each player takes turns answering questions
- Final leaderboard shows all rankings
- Real-time score tracking during gameplay

## 🎨 Styling Features

- **Gradient Backgrounds**: Purple to violet color scheme
- **Smooth Animations**: Slide-in, fade-in, and pulse effects
- **Responsive Grid Layouts**: Adapts to any screen size
- **Interactive Buttons**: Hover states and active indicators
- **Color-coded Difficulty**: Easy (green), Medium (yellow), Hard (red)

## 💡 Future Enhancements

- Add more quiz questions and categories
- Implement difficulty selection
- Add timed competition mode
- Create quiz creation tool
- Add sound effects and background music
- Implement user authentication
- Add global leaderboard
- Create custom quiz packs

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

---

Enjoy the quiz competition! 🎉
