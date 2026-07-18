````markdown
# ResearchMind 🔬

ResearchMind is a simple AI-powered research assistant built using **LangChain**, **Mistral AI**, **Tavily Search**, and **Streamlit**. It uses multiple AI agents to search the web, read relevant sources, generate a research report, and critique the final output.

## Features

- 🔍 Web Search Agent
- 📄 Web Page Reader Agent
- ✍️ AI Research Report Generator
- 🧐 AI Report Critic
- 🎨 Clean Streamlit UI
- 📥 Download report as Markdown

## Tech Stack

- Python
- Streamlit
- LangChain
- Mistral AI
- Tavily Search API
- BeautifulSoup
- Requests

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/researchmind.git
cd researchmind
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root:

```env
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
```

## Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Project Structure

```
researchmind/
│── app.py
│── agents.py
│── tools.py
│── requirements.txt
│── .env
│── README.md
```

## Deployment

This project can be deployed easily on **Streamlit Community Cloud** by:

1. Push the project to GitHub.
2. Create a new Streamlit app.
3. Add your API keys in **Secrets**.
4. Deploy.

## License

This project is for learning and educational purposes.
````
