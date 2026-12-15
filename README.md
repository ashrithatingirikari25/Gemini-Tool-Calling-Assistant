# Gemini Tool Calling Assistant

A Google Colab demo by Ashritha Tingirikari. Ask “How many leaves are remaining for E003?” and follow the request from the model’s choice of function to the final answer.

| Stage | Example |
|---|---|
| Gemini selects a function | `get_leave_balance` |
| Python validates the arguments | `{"employee_id": "E003"}` |
| The function reads the sample dictionary | `15` |
| Gemini explains the result | E003 has 15 days of leave remaining. |

The calculator supports addition, subtraction, multiplication and division. General questions can receive a direct answer. Python runs only functions in the tool dictionary and returns validation errors directly.

## Run in Google Colab

1. Download [the notebook](Tool_and_Function_Calling.ipynb) and upload it to [Colab](https://colab.research.google.com/).
2. Run sections 1 and 2 for eight offline checks. No API key is needed for these.
3. For the live demo, add `GEMINI_API_KEY` in Colab Secrets and enable notebook access. Keep the key out of code and saved outputs.
4. Run sections 3–6 in order. The notebook installs the dependency listed in [requirements.txt](requirements.txt). If needed, change `MODEL` to a function-calling model available to your account.
5. Edit the last question and rerun that cell. Live requests use API quota. Use sample data only.

## Manual tests

These seven checks passed in the original Colab session. The first six exercise Gemini. The last checks Python error handling directly. Model responses can vary.

| Input or scenario | Observed behavior |
|---|---|
| How many leaves are remaining for E003? | Returned 15 days |
| Multiply 25 and 4 | Called the calculator and returned 100 |
| What is AI? Answer in one sentence. | Answered without a tool |
| How many leaves does E999 have? | Reported an unknown employee ID |
| Divide 100 by 0 | Reported division by zero |
| How many leaves do I have? | Asked for an employee ID |
| Simulated connection failure | Returned a service error without crashing |

## Scope

Each question starts a fresh request. Include the employee ID when rephrasing a question. The demo handles one tool call per question and uses five fictional records. It has no employee authentication or live HR connection. Gemini API errors such as quota limits are separate from Python tool errors.
