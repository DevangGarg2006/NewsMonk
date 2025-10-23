
# 📰 NewsMonk

**NewsMonk** is a dynamic, category-based news aggregation website that delivers daily headlines from across the United States. It fetches real-time news using the [NewAPI.org](https://newapi.org) service and presents it in a clean, user-friendly interface.

---

## 🚀 Project Purpose

This project was built during my learning phase to deepen my understanding of API integration, frontend/backend architecture, and real-world data handling. While I used **ChatGPT** and a bit of **YouTube guidance** to accelerate development, I fully understand every concept, line of code, and design decision in this project.

---

## 🧠 Features

- ✅ Daily news updates from U.S. sources
- ✅ Category filtering (Politics, Business, Technology, Health, etc.)
- ✅ Clean and responsive UI
- ✅ API-powered data fetching via NewAPI.org
- ✅ Source attribution and external article linking

---

## 🛠️ Tech Stack

- **Frontend**: React.js
- **Backend**: Node.js / Express (or serverless functions)
- **API**: [NewAPI.org](https://newapi.org)
- **Styling**: CSS / Tailwind / Bootstrap (based on your choice)
- **Deployment**: Vercel / Netlify / GitHub Pages

---

## 🔑 Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/newsmonk.git
   cd newsmonk
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file and add your API key:
   ```env
   REACT_APP_NEWS_API_KEY=your_api_key_here
   ```

4. Run the development server:
   ```bash
   npm start
   ```

---

## 📦 API Usage

NewsMonk uses the following endpoint from NewAPI.org:

```
https://newapi.org/v2/top-headlines?country=us&category=technology&apiKey=YOUR_API_KEY
```

You can dynamically change the `category` parameter to fetch news across different domains.

---

## 🙋‍♂️ Author Note

I created NewsMonk as a hands-on learning project to explore real-world web development. With help from **ChatGPT** and a few **YouTube tutorials**, I was able to build this from scratch and understand every aspect of it—from API calls to UI rendering. This project reflects my growth and passion for building meaningful tools.

---



