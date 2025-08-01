# Analyser GPT - Digital Data Analyzer

An intelligent data analysis application powered by AutoGen multi-agent framework that automatically analyzes CSV data and generates insights through natural language conversations.

## 🚀 Features

- **Interactive Web Interface**: Streamlit-based UI for easy file upload and task interaction
- **Multi-Agent Architecture**: Utilizes AutoGen's agent framework with specialized roles:
  - **Data Analyzer Agent**: AI-powered analyst that understands data analysis requests and generates Python code
  - **Code Executor Agent**: Safely executes Python code in isolated Docker containers
- **Automated Code Generation**: Converts natural language queries into executable Python code
- **Visual Output**: Automatically generates and displays charts, graphs, and visualizations
- **Docker Integration**: Secure code execution in containerized environment
- **Conversation Memory**: Maintains context across multiple interactions
- **Error Handling**: Intelligent error detection and resolution

## 🏗️ Architecture

The application follows a multi-agent pattern:

```
User Input → Data Analyzer Agent → Code Executor Agent → Results
     ↑                                                      ↓
     └─────────────── Feedback Loop ──────────────────────┘
```

### Components

- **Streamlit App** (`streamlit_app.py`): Web interface for user interactions
- **Agent Team** (`teams/analyzer_gpt.py`): Orchestrates the multi-agent workflow
- **Data Analyzer Agent** (`agents/Data_analyzer_agent.py`): GPT-4 powered analyst
- **Code Executor Agent** (`agents/Code_executor_agent.py`): Docker-based code execution
- **Model Client** (`models/openai_model_client.py`): OpenAI API integration
- **Docker Utilities** (`config/docker_util.py`): Container management

## 🛠️ Prerequisites

- Python 3.8+
- Docker Desktop
- OpenAI API key
- Required Python packages (see requirements.txt)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd "01. Analyser GPT - Autogen"
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up OpenAI API Key**
   - Update `models/openai_model_client.py` with your OpenAI API key
   - Or create a `.env` file with `OPENAI_API_KEY=your_key_here`

4. **Ensure Docker is running**
   - Start Docker Desktop
   - The application uses the `amancevice/pandas` Docker image

## 🚀 Usage

### Web Interface (Recommended)

1. **Start the Streamlit app**
   ```bash
   streamlit run streamlit_app.py
   ```

2. **Upload your CSV file** using the file uploader

3. **Enter your analysis request** in natural language, such as:
   - "Create a histogram of the age distribution"
   - "Show me the correlation between different variables"
   - "Generate a scatter plot of sepal length vs sepal width"
   - "What are the summary statistics of this dataset?"

4. **View results** including generated code, outputs, and visualizations

### Command Line Interface

```bash
python main.py
```

## 📊 Example Use Cases

- **Exploratory Data Analysis**: Get quick insights about your dataset
- **Data Visualization**: Generate charts and graphs automatically
- **Statistical Analysis**: Perform correlation analysis, hypothesis testing
- **Data Cleaning**: Identify and handle missing values, outliers
- **Pattern Recognition**: Discover trends and patterns in your data

## 🔧 Configuration

Key configuration options in `config/constants.py`:

- `MODEL_OPENAI`: OpenAI model to use (default: 'gpt-4o')
- `TIMEOUT_DOCKER`: Docker execution timeout (default: 120 seconds)
- `WORK_DIR_DOCKER`: Working directory for Docker container

## 📁 Project Structure

```
├── agents/                 # Agent implementations
│   ├── Data_analyzer_agent.py
│   └── Code_executor_agent.py
├── config/                 # Configuration files
│   ├── constants.py
│   └── docker_util.py
├── models/                 # Model client implementations
│   └── openai_model_client.py
├── teams/                  # Agent team orchestration
│   └── analyzer_gpt.py
├── temp/                   # Temporary files and outputs
├── main.py                 # CLI entry point
├── streamlit_app.py        # Web interface
└── requirements.txt        # Dependencies
```

## 🐳 Docker Integration

The application uses Docker for secure code execution:
- **Image**: `amancevice/pandas` (includes pandas, numpy, matplotlib)
- **Isolation**: Code runs in isolated containers
- **Safety**: Prevents system-level access
- **Cleanup**: Automatic container lifecycle management

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is open source. Please add your preferred license.

## 🔮 Future Enhancements

- Support for additional file formats (Excel, JSON, etc.)
- Advanced visualization options
- Database connectivity
- Collaborative features
- Model fine-tuning capabilities
- Enhanced error handling and debugging


---

**Built with ❤️ using AutoGen, Streamlit, and OpenAI GPT-4**