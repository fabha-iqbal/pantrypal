# 🥘 PantryPal – Zero-Waste Kitchen

**SDG 2: Zero Hunger | SDG 12: Responsible Consumption and Production**

🔗 **Live app:** https://pantrypal-kprljvtcjdrvtujqgcizk9.streamlit.app/

## Problem
Households throw away a lot of edible food because it spoils before it is used, while food prices keep rising. Wasted food also means wasted money, water and energy.

## Solution
PantryPal lets users enter the ingredients they already have and mark what will spoil soon. The AI suggests meals that use those items first, gives step-by-step recipes, and creates a shopping list of only the missing items. An impact counter shows how many meals were saved.

## Features
- Ingredient input with a "use soon" option
- Recipe suggestions that use "use soon" items first
- Cuisine options: Desi, Continental, Chinese, Any
- Dietary needs (e.g. vegetarian) and number of people
- Step-by-step recipes with cooking time
- Shopping list of missing items only
- "I cooked this" button with a saved-meals impact counter

## Tech Stack
| Part | Tool |
|---|---|
| Interface | Streamlit |
| AI model | Groq (openai/gpt-oss-120b) |
| Tracking and charts | Streamlit session state, pandas |
| Code and deployment | GitHub, Streamlit Community Cloud |

## How It Works
User → Streamlit interface (ingredients and preferences) → prompt builder → Groq AI model → recipes and shopping list → results page → "I cooked this" → impact tracker

## Run Locally
```bash
git clone https://github.com/fabha-iqbal/pantrypal.git
cd pantrypal
pip install -r requirements.txt
```
Create a file `.streamlit/secrets.toml` and add:
```toml
GROQ_API_KEY = "your-key-here"
```
Then run:
```bash
streamlit run app.py
```

## Limitations
- The impact tracker works per session only (free hosting does not store data permanently).
- Savings numbers are rough estimates.
- Food safety: when in doubt, throw it out.

## Team
| Member | Contribution |
|---|---|
| Muzna | App code (app.py, requirements.txt) |
| Fabha | GitHub repo, deployment, testing and bug fixing |
| Abeera | Presentation slides and video, submission |
| Waniya | PRD document, presentation video |
