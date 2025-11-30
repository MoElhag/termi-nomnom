# 🔪 Termi-NomNom: Your Kitchen Terminal Tool



> **Tired of juggling browser tabs with sticky fingers?** Termi-NomNom brings the kitchen right to your command line. Quickly search, view, and save your favorite recipes without leaving your terminal environment. Perfect for developers who cook!

---

## 🍽️ The Why: Developer Cooking Workflow

Why build this? As developers, we love efficiency. Opening a browser, dealing with ads, and scrolling through a life story just to find a list of ingredients is a pain. Termi-NomNom gives you **raw, clean cooking data** instantly.

## ✨ Core Features (The Ingredients)

* **Fast `search`:** Find recipes based on specific ingredients or dish names. Powered by the **[API Provider Name] API**.
* **Aesthetic `view`:** Display recipes in a clean, terminal-friendly format, filtering out unnecessary prose.
* **Local `save`:** Persist your favorite recipes to a local `recipes.json` file for offline access.
* **Dynamic `list`:** Browse your saved favorites with sorting and filtering options.

---
This is a great idea. A detailed, step-by-step build log is exactly what turns a simple project description into a portfolio-ready, blog-like explanation.

Here is the complete Step-by-Step Explanation of the Project you can paste directly into your README.md.

🏗️ Termi-NomNom: Project Construction & Methodology
This project was built as a command-line interface (CLI) application in Python to demonstrate proficiency in API integration, command-line argument parsing, and local data persistence using JSON. The entire process was broken down into four core phases: Setup, API Integration, Data Persistence, and CLI Interface.

Phase 1: Environment Setup and Security
This initial phase focused on creating a robust project structure and ensuring the external API key was handled securely.

Step 1.1: Initialize Repository and Virtual Environment
I started by cloning the GitHub repository to my local machine and creating a Python virtual environment (venv) to isolate dependencies. This ensures the project is portable and doesn't interfere with other Python installations. I then created the core files: cli.py (the application), requirements.txt (dependencies), and .gitignore (to exclude sensitive or temporary files).

Step 1.2: Install Dependencies
I installed the required packages:

requests: To make HTTP calls to the external Recipe API.

python-dotenv: To load environment variables from a local .env file.

The dependencies were listed in requirements.txt and installed via pip install -r requirements.txt.

Step 1.3: Implement Secure API Key Loading
To protect the API key, I used the .env file to store the RECIPE_API_KEY and used python-dotenv and Python's built-in os module to load it into the application. This ensures the private key is never committed to the public GitHub repository.

Python

# In cli.py (top)
import os
from dotenv import load_dotenv

load_dotenv()
RECIPE_API_KEY = os.getenv("RECIPE_API_KEY")
Phase 2: Core API Integration (search and view)
This phase implemented the primary functions for retrieving and displaying recipe data from the external API (e.g., TheMealDB).

Step 2.1: Implement search_recipes(query)
This function takes a dish name as a query and executes the following steps:

Constructs the API Endpoint: Builds the correct URL and query parameters (e.g., .../search.php?s=pasta).

Makes the Request: Uses the requests.get() method to send the request to the API.

Handles Errors: Uses response.raise_for_status() within a try...except block to catch connection errors or bad response codes (4xx/5xx).

Parses and Filters: Extracts the list of recipes (meals) from the JSON response.

Displays Output: Formats the results to show a clean list of [Recipe ID] - Recipe Name, which is crucial for the next command.

Step 2.2: Implement view_recipe(recipe_id)
This function is responsible for retrieving all details for a single recipe:

Constructs the Lookup Endpoint: Builds the URL to look up a recipe by its specific ID (e.g., .../lookup.php?i=52822).

Retrieves Full Data: Makes the API request and receives a complex JSON object containing all ingredients, measurements, and instructions.

Formats Recipe Details: The function iterates through the 20 possible strIngredient and strMeasure fields in the JSON response, combining them into a readable list of ingredients.

Prints Final Output: Displays the complete recipe details, including the ingredient list and the preparation instructions, to the terminal.

Phase 3: Local Data Persistence (save and list)
This phase added the ability to save favorite recipes locally, ensuring data remains even after the application closes. This was achieved using a JSON file as a simple database.

Step 3.1: Implement JSON Utility (_load_favorites)
I created a private helper function, _load_favorites(), which is essential for the Read-Modify-Write (RMW) pattern:

It attempts to open and load the content of favorites.json using json.load().

It uses a try...except FileNotFoundError block to safely return an empty Python list ([]) if the file does not exist, preventing the application from crashing on the first run.

Step 3.2: Implement save_recipe(recipe_id)
This function handles adding a new favorite:

Read: Calls _load_favorites() to retrieve the current list of saved IDs.

Modify: Appends the new recipe_id to the list (after checking for duplicates).

Write: Overwrites the entire favorites.json file with the complete, updated list using json.dump(). I used the indent=4 argument to ensure the JSON file is human-readable.

Step 3.3: Implement list_favorites()
This function provides the user with an overview of their saved recipes:

It calls _load_favorites() to get the list of saved IDs.

It then iterates through the list and uses the view_recipe() functionality (or a similar lightweight call) to quickly retrieve and display the names of the saved favorites, making the list informative for the user.

Phase 4: Command-Line Interface (CLI)
The final step is connecting all the functions to a single entry point using the standard library's argparse module.

Step 4.1: Define CLI Commands
I used argparse to set up the main interface, supporting the following commands and arguments:

termi-nomnom search <query>: To find recipes by name.

termi-nomnom view <recipe_id>: To view full details of a recipe.

termi-nomnom save <recipe_id>: To add a recipe to favorites.

termi-nomnom list: To show all saved favorites.

Step 4.2: Main Execution Logic
The main() function uses the parsed arguments to call the correct business logic function (search_recipes, view_recipe, etc.), ensuring the application executes correctly based on the user's input.
