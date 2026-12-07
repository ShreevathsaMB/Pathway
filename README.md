# Pathway - Mental Wellness Web Application

🛤️ **A comprehensive platform to help people find peace through daily wellness tasks, AI companionship, community support, and personalized resources.**

## 📁 Project Structure

```
pathway/
├── pathway-backend/     # Django REST API backend
│   ├── users/          # User authentication & profiles
│   ├── tasks/          # Daily tasks & streak system
│   ├── community/      # Forums & discussions
│   ├── ai_companion/   # AI chat companion
│   ├── resources/      # Content library
│   ├── safety/         # Emergency contacts & legal info
│   └── README.md       # Backend documentation
│
├── pathway-frontend/    # React + TypeScript + Vite frontend
├── dev.ps1             # Run backend + frontend together (Windows)
└── README.md           # This file
```

## 🌟 Key Features

- **Daily Tasks & Streaks** - Build healthy habits with daily wellness activities
- **AI Companion** - Personalized support in your language
- **Community Forums** - Connect with others facing similar challenges
- **Resources Library** - Curated videos, articles, music, and meditation
- **Safety Section** - Emergency contacts and legal information
- **Multi-language** - Telugu, Hindi, Tamil, Kannada, Malayalam, English

## 📸 Screenshots

| Home Dashboard | AI Companion |
|---|---|
| ![Home](screenshots/desktop-home-check.png) | ![AI Companion](screenshots/desktop-ai-check.png) |

| Tasks & Daily Missions | Community |
|---|---|
| ![Tasks](screenshots/taskpage.png) | ![Community](screenshots/communitypage.png) |

| Resources Library |
|---|
| ![Resources](screenshots/resource%20page.png) |

---

## 🚀 Quick Start

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd pathway-backend
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   .\venv\Scripts\activate  # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create PostgreSQL database**
   - Install PostgreSQL and create a database named `pathway`:
     ```sql
     CREATE DATABASE pathway;
     ```

5. **Configure environment**
   - Copy `.env.example` to `.env`
   - Set your PostgreSQL credentials (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`)
   - Add your NVIDIA NIM API key (get a free one at https://build.nvidia.com)

6. **Run migrations & seed initial data**
   ```bash
   python manage.py migrate
   python manage.py populate_data
   ```

7. **Start server**
   ```bash
   python manage.py runserver
   ```

   API available at: `http://localhost:8000/`

### Frontend Setup

```bash
cd pathway-frontend
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

### ⚡ Run both at once (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File .\dev.ps1
```

## 📋 Prerequisites

- Python 3.9+
- Node.js 18+ (for frontend)
- PostgreSQL 14+ (local or cloud such as Neon / Supabase)
- NVIDIA NIM API key (free at https://build.nvidia.com)

## 🗄️ Database Setup

Pathway uses a single **PostgreSQL** database for everything (users & authentication, daily tasks, community posts/comments, AI companion conversations, resources, and safety data).

### Option 1: Local PostgreSQL
1. Download and install PostgreSQL from https://www.postgresql.org/download/
2. Create a database named `pathway`
3. Update `pathway-backend/.env`:
   ```env
   DB_NAME=pathway
   DB_USER=postgres
   DB_PASSWORD=your-postgres-password
   DB_HOST=localhost
   DB_PORT=5432
   ```

### Option 2: Cloud PostgreSQL (Free Tiers)
- Providers like **Neon** or **Supabase** work out of the box — just add the host, database name, user, password, and port to `pathway-backend/.env`.

## 🤖 AI Companion

The AI companion uses the **NVIDIA NIM API**. To get a free key:
1. Visit https://build.nvidia.com
2. Sign up and generate an API key
3. Add to `.env`: `ANTHROPIC_API_KEY=your-nvidia-key`

## 📡 API Documentation

### Base URL
```
http://localhost:8000/api/
```

### Endpoints

**Authentication**
- `POST /users/register/` - Register new user
- `POST /users/login/` - Login
- `POST /users/logout/` - Logout

**Profile**
- `GET /users/profile/` - Get profile
- `PUT /users/profile/` - Update profile

**Mood & Streak**
- `POST /users/mood/` - Log mood
- `GET /users/mood/history/` - Mood history
- `POST /users/streak/update/` - Update streak

See `pathway-backend/README.md` for complete API documentation.

## 🛠️ Technology Stack

**Backend**
- Django 5.0 + Django REST Framework
- PostgreSQL (`psycopg2-binary`)
- NVIDIA NIM API
- JWT Authentication

**Frontend**
- React 19 + TypeScript (Vite)
- Tailwind CSS 4
- Axios
- React i18next
- React Router DOM

## 📱 Target Audience

- Indians aged 30-60
- Dealing with:
  - Depression & loneliness
  - Family conflicts
  - Relationship issues
  - Life regrets
  - Career challenges

## 🔐 Security & Privacy

- JWT token authentication
- Anonymous posting option
- Encrypted passwords
- CORS protection
- Secure file uploads

## 🌍 Languages Supported

- English (en)
- Telugu (te)
- Hindi (hi)
- Tamil (ta)
- Kannada (kn)
- Malayalam (ml)

## 📊 Current Status

### ✅ Completed
- Django project setup & PostgreSQL migration
- Database models (all apps)
- User authentication system
- API structure & views
- React frontend & admin interface

### 🚧 In Progress
- Multi-language translations
- AI companion enhancements
- UI polish and bug fixes

### ⏳ Upcoming
- Testing and deployment

## 🤝 Development

### Running Tests
```bash
cd pathway-backend
python manage.py test
```

### Creating Superuser
```bash
python manage.py createsuperuser
```

### Admin Panel
Access at: `http://localhost:8000/admin/`

## 📖 Documentation

- **Backend**: See `pathway-backend/README.md`
- **API Docs**: Available after starting server

## 💡 Vision

To create a safe, supportive digital space where people can:
- Find daily peace through structured wellness activities
- Connect with understanding community members
- Access personalized AI support anytime
- Learn about their rights and safety
- Build lasting positive habits

---

Built with ❤️ to help people find their pathway to peace.

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started, what areas need help most, and how to open a pull request.

## 🔐 Security

If you find a security vulnerability, please **do not** open a public issue. Read [SECURITY.md](SECURITY.md) for how to report it privately.

## 📄 License

MIT — see [LICENSE](LICENSE) for details.
