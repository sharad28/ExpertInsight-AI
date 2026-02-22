# 🏆 Expertadvisor Application

**🏆 Winner of the LTIMindtree Travel and Hospitality (TTH) Hackathon**

Collaborator space for the **Expertadvisor** project.

This application uses a Streamlit web interface and a Gemini multi-model backend to act as an expert advisor, providing insights based on referenced data (PDFs and JSONs).

---

## 🏗 Architecture & Technical Details

The Expertadvisor application is built with a modern AI stack designed for contextual, multi-turn conversations and function calling. It's essentially a Retrieval-Augmented Generation (RAG) system with agentic capabilities.

### Core Technologies
*   **Frontend UI**: [Streamlit](https://streamlit.io/) provides the interactive web-based chat interface. It handles user inputs, customer session tracking, and rendering chat history.
*   **LLM Reasoning Engine**: [Google Vertex AI `gemini-1.5-pro-002`](https://cloud.google.com/vertex-ai). This generative model acts as the core reasoning engine.
*   **Data Processing**: `PyPDF2` is used for extracting text from PDF documents. Native Python `json` parsing is used to handle structured data, which is parsed dynamically and supplied to the model as context.

### Key Workflows
1.  **Personalized Context Injection (`customer_profiles.json`)**: 
    The app matches the user-provided "Customer Name" against records in `customer_dir/customer_profiles.json`. If a match is found, the system automatically injects the customer's personal data and preferences directly into the LLM system prompt space to provide tailored responses.
2.  **Multi-turn Session Management**:
    Chat history is maintained per customer and saved locally as `<cust_name>_chat_history.json`. The web interface explicitly loads this history into Streamlit's `session_state`, allowing the LLM to retain conversational memory across the entire session.
3.  **Dynamic Knowledge Retrieval (RAG & Tool Use)**:
    *   **Context Stuffing (`Sakwatchen_streamlit_gemini_multi.py`)**: The system can ingest entire knowledge bases (PDFs, JSONs) from the `data/` directory, formatting them into concatenated strings and appending them to the Gemini model's context window.
    *   **Agentic Function Calling (`Sakwatchen_streamlit_gemini_function_call.py`)**: The application leverages Gemini's `FunctionDeclaration` and `Tool` structures to intelligently query specific datasets. For example, it defines a tool to query `hotel_data_updated.json` based on the user's `location` (city) and `pet_friendly` preference, allowing the LLM to fetch only relevant data when a user asks for recommendations.

---

## 🚀 Replicating the Project (Environment Setup)

The following steps outline how to replicate the project environment for local development.

### Prerequisites
- Miniconda3 (or Anaconda) installed on your system.
- Git installed.
- (Optional) PyCharm Community Edition 2024.02 or your preferred IDE.

### 1. Clone the Repository
Clone the project repository to your local machine:
```bash
git clone https://github.com/sharad28/ExpertInsight-AI
cd ExpertInsight-AI
```

### 2. Set Up the Conda Environment
Create the environment using the provided `requirements.txt` file (ensure you run this from the project root):
```bash
conda create --name advexpert python=3.9.20 -c conda-forge --file requirements.txt
```

Activate the environment:
```bash
conda activate advexpert
```

### 3. Install Additional Dependencies
Install the required GCP key-related dependencies:
```bash
pip install grpcio==1.68.0 grpcio-status==1.62.3 pyPDF2
```

### 4. Prepare Directory Structure
Inside the project root, create the following two directories for data and access keys:
- `data/`: Place your reference data files (JSON and PDF files) used by the LLM here.
- `access/`: Place your Gemini access key here. Name the file `gemini_key.json`.

### 5. IDE Setup (PyCharm Example)
If using PyCharm:
1. Go to **File > Open** and select the cloned `expertadvisor` directory.
2. Go to **File > Settings > Project: expertadvisor > Python Interpreter**.
3. Add the `advexpert` conda environment as your interpreter.

![PyCharm Setup](https://github.com/user-attachments/assets/a519ba40-b12b-44e5-a3de-d0c3f9503b51)

---

## 💻 Running the Application

Ensure your conda environment is activated in your terminal:
```bash
conda activate advexpert
```

Launch the Streamlit web app by running the main entry script from the project root:
```bash
python -m streamlit run Sakwatchen_streamlit_gemini_multi.py
```
*The web app will automatically launch in your browser at `http://localhost:8501/`.*

---

## 📖 Usage Instructions

1. **Customer Setup**: In the web interface, key in the customer name.  
   ![Customer Name Input](https://github.com/user-attachments/assets/0c2157eb-cb61-44ed-ad40-4f28ae6d5bdc)

2. **Querying**: Key in your query and wait for the response to be generated.  
   ![Query Input](https://github.com/user-attachments/assets/64d40b41-61de-4e3e-9db0-061a05974196)
