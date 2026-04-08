# JobSeekSolution - Martin's Job Portal

> ** Portfolio Showcase Notice:**
> The full source code for this project is maintained in a **private repository**. This repository serves as a technical showcase. **Full source code access or a live technical walkthrough is readily available upon request for interview purposes.**


### 🛠️ Core Tech Stack
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-API_%2B_Pages-blue?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-ORM-33b5e5?style=for-the-badge)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

---

A complete job search and application tracking solution with Web UI and API that aggregates job posts across multiple job sites. Features include:

- **Track Applications** - Mark jobs as applied to maintain your application history in a database
- **Company Insights** - View all jobs from the same company that you've already applied to
- **Multi-Site Search** - Search across Indeed, JobBank, and other job sites from a single interface
- **Smart Caching** - 24-hour caching prevents redundant searches for the same keywords
- **Planned Enhancements** - Email verification, password reset, profile management, email notifications, and analytics
- Built with .NET 10.0, ASP.NET Core, Entity Framework Core, Playwright, and Bootstrap 5

## Solution Structure

```
JobSeekSolution/
├── MartinJobSeekAPI/          # ASP.NET Core Web API
│   ├── Controllers/           # JWT Auth + Jobs endpoints
│   ├── Services/              # Job site data retrieval service
│   └── Models/                # Data models & DbContext
│
└── MartinJobSeekPage/         # ASP.NET Core Razor Pages Web UI
    ├── Pages/                 # Web pages
    │   ├── Index.cshtml       # Job search page
    │   ├── MyApplied.cshtml   # Applied jobs tracking page
    │   ├── Login.cshtml       # User login page
    │   ├── SignUp.cshtml      # User registration page
    │   └── Logout.cshtml      # Logout handler
    ├── Services/              # API client service
    └── Models/                # View models
```

## Quick Start

### Prerequisites
- .NET 10.0 SDK
- SQL Server (Docker or local)
- Playwright browsers installed

### Step 1: Start SQL Server (if using Docker)
```bash
docker start your-sql-container
# or create a new container (replace YOUR_SECURE_PASSWORD with your own)
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YOUR_SECURE_PASSWORD" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

**Security Note:** Never commit SQL Server passwords to source control. Use User Secrets for development and environment variables for production.

### Step 2: Run the API
Open a terminal and run:
```bash
cd MartinJobSeekAPI
dotnet run
```

API will start at: **https://localhost:7001**

### Step 3: Run the Web UI
Open a **new terminal** and run:
```bash
cd MartinJobSeekPage
dotnet run
```

Web UI will start at: **https://localhost:7030**

### Step 4: Use the Application
1. Open browser to **https://localhost:7030**
2. **First time users:** Click "Sign Up" to create an account
   - Enter your email address
   - Choose a password (minimum 6 characters)
   - Click "Create Account"
3. **Login** with your email and password
4. Default landing page: **My Applications** - View all jobs you've applied to
5. Click **Search Jobs** in the navigation menu
6. Enter a job keyword (e.g., "Software Developer")
7. Select a job site (Indeed, JobBank) or leave as "All Sites"
8. Click "Search Jobs"
9. Mark jobs as applied by clicking the "Apply" button
10. Click the building icon to see related jobs from the same company
11. **Logout** by clicking your email in the navigation bar, then "Logout"

---

## Features

### Web UI (MartinJobSeekPage)

**User Authentication**
- **Sign Up** - Create a new account with email and password
- **Login** - Secure authentication with session management
- **Logout** - Clear session and return to login page
- **Protected Pages** - Automatic redirect to login for unauthenticated users
- **Return URL** - Redirects back to intended page after login

**My Applications Page**
- **Application Dashboard** - Landing page showing all jobs you've applied to
- **Green Highlighting** - All applied jobs displayed with success indicators
- **Application Count** - See total number of applications at a glance
- **Related Jobs** - Click building icon to see other positions from the same company
- **Empty State** - Helpful prompt to start searching if no applications yet

**Job Search Page**
- **Multi-Site Search** - Search Indeed, JobBank, or all sites at once
- **Search Jobs** - Enter any keyword to find relevant positions
- **View Results** - See all jobs in a clean table format with site badges
- **Mark as Applied** - Click "Apply" button to track your applications
- **Visual Status** - Applied jobs are highlighted in green with checkmarks
- **Data Freshness** - See if data is cached or freshly retrieved
- **Direct Links** - Click "View" to open job on source site
- **Persistent Tracking** - Applied status saved in database per user
- **Related Jobs** - View all jobs from the same company in a modal popup

**Navigation**
- **My Applications** - Quick access to your application history
- **Search Jobs** - Find new job opportunities
- **User Profile** - Displays logged-in user's email
- **Responsive Design** - Works on desktop and mobile devices

### API (MartinJobSeekAPI)
- **User Registration** - Create new user accounts with BCrypt password hashing
- **JWT Authentication** - Secure API access with user-specific data
- **Password Security** - BCrypt hashing with industry-standard work factor
- **Smart Caching** - Returns cached data if keyword+site searched within 24 hours
- **Multi-Site Support** - Retrieves data from Indeed and JobBank
- **De-duplication** - Prevents duplicate job entries
- **Application Tracking** - Stores which jobs each user has applied to
- **Session Management** - Automatic token refresh and expiration handling

## How It Works

### Data Flow
```
1. User navigates to application → Redirected to Login if not authenticated
   ↓
