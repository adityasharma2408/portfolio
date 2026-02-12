# Mini Project 1 - Flask Web Application

A lightweight Flask-based web application with a responsive frontend and contact form functionality.

## Features

- **Home Page**: Clean and responsive landing page
- **Contact Form**: Endpoint to handle contact submissions
- **Static Assets**: Organized CSS and JavaScript files for styling and interactivity
- **Flask Backend**: Simple and scalable Python backend

## Project Structure

```
.
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── static/               # Static files
│   ├── css/
│   │   └── style.css    # Stylesheet
│   ├── image/           # Image assets
│   └── js/
│       └── script.js    # JavaScript functionality
└── Templates/           # HTML templates
    └── index.html       # Home page
```

## Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mini\ project\ 1\ h4t
   ```

2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the application**
   ```bash
   python app.py
   ```

2. **Access the application**
   - Open your web browser and navigate to `http://localhost:5000`
   - You will see the home page with the contact form

3. **Submit a contact form**
   - Fill out the contact form on the home page
   - Submit to send data to the `/contact` endpoint

## Technologies Used

- **Flask 3.0.3**: Python web framework
- **HTML/CSS/JavaScript**: Frontend technologies
- **Python**: Backend language

## Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Renders the home page |
| `/contact` | POST | Handles contact form submissions |

## Development

To enable debug mode and auto-reload during development:

```bash
python app.py
```

The Flask app is configured to run in debug mode by default.

## License

[Add your license information here]

## Author

[Add your name/organization here]
