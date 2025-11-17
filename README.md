🚀 Custom Tools, Function Tools & Code Execution in Google ADK
Kaggle 5-Day Agents Program — Day 2a

This repository contains the complete implementation of Day 1C: Custom Tools & Code Execution from the Kaggle AI Agents course.

Here, you learn how to extend your agent’s intelligence by building your own tools, connecting custom Python logic, and integrating specialized agents as callable tools using the Google Agent Development Kit (ADK).

This notebook teaches you:

How to build Function Tools (custom Python functions as tools)

How to build and use Agent Tools (one agent calling another agent as a tool)

How to use BuiltInCodeExecutor for reliable arithmetic & code-based results

How ADK handles tool schemas, structured responses, and retries

How to design reliable, production-quality agent workflows

📦 Contents
✔️ Retry configuration for robust API calls
✔️ Building custom tools with best practices
✔️ Creating a Currency Converter Agent
✔️ Delegating calculations to a specialist agent
✔️ Using BuiltInCodeExecutor for precise results
✔️ Tool types in ADK (full breakdown)
⚙️ 1.5 Retry Configuration

This notebook uses ADK's retry system to automatically handle:

429 (rate limit)

500 / 503 / 504 (temporary server errors)

retry_config = types.HttpRetryOptions(
    attempts=5,
    exp_base=7,
    initial_delay=1,
    http_status_codes=[429, 500, 503, 504],
)

🤖 2. What Are Custom Tools?

Custom Tools = tools created using your own Python functions or agents.
They allow you to:

Add business logic

Connect internal systems

Implement domain-specific rules

Ensure predictable output using structured results

You use custom tools when built-in tools (like Google Search) are not enough.

🛠️ 2.1 Building Custom Function Tools
Example Use Case: 💱 Currency Converter Agent

The agent uses:

A Fee Lookup Tool → get_fee_for_payment_method()

An Exchange Rate Tool → get_exchange_rate()

A final calculation step to compute the converted amount

Both functions follow ADK best practices:

ADK Tool Best Practices

Return a dictionary

{"status": "success", ...}

{"status": "error", ...}

Clear docstrings

Type hints

Structured error handling

These patterns help LLMs call tools correctly and reliably.

🔧 Example: Fee Lookup Tool
def get_fee_for_payment_method(method: str) -> dict:
    """Looks up the transaction fee percentage for a given payment method."""
    ...

🔧 Example: Exchange Rate Tool
def get_exchange_rate(base_currency: str, target_currency: str) -> dict:
    """Looks up and returns the exchange rate between two currencies."""
    ...

🤖 Currency Conversion Agent (With Custom Tools)

The agent:

Calls your fee lookup tool

Calls your exchange rate tool

Checks the status of each tool

Calculates final amount including fees

Shows a full breakdown

currency_agent = LlmAgent(
    name="currency_agent",
    instruction="""...""",
    tools=[get_fee_for_payment_method, get_exchange_rate],
)

🧪 Example Query

“Convert 500 USD to EUR using my platinum credit card.”

The agent:

Gets fee

Gets exchange rate

Calculates final amount

Shows the fee, deduction, and final converted result

💻 3. Improving Reliability Using Code Execution

LLMs are weak at arithmetic.
So instead of asking the LLM to “calculate,” we:

✔️ Ask the LLM to generate Python code
✔️ Use BuiltInCodeExecutor to run it
✔️ Return precise results

This gives perfect accuracy, not LLM estimation.

🧮 3.1 The Calculation Agent
calculation_agent = LlmAgent(
    name="CalculationAgent",
    instruction="""You are a calculator. Only output Python code.""",
    code_executor=BuiltInCodeExecutor(),
)

🤝 3.2 Enhanced Currency Agent (Delegation)

The enhanced agent:

Calls fee tool

Calls exchange rate tool

Delegates math to calculation_agent

Returns final amount + full explanation

enhanced_currency_agent = LlmAgent(
    instruction="""...""",
    tools=[
        get_fee_for_payment_method,
        get_exchange_rate,
        AgentTool(agent=calculation_agent),
    ],
)

🧾 Example Output Breakdown

Fee: 1%

Fee amount: 12.50 USD

Remaining amount: 1237.50 USD

Rate: 83.58

Final amount: 103,199.10 INR

Precise, code-verified output.

🔍 View the Python Code That Was Generated

The notebook includes a helper:

show_python_code_and_result(response)


Useful for debugging and transparency.

🤔 3.3 Agent Tools vs Sub-Agents
Feature	Agent Tool	Sub-Agent
Control	Root agent stays in control	Control fully transferred
Use Case	Delegation	Escalation / Hand-off
Example	calculation_agent	customer support routing
🧰 4. Complete Guide to ADK Tool Types
Custom Tools

Function Tools (✔ used)

Long Running Function Tools

Agent Tools (✔ used)

MCP Tools

OpenAPI Tools

Built-in Tools

Gemini Tools (✔ google_search, code executor)

Google Cloud Toolsets

3rd-party tool integrations

📁 Project Structure
/
├── notebook.ipynb
├── custom_tools.py
├── enhanced_currency_agent.py
├── README.md
└── utils.py


(You may adjust based on your actual repo.)

▶️ How to Run This Notebook

Add this at the top of your notebook:

# ============================================================
# HOW TO RUN THIS NOTEBOOK
# ============================================================
# 1. Open this notebook in Kaggle.
# 2. Go to Add-ons → Secrets.
# 3. Create a secret:
#        Name: GOOGLE_API_KEY
#        Value: <Your Gemini API Key>
# 4. Check the box to attach it to the notebook.
# 5. Run cells top-to-bottom manually (avoid Run All).
# ============================================================

🎉 Congratulations!

In this notebook, you learned how to:

🔧 Build custom Function Tools
🤖 Build Agent Tools
💡 Delegate tasks between agents
🧮 Use code execution for reliable math
🧰 Understand the entire ADK tool ecosystem

These skills are foundational for building real-world production agent systems.
