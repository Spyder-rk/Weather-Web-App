# 🌤️ Know Your Weather

A sleek, responsive, and lightweight web application that allows users to instantly retrieve real-time weather information for any city in the world. Powered by the **OpenWeatherMap API**, this application features a modern, eye-catching design with smooth dual-gradients and a clean user interface.

---

## ✨ Features

- **Instant Weather Retrieval:** Search for any city in the world to get real-time weather details.
- **Comprehensive Weather Metrics:**
  - 🌡️ **Temperature:** Real-time temperature in Celsius.
  - ☁️ **Cloud Coverage:** Current cloud percentage.
  - 📝 **Conditions:** Detailed weather description (e.g., "clear sky", "light rain").
  - 👁️ **Visibility:** Visibility range in meters.
  - 💨 **Wind Speed:** Speed of the wind in km/h.
- **Modern UI/UX:** Styled with harmonious linear gradients (`indigo/dark blue` background and `orange/purple` card gradient) with responsive and interactive elements.
- **Vanilla Tech Stack:** Zero dependencies or heavy frameworks—just pure, high-performance HTML, CSS, and JavaScript.

---

## 🛠️ Tech Stack

- **Frontend Structure:** `HTML5` (Semantic markup)
- **Styling:** `CSS3` (Flexbox, responsive layouts, linear gradients, custom hovering effects)
- **Application Logic:** `JavaScript (ES6+)` (Async/Await, Fetch API, DOM Manipulation)
- **Data Provider:** [OpenWeatherMap API](https://openweathermap.org/api)

---

## 📂 Project Structure

```bash
3.2WeatherApp/
│
├── weather.html     # Semantic structure & DOM elements of the application
├── style.css        # Modern, responsive CSS styling and gradients
├── weather.js       # Core application logic, API integration, and DOM updates
└── README.md        # Project documentation
```

---

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps:

### 1. Prerequisites
You will need an API key from OpenWeatherMap to fetch weather data.
1. Go to [OpenWeatherMap](https://openweathermap.org/).
2. Register/Login to your account.
3. Navigate to the **API Keys** section and generate a free API key.

### 2. Installation & Setup
1. Clone or download this repository to your local machine:
   ```bash
   git clone <your-repository-url>
   ```
2. Open [weather.js](file:///d:/WEB%20DEV/Web-Full_Stack/Projects/3.2WeatherApp/weather.js) in your preferred code editor.
3. Locate line 10 and replace the placeholder text with your actual API key:
   ```javascript
   const API_KEY = "YOUR_OPENWEATHERMAP_API_KEY"
   ```
4. Open [weather.html](file:///d:/WEB%20DEV/Web-Full_Stack/Projects/3.2WeatherApp/weather.html) directly in any web browser, or run it using a local development server (like VS Code's Live Server) to see it in action!

---

## 🎨 Design Theme

- **Background:** `linear-gradient(135deg, rgb(2, 3, 8), rgb(71, 24, 138))`
- **Card Container:** `linear-gradient(135deg, rgb(209, 139, 64), rgb(145, 59, 163))`
- **Typography:** Arial, Helvetica, sans-serif

---

## 🔒 Security Note

> [!WARNING]
> Keep your API keys secure! When pushing your code to a public GitHub repository, make sure to add a `.gitignore` file or use environment variables to prevent exposing your private `API_KEY` to the public.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
