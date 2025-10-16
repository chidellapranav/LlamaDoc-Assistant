### LlamaDoc Assistant

LlamaDoc Assistant is an intelligent document reader that uses **Hugging Face Transformers** and **LLaMA 3.2 3B** to extract insights and answer questions directly from PDF files.  
It supports **quantized inference** using **BitsAndBytes** for efficient performance and integrates **FinBERT** for optional sentiment analysis of financial documents.

---

## Features:

-  Extracts and processes text from PDF files using `pypdf`
-  Uses **LLaMA 3.2 3B Instruct** for context-based question answering
-  Includes **FinBERT** for financial sentiment detection
-  Quantized inference using **bitsandbytes** (8-bit mode)
-  Easy to extend with **Gradio** for a web interface

---

##  Installation & Setup

## 1️. Clone the Repository

````bash
git clone https://github.com/<your-username>/LlamaDoc_Assistant.git
cd LlamaDoc_Assistant

python -m venv venv
source venv/bin/activate        # On macOS/Linux
venv\Scripts\activate           # On Windows

pip install -r requirements.txt
````

## 2. Creating a Hugging Face Access Token
 # Step-by-step process:

 - Go to https://huggingface.co/settings/tokens
 - Click “New Token”
 - Choose a name (e.g., llamadoc-token)
 - Set Role → Read
 - Click “Generate Token”
 - Copy your token (it starts with hf_...)

Now, in your code or notebook, log in as follows:

````bash
from huggingface_hub import login
login(token="hf_your_access_token_here")
````
Or, if using Google Colab:

````bash
from huggingface_hub import notebook_login
notebook_login()
````
## 3. Running the file :

# Local Execution : 

````bash
python src/main.py
````


## 3. Running the file :

# Example Workflow : 

````bash
Reading text from google_earning_transcript.pdf...
PDF has 25 pages.
Extracted page 1/25
...
Total characters in pdf: 134,562

--- Snippet of Extracted Text ---
"Alphabet Inc. reported strong Q1 2025 earnings with..."

--- Generating Answer for: "What was Google's revenue growth in Q1 2025?" ---

Answer:
"The document states that Alphabet's Q1 2025 revenue grew by 12% year-over-year."
````


