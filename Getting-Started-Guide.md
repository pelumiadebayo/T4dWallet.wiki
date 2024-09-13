Welcome to the T4dWallet System Project! This guide will help you set up the project, both the frontend and backend, and get started with development.

## Prerequisites

Make sure you have the following installed on your local machine:

- **Node.js** (for running backend and frontend)
- **Git** (for cloning the repository)
- **Docker** (optional, for containerization)

## Repository Structure

This project follows a monorepo structure, where both the backend (API) and frontend (UI) are housed in the same repository. Here's the layout:

```plaintext
wallet-system/
├── backend/
│   ├── src/
│   ├── package.json (Backend dependencies)
│   └── Other backend config files (e.g., .env, server.js)
├── frontend/
│   ├── src/
│   ├── package.json (Frontend dependencies)
│   └── Other frontend config files (e.g., webpack.config.js)
├── README.md (Project overview and instructions)
└── .gitignore (Files and directories to ignore in version control)
```

### Clone the Repository
Start by cloning the repository to your local machine:

```bash
git clone https://github.com/your-username/wallet-system.git
cd wallet-system
```

1. Navigate to the backend folder:
```bash
cd backend
```

2. Install the dependencies:
```bash
npm install
```

3. Environment Setup:
Create a `.env` file in the root of the project and set the following environment variables:
```env
DATABASE_URL=mongodb://localhost:27017/T4dWallet
JWT_SECRET=your_secret_key
```

4. Start the backend server:
```bash
npm start
```

The backend should now be running, typically on port 5000.

### Running the Frontend
1. Navigate to the frontend folder:

```bash
cd frontend
```

2. Install the dependencies:
```bash
npm install
```

3. Start the frontend application:
```bash
npm start
```

The frontend should now be running, typically on port 3000.

### Using Docker (Optional)
If you prefer to run both frontend and backend using Docker, you can use the docker-compose.yml file located in the root directory.

To start both services using Docker, run:

```bash
docker-compose up --build
```
This will start both the backend and frontend services in their respective containers.

### Project Configuration
Ensure you configure environment variables for the backend (e.g., in the .env file) and any API keys or services used by the frontend
