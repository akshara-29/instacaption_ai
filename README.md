# ✨ InstaCaption AI

**AI-Powered Instagram Caption, Hashtag & Image-to-Caption Generator**

InstaCaption AI is an AI-powered web application that helps users create engaging Instagram captions and relevant hashtags. Users can generate captions from text descriptions or uploaded images, customize their writing style, and manage their generated content.

The application uses Google's Gemini AI for content generation and MongoDB for storing user accounts and caption history.

## 🚀 Features

- **AI Caption Generation:** Generate creative Instagram captions using text descriptions.
- **Image-to-Caption:** Upload an image and generate captions based on its visual content.
- **Hashtag Generation:** Generate relevant Instagram hashtags.
- **Multiple Writing Styles:** Choose from aesthetic, funny, professional, motivational, romantic, travel, lifestyle, fashion, business, fitness and more.
- **Multiple Languages:** Generate content in English, Telugu, Hindi and Tamil.
- **Caption Customization:** Select caption length, number of variations, emojis, keywords and target audience.
- **Caption Remix:** Rework existing captions into new versions.
- **User Authentication:** Secure registration and login with password hashing and JWT authentication.
- **Save Captions:** Save your favourite generated captions.
- **Caption History:** View previously generated captions.
- **Edit and Delete:** Modify or remove saved captions.
- **Copy Captions:** Copy generated captions to the clipboard.
- **Instagram Preview:** Preview captions alongside uploaded images.
- **CSV Export:** Export generated captions as CSV files.
- **Responsive Interface:** Modern glassmorphism-inspired user interface.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| Database ODM | Mongoose |
| AI Integration | Google Gemini API |
| Authentication | JWT |
| Password Security | bcryptjs |
| API Testing | Postman |
| Deployment | Render |

## 📁 Project Structure

```text
InstaCaption-AI/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── server.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
├── Postman.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/akshara-29/InstaCaption_AI.git
```

### 2. Navigate to the Project Folder

```bash
cd InstaCaption_AI
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

Copy the contents of `.env.example` and configure the following variables:

```env
PORT=8000

MONGODB_URI=mongodb://127.0.0.1:27017/instacaption

JWT_SECRET=your_secure_secret_at_least_32_characters

GEMINI_API_KEY=your_google_gemini_api_key

GEMINI_MODEL=gemini-2.5-flash
```

**Important:**

- Get your Gemini API key from https://aistudio.google.com/apikey
- Configure your MongoDB connection string.
- Use a strong JWT secret containing at least 32 characters.
- Never upload your `.env` file or API keys to GitHub.

### 5. Start the Application

```bash
npm start
```

For development mode:

```bash
npm run dev
```

### 6. Open the Application

Visit:

http://localhost:8000

Register an account and start generating Instagram captions!

## 🧠 How the Application Works

1. The user registers or logs into the application.
2. The user enters a description or uploads an image.
3. The user selects the caption style, language, length and other preferences.
4. The frontend sends the request to the Express.js backend.
5. The backend authenticates the user and communicates with the Google Gemini API.
6. Gemini generates captions or hashtags based on the provided input.
7. Generated content is stored in MongoDB.
8. The user can preview, copy, edit, save, delete and export captions.

## 🔌 API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Get current user details |

### AI Generation

All AI generation endpoints require JWT authentication.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/ai/generate-caption` | Generate Instagram captions |
| POST | `/api/ai/image-caption` | Generate captions from images |
| POST | `/api/ai/generate-hashtags` | Generate hashtags |
| POST | `/api/ai/remix` | Remix existing captions |

### Caption Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/captions` | Retrieve captions |
| GET | `/api/history` | Retrieve generation history |
| PATCH | `/api/captions/:id` | Edit or save a caption |
| DELETE | `/api/captions/:id` | Delete a caption |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check server and database status |

## 🧪 API Testing

The project includes a Postman collection named `Postman.json`.

To test the APIs:

1. Open Postman.
2. Import `Postman.json`.
3. Register a user using the registration endpoint.
4. Copy the authentication token.
5. Add the token as a Bearer Token for protected endpoints.
6. Test caption generation and caption management APIs.

## ☁️ Deployment on Render

1. Push the project to GitHub.
2. Log in to https://render.com.
3. Create a new Web Service.
4. Connect your GitHub repository.
5. Select the Node.js environment.
6. Configure the following commands:

**Build Command:**
```bash
npm install
```

**Start Command:**
```bash
npm start
```

7. Add the environment variables in Render.
8. Configure MongoDB Atlas network access.
9. Deploy the application.
10. Test the deployed application using its public URL.

## 🔐 Security

- Passwords are hashed using bcryptjs.
- JWT authentication protects private API endpoints.
- API requests are rate-limited.
- Environment variables protect sensitive credentials.
- User-specific caption records are associated with authenticated accounts.

## 🎯 Project Objective

The main objective of InstaCaption AI is to simplify social media content creation by using Artificial Intelligence.

It helps users save time, improve their content quality and generate creative captions and hashtags without manually writing everything.

## 🔮 Future Enhancements

- Direct Instagram integration.
- Social media post scheduling.
- More AI-powered content generation options.
- Advanced analytics for generated captions.
- Additional language support.
- Downloadable content templates.

## 👩‍💻 Contributors

Developed as an Open Innovation Project.

## 📄 License

This project is developed for educational and academic purposes.
