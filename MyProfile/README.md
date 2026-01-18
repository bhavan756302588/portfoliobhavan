# My Portfolio Website

A modern, responsive portfolio website built with React and FastAPI. Showcase your skills, experience, projects, and connect with potential clients through a beautiful, interactive interface.

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI**: Built with React and Tailwind CSS using shadcn/ui components
- **Interactive Sections**:
  - Hero section with smooth scrolling
  - About section
  - Work Experience
  - Skills showcase
  - Services offered
  - Certifications
  - Projects portfolio
  - Hobbies & Interests
  - Contact form with email integration
- **Backend API**: FastAPI backend for handling contact form submissions
- **Email Integration**: Automated email notifications via Gmail SMTP
- **MongoDB Integration**: Store contact form submissions in MongoDB

## 🛠️ Tech Stack

### Frontend
- React 19
- React Router DOM
- Tailwind CSS
- shadcn/ui components
- Lucide React icons
- Axios for API calls

### Backend
- FastAPI
- MongoDB (via Motor)
- Python-dotenv for environment variables
- Email service via SMTP

## 📁 Project Structure

```
MyProfile/
├── backend/                 # FastAPI backend
│   ├── server.py           # Main FastAPI application
│   ├── email_service.py    # Email sending service
│   └── requirements.txt    # Python dependencies
├── frontend/               # React frontend
│   ├── public/            # Public assets
│   │   └── index.html
│   ├── src/
│   │   ├── components/    # React components
│   │   │   ├── About.jsx
│   │   │   ├── Certifications.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── Experience.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── Hobbies.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   ├── Projects.jsx
│   │   │   ├── Services.jsx
│   │   │   ├── Skills.jsx
│   │   │   └── ui/        # shadcn/ui components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── lib/           # Utility functions
│   │   ├── App.js         # Main App component
│   │   ├── App.css        # Global styles
│   │   ├── index.js       # Entry point
│   │   ├── index.css      # Base styles
│   │   └── mock.js        # Data/configuration
│   ├── package.json       # Node dependencies
│   └── tailwind.config.js # Tailwind configuration
├── tests/                  # Test files
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- Python (v3.8 or higher)
- MongoDB (local or cloud instance)
- Gmail account (for email service)

### Installation

#### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd MyProfile
```

#### 2. Backend Setup

```bash
cd backend

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env  # Or create .env manually
```

#### 3. Configure Environment Variables

Create a `.env` file in the `backend/` directory:

```env
MONGO_URL=mongodb://localhost:27017
DB_NAME=portfolio_db
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
EMAIL_FROM=your_email@gmail.com
EMAIL_TO=recipient_email@gmail.com
CORS_ORIGINS=http://localhost:3000
```

**Note**: For Gmail, you'll need to generate an [App Password](https://support.google.com/accounts/answer/185833) instead of using your regular password.

#### 4. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Or if using yarn
yarn install
```

#### 5. Run the Application

**Backend** (from `backend/` directory):
```bash
uvicorn server:app --reload --port 8000
```

**Frontend** (from `frontend/` directory):
```bash
npm start
# Or
yarn start
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## 📝 Customization

### Update Personal Information

Edit `frontend/src/mock.js` to update:
- Personal information
- Skills
- Experience
- Projects
- Certifications
- Social media links
- Contact information

### Styling

The project uses Tailwind CSS with custom CSS variables defined in `frontend/src/App.css`. Modify the CSS variables to change the color scheme:

```css
:root {
  --color-accent-primary: #2563eb;  /* Primary accent color */
  --color-bg-primary: #ffffff;      /* Background color */
  /* ... more variables */
}
```

## 📡 API Endpoints

- `POST /api/contact` - Submit contact form
- `GET /api/contact` - Get all contact submissions (admin)
- `POST /api/status` - Create status check
- `GET /api/status` - Get status checks

## 🧪 Testing

```bash
cd backend
pytest
```

## 📦 Deployment

### Frontend (Vercel/Netlify)
1. Build the frontend: `cd frontend && npm run build`
2. Deploy the `build/` folder to your hosting service

### Backend (Railway/Heroku/Render)
1. Set environment variables in your hosting platform
2. Deploy the backend directory
3. Update CORS_ORIGINS with your frontend URL

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📄 License

This project is open source and available under the MIT License.

## 🔗 Links

- [Live Demo](#) - Add your deployed URL here
- [Backend API Docs](#) - Add your API documentation URL here

## 📧 Contact

For questions or inquiries, please use the contact form on the website or reach out directly.

---

**Note**: Remember to update the README with your specific information, deployment URLs, and any additional features you add to the portfolio!
