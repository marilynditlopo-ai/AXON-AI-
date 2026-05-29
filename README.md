
⬡  AXON AI
Intelligent Workplace Productivity Assistant
Your intelligent work companion  |  GitHub README

React 18.x	TypeScript 5.x	Tailwind 3.x	MIT License	Vite

AXON AI is a dark-themed, blue-spectrum SaaS dashboard that helps professionals automate daily work tasks using structured AI — from email generation to meeting summarization, task planning, research, and real-time chat.

✨  Features
Core AI Tools
Feature	Description
✉️  Smart Email Generator	Tone-aware, audience-targeted emails with structured prompt engineering
📋  Meeting Notes Summarizer	Extracts key points, action items, assignees, and deadlines from raw notes
✅  AI Task Planner	Prioritizes, schedules, and organizes tasks into a Kanban board with AI subtask breakdown
🔍  AI Research Assistant	Generates summaries, insights, pros/cons, and source citations on any topic
💬  AI Chat Interface	Full conversational AI powered by AXON — your workplace assistant

Design System
•	Theme: Deep navy dark mode (#050A14) with full blue spectrum accents
•	Typography: Syne (headings) + DM Sans (body) — Google Fonts
•	UI Style: Glassmorphism cards, blue glow hover states, animated dot background
•	Layout: Fixed sidebar + scrollable main content + responsive grid
•	Inspiration: Instagram-style activity feed + SaaS dashboard density

🗂️  Project Structure
axon-ai/
├── public/
│   ├── index.html
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── layout/  (Sidebar, TopBar, Layout)
│   │   ├── ui/      (StatCard, QuickCard, Disclaimer, LoadingSkeleton)
│   │   └── features/ (EmailGenerator, MeetingNotes, TaskPlanner, ResearchAssistant, ChatInterface)
│   ├── pages/       (Dashboard, Email, Meetings, Tasks, Research, Chat)
│   ├── hooks/       (useAI.ts, useLocalTasks.ts)
│   ├── utils/       (prompts.ts — structured prompt templates)
│   ├── styles/      (globals.css — CSS variables + blue spectrum tokens)
│   ├── App.tsx
│   └── main.tsx
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
└── package.json

🚀  Getting Started
Prerequisites
•	Node.js 18.x or higher
•	npm 9.x or yarn 1.22.x
Installation
# 1. Clone the repository
https://axon-work-nexus.lovable.app
# 2. Navigate into the project
cd axon-ai

# 3. Install dependencies
npm install

# 4. Start the development server
Build for Production
npm run build
npm run preview

🛠️  Tech Stack
Layer	Technology
Framework	React 18 + TypeScript
Styling	Tailwind CSS v3
Routing	React Router v6
Animations	Framer Motion
Icons	Lucide React
State	useState / useContext
AI Simulation	Structured mock responses with realistic delay
Fonts	Google Fonts — Syne + DM Sans
Build Tool	Vite


🎨  Design Tokens — Blue Spectrum
Variable	Hex Value	Usage
--navy	#050A14	App background
--surface	#0A1628	Card surfaces
--sidebar	#070E1C	Sidebar background
--blue-1	#1E90FF	Primary accent
--blue-2	#00BFFF	Secondary / glow
--blue-3	#63B3ED	Highlights
--blue-4	#0047AB	Cobalt / deep
--blue-5	#003580	Darkest blue fill
--border	#1A3A6E	Card / nav borders
--text	#E8F4FD	Primary text
--muted	#5A8AB0	Secondary text


🧩  Feature Breakdown
✉️  Smart Email Generator
•	Input: purpose, audience (Colleague / Client / Manager / Partner / Vendor), tone toggle, length slider
•	Output: Subject line + full email body with copy, regenerate, edit, and export actions
•	Prompt engineering: audience-aware + tone-calibrated structured prompts
📋  Meeting Notes Summarizer
•	Input: paste or drag-and-drop meeting transcript / notes (.txt supported)
•	Output: three-panel view — Key Points, Action Items (assignees + due dates), Deadlines
•	Supports bulk export as formatted document
✅  AI Task Planner
•	Input: free-text goal description + context chips (Work / Personal / Urgent / Strategic)
•	Output: AI-prioritized Kanban board (To Do / In Progress / Done) + daily schedule optimizer
•	Per-task AI subtask breakdown on demand
🔍  AI Research Assistant
•	Input: research topic, depth toggle (Quick Scan / Standard / Deep Dive), format selector
•	Output: tabbed view — Summary, Key Insights, Sources, Recommendations
•	Blue-highlighted key terms in summary view
💬  AI Chat Interface
•	Instagram DM-inspired layout with conversation history sidebar
•	User messages: blue gradient bubble (right-aligned); AXON replies: dark glass card (left-aligned)
•	Quick prompt chips + typing indicator with animated blue dots

📱  Responsive Breakpoints
Screen	Layout
Desktop  1200px+	Full sidebar (240px) + multi-column grid
Tablet  768–1199px	Collapsed icon sidebar (72px) + 2-column grid
Mobile  < 768px	Bottom tab navigation (Instagram-style) + single column


🔌  Extending with Real AI
AXON ships with mock AI responses for demonstration. To connect a real AI provider:
Step 1 — Create a .env file in the project root:
VITE_OPENAI_API_KEY=your_key_here
# or
VITE_ANTHROPIC_API_KEY=your_key_here
Step 2 — Replace the mock useAI hook in src/hooks/useAI.ts with your preferred API client.
Step 3 — The structured prompts in src/utils/prompts.ts are pre-engineered for each feature and ready to use.

🤝  Contributing
Contributions are welcome! Please follow these steps:
# Fork the repo, then:
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
# Open a Pull Request
Please keep the blue-spectrum design system consistent and follow the existing component patterns.

⚠️  AI Disclaimer
All AI-generated outputs in AXON include the following notice: "AI-generated content may require human review before use in professional settings."  This disclaimer appears below every generated output across all features.


📄  License
This project is licensed under the MIT License — see the LICENSE file for details.

⬡  AXON AI  —  Your intelligent work companion
Built with  by [Your Name]  |  github.com/YOUR_USERNAME
