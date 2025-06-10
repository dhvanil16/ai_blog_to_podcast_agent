# Blog to Podcast Agent

A Streamlit app that converts blog posts into podcasts. Enter a blog URL and get an audio version of the content generated using AI summarization and voice synthesis.

## Features

- Scrapes blog content using Firecrawl
- Summarizes blog posts with GPT-4
- Generates audio using ElevenLabs voice API
- Simple web interface
- Download generated podcasts

## Requirements

- Python 3.8 or higher
- OpenAI API key
- ElevenLabs API key
- Firecrawl API key

## Setup

### Requirements 

1. **API Keys**:
    - **OpenAI API Key**: Sign up at OpenAI to obtain your API key.

    - **ElevenLabs API Key**: Get your ElevenLabs API key from ElevenLabs.

    - **Firecrawl API Key**: Get your Firecrawl API key from Firecrawl.

2. **Python 3.8+**: Ensure you have Python 3.8 or higher installed.

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/dhvanil16/ai_blog_to_podcast_agent
   ```

2. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```
### Running the App

3. Start the Streamlit app:
   ```bash
   streamlit run blog_to_podcast_agent.py
   ```
