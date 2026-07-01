1. Intake & Structural Checks
On form submission (Form Trigger): Hosts a public-facing web form with a single file upload field labeled "upload file".

Switch: Acts as a gatekeeper to verify that the file upload property is populated and contains data before passing it down the pipeline.

2. Data Extraction & AI Cleaning
Extract from File: Parses incoming documents (such as CSVs or text tables) into raw data JSON objects.

Basic LLM Chain & OpenAI Chat Model: Passes each individual student enrollment record through gpt-4.1-mini with explicit schema and normalization instructions:

Name: Formatted to Title Case.

Email: Flagged as INVALID_EMAIL if formatting is broken.

Phone: Flagged as MISSING if under 10 digits.

Course: Standardized explicitly to Python, Machine Learning, or Data Science.

Fee Paid: Evaluated from fuzzy string formats (yes, YES, no, NO) into proper booleans (true/false).

City: Formatted to Title Case, defaulting to UNKNOWN if empty.

Enrolled Date: Standardized strictly to YYYY-MM-DD.

3. Loop, Script Post-Validation, & Routing
Loop Over Items: Processes batches sequentially to ensure stable iteration through extracted table records.

Code in JavaScript: Safely parses structural LLM string responses back into native JSON fields (data.output, data.text, or data.response) and applies an explicit regular expression check (/^[^\s@]+@[^\s@]+\.[^\s@]+$/) to assign a final, strict Email_Status (Valid / Invalid).

If / If1 / If2 (Multi-conditional Branching): Dynamically filters and routes clean rows based on geographic location (City == 'Chennai') and the JavaScript calculated Email_Status.

Convert to File (0-3): Compiles segmented tabular data packages back into four separate downstream .xlsx spreadsheets matching your targeted cohorts.
