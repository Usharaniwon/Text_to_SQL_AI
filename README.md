# Text-to-SQL: Natural Language to SQL Query Generator

Convert English questions into SQL queries using AI and fetch answers from MySQL database — without writing SQL.

> **Example:** Ask `"Show me all students"` → AI generates `SELECT * FROM students;` → Returns the result from MySQL.

---

## ✨ Features

- Ask questions in simple English
- AI automatically generates SQL queries
- Executes queries in MySQL and shows results
- College Management Database with 6 interconnected tables
- Secure API keys and DB credentials using `.env` file
- Built with Groq LLM + LangChain + MySQL

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| Python | Main programming language |
| Jupyter Notebook | Interactive execution |
| MySQL | Database to store data |
| Groq LLM (`openai/gpt-oss-120b`) | AI Brain to generate SQL |
| LangChain | Connect LLM with Database |
| SQLAlchemy | Python-MySQL connection |
| python-dotenv | Secure environment variables |

---

## 📁 Project Structure

text_to_sql_project/
│
├── text_to_sql.ipynb      # Main Notebook - All Code
├── requirements.txt        # Required Python Libraries
├── .env                    # API Keys & DB Credentials (Do not share)
└── README.md               # Project Documentation

---

## ⚙️ Installation

### 1. Clone the Project / Create Folder

```bash
mkdir text_to_sql_project
cd text_to_sql_project

2. Create Virtual Environment

py -m venv venv
venv\Scripts\activate

3. Install Required Libraries
pip install -r requirements.txt

requirements.txt

langchain
langchain-groq
langchain-community
sqlalchemy
pymysql
mysql-connector-python
python-dotenv
ipykernel
pandas

4. Install Kernel for Jupyter

pip install ipykernel
py -m ipykernel install --user --name=venv --display-name="Python (venv)"

🔑 Setup .env File
Create a file named .env in the project folder:

GROQ_API_KEY=your_groq_api_key_here
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_HOST=127.0.0.1
MYSQL_DB=harvestjc

To get GROQ_API_KEY:Go to https://console.groq.comSign up / LoginCreate API KeyPaste it in .envNote: Use 127.0.0.1 instead of localhost to avoid DNS resolution error on Windows.

🗄️ Database Design
Database Name: harvestjcTableColumnsdepartmentsdept_id (PK), dept_name, hod_namestudentsstudent_id (PK), name, email, dept_id (FK), yearstaffstaff_id (PK), name, email, dept_id (FK), roleresultresult_id (PK), student_id (FK), subject, marks, gradefeedbackfeedback_id (PK), student_id (FK), staff_id (FK), rating, commentofficeoffice_id (PK), staff_id (FK), work, status▶️ How to Run
Open text_to_sql.ipynb in VS CodeSelect Kernel: Python (venv)Run cells one by one:CellWhat it doesCell 1Loads environment variables from .envCell 2Sets up Groq LLMCell 3Connects to MySQLCell 4Creates 6 tablesCell 5Inserts sample dataCell 6Main Text-to-SQL functionCell 7Ask your own questions💬 Usagepythonask_question("Show me all students")
ask_question("Who got more than 85 marks?")
ask_question("Show me students in CSE department")
ask_question("Who is the HOD of MBA?")
ask_question("Show office works which are pending")
ask_question("Which student got highest marks?")


Sample Output

c:\Users\DELL\Pictures\Screenshots\Screenshot 2026-12-14 225547.png


👩‍💻 Author
Usharani
Text-to-SQL Project using LLM + MySQL