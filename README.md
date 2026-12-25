## TicketSense: AI Order-Desk Assistant for Kartly

TicketSense is an AI-powered customer support system built for Kartly, an online store that receives around 5,000 customer messages every day. Instead of making human agents answer repetitive questions manually, TicketSense reads incoming messages, looks up real order details, follows company rules, and double-checks every answer before replying.


## How It Works (Step-by-Step)

1. Understands What the Customer Wants (Intent Classification)
	• Reads messy messages (even with typos like "canmcel my oder") and sorts them into 12 clear categories (such as track_order, cancel_order, or get_refund) or sends complex issues to OTHER (a human agent).
	• Uses Pydantic to validate the AI's JSON output so broken responses never crash the app.
2. Resolves Routine Tickets Using Tools (ReAct Agent)
	• For routine order requests, an AI agent uses safe Python tools (get_order, track_shipment, get_refund_status, get_policy, cancel_order, handoff_to_human) to look up actual customer records and take approved actions.
3. Fact-Checks Every Reply Before Sending (Verification Gate)
	• Before any message reaches a customer, plain Python code audits the draft reply against the database tool results.
	• If the AI invents a fake order ID, wrong rupee amount, wrong date, or tries to break company policy (like cancelling a shipped order or refunding over ₹5,000), the system blocks the reply and routes the ticket to a human agent.
4. Handles High Volume Safely (Async & Rate Limits)
	• Processes batches of tickets concurrently while respecting API speed limits using timeouts, exponential backoff, and automatic retries.
5. Ready to Connect via Web API (FastAPI)
	• Exposes a POST /tickets endpoint (plus GET /healthz) with unique X-Request-ID tracking and single-line JSON logs.

## Tech Stack

• Language: Python 3
• LLMs: Groq API (openai/gpt-oss-20b for fast classification, openai/gpt-oss-120b for tool-using agent reasoning)
• Validation & API: Pydantic, FastAPI, httpx
• Dataset: Hugging Face (Bitext-customer-support-llm-chatbot-training-dataset) + Kartly mock order database