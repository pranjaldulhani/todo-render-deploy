# Todo App - Render Deployment

A Todo application with Spring Boot REST API (session login) and an HTML/CSS/JavaScript frontend, deployed on Render using Docker.

## 🔗 Live Demo
https://todo-render-deploy-l1ks.onrender.com

> Note: This app runs on Render's free plan, so the first load may take up to a minute while the service wakes up.

## 🎥 Video Walkthrough
https://youtu.be/bf5vIvmGcxE

## 📸 Screenshots

### Login
![Login](screenshots/login.png)

### Home
![Home](screenshots/home.png)

### Add Todo
![Add Todo](screenshots/add-todo.png)

### Edit and Delete
![Edit and Delete](screenshots/edit-delete.png)

## ✨ Features
- Session-based login and logout
- Add new todos
- Edit and delete todos
- REST API built with Spring Boot and JPA
- Deployed on Render with Docker

## 🛠 Tech Stack
- Java 17, Spring Boot, JPA, H2
- HTML, CSS, JavaScript
- Docker, Render

## 📁 Structure
- `src/` - Spring Boot backend
- `frontend/` - static front-end files
- `Dockerfile` - build and run config for Render

## ▶️ Run Locally
```
git clone https://github.com/pranjaldulhani/todo-render-deploy.git
cd todo-render-deploy
mvnw spring-boot:run
```
Then open http://localhost:8080

## 🤝 Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file.

## 👤 Author
Pranjal Dulhani - [GitHub](https://github.com/pranjaldulhani)