2. User signs up or logs in → JWT token stored in session
   ↓
3. User lands on "My Applications" page → Shows all applied jobs
   ↓
4. User clicks "Search Jobs" → Enters keyword and selects job site
   ↓
5. Web UI calls API with JWT token in Authorization header
   ↓
6. API checks if keyword+site combination searched within 24 hours
   ├─ Yes: Returns cached data from database
   └─ No:  Retrieves fresh data → Saves to DB → Returns data
   ↓
7. Web UI displays jobs with applied status for current user
   ↓
8. User clicks "Apply" → API saves to JobsApplied table
   ↓
9. Applied status persists across sessions and devices
   ↓
10. User clicks building icon → View related jobs from same company
    ↓
11. User logs out → Session cleared, redirected to Login page
```

## Screenshots

### Login & Sign Up Pages
- Clean, modern authentication UI
- Email and password input fields
- Password confirmation on sign-up
- Client-side validation
- Error message display
- Links between login and sign-up pages

### My Applications Page (Landing Page)
- Clean dashboard showing all applied jobs
- Green highlighting for all applied positions
- Application count display
- Building icon to view related jobs from same company
- Empty state with link to job search if no applications
- User email displayed in navigation bar
- "Logout" button in navigation

### Job Search Page
- Modern UI with Bootstrap 5
- Search box with keyword input
- Job site dropdown selector
- Data freshness indicator
- Applied status with green highlighting

### Job Table Features
- **Status Column** - Green checkmark for applied jobs
- **Job Title** - Bold, with "Applied" badge if applicable
- **Company & Location** - Clean layout
- **Site Badge** - Shows which job site (Indeed, JobBank)
- **Date Found** - When the job was discovered
- **View Link** - Opens job on source site in new tab
- **Action Button** - Mark as applied (saves to database)
- **Related Button** - Building icon to view other jobs from same company

### Related Jobs Modal
- Popup showing all jobs from the same company
- Displays both applied and unapplied positions
- Green highlighting for already applied jobs
- Direct links to view each job posting
- Quick apply buttons for unapplied positions

## Configuration

### Web UI Configuration (appsettings.json)
```json
{
  "ApiSettings": {
    "BaseUrl": "https://localhost:7001",
  }
}
```

**Note:** The hardcoded credentials are only used for automatic API authentication during development. In production, users authenticate through the login page, and their credentials are never stored in configuration files.

### API Configuration

#### Development Environment (User Secrets - Recommended)

**Step 1:** Initialize User Secrets (one-time setup)
```bash
cd MartinJobSeekAPI
dotnet user-secrets init
```

**Step 2:** Set the connection string
```bash
dotnet user-secrets set "ConnectionStrings:MartinJobSeekDBConnection" "Server=localhost,1433;Database=MartinJobSeekDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True"
```

**Step 3:** Set JWT configuration
```bash
dotnet user-secrets set "Jwt:Key" "YourSuperSecretKeyForJWTAuthenticationMinimum32Characters"
dotnet user-secrets set "Jwt:Issuer" "MartinJobSeekAPI"
dotnet user-secrets set "Jwt:Audience" "MartinJobSeekAPIUsers"
dotnet user-secrets set "Jwt:ExpirationInMinutes" "60"
```

#### Production/Server Environment

**appsettings.json** (do NOT include sensitive data):
```json
{
  "Jwt": {
    "Issuer": "MartinJobSeekAPI",
    "Audience": "MartinJobSeekAPIUsers",
    "ExpirationInMinutes": 60
  }
}
```

**Environment Variables** (set these on your server):
```bash
# Linux/macOS
export ConnectionStrings__MartinJobSeekDBConnection="Server=your-server;Database=MartinJobSeekDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True"
export Jwt__Key="YourSuperSecretKeyForJWTAuthenticationMinimum32Characters"

