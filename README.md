# Fake News Detection Bot

An intelligent Telegram bot that uses machine learning and web scraping to fact-check news headlines and claims in real-time. The bot leverages the Mistral-7B language model for natural language processing and Google Custom Search API for gathering verification data.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [System Requirements](#system-requirements)
- [Dependencies and Libraries](#dependencies-and-libraries)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Integration](#api-integration)
- [Technical Implementation](#technical-implementation)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This Fake News Detection Bot is designed to combat misinformation by providing real-time fact-checking capabilities through Telegram. Users can send any news headline or claim to the bot, which then:

1. Generates optimized search queries using AI
2. Searches the web for relevant information using Google Custom Search API
3. Scrapes and analyzes content from reliable sources
4. Uses the Mistral-7B language model to provide fact-checking analysis
5. Returns a comprehensive verdict with confidence levels and supporting evidence

## 🏗️ Architecture

### System Architecture Diagram

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Telegram      │    │   Bot Server    │    │   External      │
│   Users         │◄──►│   (Python)      │◄──►│   APIs          │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │                         │
                              ▼                         ▼
                    ┌─────────────────┐    ┌─────────────────────┐
                    │   Mistral-7B    │    │  Google Search API  │
                    │   LLM Model     │    │  + Web Scraping     │
                    └─────────────────┘    └─────────────────────┘
```

### Data Flow Architecture

```
User Input (Telegram)
        │
        ▼
┌─────────────────┐
│ Message Handler │
└─────────────────┘
        │
        ▼
┌─────────────────┐     ┌─────────────────┐
│ Query Generator │────►│ Google Search   │
│ (Mistral-7B)    │     │ API             │
└─────────────────┘     └─────────────────┘
        │                        │
        ▼                        ▼
┌─────────────────┐     ┌─────────────────┐
│ Fact Checker    │◄────│ Web Scraper     │
│ (Mistral-7B)    │     │ (BeautifulSoup) │
└─────────────────┘     └─────────────────┘
        │
        ▼
┌─────────────────┐
│ Response        │
│ Processing      │
└─────────────────┘
        │
        ▼
User Response (Telegram)
```

### Model Processing Flow

```
Input Claim
    │
    ▼
┌─────────────────────┐
│ Normalize Message   │
│ (Remove punctuation,│
│  convert to lower)  │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐    Yes   ┌─────────────────────┐
│ Is Greeting?        │─────────►│ Send Welcome        │
│ (hello, hi, hey)    │          │ Message             │
└─────────────────────┘          └─────────────────────┘
    │ No
    ▼
┌─────────────────────┐
│ Generate Search     │
│ Query (Mistral-7B)  │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│ Search Web Sources  │
│ (Google CSE API)    │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│ Scrape Content      │
│ (BeautifulSoup)     │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│ Fact Check Analysis │
│ (Mistral-7B)        │
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│ Clean & Format      │
│ Response            │
└─────────────────────┘
    │
    ▼
Send to User
```

## ✨ Features

- **Real-time Fact Checking**: Instant verification of news claims and headlines
- **AI-Powered Analysis**: Uses Mistral-7B for intelligent query generation and fact analysis
- **Web Scraping**: Automatically gathers information from multiple web sources
- **Telegram Integration**: Easy-to-use conversational interface
- **Memory Efficient**: Uses 4-bit quantization for optimal performance
- **Context-Aware**: Distinguishes between greetings and fact-check requests
- **Error Handling**: Robust error handling and logging system
- **Message Splitting**: Handles long responses by splitting them into multiple messages

## 💻 System Requirements

### Python Version
- **Python 3.8+** (Recommended: Python 3.9 or 3.10)
- Compatible with Google Colab environment

### Hardware Requirements
- **RAM**: Minimum 8GB, Recommended 16GB+
- **GPU**: CUDA-compatible GPU recommended for faster model inference
- **Storage**: At least 10GB free space for model downloads
- **Internet**: Stable internet connection for API calls and model downloads

## 📚 Dependencies and Libraries

### Core Machine Learning Libraries

#### 🤗 Transformers (`transformers`)
- **Version**: Latest stable
- **Purpose**: Provides pre-trained models and tokenizers
- **Usage**: Loading and running Mistral-7B model
- **Key Components**:
  - `AutoModelForCausalLM`: For loading the language model
  - `AutoTokenizer`: For text tokenization
  - `BitsAndBytesConfig`: For model quantization

#### 🔥 PyTorch (`torch`)
- **Version**: Latest stable (with CUDA support if available)
- **Purpose**: Deep learning framework
- **Usage**: Model inference and tensor operations
- **Features**: Automatic GPU utilization, gradient computation

#### ⚡ Accelerate (`accelerate`)
- **Version**: Latest stable
- **Purpose**: Distributed training and inference optimization
- **Usage**: Optimizing model loading and inference

#### 🎯 BitsAndBytes (`bitsandbytes`)
- **Version**: Latest stable
- **Purpose**: 4-bit and 8-bit quantization
- **Usage**: Reducing model memory footprint
- **Benefits**: Enables running large models on limited hardware

### Natural Language Processing

#### 📝 SentencePiece (`sentencepiece`)
- **Version**: Latest stable
- **Purpose**: Text tokenization
- **Usage**: Tokenizing input text for the Mistral model

#### 🔧 Einops (`einops`)
- **Version**: Latest stable
- **Purpose**: Tensor operations
- **Usage**: Reshaping and manipulating tensors

### Telegram Bot Framework

#### 🤖 Python Telegram Bot (`python-telegram-bot`)
- **Version**: Latest stable (v20+)
- **Purpose**: Telegram Bot API wrapper
- **Key Components**:
  - `Application`: Main bot application
  - `CommandHandler`: Handling bot commands
  - `MessageHandler`: Processing user messages
  - `Update`: Incoming update objects
  - `ContextTypes`: Type hints for context

### Web Scraping and HTTP

#### 🌐 Requests (`requests`)
- **Version**: Latest stable
- **Purpose**: HTTP library for making web requests
- **Usage**: Fetching web pages and API calls
- **Features**: Session management, timeout handling

#### 🍲 Beautiful Soup (`beautifulsoup4`)
- **Version**: Latest stable
- **Purpose**: HTML parsing and web scraping
- **Usage**: Extracting text content from web pages
- **Features**: CSS selectors, tree traversal

### Google APIs

#### 🔍 Google API Client (`google-api-python-client`)
- **Version**: Latest stable
- **Purpose**: Google API integration
- **Usage**: Google Custom Search Engine API
- **Features**: Search result retrieval, API authentication

### Hugging Face Integration

#### 🤗 Hugging Face Hub (`huggingface_hub`)
- **Version**: Latest stable
- **Purpose**: Model repository access
- **Usage**: Authentication and model downloads
- **Features**: Token-based authentication, model caching

### System and Utility Libraries

#### ⚙️ Standard Library Modules
- **`os`**: Operating system interface, environment variables
- **`re`**: Regular expressions for text processing
- **`json`**: JSON data handling
- **`time`**: Time-related functions
- **`asyncio`**: Asynchronous programming
- **`string`**: String operations and constants

#### 🔄 Nest AsyncIO (`nest_asyncio`)
- **Version**: Latest stable
- **Purpose**: Nested event loops
- **Usage**: Enabling asyncio in Jupyter notebooks
- **Required**: For Google Colab compatibility

## 🚀 Installation

### Step 1: Clone or Download the Notebook
```bash
# If using git
git clone <repository-url>
cd FakeNewsDetectionBot

# Or download the FakeNewsDetectionBot.ipynb file directly
```

### Step 2: Environment Setup

#### Option A: Google Colab (Recommended)
1. Upload the notebook to Google Colab
2. Ensure GPU runtime is enabled:
   - Runtime → Change runtime type → Hardware accelerator → GPU

#### Option B: Local Installation
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Jupyter
pip install jupyter

# Launch Jupyter Notebook
jupyter notebook
```

### Step 3: Install Dependencies
Run the first cell in the notebook:
```python
!pip install -q transformers accelerate bitsandbytes sentencepiece einops
!pip install -q python-telegram-bot
!pip install -q google-api-python-client
!pip install -q requests beautifulsoup4
!pip install -q huggingface_hub
```

## ⚙️ Configuration

### Required API Keys and Tokens

Update the configuration variables in cell 2:

```python
# Telegram Bot Configuration
TELEGRAM_TOKEN = "your_telegram_bot_token_here"

# Google Custom Search Configuration
GOOGLE_API_KEY = "your_google_api_key_here"
GOOGLE_CSE_ID = "your_custom_search_engine_id_here"

# Hugging Face Configuration
HF_TOKEN = "your_huggingface_token_here"
```

### API Setup Instructions

#### 1. Telegram Bot Token
1. Message @BotFather on Telegram
2. Send `/newbot` command
3. Follow instructions to create your bot
4. Save the provided bot token

#### 2. Google Custom Search API
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Enable Custom Search JSON API
3. Create credentials (API Key)
4. Set up a Custom Search Engine at [CSE Control Panel](https://cse.google.com/)
5. Get your Search Engine ID

#### 3. Hugging Face Token
1. Create account at [Hugging Face](https://huggingface.co/)
2. Go to Settings → Access Tokens
3. Create a new token with read access
4. Accept the Mistral model license terms

### Model Configuration Parameters

```python
# Model settings
MODEL_ID = "mistralai/Mistral-7B-Instruct-v0.3"  # Model identifier
MAX_NEW_TOKENS = 512                              # Maximum response length
MAX_INPUT_TOKEN_LENGTH = 2048                     # Input context limit

# Search configuration
NUM_SEARCH_RESULTS = 3                            # Number of search results
MAX_SCRAPE_CONTENT_LENGTH = 3000                  # Content length limit

# Telegram settings
TELEGRAM_MESSAGE_LIMIT = 4096                     # Message size limit
```

## 📖 Usage

### Starting the Bot

1. **Configure API Keys**: Update all required tokens in the configuration cell
2. **Run Setup Cells**: Execute cells 1-3 to install dependencies and load the model
3. **Test APIs**: Run cell 13 to verify all APIs are working
4. **Start Bot**: Execute cells 14-15 to launch the bot

### Bot Commands

- **`/start`**: Initialize the bot and get welcome message
- **`/help`**: Display help information and usage instructions

### User Interactions

#### Greeting Detection
The bot recognizes common greetings:
- "hello", "hi", "hey"
- "hello there", "hi there", "hey there"

**Response**: Welcome message explaining the bot's purpose

#### Fact-Checking Mode
Send any news headline or claim for verification:

**Example Input**:
```
"Scientists have discovered a cure for all cancers"
```

**Bot Process**:
1. Generates optimized search query
2. Searches for relevant sources
3. Scrapes content from web pages
4. Analyzes information using AI
5. Provides verdict with confidence level

**Example Output**:
```
Verdict: False
Confidence: High
Summary: No scientific consensus exists on a universal cancer cure...
Key Evidence:
• Multiple cancer types require different treatments
• Current research focuses on targeted therapies
• No peer-reviewed studies support universal cure claims
```

## 📁 Project Structure

```
FakeNewsDetectionBot/
│
├── FakeNewsDetectionBot.ipynb    # Main notebook file
├── README.md                     # This documentation
│
└── Cell Structure:
    ├── Cell 1:  Package Installation
    ├── Cell 2:  Imports and Configuration
    ├── Cell 3:  Model Loading and Authentication
    ├── Cell 4:  Message Splitting Utility
    ├── Cell 5:  Text Generation Function
    ├── Cell 6:  Google Search Integration
    ├── Cell 7:  Web Scraping (Method 1)
    ├── Cell 8:  Web Scraping (Method 2)
    ├── Cell 9:  Search Query Generation
    ├── Cell 10: Fact-Checking Workflow
    ├── Cell 11: Response Processing
    ├── Cell 12: Message Handling
    ├── Cell 13: API Testing
    ├── Cell 14: Bot Setup
    └── Cell 15: Bot Execution
```

## 🔌 API Integration

### Google Custom Search Engine API

**Endpoint**: `https://www.googleapis.com/customsearch/v1`

**Parameters**:
- `q`: Search query
- `cx`: Custom Search Engine ID
- `key`: API key
- `num`: Number of results (1-10)

**Rate Limits**: 100 queries per day (free tier)

**Response Format**:
```json
{
  "items": [
    {
      "title": "Article Title",
      "snippet": "Brief description",
      "link": "https://example.com/article"
    }
  ]
}
```

### Telegram Bot API

**Webhook vs Polling**: This implementation uses polling for simplicity

**Key Methods**:
- `sendMessage`: Send text messages
- `getUpdates`: Receive user messages
- `setWebhook`: Alternative to polling

**Message Limits**:
- Text messages: 4096 characters
- File uploads: 50MB

### Hugging Face Hub API

**Model Access**: Token-based authentication required

**Model Loading**:
```python
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    device_map="auto",
    quantization_config=quantization_config,
    token=hf_token
)
```

## 🛠️ Technical Implementation

### Model Quantization

The bot uses 4-bit quantization to reduce memory usage:

```python
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,                    # Enable 4-bit quantization
    bnb_4bit_compute_dtype=torch.float16, # Computation data type
    bnb_4bit_quant_type="nf4",           # Quantization algorithm
    bnb_4bit_use_double_quant=True,      # Double quantization
)
```

**Benefits**:
- Reduces model size from ~14GB to ~4GB
- Enables running on consumer GPUs
- Minimal impact on model performance

### Asynchronous Processing

The bot uses Python's `asyncio` for handling multiple users:

```python
async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    # Non-blocking message processing
    user_message = update.message.text.strip()
    # ... processing logic
    await update.message.reply_text(response)
```

### Context Management

The bot implements intelligent context handling:

1. **Context Injection**: Embeds search results in model prompts
2. **Context Cleaning**: Removes internal markers from responses
3. **Token Management**: Truncates prompts that exceed token limits

### Error Handling and Logging

Comprehensive logging system:
- `[LOG]`: General information
- `[ERROR]`: Error conditions
- `[TEST]`: Testing operations

Error handling strategies:
- API timeout handling
- Graceful degradation
- User-friendly error messages

## 🐛 Troubleshooting

### Common Issues

#### 1. Model Loading Errors
**Problem**: CUDA out of memory
**Solution**: 
- Use Google Colab with GPU runtime
- Ensure quantization is enabled
- Restart runtime and try again

#### 2. API Authentication Errors
**Problem**: Invalid API keys
**Solution**:
- Verify all tokens are correctly set
- Check API key permissions
- Ensure model license acceptance

#### 3. Search API Quota Exceeded
**Problem**: Google Search API limit reached
**Solution**:
- Wait for quota reset (daily)
- Consider upgrading to paid tier
- Implement caching mechanism

#### 4. Bot Not Responding
**Problem**: Telegram bot not receiving messages
**Solution**:
- Verify bot token is correct
- Check internet connection
- Restart the bot application

### Performance Optimization

1. **Model Caching**: Models are cached after first load
2. **Content Limits**: Text scraping is limited to prevent overload
3. **Timeout Settings**: All API calls have timeout protection
4. **Memory Management**: Explicit garbage collection for large operations

### Debugging Tips

1. **Enable Verbose Logging**: Monitor all `[LOG]` messages
2. **Test Individual Components**: Use the `test_apis()` function
3. **Check API Responses**: Verify each API returns expected data
4. **Monitor Memory Usage**: Watch for memory leaks during operation

## 🤝 Contributing

### Development Setup

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Code Standards

- Follow PEP 8 style guidelines
- Add docstrings to all functions
- Include error handling for all external API calls
- Test with multiple input scenarios

### Areas for Improvement

- [ ] Add support for image-based fact-checking
- [ ] Implement caching for repeated queries
- [ ] Add multi-language support
- [ ] Create web dashboard for monitoring
- [ ] Add fact-checking confidence calibration
- [ ] Implement user feedback system

## 📄 License

This project is released under the MIT License. See LICENSE file for details.

## 🙏 Acknowledgments

- **Mistral AI** for the Mistral-7B language model
- **Hugging Face** for the transformers library and model hosting
- **Google** for the Custom Search API
- **Telegram** for the Bot API
- **Python Community** for the excellent libraries used

## 📞 Support

For issues and questions:
1. Check this README for common solutions
2. Review the troubleshooting section
3. Test individual components using provided functions
4. Check API documentation for external services

---

*Last Updated: December 2024*
*Version: 1.0*

## 📈 Performance Metrics

- **Response Time**: ~5-15 seconds per fact-check
- **Memory Usage**: ~4-6GB with quantization
- **API Calls**: 3-5 per fact-check request
- **Accuracy**: Dependent on source quality and model performance

## 🔒 Security Considerations

- Store API keys securely
- Never commit tokens to version control
- Use environment variables in production
- Implement rate limiting for production use
- Monitor API usage and costs

## 🌍 Deployment Options

### Google Colab (Current)
- **Pros**: Free GPU access, no setup required
- **Cons**: Session timeouts, limited uptime

### Local Deployment
- **Pros**: Full control, persistent operation
- **Cons**: Requires powerful hardware

### Cloud Deployment
- **Pros**: Scalable, reliable
- **Cons**: Higher costs, setup complexity

### Docker Deployment
```dockerfile
# Example Dockerfile structure
FROM python:3.9-slim
RUN pip install torch transformers telegram-bot
COPY . /app
WORKDIR /app
CMD ["python", "bot.py"]
```