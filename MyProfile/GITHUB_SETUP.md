# GitHub Setup Instructions

Your portfolio website code has been successfully copied to this directory! Follow these steps to push it to GitHub:

## Prerequisites

1. **Install Xcode Command Line Tools** (if not already installed):
   ```bash
   xcode-select --install
   ```

2. **Install Git** (if not already installed):
   - Git usually comes with Xcode Command Line Tools
   - Verify installation: `git --version`

## Step-by-Step Instructions

### 1. Initialize Git Repository
```bash
cd /Users/bandlabhavan/Downloads/MyProfile
git init
```

### 2. Add All Files to Git
```bash
git add .
```

### 3. Create Initial Commit
```bash
git commit -m "Initial commit: Portfolio website"
```

### 4. Create a New Repository on GitHub
1. Go to [GitHub.com](https://github.com)
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., "my-portfolio")
5. **DO NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

### 5. Connect Your Local Repository to GitHub
After creating the repository on GitHub, you'll see instructions. Run these commands (replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual values):

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### 6. Verify Push
Go to your GitHub repository page and verify all files are there!

## Project Structure

```
MyProfile/
├── backend/              # Python FastAPI backend
│   ├── server.py        # Main FastAPI server
│   ├── email_service.py # Email sending service
│   └── requirements.txt # Python dependencies
├── frontend/            # React frontend
│   ├── src/            # React source code
│   ├── public/         # Public assets
│   └── package.json    # Node dependencies
├── tests/              # Test files
└── README.md           # Project documentation
```

## Environment Variables

Before running the application, you'll need to create a `.env` file in the `backend/` directory with the following variables:

```
MONGO_URL=your_mongodb_connection_string
DB_NAME=your_database_name
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
EMAIL_FROM=your_email@gmail.com
EMAIL_TO=recipient_email@gmail.com
CORS_ORIGINS=http://localhost:3000
```

**Note:** The `.env` file is already in `.gitignore` and won't be pushed to GitHub for security.

## Running the Application

### Backend (FastAPI)
```bash
cd backend
pip install -r requirements.txt
uvicorn server:app --reload
```

### Frontend (React)
```bash
cd frontend
npm install
npm start
```

## Troubleshooting

- If you get permission errors, make sure Xcode Command Line Tools are installed
- If git commands fail, try restarting your terminal
- Make sure you're authenticated with GitHub (use `gh auth login` or SSH keys)

Happy coding! 🚀
