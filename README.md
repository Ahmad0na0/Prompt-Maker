📋 Workflow Documentation & User Guide
This is a fully automated production pipeline designed to bridge cloud storage with a generative AI engine. It systematically detects new assets, analyzes products from a marketing perspective, and synthesizes high-quality, commercial-grade image generation prompts, storing the structured output automatically.

⚙️ 1. Workflow Architecture & Data Flow
The pipeline executes a deterministic, step-by-step sequence divided into 5 core phases:

Trigger Phase (Polling): The Google Drive Trigger continuously monitors a designated cloud folder (AI Automation Projects) on an hourly schedule to catch any newly updated or uploaded assets.

Validation Phase (Filtering): Data passes through the If Image routing node. It strictly verifies the file extension. If it matches an image format (jpg, jpeg, png), it proceeds; otherwise, it is routed to a dead-end (NoOp) node to prevent unnecessary computing costs.

Deduplication Phase (Database Check): The Check node queries the AI Agent Images Maker Google Sheet using the unique File ID. If the asset already exists, execution terminates. If it is unique, its initial metadata is logged via Append row, and the actual raw image binary is fetched via Download Image.

Cognitive Processing Phase (AI Agent): The AI Agent (PromptMaker) ingests the binary image data. Powered by Gemini 2.5 Flash, it evaluates the product's attributes (brand, materials, colors, context). It orchestrates the generation of 4 tailored advertising prompt variations using an associated tool and constraints.

Output & Structuring Phase (Logging): The generated prompts are handled by a Structured Output Parser to ensure data integrity. The Update row node then inserts the final optimized prompts and timestamp right next to the corresponding image record in the Google Sheet.

🚀 2. Operational User Guide
Follow these steps to operate and interact with this automated system:

Step 1: Upload your product images directly into your designated Google Drive folder (AI Automation Projects). Ensure file names are clear and images are well-lit for ideal AI vision processing.

Step 2: The workflow will trigger completely on its own every hour. If you need immediate results, click the "Execute Workflow" button at the bottom of your n8n canvas to manually force a run.

Step 3: Open your tracking spreadsheet (AI Agent Images Maker). You will see a new entry appended in real-time containing the file name, extension, and a direct preview link.

Step 4: Once the AI finishes its analysis, the GenPrompt and GenDate columns will instantly update with the 4 highly descriptive prompt blocks. Copy these texts directly into your preferred image generation model (e.g., Midjourney).

🔒 3. Authentication & Credential Management
Security and data isolation are strictly maintained via distinct, secure integration layers:

Google Services Credentials (OAuth 2.0): The Google Drive account and Google Sheets account connections utilize individual OAuth 2.0 user tokens. This securely grants n8n scoped read/write access to your specific files and sheets without exposing master account login details.

Google Gemini API Key: The Google Gemini(PaLM) Api account uses a secure API key authentication standard. This protocol safely bridges the multimodal vision model (Gemini 2.5 Flash) and its tool configurations for processing payload data.

Telegram Bot API (Optional Alerting): The Telegram account credentials use standard bot token routing to post system exceptions and node failures to your private monitoring channel when activated.
