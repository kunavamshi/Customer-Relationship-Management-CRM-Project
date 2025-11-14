# Customer Relationship Management (CRM) Project

A full-stack CRM application built with React (Frontend) and Django REST Framework (Backend).

## Author

**VAMSHI KUNA**

- GitHub: [@kunavamshi](https://github.com/kunavamshi)
- Email: 118479150+kunavamshi@users.noreply.github.com

## Features

- User Authentication (JWT-based)
- Customer Record Management (CRUD operations)
- Dashboard with analytics
- Chat functionality
- Responsive UI with Tailwind CSS

## Tech Stack

### Frontend
- React 18
- Vite
- Tailwind CSS
- Axios
- React Router DOM
- JWT Decode
- SweetAlert2

### Backend
- Django 5.0.4
- Django REST Framework
- JWT Authentication (djangorestframework-simplejwt)
- SQLite Database
- CORS Headers

## Installation

### Prerequisites
- Node.js (v14 or higher)
- Python 3.8 or higher
- pip

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Configuration

Create a `.env` file in the `backend` directory with the following variables:

```env
SECRET_KEY=your-secret-key
DEBUG=True
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Repository

[GitHub Repository](https://github.com/kunavamshi/Customer-Relationship-Management-CRM-Project)

