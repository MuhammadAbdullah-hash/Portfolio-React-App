# Portfolio-React-App

## Overview

This project is a professional portfolio website built using React.js for the front end and Django with Django REST Framework as the backend. The application allows users to view their skills, projects, and contact information.

## Working

The React front end is located in the `front` directory of the project, which communicates with the Django-based API backend in the `api` directory. The front end fetches data from the API, updates the state, and renders components accordingly. This project uses class-based components for managing the application's state.

## Installation

To set up the project, you need to install the following packages:

- **Django**: Install Django using pip:
  ```bash
  pip install django
  ```

- **Django REST Framework**: Install Django REST Framework using pip:
  ```bash
  pip install djangorestframework
  ```

## Usage

1. **Install Dependencies**: Download the project files and extract them to a directory.
2. **Set Up Django Backend**:
   - Navigate to the `api` directory and run the following command to start the Django development server:
     ```bash
     python manage.py runserver
     ```
3. **Set Up React Frontend**:
   - Navigate to the `front` directory and install the necessary dependencies by running:
     ```bash
     npm install
     ```
   - Start the development server for the React app:
     ```bash
     npm run dev
     ```
4. **Access the Application**: Open a web browser and navigate to the local URL provided by the Django server (e.g., `http://127.0.0.1:8000/`) to view the portfolio.

## Samples

- **Home Section**: ![Screenshot](HOME-PORT.png)
- **Skills Section**: ![Screenshot](SKILLS-PORT.png)
- **Footer Section**: ![Screenshot](FOOTER-PORT.png)
- **Projects Section**: ![Screenshot](PROJECTS-PORT.png)

## Contributing

We welcome pull requests for improvements and new features. If you have any suggestions or issues, please open an issue on the project's repository.

Please ensure to update tests as necessary when making changes to the codebase.

## License

This project is licensed under the [MIT License](LICENSE).

---

Feel free to customize this README further based on your specific requirements and branding.