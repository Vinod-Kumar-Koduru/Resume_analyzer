Resume Analyzer

An AI-powered resume analysis tool that extracts key details from PDF resumes, provides a rating, and offers improvement suggestions.

## Features
- **Upload Resumes**: Upload PDF files for analysis.
- **AI-Powered Parsing**: Utilizes the **Google Gemini API** to extract details like name, email, phone, education, skills, and experience.
- **Resume Rating & Suggestions**: Provides a rating, areas for improvement, and upskilling suggestions based on AI analysis.
- **Robust Extraction**: Includes a **fallback regex extractor** for reliable parsing even if the AI fails.
- **History Viewer**: Saves parsed resumes in a **PostgreSQL** database for easy access to past analyses.
- **Modern UI**: A clean and responsive user interface built with **Tailwind CSS**.

---

## Tech Stack
- **Frontend**: React (Vite), Axios, Tailwind CSS
- **Backend**: Node.js, Express
- **Database**: PostgreSQL
- **AI**: Google Generative AI (Gemini API)

---

## Project Structure
```

fullstackWeb/
│── resume-analyzer-frontend/   \# React frontend (Vite)
│── resume-analyzer-backend/    \# Node.js backend (Express)

````

---

## Prerequisites
- **Node.js** (>= 18.x)
- **PostgreSQL** installed and running
- **npm** or **yarn**

---

## Environment Variables
Create a `.env` file in the **`resume-analyzer-backend/`** directory with the following variables:

```env
# Backend server port
PORT=5000

# PostgreSQL database credentials
DB_USER=resume_user
DB_HOST=localhost
DB_DATABASE=resume_analyzer
DB_PASSWORD=your_password
DB_PORT=5432

# Google Gemini API Key
GOOGLE_API_KEY=your_gemini_api_key
````

-----

## Database Setup

Follow these steps to set up the PostgreSQL database:

1.  **Open a PostgreSQL terminal**:

    ```bash
    psql -U postgres
    ```

2.  **Create a user and database**:

    ```sql
    CREATE USER resume_user WITH PASSWORD 'your_password';
    CREATE DATABASE resume_analyzer OWNER resume_user;
    ```

3.  **Grant privileges**:

    ```sql
    GRANT ALL PRIVILEGES ON DATABASE resume_analyzer TO resume_user;
    ```

4.  **Connect to the new database and create the `resumes` table**:

    ```sql
    \c resume_analyzer;

    CREATE TABLE resumes (
        id SERIAL PRIMARY KEY,
        file_name TEXT,
        uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        name TEXT,
        email TEXT,
        phone TEXT,
        linkedin_url TEXT,
        portfolio_url TEXT,
        summary TEXT,
        work_experience JSONB,
        education JSONB,
        technical_skills JSONB,
        soft_skills JSONB,
        projects JSONB,
        certifications JSONB,
        resume_rating INT,
        improvement_areas TEXT,
        upskill_suggestions JSONB
    );
    ```

-----

## Running the Project

Follow these steps to get the application running locally.

### 1\. Backend

Navigate to the backend directory, install dependencies, and start the server.

```bash
cd resume-analyzer-backend
npm install
npm run dev
```

The backend server will run on `http://localhost:5000`.

### 2\. Frontend

Open a new terminal, navigate to the frontend directory, install dependencies, and start the development server.

```bash
cd resume-analyzer-frontend
npm install
npm run dev
```

The frontend application will be available at `http://localhost:5173`.

-----

## 🌐 Access

  - **Frontend**: `http://localhost:5173`
  - **Backend**: `http://localhost:5000`

-----

**Vinod Kumar**
https://www.linkedin.com/public-profile/settings?trk=d_flagship3_profile_self_view_public_profile