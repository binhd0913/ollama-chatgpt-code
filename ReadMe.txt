1. Install OllamaSetup.exe and Run it.
2. copy ".ollama" directory to C:\Users\[USER_NAME]
3. Run command prompt and execute this command "ollama run falcon3" and don't close console.
4. Install python project.
   1) Run console prompt in the project directory, go to installed virtual environment "venv"
      >venv\Scripts\activate
   2) Run python code in console.
      >streamlit run app.py
   
   3) If python packages doesn't recognized or not found:
      - Create new virtual env in console with ">python -m venv newvenv"
      - And copy and paste whole package directories in "venv\Lib\site-packages"
      - Run console prompt in the project directory, go to installed virtual environment "newvenv" and activate with "newvenv\Scripts\activate"
      - Test with step 2)
5. If there are some models, add model name at the new line in models.txt, and run ollama model
   The model list is displayed in web UI select element, so the users can get answers by the selelcted model.