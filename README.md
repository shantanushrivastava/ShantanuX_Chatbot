# ShantanuX AI - Gemini Chatbot

A modern, professional AI chatbot built with React and powered by Google Gemini API. Features a sleek dark UI with smooth animations and an interactive chat experience.

## Preview

- Welcome screen with quick suggestion chips
- Real-time AI responses via Gemini API
- Animated typing indicator
- Message timestamps
- Clear chat functionality

## Tech Stack

- **React 19** - Frontend framework
- **Vite 8** - Build tool
- **Google Gemini API** - AI backend
- **Axios** - HTTP requests
- **CSS3** - Custom animations and dark theme

## Getting Started

### Prerequisites

- Node.js installed
- Google Gemini API key ([Get it free here](https://aistudio.google.com))

### Installation

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

2. Navigate to the project folder
```bash
cd Chatboat
```

3. Install dependencies
```bash
npm install
```

4. Add your Gemini API key in `src/api/gemini.js`
```js
const API_KEY = "YOUR_GEMINI_API_KEY";
```

5. Start the development server
```bash
npm run dev
```

6. Open your browser and go to `http://localhost:5173`

## Project Structure
```
Chatboat/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── api/
│   │   └── gemini.js
│   ├── Chatbot/
│   │   ├── GeminiChatbot.jsx
│   │   └── GeminiChatbot.css
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json
```

## Features

- Dark theme UI with teal accent colors
- Welcome screen with 4 quick-start suggestion chips
- Bot avatar with online status indicator
- Smooth message animations
- Typing indicator while AI is responding
- Timestamps on every message
- Clear chat button
- Enter key support for sending messages
- Disabled send button when input is empty

## License

MIT License - feel free to use and modify!

---

Made with React + Gemini API