# Windows (PowerShell)
$env:ConnectionStrings__MartinJobSeekDBConnection="Server=your-server;Database=MartinJobSeekDB;User Id=sa;Password=YOUR_PASSWORD;TrustServerCertificate=True"
$env:Jwt__Key="YourSuperSecretKeyForJWTAuthenticationMinimum32Characters"

# Docker
docker run -e "ConnectionStrings__MartinJobSeekDBConnection=Server=your-server;..." -e "Jwt__Key=YourKey..." your-image

# Azure App Service
# Configure in Azure Portal → Configuration → Application Settings
# Key: ConnectionStrings__MartinJobSeekDBConnection
# Value: Server=your-server;Database=MartinJobSeekDB;...
```

## Authentication Flow

### User Registration & Login

1. **New User Registration:**
   - User navigates to `/SignUp`
   - Enters email and password (minimum 6 characters)
   - Password is hashed using BCrypt with work factor 11
   - User account created in `Users` table
   - User redirected to login page

2. **User Login:**
   - User navigates to `/Login` or is redirected from protected page
   - Enters email and password
   - API validates credentials against hashed password in database
   - JWT token generated with user ID claim
   - Token stored in session
   - User redirected to originally requested page or My Applications

3. **Session Management:**
   - JWT token included in all API requests via Authorization header
   - Token expires after 60 minutes (configurable)
   - Automatic re-authentication if token expires
   - Protected pages check authentication status on each request

4. **Logout:**
   - User clicks "Logout" in navigation
   - Session cleared (token removed)
   - User redirected to login page

## Database Schema

### JobPosts Table
```sql
Id              int (PK)
JobTitle        nvarchar
Company         nvarchar
Location        nvarchar
Link            nvarchar
FoundByKeyword  nvarchar
DateFound       datetime
SiteFoundId     int (FK to JobSites)
```

### JobSites Table
```sql
Id              int (PK)
SiteName        nvarchar (Indeed, JobBank, etc.)
BaseUrl         nvarchar
```

### KeyWords Table
```sql
Id            int (PK)
KeyWord       nvarchar
SiteFoundId   int (nullable, FK to JobSites)
LastSearched  datetime (nullable)
```

### Users Table
```sql
Id            int (PK)
LoginName     nvarchar (email address)
Password      nvarchar (BCrypt hashed)
```

**Security Note:** Passwords are stored using BCrypt hashing with a work factor of 11. Never store plaintext passwords.

### JobsApplied Table
```sql
Id            int (PK)
UserId        int (FK to Users)
JobPostId     int (FK to JobPosts)
AppliedDate   datetime
```

## Development

### API Endpoints

**Authentication:**
- `POST /api/auth/signup` - Create new user account
  - Request: `{ "username": "email@example.com", "password": "password123" }`
  - Response: `{ "message": "User registered successfully", "userId": 1, "username": "email@example.com" }`
- `POST /api/auth/login` - Authenticate user and get JWT token
  - Request: `{ "username": "email@example.com", "password": "password123" }`
  - Response: `{ "token": "eyJhbGc...", "expiresAt": "2024-03-20T16:30:00Z" }`

**Jobs:**
- `GET /api/jobs?keyword={keyword}&jobSite={jobSite}` - Search jobs (requires authentication)
- `GET /api/jobs?keyword=*&jobSite=mine` - Get all applied jobs for current user
- `GET /api/jobs?keyword=*&jobSite=mine&jobId={jobId}` - Get jobs from same company as specified job
- `GET /api/jobs/keywords` - Get search history (requires authentication)
- `PUT /api/jobs/apply` - Mark job as applied (requires authentication)

See [MartinJobSeekAPI/README.md](MartinJobSeekAPI/README.md) for full API documentation.

### Running Both Projects in Visual Studio

1. Right-click solution → **Set Startup Projects**
2. Choose **Multiple startup projects**
3. Set both `MartinJobSeekAPI` and `MartinJobSeekPage` to **Start**
4. Press F5

## Testing

### Manual Testing

**User Authentication:**
1. Run API and Web UI
2. Navigate to https://localhost:7030
3. Verify redirect to Login page (if not logged in)
4. Click "Sign Up"
5. Create account with email: `test@example.com`, password: `test123`
6. Verify success message and "Go to Login" button
7. Click "Go to Login" and enter credentials
8. Verify redirect to My Applications page
9. Check navigation bar shows user email
10. Click "Logout" and verify redirect to Login page
11. Try accessing `/MyApplied` without logging in (should redirect to Login)
12. Login again and verify return URL works correctly

**My Applications Page:**
1. After logging in, verify My Applications page loads
2. If no applications, verify empty state shows "Search Jobs" button
3. Click "Search Jobs" in navigation menu

**Job Search & Application:**
1. Search for "Software Developer" from "Indeed"
2. Verify jobs load with site badges
3. Click "Apply" on a few jobs
4. Verify success message appears
5. Click "My Applications" in navigation
6. Verify applied jobs appear in green table

**Related Jobs Feature:**
1. On either page, click the building icon next to any job
2. Verify modal opens showing company name
3. Verify related jobs from same company are displayed
4. Check that applied status is correctly shown for each job
5. Test "View Job" links open in new tabs
6. Test "Apply" button from modal (if on Search page)

**Data Persistence:**
1. Logout and login again
2. Verify applied status persists for your account
3. Search same keyword+site again - data should be cached (within 24 hours)
4. Create a second user account and verify separate application tracking

**Session Management:**
1. Login and wait for token to expire (default 60 minutes, can be reduced for testing)
2. Try to perform an action (search, apply)
3. Verify automatic re-authentication or redirect to login

### API Testing (Swagger)
1. Open https://localhost:7001

**Test Sign Up:**
2. POST `/api/auth/signup`
3. Request body: `{ "username": "test@example.com", "password": "test123" }`
4. Verify 200 OK response

**Test Login:**
5. POST `/api/auth/login`
6. Request body: `{ "username": "test@example.com", "password": "test123" }`
7. Copy the token from response

**Test Authenticated Endpoints:**
8. Click "Authorize" button at top
9. Enter: `Bearer {your_token_here}`
10. Click "Authorize"
11. GET `/api/jobs?keyword=Developer` → See results
12. Verify 401 error if token is invalid or expired

## Ports Used

- **API**: https://localhost:7001, http://localhost:5001
- **Web UI**: https://localhost:7030, http://localhost:5041

## Dependencies

### MartinJobSeekAPI
- Microsoft.AspNetCore.Authentication.JwtBearer
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.Playwright
- BCrypt.Net-Next (password hashing)
- Swashbuckle.AspNetCore (Swagger)

### MartinJobSeekPage
- Microsoft.AspNetCore.App (included)
- Bootstrap 5 (included)
- Bootstrap Icons (CDN)

## Troubleshooting

### Cannot access any pages (redirects to Login)
- This is expected behavior - all pages except `/Login` and `/SignUp` require authentication
- Create an account at `/SignUp` or login at `/Login`
- Verify you're not in an incognito/private browsing window (session won't persist)

### "Invalid email or password" error on login
- Verify email and password are correct (case-sensitive)
- If you just signed up, make sure you're using the same email
- Check API logs for authentication errors
- Verify database `Users` table contains your account

### Sign up fails with "Username already exists"
- Email address is already registered
- Try logging in instead or use a different email address
- Check database `Users` table to verify existing accounts

### Sign up fails with "Password must be at least 6 characters"
- Password is too short
- Use a password with 6 or more characters

### Session expires frequently
- Default token expiration is 60 minutes
- Increase `Jwt:ExpirationInMinutes` in API configuration
- Check that system time is synchronized (JWT uses timestamps)

### Web UI shows "Failed to retrieve jobs"
- Make sure API is running at https://localhost:7001
- Verify you're logged in (check navigation bar for your email)
- Check browser console for 401 Unauthorized errors
- Try logging out and logging in again

### Related Jobs modal doesn't load
- Check browser console for JavaScript errors
- Verify API endpoint `/Index?handler=RelatedJobs&jobId={id}` is accessible
- Ensure Bootstrap 5 JavaScript is loaded

### My Applications page shows no jobs
- Verify you've actually clicked "Apply" on some jobs while logged in
- Check that you're logged in with the correct account (check email in navigation)
- Different users have separate application histories
- View API logs to ensure `/api/jobs?keyword=*&jobSite=mine` returns data

### API returns 401 Unauthorized
- Check that you're logged in (JWT token in session)
- Verify token hasn't expired (default 60 minutes)
- Try logging out and logging in again to get a fresh token
- Check API logs for authentication errors
- Verify `Jwt:Key` configuration matches between API and stored token

### Cannot create first user account
- Database `Users` table must exist
- Run EF Core migrations: `dotnet ef database update`
- Check SQL Server connection string
- Verify API is running and accessible

### Password reset not available
- Password reset feature is not implemented in current version
- Planned for future enhancement
- For development, manually update password hash in database using BCrypt

### Database connection error
- Verify SQL Server is running (Docker: `docker ps`)
- Check connection string is set correctly:
  - **Development:** User Secrets (`dotnet user-secrets list`)
  - **Production:** Environment variables or appsettings.Production.json
- Connection string name should be `ConnectionStrings:MartinJobSeekDBConnection`
- Database name should be `MartinJobSeekDB`
- Test connection with SSMS or Azure Data Studio
- Verify SQL Server password is correct (don't use default passwords in production!)

### Secrets accidentally committed to Git
- If you've accidentally committed secrets, follow these steps:
  1. Immediately rotate/change all exposed credentials
  2. Remove secrets from Git history: [GitHub Guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
  3. Add sensitive files to `.gitignore`:
     ```
     appsettings.Production.json
     appsettings.Development.json
     **/secrets.json
     ```
  4. Use User Secrets or environment variables going forward

## Author

Built by Martin for job seeking automation using:
- .NET 10.0
- ASP.NET Core
- Entity Framework Core
- Playwright
- Bootstrap 5

---

**Happy Job Hunting!**
