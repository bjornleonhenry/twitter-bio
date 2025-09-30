# Twitter Bio Generator

An AI-powered application that generates creative and professional Twitter bios using advanced language models and real-time streaming.

## Features

- 🤖 AI-powered bio generation using advanced language models
- ⚡ Real-time streaming responses
- 🎨 Customizable tone and style options
- 📱 Responsive design for mobile and desktop
- 🔧 Easy-to-use interface with form validation

## Tech Stack

- **Next.js** - React framework with App Router
- **OpenAI API** - AI-powered text generation
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Modern styling framework
- **Vercel Edge Functions** - Serverless API functions

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- OpenAI API key

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd twitter-bio
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
# Add your OpenAI API key to .env.local
```

4. Start the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

5. Open your browser and navigate to `http://localhost:3000`

## Environment Variables

Create a `.env.local` file with:
```env
OPENAI_API_KEY=your_openai_api_key_here
```

## Deployment

The application can be deployed to Vercel, Netlify, or any other hosting platform that supports Next.js applications.
