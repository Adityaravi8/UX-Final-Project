# TableTalk

A restaurant reservation website where **Ava**, a conversational avatar, books a table for you by voice or text. Built for **SOFE4850U: User Experience Design** (Fall 2026, Group 16).

Ava asks for six details (date, time, number of guests, seating, name, and one contact), remembers what you have already told her, lets you correct anything without starting over, and confirms the full booking before finalizing it.

> Desktop prototype. Restaurant availability is simulated: there is no real booking service, payment, or account, and nothing is sent to a server.

---

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Setup](#setup)
- [Available scripts](#available-scripts)
- [Using the app](#using-the-app)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Course documents](#course-documents)

---

## Features

- **Voice or text, your choice.** Speak, type, or tap quick-choice buttons. Every spoken reply from Ava is also shown as text, so the whole booking can be done without a microphone.
- **Hands-free voice.** Tap the mic once and Ava listens again after each of her replies.
- **Several details at once.** "Friday at 6 for 4 people" fills in three details in one go; Ava then asks only for what is missing.
- **Live booking summary.** A panel shows everything Ava has understood. Rows flash **Updated** when they change, and each row has an **Edit** button.
- **Error handling.** Past dates, closed hours, fully booked times (with suggested alternatives), unsupported answers, wrong-length phone numbers, and misheard speech are all explained and asked again.
- **User control.** Pause, Go back, Restart, or say "change time" / "actually make it 5 people" at any point.
- **Confirmation before booking.** A summary window needs an explicit yes before a confirmation code is issued.

## Requirements

| Requirement | Version / notes |
|---|---|
| [Node.js](https://nodejs.org/) | **20.19+** or **22.12+** (required by Vite 8). npm comes with it. |
| Browser | **Chrome** or **Edge** on desktop for voice input. Other browsers work with typing only. |
| Microphone | Optional, only for voice input. |

No API keys, database, or backend are needed. See [`requirements.txt`](requirements.txt) for the full list of packages and versions.

Check whether Node is installed:

```bash
node -v
```

If you see `command not found`, install Node first:

- **macOS (Homebrew):**
  ```bash
  brew install node
  ```
- **Windows / macOS / Linux:** download the LTS installer from [nodejs.org](https://nodejs.org/).

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/Adityaravi8/UX-Final-Project.git
   ```

2. **Go into the project folder.** All commands below must be run from here.

   ```bash
   cd UX-Final-Project
   ```

3. **Install dependencies**

   ```bash
   npm install
   ```

4. **Start the development server**

   ```bash
   npm run dev
   ```

5. **Open the app** at the URL Vite prints, usually **http://localhost:5173/**, in Chrome or Edge. Allow microphone access when asked if you want to use voice.

Stop the server with `Ctrl + C` in the terminal.

## Available scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server with hot reload |
| `npm run build` | Type-checks the code and builds a production version into `dist/` |
| `npm run preview` | Serves the production build locally |
| `npm run smoke` | Runs the automated conversation tests (see [Testing](#testing)) |
| `npm run lint` | Checks the code with oxlint |

## Using the app

### A quick booking

1. Answer Ava's questions by typing, speaking, or tapping a quick-choice button. Try a full sentence such as `tomorrow at 7 for 2 outdoor`.
2. Give a name and a phone number (10 digits) or an email address.
3. Check the summary in the confirmation window and press **Confirm booking** (or say "yes").
4. Ava shows a confirmation code and her status changes to **Completed**. Type `restart` to book another table.

### Voice

1. Tap the **mic** once to turn on hands-free mode. The mic gets a gold outline and a note appears under the input box.
2. Speak. You will see "Hearing: …" while Ava listens, then your message in the chat.
3. After Ava replies and finishes speaking, she listens again automatically. Tap the mic again to stop.
4. Untick **Ava speaks** to turn off her spoken replies; they still appear as text.
5. If Ava mishears, say it again or use **Type instead**. Hands-free turns itself off after three silent turns, on Pause, and when the booking is confirmed.

### Things to try (error and recovery)

| Try this | What Ava does |
|---|---|
| A past date | Explains and asks for another date |
| `Friday at 6` | Friday 6:00 PM is always fully booked in the demo, so Ava suggests other times |
| `3 AM` or `rooftop` | Explains opening hours or lists the seating options |
| `Saturday` on its own | Saves the date and asks only for the time |
| A 9-digit phone number | Says it should have 10 digits |
| `actually make it 5 people` or **Edit** on a summary row | Changes only that detail and keeps everything else |
| Just `4` at the review step | Asks whether you meant 4 guests or 4:00 PM |

## Project structure

```
UX-Final-Project/
├── src/
│   ├── App.tsx                  Page layout, mic/hands-free logic, session controls
│   ├── components/
│   │   ├── AvaAvatar.tsx        Ava and her status (waiting, listening, speaking, …)
│   │   ├── MessageList.tsx      Conversation transcript
│   │   ├── BookingSummary.tsx   Live summary with Edit buttons and "Updated" highlight
│   │   └── ConfirmModal.tsx     Final confirmation window
│   ├── hooks/
│   │   ├── useSpeechRecognition.ts   Browser speech-to-text
│   │   └── useSpeechSynthesis.ts     Ava's spoken replies
│   └── lib/
│       ├── parser.ts            Reads dates, times, guests, seating, names, contacts from text
│       ├── conversation.ts      Decides Ava's replies, validation, corrections, confirmation
│       ├── availability.ts      Simulated opening hours and fully booked slots
│       └── types.ts             Shared types
├── scripts/smoke.ts             Automated conversation tests
├── docs/                        Course deliverables (persona, flows, wireframes, testing, script)
├── public/                      Static files
├── requirements.txt             Requirements and package versions
└── package.json
```

## Testing

The conversation logic is tested without a browser:

```bash
npm run smoke
```

It walks through the six required conversation test cases (normal completion, missing information, invalid answer, correction, voice recognition problem, final confirmation) plus every bug fixed during development, and prints `All smoke checks passed.` when everything works. One check about times that have already passed today only runs after 11:00 AM and says `SKIP` otherwise.

## Troubleshooting

| Problem | Fix |
|---|---|
| `npm: command not found` or `node: command not found` | Node.js is not installed. See [Requirements](#requirements). |
| `npm error enoent Could not read package.json` | You are in the wrong folder. Run `cd UX-Final-Project` first. |
| The mic button is disabled or there is a "Voice input is unavailable" banner | Your browser does not support speech recognition. Use Chrome or Edge, or type instead. |
| "Microphone permission was blocked" | Allow the microphone in the browser's site settings (the icon left of the address bar), then reload. |
| Ava doesn't speak | Check that **Ava speaks** is ticked and your volume is up. Her replies are always shown as text. |
| Port 5173 is already in use | Stop the other server, or run `npm run dev -- --port 5174`. |

## Course documents

| Deliverable | File |
|---|---|
| Persona | [docs/persona.md](docs/persona.md) |
| User journey / task flow | [docs/user-journey.md](docs/user-journey.md) |
| Conversation flow | [docs/conversation-flow.md](docs/conversation-flow.md) |
| Wireframes | [docs/wireframes.md](docs/wireframes.md) |
| Usability testing plan | [docs/usability-testing.md](docs/usability-testing.md) |
| Final UX report notes | [docs/final-ux-report.md](docs/final-ux-report.md) |
| Presentation script | [docs/presentation-script.md](docs/presentation-script.md) |
