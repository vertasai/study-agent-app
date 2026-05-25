# Study Planner AI 📚

An intelligent study planning application powered by AI to help students optimize their learning journey.

## 🚀 Features

- **AI-Powered Study Plans** - Generate personalized study schedules based on your goals and availability
- **Smart Timer** - Track study sessions with Pomodoro technique and focus scoring
- **Progress Analytics** - Visualize your study patterns with interactive charts and heatmaps
- **Subject Management** - Organize topics, set goals, and track progress
- **AI Quiz Generator** - Auto-generate quizzes from your notes
- **Streak Tracking** - Build consistent study habits with daily streak tracking
- **Note Summarization** - AI-powered summaries and key concept extraction

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **UI Components**: shadcn/ui, Recharts
- **Backend**: Next.js API Routes, Supabase
- **Database**: PostgreSQL (Supabase)
- **Authentication**: Supabase Auth
- **AI**: OpenAI GPT-4
- **Storage**: Supabase Storage

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/study-planner-ai.git
cd study-planner-ai

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Add your Supabase and OpenAI credentials

# Run database migrations
npm run db:migrate

# Start development server
npm run dev
🔐 Environment Variables
env

NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
OPENAI_API_KEY=your_openai_api_key
🗄️ Database Setup
Create a new Supabase project
Run the SQL migration file from /supabase/migrations/
Enable Row Level Security (RLS) policies
Configure authentication providers
📱 Usage
Sign Up - Create an account or login with Google
Add Subjects - Set up your subjects with target hours
Generate Plan - Use AI to create your personalized study schedule
Start Studying - Use the timer to track your sessions
Track Progress - View analytics and insights on your dashboard
🏗️ Project Structure
text

study-planner-ai/
├── app/
│   ├── (auth)/          # Authentication pages
│   ├── (dashboard)/     # Main app pages
│   ├── api/             # API routes
│   └── layout.tsx
├── components/
│   ├── ui/              # shadcn components
│   ├── dashboard/       # Dashboard components
│   ├── study/           # Study session components
│   └── ai/              # AI-powered components
├── lib/
│   ├── supabase/        # Supabase client config
│   ├── ai/              # OpenAI integration
│   └── utils/           # Helper functions
├── types/               # TypeScript types
└── supabase/
    └── migrations/      # Database migrations
🚧 Roadmap
 Mobile app (React Native)
 Collaboration features (study groups)
 Calendar integration (Google Calendar)
 Spaced repetition system
 Voice notes
 Gamification (XP, levels, badges)
 Export reports (PDF)
 Dark mode
🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

Fork the project
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

👨‍💻 Author
Apoorv Karanwal

🙏 Acknowledgments
Next.js
Supabase
OpenAI
shadcn/ui
Made with ❤️ by Apoorv for students everywhere
