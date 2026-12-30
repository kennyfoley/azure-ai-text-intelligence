# Azure AI Text Intelligence

An AI-powered Natural Language Processing (NLP) application built with Python and Microsoft Foundry to extract meaningful insights from unstructured text, identify named entities, detect languages, and identify and redact personally identifiable information (PII).

## Project Overview

Organizations generate significant volumes of unstructured textual data through customer reviews, support tickets, business documents, surveys, and other communication channels. Manually processing this information is time-consuming, difficult to scale, and susceptible to human error.

Azure AI Text Intelligence addresses this challenge by integrating Azure AI Language services into a Python-based text processing application that automates information extraction and sensitive data identification.

The application demonstrates the integration of cloud-based AI capabilities into software applications, with practical applications in intelligent document processing, data privacy, customer intelligence, and enterprise AI solutions.

## Key Features

### Language Detection

- Automatically identifies the primary language of an input document.
- Supports multilingual text processing.
- Enables language-aware document classification and routing workflows.

### Named Entity Recognition (NER)

- Extracts meaningful entities from unstructured text.
- Identifies people, organizations, locations, dates, and other entity categories.
- Converts unstructured information into categorized, actionable data.
- Supports downstream information extraction and intelligent search applications.

### Personally Identifiable Information (PII) Detection

- Identifies potentially sensitive personal information within text documents.
- Detects information such as names, email addresses, phone numbers, and physical addresses.
- Categorizes detected sensitive information.
- Supports privacy-aware document processing workflows.

### Automated PII Redaction

- Generates redacted versions of documents containing detected sensitive information.
- Masks identified personally identifiable information.
- Supports data anonymization and privacy protection initiatives.
- Provides a foundation for preparing documents for downstream AI processing.

### Multi-Document Processing

- Automatically discovers text files within a designated input directory.
- Iterates through and processes multiple documents.
- Executes language detection, entity recognition, and PII detection for each document.
- Displays document-level analysis results.

### Cloud Authentication and Configuration

- Integrates Microsoft Entra ID authentication through Azure Identity.
- Uses DefaultAzureCredential for Azure service authentication.
- Externalizes environment-specific configuration using environment variables.
- Avoids hardcoded API credentials within the application source code.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Microsoft Foundry | Cloud AI resource management |
| Azure AI Language | Natural language processing services |
| Azure AI Text Analytics SDK | Integration with Azure Language APIs |
| Azure Identity SDK | Authentication and credential management |
| Microsoft Entra ID | Identity-based Azure authentication |
| Python-dotenv | Environment configuration management |
| Azure CLI | Azure authentication and development operations |
| Visual Studio Code | Application development environment |
| Git and GitHub | Source code management and version control |

## Solution Architecture

```mermaid
flowchart TD
    A[Input Text Documents] --> B[Python Text Processing Application]
    C[Environment Configuration] --> B
    D[Microsoft Entra ID Authentication] --> E[Azure Text Analytics Client]
    B --> E
    E --> F[Azure AI Language]
    F --> G[Language Detection]
    F --> H[Named Entity Recognition]
    F --> I[PII Detection and Redaction]
    G --> J[Analysis Results]
    H --> J
    I --> J
    J --> K[Console Output]
```

The application follows a cloud-integrated text processing architecture in which a Python client authenticates with Microsoft Azure, submits documents to Azure AI Language, and processes the returned analysis results.

## Application Workflow

1. Load application configuration from environment variables.
2. Authenticate with Microsoft Azure using DefaultAzureCredential.
3. Initialize the Azure Text Analytics client.
4. Discover available text documents in the input directory.
5. Read and process each document individually.
6. Detect the document's primary language.
7. Extract and categorize named entities.
8. Identify personally identifiable information.
9. Generate redacted text when sensitive information is detected.
10. Display the analysis results.

## Project Structure

