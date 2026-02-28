# 🏥 Medical Assistant Agent

An AI-powered Medical Assistant Agent that provides healthcare support, symptom analysis, and medical information assistance.

## Features

- 🩺 Symptom checker and triage
- 💊 Medication information and reminders
- 📋 Medical history tracking
- 🔬 Lab results interpretation
- 📅 Appointment scheduling assistance
- 🚨 Emergency guidance

## Tech Stack

- **Framework**: Next.js (App Router)
- **AI**: OpenAI / Gemini API
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth
- **Styling**: Tailwind CSS
- **Language**: TypeScript

## Getting Started

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
OPENAI_API_KEY=your_openai_api_key
```

## Project Structure

```
medical-assistant-agent/
├── app/                  # Next.js App Router pages
├── components/           # Reusable UI components
├── lib/                  # Utility functions and API clients
├── agents/               # AI agent logic
├── types/                # TypeScript type definitions
└── public/               # Static assets
```

## License

MIT
