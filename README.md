# Website URL to Info

A Python-based web scraping tool that extracts text content from any website URL and performs natural language processing (NLP) analysis to identify the most frequently used words.

## Features

- 🌐 **Web Scraping**: Fetches content from any website URL using urllib
- 📝 **Text Extraction**: Parses HTML and extracts clean text using BeautifulSoup
- 🔍 **NLP Analysis**: Tokenizes text and removes common stopwords using NLTK
- 📊 **Frequency Analysis**: Calculates word frequency distribution
- 📈 **Data Visualization**: Plots the top 20 most frequent words

## Technologies Used

- **Python 3.10+**
- **BeautifulSoup4**: HTML parsing and text extraction
- **NLTK**: Natural language processing and stopwords removal
- **html5lib**: HTML parser backend
- **Matplotlib**: Data visualization

## Installation

1. Clone or navigate to the project directory:
```bash
cd "Website URL to Info"
```

2. Activate the virtual environment:
```bash
# PowerShell
& "C:/Users/hp/OneDrive/Desktop/vs code/python/AI master/Deep learning/.venv/Scripts/Activate.ps1"

# Command Prompt
"C:/Users/hp/OneDrive/Desktop/vs code/python/AI master/Deep learning/.venv/Scripts/activate.bat"
```

3. Install required dependencies:
```bash
pip install beautifulsoup4 nltk html5lib matplotlib
```

## Usage

Run the script:
```bash
python main.py
```

The script will:
1. Fetch content from the specified URL (default: SpaceX Wikipedia page)
2. Extract and clean the text
3. Remove common English stopwords
4. Display word frequency counts in the console
5. Show a plot of the top 20 most frequent words

## How It Works

1. **URL Request**: Creates an HTTP request with user-agent headers to avoid 403 errors
2. **HTML Parsing**: Uses BeautifulSoup with html5lib parser to extract text from HTML
3. **Tokenization**: Splits text into individual words (tokens)
4. **Stopword Removal**: Filters out common English words (the, is, at, etc.)
5. **Frequency Distribution**: Counts occurrence of each remaining word
6. **Visualization**: Displays a matplotlib plot showing word frequency

## Customization

To analyze a different website, modify the URL in `main.py`:

```python
req = urllib.request.Request('https://your-target-url.com', 
                              headers={'User-Agent': 'Mozilla/5.0'})
```

## Output

- **Console Output**: Prints each word and its frequency count
- **Visual Plot**: Displays a bar chart of the top 20 most frequent words

## Example Use Cases

- Content analysis for SEO optimization
- Topic identification from web articles
- Keyword extraction for research
- Text mining from news websites
- Blog post analysis

## Requirements

```
beautifulsoup4>=4.12.0
nltk>=3.8.0
html5lib>=1.1
matplotlib>=3.7.0
```

## Notes

- The script automatically downloads NLTK stopwords data on first run
- User-agent header is required to access some websites (e.g., Wikipedia)
- Large websites may take longer to process

## License

Open source - free to use and modify

## Author

Created as part of the Deep Learning AI Master project collection