```text
azure-ai-text-intelligence/
│
├── reviews/
│   └── *.txt
│
├── text-analysis.py
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.13
- Microsoft Azure subscription
- Microsoft Foundry resource with Azure AI Language capabilities
- Appropriate Azure resource access permissions
- Azure CLI
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/azure-ai-text-intelligence.git

cd azure-ai-text-intelligence
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

Alternatively, on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the application directory and configure your Microsoft Foundry resource endpoint.

```env
FOUNDRY_ENDPOINT=https://your-foundry-resource-name.services.ai.azure.com
```

Replace `your-foundry-resource-name` with the name of your Microsoft Foundry resource.

### 5. Authenticate with Azure

```bash
az login
```

Sign in using an Azure account with the appropriate permissions to access the configured resource.

### 6. Run the Application

```bash
python text-analysis.py
```

The application processes the text documents available in the `reviews` directory and displays the corresponding analysis results.

## Example Input and Output

### Input Document

```text
John Smith visited Chicago last weekend.
He enjoyed his stay at the hotel.
He can be contacted at john@example.com.
```

### Illustrative Analysis Results

```text
Language: English

Entities:
    John Smith (Person)
    Chicago (Location)

PII Entities:
    John Smith (Person)
    john@example.com (Email)

Redacted Text:
    ********** visited Chicago last weekend.
    He enjoyed his stay at the hotel.
    He can be contacted at ****************.
```

Actual entity categories, detected values, and redaction results depend on the Azure AI Language response.

## Business Use Cases

The capabilities implemented in this application can be applied to a variety of business and enterprise scenarios.

| Use Case | Business Value |
|---|---|
| Customer Review Analysis | Extract relevant information from customer feedback |
| Intelligent Document Processing | Identify and categorize information within documents |
| Data Privacy | Detect and mask sensitive personal information |
| Customer Support Automation | Enrich support tickets for downstream processing |
| Multilingual Applications | Identify languages for document routing |
| Enterprise Search | Enrich searchable content with extracted entities |
| AI and RAG Applications | Prepare and enrich documents before indexing |
| Compliance Workflows | Support sensitive data identification and review |
| AI Agent Workflows | Provide language analysis capabilities to intelligent agents |

## Engineering Capabilities Demonstrated

- Cloud-based AI service integration
- Natural Language Processing
- Microsoft Foundry resource configuration
- Azure SDK integration
- Identity-based cloud authentication
- Named entity recognition
- Sensitive data identification and redaction
- Automated document processing
- Environment-based configuration management
- Python exception handling
- Multi-document processing workflows

## Security and Privacy Considerations

The application uses identity-based authentication and externalized configuration rather than embedding Azure API credentials in source code.

The current implementation displays original document contents and detected PII in the console. Production implementations should avoid logging sensitive information, enforce appropriate access controls, and validate redaction results before distributing processed documents.

Environment files containing deployment-specific configuration should not be committed to source control.

## Future Enhancements

- Sentiment analysis and opinion mining
- Key phrase extraction
- Document summarization
- Custom named entity recognition
- PDF and Microsoft Word document processing
- Azure Blob Storage integration
- REST API development using FastAPI
- Asynchronous and batch document processing
- Structured JSON and CSV output
- Docker containerization
- Azure Application Insights integration
- Automated testing and CI/CD pipelines
- Integration with Azure AI Search
- Integration with Retrieval-Augmented Generation (RAG) pipelines
- Integration with AI agents through Model Context Protocol (MCP)
- Interactive document analysis dashboard

## Author

**Kenny Afolabi**

Software Engineer | AI Engineering | AI Platform Engineering | Cloud AI Solutions

Focused on building intelligent software applications, cloud-integrated AI solutions, enterprise AI platforms, and agentic AI systems.

## Acknowledgments

The initial application scaffold was adapted from the [Microsoft Azure AI Language repository](https://github.com/MicrosoftLearning/mslearn-ai-language) and implemented using Microsoft Foundry and Azure AI Language services.
