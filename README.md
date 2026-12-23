# Agriculture Equipment Rental Management System

This project is a full-stack web application developed using the Flask micro-framework. It integrates a secure user authentication system with a machine learning model to provide real-time predictive analytics based on user input. The primary goal is to offer a secure, interactive, and scalable platform for deploying ML models.

This project was submitted to Jawaharlal Nehru Technological University, Hyderabad, in partial fulfillment of the requirements for the award of a Bachelor of Technology in Computer Science and Engineering (Artificial Intelligence & Machine Learning).

- **Author:** PALLA SRIJA (226Y1A66E3)
- **Institution:** Sumathi Reddy Institute of Technology for Women
- **Guide:** Ms. G. ARUNA, Asst. Professor

## 📋 Features

- **Secure User Authentication**: Users can register for an account and log in to access protected features. Passwords are securely hashed to protect user credentials.
- **Session Management**: Secure cookie-based sessions are used to maintain the user's logged-in state.
- **Real-Time ML Predictions**: Authenticated users can submit data through a form to receive instant predictions from a pre-trained machine learning model.
- **Dynamic Frontend**: The user interface is built with HTML, CSS, and JavaScript, using the Jinja2 templating engine to dynamically render content and prediction results.
- **Modular Architecture**: The system is structured with a clear separation of concerns, including distinct layers for the client-side, server-side (Flask), machine learning model, and data storage.
- **Scalable Design**: The application is architected to be extensible, allowing for future upgrades to the database, frontend frameworks, and ML models without a complete overhaul.

## 🛠️ Technology Stack

### Software Requirements

- **Programming Language**: Python (version 3.10 or higher)
- **Web Framework**: Flask
- **Machine Learning**: Scikit-learn, joblib
- **Frontend**: HTML5, CSS3, JavaScript
- **Templating Engine**: Jinja2
- **Database**: SQLite (for development), with the ability to migrate to PostgreSQL or MySQL
- **Security Libraries**: Werkzeug.security (for password hashing), Flask-Login, Flask-WTF (for CSRF protection)
- **Version Control**: Git
- **Deployment**: Gunicorn/uWSGI, Nginx, Docker, Heroku/PythonAnywhere

### Hardware Requirements

- **Development**:
  - **Processor**: Intel Core i3 ($10^{th}$ Gen) or equivalent
  - **RAM**: 4GB minimum, 8GB recommended
  - **Storage**: 500MB of available disk space
- **Production (Cloud/On-Premise)**:
  - **Processor**: Quad-core virtual CPU (vCPU)
  - **RAM**: 4GB minimum, 8GB or more recommended
  - **Storage**: At least 10GB of SSD-based storage

## 🚀 Setup and Installation

1. **Clone the Repository**

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Create and Activate a Virtual Environment**
   Python virtual environments are used to isolate project-specific dependencies.

   ```bash
   # For Windows
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # For macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies**
   The required packages are listed in a `requirements.txt` file to simplify setup.

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Application**
   The application can be started using Flask's built-in development server.
   ```bash
   flask run
   ```
   The application will be accessible at `http://127.0.0.1:5000`.

## 🔮 Future Enhancements

The system is designed with future growth in mind. Potential improvements include:

- **Database and Management**: Upgrading to a robust RDBMS like PostgreSQL and implementing admin dashboards.
- **Advanced Authentication**: Integrating JWT for APIs, OAuth 2.0 for social logins, and Two-Factor Authentication (2FA).
- **Deployment and Scalability**: Containerizing with Docker, using Kubernetes for orchestration, and setting up CI/CD pipelines.
- **Frontend Modernization**: Replacing static HTML with a framework like React or Vue.js for a more dynamic user experience.
- **ML Model Upgrades**: Enabling model retraining via the UI, introducing model versioning, and adding Explainable AI (XAI) tools like SHAP or LIME.
- **AI-Powered Assistance**: Developing an NLP-based chatbot for user support and providing smart recommendations.
- **Mobile App Development**: Creating cross-platform mobile apps using frameworks like Flutter or React Native.
