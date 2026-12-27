# Productify-AI

# Productify AI

Productify AI is an AI-powered shopping assistant and product analysis platform that interprets user queries, generates product insights, compares marketplace offerings, and provides approximate price intelligence using AI and SERP API integration.

The application combines generative AI with marketplace search capabilities to deliver product insights and estimated market price ranges. Productify AI is intended as a decision-support tool rather than a real-time price tracker.

---

## Live Demo

`https://productify-ai-hazel.vercel.app/`

---

## Features

* AI-powered product analysis
* Approximate marketplace price comparison
* Product summaries and purchase recommendations
* Pros and cons breakdown
* Interactive marketplace comparison graph
* Trending product suggestions
* Marketplace redirection links
* Product ratings and scoring
* Shopping insights generated using AI
* Smart product discovery assistance

---

## Note on Pricing

Productify AI provides estimated product price ranges and marketplace comparisons. Prices are not guaranteed to be real-time and may vary across platforms. The system is designed to act as a shopping assistant and product advisor rather than a live price-tracking service.

---

## Tech Stack

Frontend:

* React.js
* Vite
* Tailwind CSS
* Framer Motion
* React Router
* Axios
* Recharts

Backend:

* Flask
* Python
* Flask-CORS

AI & APIs:

* Google Gemini API
* SerpAPI

Deployment:

* Vercel (Frontend)
* Render (Existing Backend API)

---

## Project Structure

Productify-AI-main/

├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json

├── backend/
│   ├── app.py
│   ├── database.py
│   └── requirements.txt

├── scrapper/
│   └── product_analyzer.py

└── README.md

---

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/<your-github-username>/<your-repository-name>.git
```

Move into the project directory:

```bash
cd <your-repository-name>
```

Backend setup:

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file inside the `backend` directory:

```env
GEMINI_API_KEY=your_key
SERP_API_KEY=your_key
```

Run backend:

```bash
python app.py
```

Frontend setup:

```bash
cd frontend
npm install
npm run dev
```

---

## Future Improvements

* More marketplace integrations
* Live market trends with discounts
* Improved recommendation accuracy
* Enhanced product trend analysis
* Personalized shopping preferences
* Personal shopping companion

---

## Author

Abhay Raj Verma 

