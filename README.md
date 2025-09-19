\# 📊 Financial Document Q\&A Assistant



This is a \*\*Streamlit web application\*\* that allows users to upload \*\*PDF\*\* and \*\*Excel\*\* documents and ask \*\*natural language questions\*\*.  

The app extracts data from the files and provides answers using a combination of \*\*NLP techniques\*\* and \*\*pandas computations\*\*.



---



\## 🚀 Features

\- Upload \*\*PDFs\*\* (e.g., reports, financial statements).  

\- Upload \*\*Excels\*\* (tables with columns like Sales, Price, Quantity).  

\- Ask questions in \*\*plain English\*\*:

&nbsp; - \*"What is the sum of Sales?"\*

&nbsp; - \*"Average Price"\*

&nbsp; - \*"Maximum Quantity"\*

\- \*\*Excel files\*\* → NLP interprets the question, and `pandas` computes the exact numeric result.  

\- \*\*PDF files\*\* → Uses a pre-trained NLP model (`roberta-base-squad2`) to extract answers from text.  

\- \*\*Option to swap Hugging Face with Ollama\*\* for local deployment.  



---



\## 🧠 NLP Techniques Used

1\. \*\*Question Understanding\*\*

&nbsp;  - Detects intent (operations: sum, average, max, min, count).

&nbsp;  - Maps words in the question to column names in the dataset.

&nbsp;  - Identifies conditions (e.g., \*"for March"\*, \*"where Product is A"\*).



2\. \*\*Answer Extraction\*\*

&nbsp;  - \*\*Excel\*\* → NLP interprets the question, but pandas computes the result → ensures \*\*correct numeric answers\*\*.  

&nbsp;  - \*\*PDF\*\* → Extractive Q\&A using \*\*RoBERTa (SQuAD2)\*\* with chunking.  



---



\## ⚙️ Setup Instructions



1\. Install Dependencies:

!pip install streamlit pdfplumber pandas openpyxl transformers pyngrok



2\. Run the App Locally:

!streamlit run app.py --server.port 8501 \& sleep 5



3\. Create a tunnel:

from pyngrok import ngrok

ngrok.kill()

print(ngrok.connect(8501))





**Usage Instructions**



Launch the app:

Upload a PDF or Excel file

Preview the extracted content

Ask a question in natural language

Click Get Answer → answer is displayed



**Using Ollama Instead of Hugging Face:**



Since I've used Google Collab Ollama doesn't work so I have used hugging face which can be replaced with Ollama by 



Replace Hugging Face pipeline in app.py:

from transformers import pipeline

qa\_pipeline = pipeline("question-answering", model="deepset/roberta-base-squad2")



with Ollama:

import subprocess



def pdf\_qa(question, text):

&nbsp;   prompt = f"Context: {text\[:3000]}\\n\\nQuestion: {question}\\nAnswer:"

&nbsp;   result = subprocess.run(

&nbsp;       \["ollama", "run", "mistral"],

&nbsp;       input=prompt,

&nbsp;       text=True,

&nbsp;       capture\_output=True

&nbsp;   )

&nbsp;   return result.stdout.strip()



**Example Queries:**



For Excel

Sum of Sales

Average Price

Maximum Quantity

Count of Revenue entries



For PDF

What is the total revenue?

What are the expenses in 2023?

Who is the auditor of the company?



**Limitations**



Works best with simple Excel sheets and short PDFs

Hugging Face model is general-purpose, not financial-specific

Complex/multi-sheet files may need preprocessing



**Success Criteria**

Upload documents

Extract data successfully

Ask questions in natural language

Get correct answers for Excel numeric queries and meaningful answers for PDF text queries



