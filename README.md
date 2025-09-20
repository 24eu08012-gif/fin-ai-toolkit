# AI-Kline

AI-Kline is an AI-powered financial market analysis tool that integrates data fetching, technical analysis, and visualization into a simple web application.  
It provides insights on stock/crypto K-line (candlestick) charts using AI models.

---

## 🚀 Features
- 📊 Fetch and process financial market data.
- 🤖 AI-driven technical analysis (`ai_analyzer.py`).
- 📈 Visualization of candlestick charts with indicators (`visualizer.py`).
- 🌐 Web interface built with Flask (`web_app.py`).
- 🔑 Environment-based configuration (`.env`).

---

## 📂 Project Structure
```
AI-Kline-main/
├── main.py                # Entry point
├── web_app.py             # Flask web application
├── mcp_server.py          # MCP server logic
├── modules/               # Core functionality
│   ├── ai_analyzer.py
│   ├── data_fetcher.py
│   ├── technical_analyzer.py
│   └── visualizer.py
├── templates/             # HTML templates
│   └── index.html
├── static/                # Static assets (CSS, JS, Images)
├── requirements.txt       # Dependencies
├── pyproject.toml         # Project metadata
├── .env.example           # Example environment variables
└── example.py             # Example usage
```

---

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/AI-Kline.git
   cd AI-Kline
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   Update `.env` with your API keys or configurations.

---

## ▶️ Usage

Run the main script:
```bash
python main.py
```

Or start the web application:
```bash
python web_app.py
```

Then open [http://localhost:5000](http://localhost:5000) in your browser.

---

## 📌 Example
```bash
python example.py
```
This runs a sample AI analysis workflow.

---

## 🤝 Contributing
Contributions are welcome! Please fork the repo and submit a pull request.

---

## 📜 License
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
