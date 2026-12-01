# 🔥 Captain Crispy – The Roast Chatbot

Meet Captain Crispy, your snarky AI sidekick. Every word you type is fuel for his fire, and he's serving burns hotter than lava. Quick, clever, and merciless, he turns chats into roast battles you can't win… but secretly enjoy losing.

## 📸 Screenshots

| Welcome Screen | Roast Battle |
|---|---|
| ![Welcome screen](Screenshot%202025-08-08%20162633.png) | ![Roast chat](Screenshot%202025-08-08%20162728.png) |

## ✨ Features

- **Instant roasts** – type anything and Captain Crispy fires back with a savage, funny reply
- **Welcome screen** – a "Let's Get Roasted!" button to kick off the battle
- **Quick prompts** – one-tap suggestions like *Roast my profile pic*, *Tell me what you really think*, *Destroy my confidence* and *Rate my style*
- **Typing indicator** – shows when Captain Crispy is cooking up a reply
- **Timestamped chat bubbles** – every message shows the time it was sent
- **Dark theme with a pink-to-purple glow** – styled to match the fiery personality

## 🛠️ Tech Stack

- **React** (functional components and hooks)
- **Tailwind CSS** for styling
- **shadcn/ui** components
- **Lucide React** icons

## 📁 Files

| File | Description |
|---|---|
| `git.txt` | Source code of the main chat page (`Index` component) |
| `Screenshot 2025-08-08 162633.png` | Welcome screen |
| `Screenshot 2025-08-08 162728.png` | Roast chat in action |

## 🧩 How It Works

The main page uses a custom `useRoastGenerator` hook that manages the message list, the typing state and sending messages. Each message is shown as a `ChatBubble`, a `TypingIndicator` appears while a reply is being generated, and `ChatInput` handles user input.

---

*Built for fun. No feelings were spared in the making of this chatbot.* 💀
