
# AI-Powered Resume Parser & Job Matching System

An LLM-powered application that parses resumes, extracts structured candidate information, analyzes job descriptions, and evaluates how closely candidates match a given job role.

## 1. Project Overview

Recruiters often receive resumes in different formats and structures. Manually reviewing each resume against a job description can be time-consuming.

This project uses a Large Language Model (LLM) to automate parts of this process.

The application:
- Extracts structured information from a job description.
- Reads resumes in PDF and DOCX formats.
- Extracts candidate details using an LLM.
- Compares candidate profiles with job requirements.
- Generates a match score and explains matching and missing skills.
- Ranks candidates based on their match scores.

## 2. Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Groq API | Access to the LLM |
| Pydantic | Data validation and structured output |
| PyPDF | Extract text from PDF resumes |
| python-docx | Extract text from DOCX resumes |
| python-dotenv | Load API keys from environment variables |
| JSON | Exchange structured information with the LLM |
| uv | Python dependency and environment management |

**LLM model:** `openai/gpt-oss-120b`

## 3. Project Structure

```text
mini/
│
├── resume_parser.py
├── pyproject.toml
├── uv.lock
├── .env
├── .gitignore
│
└── resumes/
    ├── resume1.pdf
    ├── resume2.pdf
    └── resume3.docx
```

- `resume_parser.py`: Main application.
- `.env`: Stores the Groq API key.
- `pyproject.toml`: Project dependencies.
- `uv.lock`: Locked dependency versions.
- `resumes/`: Contains candidate resumes.

Never upload your `.env` file or API key to GitHub.

## 4. How the Application Works

### Part 1: Job Description Analysis

The job description is passed to the LLM.

The LLM extracts:
- Job role
- Required skills
- Preferred skills
- Minimum experience
- Education requirements
- Responsibilities

The extracted information is validated using the `JobD` Pydantic model.

### Part 2: Resume Schema

Two Pydantic models define the structure of candidate information.

**Experience**
- Company
- Role
- Duration
- Description
- Skills used

**Resume**
- Candidate name
- Email
- Phone
- Total experience
- Skills
- Work experience
- Education
- Projects
- Certifications

Pydantic ensures that the extracted information follows the expected structure.

### Part 3: Reading Resumes

The application supports two file formats:

- PDF: `PdfReader` from PyPDF
- DOCX: `Document` from python-docx

The `read_resume()` function checks the file extension and calls the appropriate reading function.

The extracted text is passed to the LLM for processing.

### Part 4: Parsing Resumes

The resume text is sent to the LLM with:
- A system prompt describing the extraction task.
- A JSON schema generated from the `Resume` model.
- Instructions to avoid inventing missing information.

The LLM returns structured JSON, which is converted into a Pydantic `Resume` object.

### Part 5: Matching and Scoring

The `final_score()` function compares the parsed resume with the structured job description.

It asks the LLM to generate:
- Candidate name
- Matching skills
- Missing important skills
- Whether the experience requirement is met
- Overall match percentage
- Final verdict

The result is validated using the `MatchResult` model.

### Part 6: Candidate Ranking

The application processes all supported resumes in the `resumes/` folder.

Each candidate's result is stored in a list.

The list is sorted in descending order of match score.

Finally, the application displays:
- Top 2 candidates
- Lowest 2 candidates

## 5. Installation and Execution

### Prerequisites

- Python
- uv
- Groq API key
- VS Code (recommended)

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### Step 2: Create a Virtual Environment

```bash
uv venv
```

