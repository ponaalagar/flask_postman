# 🚀 Flask Postman Clone

A lightweight, modern API testing tool built with Flask and vanilla JavaScript. Test your REST APIs with a clean, intuitive interface inspired by Postman.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.7+-blue.svg)
![Flask](https://img.shields.io/badge/flask-2.0+-green.svg)

## ✨ Features

- 🎯 **Multiple HTTP Methods**: Support for GET, POST, PUT, DELETE, and PATCH requests
- 📝 **Request Body Editor**: JSON body editor with syntax validation
- 🔧 **Custom Headers**: Configure custom headers for your API requests
- ⚡ **Response Time Tracking**: Monitor API response times in milliseconds
- 🎨 **Syntax Highlighting**: Beautiful JSON syntax highlighting for responses
- 🌙 **Dark Theme**: Modern dark UI inspired by VS Code
- 📊 **Status Code Display**: Clear visual feedback for successful and failed requests
- 🔄 **Real-time Testing**: Instant API testing without leaving your browser

## 🖼️ Screenshots

### Main Interface
The application features a split-panel design with request configuration on the left and response display on the right.

**Key Components:**
- Method selector (GET, POST, PUT, DELETE, PATCH)
- URL input field
- Tabbed interface for Body and Headers
- Real-time response viewer with syntax highlighting
- Status code and response time indicators

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- pip (Python package manager)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/flask-postman.git
   cd flask-postman
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Open your browser**
   Navigate to `http://localhost:5000`

## 📖 Usage

### Making a GET Request

1. Select **GET** from the method dropdown
2. Enter your API endpoint URL (e.g., `https://api.example.com/users`)
3. (Optional) Add custom headers in the Headers tab
4. Click **Send**
5. View the response, status code, and response time

### Making a POST Request

1. Select **POST** from the method dropdown
2. Enter your API endpoint URL
3. Switch to the **Body** tab
4. Enter your JSON payload:
   ```json
   {
     "name": "John Doe",
     "email": "john@example.com"
   }
   ```
5. (Optional) Configure headers in the Headers tab
6. Click **Send**

### Adding Custom Headers

1. Click on the **Headers** tab
2. Enter headers in JSON format:
   ```json
   {
     "Content-Type": "application/json",
     "Authorization": "Bearer your-token-here"
   }
   ```
3. Send your request

## 🏗️ Project Structure

```
flask-postman/
│
├── app.py                 # Flask backend server
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html        # Frontend interface
└── README.md             # Project documentation
```

## 🔧 Technical Details

### Backend (Flask)

The Flask backend acts as a proxy server that:
- Receives API request configurations from the frontend
- Makes HTTP requests to external APIs using the `requests` library
- Measures response times
- Returns formatted responses with status codes, headers, and body

**Key Endpoint:**
- `POST /api/proxy` - Proxies API requests and returns responses

### Frontend (Vanilla JavaScript)

The frontend provides:
- Clean, responsive UI built with vanilla HTML/CSS/JavaScript
- Tab-based interface for organizing request configuration
- JSON validation for body and headers
- Syntax highlighting for JSON responses
- Real-time status updates

## 🎨 Customization

### Changing the Port

Edit `app.py` and modify the port number:
```python
if __name__ == '__main__':
    app.run(debug=True, port=5000)  # Change 5000 to your desired port
```

### Modifying the Theme

The color scheme is defined in CSS variables in `templates/index.html`:
```css
:root {
    --bg-primary: #1e1e1e;
    --bg-secondary: #252526;
    --accent: #0078d4;
    /* Modify these values to customize the theme */
}
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions

- [ ] Add request history/collections
- [ ] Support for file uploads
- [ ] Environment variables management
- [ ] Export/import request configurations
- [ ] Authentication presets (OAuth, API Key, etc.)
- [ ] Response download functionality
- [ ] Request timeout configuration

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by [Postman](https://www.postman.com/)
- Built with [Flask](https://flask.palletsprojects.com/)
- UI design inspired by VS Code's dark theme

## 📧 Contact

Your Name - [@yourtwitter](https://twitter.com/yourtwitter)

Project Link: [https://github.com/yourusername/flask-postman](https://github.com/yourusername/flask-postman)

## 🐛 Known Issues

- Large response bodies may cause UI lag (consider implementing pagination)
- No support for binary file uploads yet
- Response headers are displayed but not syntax-highlighted

## 🚀 Future Enhancements

- [ ] WebSocket support for real-time APIs
- [ ] GraphQL query support
- [ ] Request chaining and automation
- [ ] Mock server functionality
- [ ] Team collaboration features
- [ ] Docker containerization

---

**Made with ❤️ using Flask and JavaScript**
