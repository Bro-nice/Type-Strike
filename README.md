# Type-Strike

**Type fast. Strike hard. Survive the chaos.**

Type-Strike is a fast-paced cyber typing arcade game that transforms typing practice into an action-packed survival challenge. Type words to fire plasma lasers, unleash EMP chain blasts, activate combo overdrive, and defend your grid against incoming threats. Built to make improving typing speed and accuracy more engaging, competitive, and fun.

## Features

-  **Action-Packed Gameplay:** Turn every correctly typed word into an attack.
-  **Typing-Based Combat:** Type words to fire plasma lasers and defend your grid.
-  **EMP Chain Blasts:** Trigger powerful chain reactions.
-  **Combo Overdrive:** Build combos and unleash powerful attacks.
-  **Grid Defense:** Survive incoming threats through speed and accuracy.
-  **Arcade Experience:** Enjoy a cyber-themed typing challenge.

## Tech Stack

- **Frontend:** React 19, TypeScript
- **Build Tool:** Vite 8
- **Styling:** Tailwind CSS 4
- **Backend:** Node.js, Express
- **Animations:** Motion
- **Icons:** Lucide React
- **Charts:** Recharts
- **AI Integration:** Google Gemini API

## Getting Started

### Prerequisites

- Node.js
- Bun or npm
- Git
- Google Gemini API key (for AI-powered functionality)

### Installation

```bash
git clone https://github.com/Bro-nice/Type-Strike.git
cd Type-Strike
bun install
```

Alternatively, use npm:

```bash
npm install
```

### Environment Configuration

Create a `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
PORT=3000
```

See `.env.example` for configuration details.

### Run Locally

```bash
bun run dev
```

Open **http://localhost:3000** in your browser.

### Production Build

```bash
bun run build
bun run start
```

## Project Structure

```text
Type-Strike/
├── public/
│   └── assets/          # Public assets
├── src/                 # Application source code
├── .github/
│   └── workflows/       # GitHub Actions workflows
├── server.ts            # Express server
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
├── bun.lock             # Dependency lockfile
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript configuration
├── firestore.rules      # Firestore security rules
└── README.md
```

## Available Commands

| Command | Description |
|---|---|
| `bun install` | Install dependencies |
| `bun run dev` | Start development server |
| `bun run build` | Build for production |
| `bun run start` | Start production server |
| `bun run preview` | Preview production build |
| `bun run lint` | Run TypeScript type checking |
| `bun run clean` | Remove build artifacts |

## Contributing

Contributions, suggestions, and bug reports are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run `bun run lint` and `bun run build`.
5. Submit a pull request.

## License

No license file is currently provided. All rights remain with the respective copyright holder unless a license is added.

---

**Created by [Aarogya Parajuli](https://github.com/Bro-nice).**

*Your keyboard is your weapon. Every keystroke counts.*
