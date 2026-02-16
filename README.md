# RAG Chatbot for Company Documents

This n8n workflow implements a **Retrieval Augmented Generation (RAG)** chatbot that allows employees to query company documents stored in Google Drive using natural language. The system automatically indexes documents and provides accurate answers based on company policies and internal documentation.

## 🌟 Features

- **Automatic Document Indexing**: Automatically indexes new and updated documents from Google Drive
- **Intelligent Chat Interface**: AI-powered chatbot that answers questions based on company documents
- **Vector Search**: Uses Pinecone for efficient semantic search across documents
- **Conversation Memory**: Maintains chat history for contextual conversations
- **Real-time Updates**: Monitors Google Drive for file changes every minute
- **Google Gemini Integration**: Powered by Google's latest Gemini 2.0 Flash model

## 📋 Prerequisites

Before setting up this workflow, you'll need:

### 1. Google Cloud Project
- Create a [Google Cloud Project](https://console.cloud.google.com/)
- Enable the **Vertex AI API** for your project
- Generate a **Google AI API Key** from [Google AI Studio](https://aistudio.google.com/)

### 2. Pinecone Account
- Create a free account at [Pinecone](https://www.pinecone.io/)
- Obtain your **API key** from the Pinecone dashboard
- Create an index named `company-files` with the following settings:
  - Dimensions: 768 (for text-embedding-004)
  - Metric: cosine

### 3. Google Drive
- Create a dedicated folder in Google Drive for company documents
- Note the folder ID from the URL (e.g., `1evDIoHePhjw_LgVFZXSZyK1sZm2GHp9W`)

### 4. n8n Instance
- Self-hosted n8n or n8n Cloud account
- Version with LangChain nodes support

## 🔧 Setup Instructions

### Step 1: Configure Credentials in n8n

Add the following credentials in your n8n instance:

1. **Google Drive OAuth2**
   - Go to Settings → Credentials → Add Credential
   - Select "Google Drive OAuth2 API"
   - Follow the OAuth setup process

2. **Google Gemini (PaLM) API**
   - Add "Google PaLM API" credential
   - Enter your Google AI API key from Google AI Studio

3. **Pinecone API**
   - Add "Pinecone API" credential
   - Enter your Pinecone API key

### Step 2: Import the Workflow

1. Open your n8n instance
2. Click on "Workflows" → "Import from File"
3. Select the `rag-company-documents-workflow.json` file
4. The workflow will be imported with all nodes

### Step 3: Configure Google Drive Triggers

Update both trigger nodes with your Google Drive folder:

1. **Google Drive File Created** node:
   - Open the node settings
   - Update "Folder to Watch" to your company documents folder
   - Set poll interval (default: every minute)

2. **Google Drive File Updated** node:
   - Open the node settings
   - Update "Folder to Watch" to your company documents folder
   - Set poll interval (default: every minute)

### Step 4: Configure Pinecone Vector Store

Ensure both Pinecone nodes are pointing to your index:

1. **Pinecone Vector Store** (for insertion)
2. **Pinecone Vector Store (Retrieval)** (for queries)

Both should use the index name: `company-files`

### Step 5: Test Credentials

1. Click on each node with credentials
2. Verify the credential connection is successful
3. Fix any credential errors before proceeding

### Step 6: Activate the Workflow

1. Toggle the workflow to "Active"
2. The triggers will now monitor your Google Drive folder
3. The chat interface will be available via webhook

## 🚀 How It Works

### Document Indexing Flow

```
Google Drive (New/Updated File)
  ↓
Download File From Google Drive
  ↓
Recursive Text Splitter (chunks with 100 char overlap)
  ↓
Default Data Loader
  ↓
Google Gemini Embeddings (text-embedding-004)
  ↓
Pinecone Vector Store (Insert)
```

### Chat Query Flow

```
User Question (Chat Trigger)
  ↓
AI Agent (with system prompt)
  ↓
Vector Store Tool (searches company documents)
  ↓
Pinecone Vector Store (Retrieval)
  ↓
Google Gemini Embeddings (for query)
  ↓
Google Gemini Chat Model (generates answer)
  ↓
Response to User
```

## 💬 Using the Chatbot

### Access the Chat Interface

1. After activating the workflow, find the webhook URL in the "When chat message received" node
2. The chat interface will be available at: `https://your-n8n-instance.com/webhook/chat/{webhookId}`
3. Open this URL in a browser to access the chat interface

### Example Questions

- "What is our vacation policy?"
- "How do I submit expense reports?"
- "What are the company holidays for 2026?"
- "What's the process for requesting time off?"

### System Behavior

- The AI agent will search through indexed documents to find relevant information
- If the answer isn't found, it will respond: "I cannot find the answer in the available resources."
- Conversation history is maintained for contextual follow-up questions

## 🎯 Workflow Components

### Nodes Overview

| Node | Purpose |
|------|---------|
| **Google Drive File Created** | Triggers when new files are added |
| **Google Drive File Updated** | Triggers when files are modified |
| **Download File From Google Drive** | Downloads the file content |
| **Recursive Character Text Splitter** | Splits documents into chunks (100 char overlap) |
| **Default Data Loader** | Loads document data for processing |
| **Embeddings Google Gemini** | Creates vector embeddings for documents |
| **Pinecone Vector Store** | Stores document embeddings |
| **When chat message received** | Webhook trigger for chat messages |
| **AI Agent** | Orchestrates the RAG pipeline |
| **Vector Store Tool** | Retrieves relevant document chunks |
| **Google Gemini Chat Model** | Generates natural language responses |
| **Window Buffer Memory** | Maintains conversation history |

## ⚙️ Configuration Options

### Adjust Text Chunking

In the "Recursive Character Text Splitter" node:
- **Chunk Size**: Default 1000 characters (adjust based on document complexity)
- **Chunk Overlap**: 100 characters (prevents context loss at boundaries)

### Modify AI Behavior

In the "AI Agent" node, update the system message to change the assistant's personality or focus:

```
You are a helpful HR assistant designed to answer employee questions based on company policies.

Retrieve relevant information from the provided internal documents and provide a concise, accurate, and informative answer to the employee's question.

Use the tool called "company_documents_tool" to retrieve any information from the company's documents.

If the answer cannot be found in the provided documents, respond with "I cannot find the answer in the available resources."
```

### Change Polling Frequency

In both Google Drive trigger nodes:
- Navigate to "Poll Times"
- Options: Every minute, Every 5 minutes, Every hour, Custom cron expression

## 🐛 Troubleshooting

### Documents Not Indexing

1. Check Google Drive credentials are valid
2. Verify the folder ID is correct in trigger nodes
3. Check workflow execution history for errors
4. Ensure files are in supported formats (PDF, DOCX, TXT, etc.)

### Chat Not Responding

1. Verify Pinecone index exists and has data
2. Check Google Gemini API key is valid and has quota
3. Review the AI Agent execution logs
4. Test the webhook URL is accessible

### Empty or Incorrect Answers

1. Ensure documents are properly indexed in Pinecone
2. Check embedding model consistency (same model for indexing and retrieval)
3. Verify the Vector Store Tool is properly connected
4. Review chunk size - may need adjustment for your documents

## 📊 Monitoring

### Check Indexing Status

1. Log into Pinecone dashboard
2. View your `company-files` index
3. Check vector count to see how many chunks are indexed

### Review Executions

1. In n8n, go to "Executions"
2. Filter by workflow name
3. Review successful and failed executions
4. Check execution logs for detailed information

## 🔒 Security Considerations

- Store all API keys securely in n8n credentials
- Use OAuth for Google Drive access
- Limit Google Drive folder access to authorized personnel
- Consider implementing user authentication for the chat interface
- Regularly review and rotate API keys

## 📈 Scaling Tips

- For large document sets, consider upgrading Pinecone to a paid plan
- Increase chunk overlap for better context retention
- Use metadata filtering in Pinecone for department-specific documents
- Implement rate limiting on the chat webhook
- Consider adding a caching layer for frequently asked questions

## 🤝 Support

For issues or questions:
- Check n8n documentation: https://docs.n8n.io/
- Pinecone docs: https://docs.pinecone.io/
- Google AI docs: https://ai.google.dev/

## 📝 License

This workflow template is provided as-is for use with n8n.

---

**Created**: February 2026
**Version**: 1.0
**Compatible with**: n8n v1.0+, LangChain nodes