Activate it in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
uv sync
```

If dependencies are not already declared in `pyproject.toml`, install them using:

```bash
uv add python-dotenv groq pydantic pypdf python-docx
```

### Step 4: Configure Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

### Step 5: Add Resumes

Place PDF or DOCX resumes inside the `resumes/` directory.

### Step 6: Run the Application

```bash
python resume_parser.py
```

## 6. Important Python Concepts Used

| Concept | Where it is used |
|---|---|
| Classes and objects | Pydantic models such as `Resume` and `JobD` |
| Functions | `read_pdf()`, `read_docx()`, `parse_resume()` |
| Conditional statements | Selecting the appropriate resume reader |
| Loops | Iterating through resume files and pages |
| Lists and dictionaries | Storing candidate results |
| Sorting | Ranking candidates by match score |
| File handling | Reading PDF and DOCX files |
| Exception handling | API and file-processing error handling can be added |
| Environment variables | Securely loading the API key |
| JSON parsing | Converting LLM output into Python objects |

## 7. Important Concepts for Interviews

### What is an LLM?

A Large Language Model is an AI model trained on large amounts of text that can understand and generate human-like language.

In this project, the LLM extracts information from resumes and compares it with job requirements.

### What is Prompt Engineering?

Prompt engineering means designing instructions for an LLM to produce the desired output.

This project uses system prompts to define the model's role, extraction rules, output structure, and restrictions against inventing information.

### What is Pydantic?

Pydantic is a Python library used for data validation and parsing.

It validates whether the data returned by the LLM follows the expected structure.

For example:

```python
class Resume(BaseModel):
    name: str | None = None
    email: str | None = None
    skills: list[str] = Field(default_factory=list)
```

If the model returns data that does not conform to the expected types, Pydantic can raise a validation error.

### Why use JSON?

JSON provides a structured way to exchange information between the LLM and Python application.

Instead of receiving an unstructured paragraph, the application receives fields that can be parsed and validated.

### What is the difference between PDF parsing and resume parsing?

- PDF parsing extracts text from a PDF document.
- Resume parsing interprets that text and identifies meaningful information such as skills, education, experience, and projects.

Extracting text does not automatically mean understanding its meaning.

### Why use separate functions?

The application separates responsibilities into functions.

For example:
- `read_pdf()` handles PDF extraction.
- `read_docx()` handles DOCX extraction.
- `parse_resume()` handles information extraction.
- `final_score()` handles candidate evaluation.

This makes the code easier to maintain, test, and extend.

## 8. Limitations

- Match scores are generated by an LLM and are not objective hiring scores.
- Results may vary between model responses.
- Scanned PDFs may not produce readable text because OCR is not implemented.
- Complex resume layouts may lead to incomplete text extraction.
- The current application processes resumes sequentially.
- Only PDF and DOCX formats are supported.
- The current implementation does not have a graphical user interface or database.

## 9. Future Improvements

- Add OCR support for scanned resumes.
- Add a web interface using Streamlit or FastAPI.
- Store candidate information in a database.
- Export candidate rankings to CSV or Excel.
- Add batch processing and asynchronous API calls.
- Implement a rule-based scoring system alongside LLM evaluation.
- Add error handling and logging.
- Add resume upload and job-description input through a web interface.
- Evaluate scoring consistency using a labelled test dataset.

## 10. Interview Explanation

**Short explanation (30 seconds):**

I developed an AI-powered resume parsing and job matching system using Python and LLMs. It extracts information from PDF and DOCX resumes, converts the information into structured data using Pydantic, and compares candidate profiles against a job description. It then identifies matching skills, missing skills, and generates a match score to rank candidates.

**Detailed explanation (1–2 minutes):**

The application has five main stages. First, I pass a job description to an LLM and extract structured requirements such as skills, education, and responsibilities. Second, I define Pydantic schemas for resume information and work experience. Third, I extract text from PDF and DOCX files using PyPDF and python-docx. Fourth, I send the extracted text to the LLM with a structured prompt to obtain candidate information in JSON format. Finally, I compare the candidate's profile with the job requirements and generate a match score, missing skills, and a final verdict.

I also implemented candidate ranking based on the generated scores.

## 11. Questions You Should Be Able to Answer

1. Why did you choose an LLM instead of traditional regular expressions?
2. What is the role of Pydantic in this project?
3. How does the application convert an unstructured resume into structured data?
4. What is the difference between system prompts and user prompts?
5. Why is JSON output useful when working with LLMs?
6. How does the application handle PDF and DOCX files differently?
7. What happens if a resume does not contain an email address?
8. How does candidate ranking work?
9. Why might two identical resumes receive different match scores?
10. What are the limitations of LLM-based scoring?
11. How would you prevent bias in candidate ranking?
12. How would you scale this application to process thousands of resumes?

---

**Important:** Be prepared to explain the code behind every feature you mention. A project is much more valuable in an interview when you understand its decisions and limitations, rather than just its output.
