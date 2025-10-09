# 📝 Agentic Blog Generator

## 🌟 Overview

The Agentic Blog Generator is a sophisticated, autonomous system designed to create high-quality, well-researched blog posts from a simple prompt. Leveraging a multi-agent architecture (powered by tools like LangChain/LangGraph), this project simulates a complete editorial workflow, from initial research and outlining to drafting and final editorial review.
It is built to demonstrate the power of cooperative AI agents in automating complex content creation tasks.

## ✨ Key Features

This system utilizes a series of specialized agents working together to produce a polished blog article:
Research Agent: Conducts real-time web searches to gather up-to-date, relevant facts and sources for the specified topic.
Outline Agent: Based on the research, structures the information into a logical, SEO-friendly outline, including headings and subheadings.
Writer Agent: Generates the full blog content, paragraph by paragraph, adhering strictly to the provided outline and integrating the gathered research.

Editorial Agent: Reviews the draft for grammar, tone, clarity, and consistency, ensuring the final output is professional and engaging.

Clean Output: Automatically saves the final, formatted blog post as a Markdown file.

## 🛠️ Prerequisites

Before running the application, ensure you have the following installed:
Python 3.10+

An API key for your chosen Large Language Model (e.g., OpenAI, Anthropic, or Gemini).

## 🚀 Installation and Setup

Follow these steps to get your blog generator running locally.

1. Clone the Repository
   
```
git clone [https://github.com/JainHarsh00/Agentic-Blog-Generator.git](https://github.com/JainHarsh00/Agentic-Blog-Generator.git)
cd Agentic-Blog-Generator
```

2. Set up a Virtual Environment (Recommended)
 ```
python -m venv venv
source venv/bin/activate  # On Windows, use: venv\Scripts\activate
```

3. Install Dependencies
Install the required Python packages (likely including langchain, langgraph, and potentially web scraping tools).
```
pip install -r requirements.txt
```
4. Configure Environment Variables
Create a file named .env in the root directory of the project and add your API keys.

```
Example using OpenAI
OPENAI_API_KEY="your_openai_api_key_here"

# If using Google Search grounding tools:
TAVILY_API_KEY="your_tavily_api_key_here"
```

## 💻 Usage

The application can typically be run via the main Python script, passing the blog topic as an argument.

**Generating a Blog Post**

Run the generator with your desired blog topic enclosed in quotes:

python main.py "The Future of Serverless Computing in 2025"

Expected Output

The agents will execute the workflow step-by-step, logging their progress to the console. Once complete, the final blog post will be saved in a designated output directory (e.g., ./output/) as a Markdown file.

## 🤝 Contributing

Contributions are highly welcome! If you have suggestions for new agent roles, better prompt engineering, or feature improvements (like image generation or social media promotion), please feel free to:

Fork the repository.

Create a new branch (`git checkout -b feature/AmazingFeature`).

Commit your changes (`git commit -m 'Add some AmazingFeature'`).

Push to the branch (`git push origin feature/AmazingFeature`).

Open a Pull Request.

## 📄 License

This project is licensed under the MIT `License`. See the LICENSE file for details.
