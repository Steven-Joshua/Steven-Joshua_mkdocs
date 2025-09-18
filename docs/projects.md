# :rocket: Projects

## Astro Bot (June 2025 - July 2025)
- Built an intelligent astrology chatbot using **LLMs + LangChain agents**.
- Multilingual support (Tamil & English), horoscope & compatibility analysis via **VedicAstroAPI**.
- Hands-on experience with **FastAPI, tool-calling agents, prompt engineering**.

### 🔹 Sample Snippets

=== "Input Model"
    ```py title="input schema for tool" linenums="1"
    class HoroscopeInput(BaseModel):
        name: str
        dob: str
    ```

=== "LangChain Tool"
    ```py title="tool for Horoscope analysis" linenums="1"
    @tool
    def get_horoscope(data: HoroscopeInput):
        return "Today is a lucky day ✨"
    ```
=== "FastAPI Endpoint"
    ```py title="calling tools for user communication" linenums="1" hl_lines="3"
    @app.post("/horoscope")
    def horoscope(data: HoroscopeInput):
        return get_horoscope(data)
    ```

## Spam Detection (Jan 2025 - Mar 2025)
- Developed an **AI-powered spam detection system** using **ML + NLP**.
- Balanced accuracy and usability with threshold tuning.
- Strengthened skills in **text classification, feature engineering, and ML pipelines**.

![Spam Detection Screenshot](images/spam_screenshot.png){ style="max-width:600px; border-radius:8px;" }

_Figure: Screenshot of the spam detection system classifying messages._

## Sales Trend Analysis (Jan 2025 - Feb 2025)
- Designed an interactive **Power BI dashboard** with geospatial + trend analysis.
- Visualized KPIs: sales, profit, order volume.
- Enhanced **data storytelling & business intelligence** skills.
