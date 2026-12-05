# Procurement Agent for SAP MM (read-only, sample data)

A small AI agent that answers questions about purchase orders, goods receipts and invoices.
It uses fictional data that has the same shape as SAP MM data, so no company data is needed.

## What it can do
- "Which purchase orders are overdue?"
- "Show details for PO 4500010"
- "Check the invoice for PO 4500010"
- "Which invoices have problems and what should I do?"

The agent is read-only. It suggests actions, a human decides.

## Step 1: Install Python
1. Download Python 3.10 or newer from python.org and install it (tick "Add Python to PATH" on Windows).
2. Open a terminal (Windows: PowerShell) and check: `python --version`

## Step 2: Set up the project
```
cd po-agent
python -m venv venv
venv\Scripts\activate          (Windows)
source venv/bin/activate       (Mac/Linux)
pip install -r requirements.txt
```

## Step 3: Create the fictional SAP data
```
python generate_data.py
```
This creates three files in `data/`:
- `pos.csv`: purchase orders (like EKKO/EKPO)
- `gr.csv`: goods receipts (like MKPF/MSEG, MB51)
- `invoices.csv`: vendor invoices (like RBKP/RSEG, MIRO)
Open them in Excel and look at the columns. Map each one to the SAP transaction you know.

## Step 4: Test the tools WITHOUT AI
```
python test_tools.py
```
This proves your Python logic works. These results are your "ground truth". The agent must give the same answers.

## Step 5: Understand the three tools (tools.py)
- `get_overdue_pos()`: delivery date passed and quantity received is less than ordered
- `get_po_details(po_number)`: one PO with received quantity
- `check_invoice(po_number)`: compares invoice price (tolerance 2%) and quantity against the PO and goods receipt
Each tool also has a schema (`TOOL_SCHEMAS`): a name, a description and inputs. The AI reads these to decide which tool to call, so write the descriptions clearly.

## Step 6: Get an API key
1. Create an account in the Anthropic Console (console.anthropic.com) and add a small amount of credit.
2. Create an API key and keep it secret. Never upload it to GitHub.
3. Set it in the terminal:
```
$env:ANTHROPIC_API_KEY="your-key"      (Windows PowerShell)
export ANTHROPIC_API_KEY="your-key"    (Mac/Linux)
```
4. In `agent.py`, check the `MODEL` name against the current list in the Anthropic docs and change it if needed.

## Step 7: Run the agent
```
python agent.py "Which purchase orders are overdue?"
```
Or run `python agent.py` for a chat loop. You will see `[tool] ...` lines showing which tool the agent called.

## Step 8: Understand the loop (agent.py)
1. Send the question, the system instructions and the tool list to the model.
2. If the model asks for a tool (`stop_reason == "tool_use"`), run it in Python.
3. Send the tool result back to the model.
4. Repeat until the model gives a final text answer. `MAX_STEPS` stops infinite loops.

## Step 9: Test properly
Ask 10 questions and compare with `test_tools.py`. Write the results in a table:
| Question | Expected | Agent answer | Correct? |
Examples to include: overdue list, a PO that does not exist (4599999), invoice mismatch on 4500010, a question the data cannot answer ("What is the weather?").
Fix the instructions or tool descriptions where it is wrong.

## Step 10: Make it better (ideas)
1. Add a tool `get_vendor_summary(vendor)` with on-time delivery rate.
2. Add a tool that returns open POs by vendor.
3. Replace the CSV reading in `tools.py` with calls to the SAP Business Accelerator Hub sandbox OData API (api.sap.com). Keep the same tool names so `agent.py` does not change.
4. Add a Power BI dashboard on the same CSV files and show both in your portfolio.
5. Wrap the tools in an MCP server later.

## Step 11: Publish on GitHub
1. Create a new public repository.
2. Upload all files except `venv/` and any file with your API key. Add a `.gitignore` containing `venv/`.
3. Add screenshots of a question and the agent's answer.
4. In this README keep: business problem, how it works, the test table, and limits.

## Limits to mention honestly
- Fictional data, not a real SAP system.
- Read-only: it never creates or changes documents.
- AI can be wrong, so check results against the tools.

## CV line
"Built a read-only AI agent in Python that checks purchase orders, goods receipts and invoice mismatches using tool calling (sample SAP MM data); tested against 10 questions."

## Interview answer (30 seconds)
"I built a small agent for procurement. It has three tools: overdue POs, PO details and an invoice check. The AI model chooses which tool to call, my Python code runs it on SAP-style data, and the model explains the result. It is read-only, and I tested it against results I calculated myself."
