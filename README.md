# 🔎 CodeHelp — LeetCode Problem Search Engine

> A lightweight search engine for discovering LeetCode problems using **TF-IDF, inverted indexing, web scraping, and Flask**.

**CodeHelp** is a Python-based search engine designed to make it easier to find relevant **LeetCode coding problems** using natural keyword-based queries.

Instead of manually browsing through hundreds or thousands of problems, users can enter a search query such as:

```text
binary tree traversal
```

or:

```text
array two sum
```

and CodeHelp ranks matching problems based on their relevance to the query.

The project combines **web scraping, information retrieval, indexing, TF-IDF scoring, and a Flask web interface** to build a simple end-to-end search system.

---

# ✨ Key Features

* 🔍 **Keyword-based LeetCode problem search**
* 📊 **TF-IDF-based document ranking**
* 🗂️ **Inverted index for efficient retrieval**
* 🌐 **LeetCode problem scraping using Selenium**
* 🧹 **Text preprocessing and vocabulary generation**
* 📑 **Search results ranked by relevance score**
* 🔗 **Direct links to original LeetCode problems**
* 🖥️ **Flask-based web interface**
* 🔌 **JSON API endpoint for programmatic search**
* 📚 **Large locally stored problem dataset**
* ⚡ **Precomputed vocabulary and index files for faster search**

---

# 🎯 Motivation

Finding the right coding problem for a particular topic can be difficult when working with a large problem collection.

For example, if someone wants to practice:

```text
binary search on arrays
```

they may have to manually search through multiple problem lists.

CodeHelp solves this by treating LeetCode problems as a collection of **documents** and applying concepts from **Information Retrieval**.

The system:

```text
User Query
     ↓
Query Preprocessing
     ↓
Vocabulary Lookup
     ↓
Inverted Index
     ↓
TF Calculation
     ↓
IDF Calculation
     ↓
TF-IDF Relevance Score
     ↓
Ranked Results
     ↓
Relevant LeetCode Problems
```

This makes CodeHelp both a useful search tool and a practical implementation of information-retrieval concepts.

---

# 🧠 Information Retrieval Approach

The core search engine uses a combination of:

* **Term Frequency (TF)**
* **Inverse Document Frequency (IDF)**
* **TF-IDF scoring**
* **Inverted indexing**

Each LeetCode problem is treated as a document.

For example:

```text
Document 1:
two sum array target integer

Document 2:
binary tree traversal preorder

Document 3:
array sorting binary search
```

A user query is broken into individual terms and matched against the indexed documents.

---

# 📊 TF-IDF Ranking

CodeHelp uses TF-IDF-style scoring to determine how relevant a document is to a query.

## Term Frequency — TF

Term Frequency measures how frequently a term appears within a document.

Conceptually:

```text
TF(term, document)
=
frequency of term in document
/
length of document
```

In the implementation, the frequency of a term is counted for each document and normalized using the document length.

---

## Inverse Document Frequency — IDF

IDF measures how informative a term is across the entire collection.

The implementation calculates:

```text
IDF(term) =
log((1 + number_of_documents) /
    (1 + document_frequency))
```

This gives less importance to terms appearing across many documents and more importance to terms that are relatively specific.

---

## Final Relevance Score

For every query term, the system calculates:

```text
TF × IDF
```

The scores are then accumulated for each candidate document.

Conceptually:

```text
Document Score
=
Σ TF(term, document) × IDF(term)
```

Documents with higher accumulated scores are considered more relevant to the user's query.

---

# 🗂️ Inverted Index

Searching every document for every query would become inefficient as the dataset grows.

To improve retrieval, CodeHelp creates an **inverted index**.

Instead of storing:

```text
Document → Terms
```

the index stores:

```text
Term → Documents containing the term
```

Example:

```text
binary
1 4 8 12

tree
2 4 7 9

array
1 3 5 8 10
```

For a query such as:

```text
binary tree
```

the system can immediately identify the documents associated with `binary` and `tree`.

This reduces the amount of data that needs to be considered during search.

The generated index is stored in `inverted_index.txt`, which is loaded when the Flask application starts.

---

# 🔄 Complete System Workflow

CodeHelp consists of two major stages:

```text
             DATA COLLECTION
                    │
                    ▼
          LeetCode Web Scraping
                    │
                    ▼
          Problem Titles / Content
                    │
                    ▼
           Text Preprocessing
                    │
                    ▼
          Vocabulary Generation
                    │
                    ▼
          Document Frequency Data
                    │
                    ▼
            Inverted Index
                    │
                    ▼
          Searchable Dataset


             SEARCH STAGE
                    │
                    ▼
              User Query
                    │
                    ▼
           Query Tokenization
                    │
                    ▼
            Vocabulary Check
                    │
                    ▼
             Inverted Index
                    │
                    ▼
               TF Score
                    │
                    ▼
               IDF Score
                    │
                    ▼
             TF × IDF Score
                    │
                    ▼
             Ranked Results
                    │
                    ▼
           LeetCode Problem Links
```

---

# 🌐 Data Collection & Web Scraping

The repository contains Selenium-based scraping scripts for collecting LeetCode problem information.

The scraper uses:

* Selenium
* Chrome WebDriver
* WebDriverWait
* BeautifulSoup
* Python

The scraper accesses LeetCode's problem-set pages and extracts links containing:

```text
/problems/
```

It removes duplicate links and stores the collected URLs for further processing.

---

# 🕷️ LeetCode Scraping Pipeline

The scraping process can be summarized as:

```text
LeetCode Problem Set
        ↓
Selenium WebDriver
        ↓
Load Problem Pages
        ↓
Find <a> Elements
        ↓
Extract /problems/ URLs
        ↓
Remove Duplicates
        ↓
Store Problem Links
```

The repository also contains a separate `Leetcode-Scraping` directory with a `scrape.py` script and a large `qData` dataset.

---

# 🧹 Data Preprocessing

The `prepare.py` script prepares scraped problem data for indexing.

The preprocessing pipeline:

1. Reads the source index file.
2. Detects the file encoding using `chardet`.
3. Removes leading identifiers.
4. Converts terms to lowercase.
5. Splits the text into tokens.
6. Builds a vocabulary.
7. Calculates document frequencies.
8. Creates the document collection.
9. Builds an inverted index.

The resulting data is stored in text files used by the search application.

---

# 📚 Vocabulary

The vocabulary contains the unique terms found across the problem collection.

The preprocessing script counts the number of documents in which each term occurs and sorts the vocabulary based on these values.

Generated files include:

```text
vocab.txt
idf-values.txt
documents.txt
inverted_index.txt
```

These files allow the Flask application to load the prepared search data instead of rebuilding the entire index for every request.

---

# 🧮 Search Algorithm

When a user submits a query, CodeHelp performs the following operations.

### Step 1 — Normalize Query

The query is converted to lowercase and split into individual terms.

Example:

```text
"Binary Tree Traversal"
```

becomes:

```text
binary
tree
traversal
```

---

### Step 2 — Check Vocabulary

Terms that do not exist in the vocabulary are ignored.

This prevents unnecessary processing for unknown terms.

---

### Step 3 — Retrieve Candidate Documents

The inverted index identifies documents containing each query term.

---

### Step 4 — Calculate TF

The term frequency is calculated for each candidate document and normalized by document length.

---

### Step 5 — Calculate IDF

The IDF value is retrieved/calculated using the vocabulary statistics.

---

### Step 6 — Calculate Relevance Score

For every document:

```text
Score += TF × IDF
```

---

### Step 7 — Build Search Results

The application maps each matching document back to:

* Question title
* Question link
* Relevance score

The Flask API returns up to **20 results** for a query.

---

# 🖥️ Flask Web Application

The search engine is exposed through a Flask application.

The application loads the prepared data files when it starts:

```text
vocab.txt
idf-values.txt
documents.txt
inverted_index.txt
Qlink.txt
```

These are used to perform the search and map indexed document IDs back to the corresponding LeetCode problem titles and links.

---

# 🔌 API Endpoint

CodeHelp provides a simple JSON endpoint:

```text
GET /<query>
```

For example:

```text
GET /binary tree
```

The application:

1. Converts the query to lowercase.
2. Splits it into terms.
3. Calculates document relevance.
4. Returns the top 20 matching results as JSON.

### Example Response

```json
[
  {
    "Question Link": "https://leetcode.com/problems/...",
    "Question Title": "Binary Tree Traversal",
    "Score": 0.84
  },
  {
    "Question Link": "https://leetcode.com/problems/...",
    "Question Title": "Binary Tree Paths",
    "Score": 0.71
  }
]
```

---

# 🌐 Web Interface

The root endpoint:

```text
/
```

provides a Flask-based search interface.

Users can enter a search query through the form, after which the application calculates the top matching problems and renders the results using the template:

```text
templates/index.html
```

The project therefore supports both:

```text
Web Interface
```

and:

```text
JSON API
```

through the same search engine.

---

# 📂 Project Structure

```text
CodeHelp/
│
├── Leetcode-Scraping/
│   ├── qData/
│   │   └── ... scraped problem data
│   │
│   └── scrape.py
│
├── static/
│
├── templates/
│
├── app.py
├── lc.py
├── prepare.py
├── probexp.py
│
├── documents.txt
├── idf-values.txt
├── inverted_index.txt
├── vocab.txt
├── Qlink.txt
│
├── .gitattributes
├── tempCodeRunnerFile.py
└── README.md
```

---

# 📄 File & Directory Responsibilities

## `app.py`

The main Flask application.

Responsibilities include:

* Loading vocabulary data
* Loading document data
* Loading the inverted index
* Loading LeetCode question links
* Calculating TF
* Calculating IDF
* Ranking documents
* Serving the HTML search interface
* Providing a JSON search endpoint

The application uses Flask, Flask-WTF, WTForms, and Python's `math` module.

---

## `prepare.py`

Responsible for preparing raw problem data for search.

It:

* Reads `Qdata/index.txt`
* Detects file encoding
* Preprocesses problem text
* Creates the vocabulary
* Calculates document frequencies
* Creates document files
* Generates the inverted index

---

## `lc.py`

Responsible for collecting LeetCode problem URLs.

It uses Selenium to:

* Open LeetCode problem-set pages
* Locate anchor tags
* Extract `/problems/` URLs
* Remove duplicates
* Save the resulting links

The script currently iterates over 54 problem-set pages.

---

## `probexp.py`

Provides another scraping/data-extraction workflow using Selenium.

It:

* Reads problem URLs from `lc_problems.txt`
* Opens each URL
* Waits for the page to load
* Extracts the problem heading
* Extracts problem body content
* Stores indexed problem data
* Writes links into an index file

It uses Selenium, BeautifulSoup, WebDriverWait, and ChromeDriver.

---

## `Leetcode-Scraping/scrape.py`

A separate scraper for collecting LeetCode problem links.

It loops through LeetCode problem-set pages, extracts problem URLs, removes duplicates, and appends them to `lc.txt`.

---

## `documents.txt`

Contains the processed document collection used by the search engine.

Each document represents text associated with a LeetCode problem.

---

## `vocab.txt`

Contains vocabulary terms extracted from the document collection.

---

## `idf-values.txt`

Stores the corresponding document-frequency values used by the search engine's IDF calculation.

---

## `inverted_index.txt`

Stores the mapping between terms and the documents in which they appear.

This is the main retrieval structure used by the search engine.

---

## `Qlink.txt`

Stores the links corresponding to the indexed LeetCode questions.

The Flask application uses the document index to map search results back to these URLs.

---

# 🛠️ Technology Stack

| Technology            | Purpose                             |
| --------------------- | ----------------------------------- |
| **Python**            | Core programming language           |
| **Flask**             | Web application and API             |
| **Flask-WTF**         | Search form handling                |
| **WTForms**           | Form fields and validation          |
| **Selenium**          | Browser automation and web scraping |
| **BeautifulSoup**     | HTML parsing                        |
| **ChromeDriver**      | Selenium browser automation         |
| **WebDriverWait**     | Dynamic page loading                |
| **webdriver-manager** | WebDriver management                |
| **chardet**           | File encoding detection             |
| **TF-IDF**            | Document relevance scoring          |
| **Inverted Index**    | Efficient information retrieval     |
| **HTML/CSS**          | Web interface                       |

The technologies listed above are reflected in the repository's Python source files.

---

# 🚀 Getting Started

## Prerequisites

Make sure you have:

* Python 3.x
* pip
* Google Chrome
* ChromeDriver compatible with your Chrome version
* Internet connection for the scraping scripts

---

# 1. Clone the Repository

```bash
git clone https://github.com/Sakshiroy2409/CodeHelp.git
```

Navigate into the project:

```bash
cd CodeHelp
```

---

# 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# 3. Install Dependencies

Install the required Python packages:

```bash
pip install flask flask-wtf wtforms selenium webdriver-manager beautifulsoup4 chardet
```

---

# 4. Run the Flask Application

Once the prepared data files are available, start the application:

```bash
python app.py
```

The Flask development server should start locally.

Open the local address shown by Flask in your browser.

---

# 🔎 Using the Search Engine

Once the application is running:

1. Open the web interface.
2. Enter a coding-related query.
3. Submit the search form.
4. CodeHelp processes the query.
5. Matching documents are scored.
6. The most relevant LeetCode problems are displayed.

Example queries:

```text
binary tree
```

```text
array sorting
```

```text
dynamic programming
```

```text
linked list
```

```text
two pointer
```

---

# 🔌 Using the JSON API

The application also supports direct API queries.

Example:

```text
GET /array sorting
```

The API returns the top matching problems in JSON format.

Example:

```json
[
  {
    "Question Link": "https://leetcode.com/problems/example",
    "Question Title": "Example Problem",
    "Score": 0.73
  }
]
```

This makes the search engine usable by another application or frontend without requiring the HTML interface.

---

# 🕷️ Running the Scraper

The scraping scripts are primarily intended for rebuilding/updating the problem dataset.

For example:

```bash
python lc.py
```

The scraper uses Selenium and ChromeDriver to browse LeetCode problem-set pages and collect problem URLs.

Another scraping workflow is available under:

```text
Leetcode-Scraping/scrape.py
```

which similarly collects LeetCode problem URLs.

---

# ⚙️ Preparing the Search Index

After collecting raw problem information, the data needs to be transformed into searchable structures.

The preparation pipeline is:

```text
Raw Problem Data
       ↓
Text Preprocessing
       ↓
Tokenization
       ↓
Lowercasing
       ↓
Vocabulary Generation
       ↓
Document Frequency
       ↓
Document Collection
       ↓
Inverted Index
       ↓
Search-Ready Data
```

The `prepare.py` script performs these operations and writes the generated files used by `app.py`.

---

# 🧪 Example Search

Suppose the user enters:

```text
binary search
```

The system performs:

```text
Query
 ↓
["binary", "search"]
 ↓
Vocabulary lookup
 ↓
Inverted index lookup
 ↓
Candidate documents
 ↓
TF calculation
 ↓
IDF calculation
 ↓
TF-IDF scoring
 ↓
Ranking
 ↓
Top 20 results
```

A result might look like:

```text
1. Binary Search
   Score: 0.91
   https://leetcode.com/problems/binary-search/

2. Search in Rotated Sorted Array
   Score: 0.82
   https://leetcode.com/problems/search-in-rotated-sorted-array/
```

The actual results depend on the indexed dataset and query terms.

---

# 📈 Why TF-IDF?

TF-IDF is useful for this project because different words have different levels of importance.

For example:

```text
array
```

may occur in many programming problems and therefore provide relatively little discrimination.

Meanwhile:

```text
palindrome
```

may be more specific to a subset of problems.

TF-IDF captures this difference by combining:

```text
Term Frequency
```

with:

```text
Inverse Document Frequency
```

This helps the search engine prioritize documents containing more informative query terms.

---

# ⚡ Why an Inverted Index?

Without an inverted index, a search engine could potentially scan every document for every query.

With an inverted index:

```text
query term
    ↓
matching document IDs
    ↓
calculate scores only for candidates
```

This provides a more scalable retrieval strategy and demonstrates an important concept used in real-world search systems.

---

# 🧩 Core Concepts Demonstrated

This project demonstrates practical implementations of several computer science concepts.

### Information Retrieval

The project models LeetCode problems as documents and retrieves documents based on query relevance.

### TF-IDF

Used to assign relevance scores to matching documents.

### Inverted Index

Maps terms to document IDs for efficient candidate retrieval.

### Web Scraping

Selenium is used to automate browser interaction and collect LeetCode problem information.

### Text Processing

Raw problem text is transformed into normalized tokens suitable for indexing.

### REST-style API

The Flask application exposes a query endpoint returning JSON results.

### Web Development

A Flask frontend provides an interactive search interface.

---

# 🔐 Security & Responsible Scraping

The scraping functionality is intended for educational and experimentation purposes.

When modifying or extending the scraper:

* Respect the target website's terms and policies.
* Avoid excessive request rates.
* Avoid bypassing access controls.
* Cache collected data where possible.
* Do not expose private credentials.
* Do not store sensitive user information.

The repository's search functionality itself operates primarily on locally stored/indexed data after preprocessing.

---

# ⚠️ Current Limitations

The current implementation has some limitations that can be addressed in future versions:

* Search is primarily keyword-based.
* Query understanding is not semantic.
* Synonyms are not automatically handled.
* Ranking is based on the implemented TF-IDF-style scoring rather than a modern semantic retrieval model.
* Scraping depends on the current structure of LeetCode pages.
* Selenium requires a compatible browser/WebDriver environment.
* The dataset/index needs to be regenerated when the underlying problem collection changes.
* There is currently no dedicated automated test suite.
* The repository does not currently include a dependency lock/requirements file.

---

# 🔮 Future Improvements

## 🔍 Better Search

Potential improvements include:

* [ ] Phrase matching
* [ ] Boolean search
* [ ] Fuzzy search
* [ ] Query expansion
* [ ] Synonym handling
* [ ] Search suggestions
* [ ] Typo correction

---

## 🧠 Semantic Search

The project could be extended with:

* [ ] Sentence embeddings
* [ ] Vector databases
* [ ] Semantic similarity
* [ ] Hybrid TF-IDF + vector search
* [ ] Natural-language problem descriptions

For example, a query such as:

```text
find problems where I need to find the longest sequence
```

could retrieve relevant problems even when the exact words do not appear in the indexed document.

---

## 📊 Better Ranking

Future ranking could combine:

```text
TF-IDF Score
      +
Semantic Similarity
      +
Problem Difficulty
      +
Topic Similarity
      +
Popularity
```

to provide more useful recommendations.

---

## 🖥️ UI Improvements

Possible frontend improvements:

* [ ] Modern responsive interface
* [ ] Problem difficulty filters
* [ ] Topic filters
* [ ] Sorting by relevance
* [ ] Pagination
* [ ] Search suggestions
* [ ] Problem previews
* [ ] Dark mode
* [ ] Search history

---

# 📌 Example Use Cases

CodeHelp can be useful for:

### 🎓 Students

Quickly find problems related to a topic being studied.

### 💻 Interview Preparation

Search for problems involving:

```text
arrays
trees
graphs
dynamic programming
binary search
linked lists
stacks
queues
```

### 👨‍💻 Developers

Explore coding problems related to a particular algorithm or programming concept.

### 📚 Information Retrieval Learning

Use the project as a practical example of:

* TF-IDF
* Inverted indexes
* Search ranking
* Document preprocessing
* Web crawling

---

# 📊 Project Architecture

```text
                         ┌─────────────────────┐
                         │      LeetCode       │
                         │   Problem Website   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Selenium Scraper    │
                         │      lc.py          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Raw Problem Data  │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    prepare.py       │
                         │                     │
                         │ Preprocessing        │
                         │ Vocabulary           │
                         │ Document Frequency   │
                         │ Inverted Index       │
                         └──────────┬──────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
            vocab.txt        documents.txt     inverted_index.txt
                 │                  │                  │
                 └──────────────────┼──────────────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │      app.py         │
                         │       Flask         │
                         └──────────┬──────────┘
                                    │
                      ┌─────────────┴─────────────┐
                      │                           │
                      ▼                           ▼
               Web Search UI                JSON API
                      │                           │
                      └─────────────┬─────────────┘
                                    │
                                    ▼
                          Ranked LeetCode
                              Results
```

---

# 🏆 What This Project Demonstrates

From a software-engineering perspective, CodeHelp demonstrates the complete process of building a small search engine:

```text
Collect Data
     ↓
Clean Data
     ↓
Build Vocabulary
     ↓
Create Index
     ↓
Implement Ranking
     ↓
Expose Search API
     ↓
Build Web Interface
```

This makes the project a practical combination of:

**Web Scraping + Data Processing + Information Retrieval + Algorithms + Backend Development + Web Development**

---

# 👩‍💻 Author

## Sakshi Roy

**B.Tech — Information Technology**

Areas of interest:

* Software Development
* Data Structures & Algorithms
* Backend Development
* Data Analytics
* Information Retrieval
* Web Technologies

---

# 🤝 Contributing

Contributions and improvements are welcome.

### Suggested workflow

```bash
# Fork the repository

# Clone your fork
git clone https://github.com/Sakshiroy2409/CodeHelp.git

# Create a feature branch
git checkout -b feature/improved-search

# Make your changes

# Test the application

# Commit your changes
git add .
git commit -m "Improve search ranking"

# Push the branch
git push origin feature/improved-search
```

Then open a Pull Request.

---

# 📄 License

This repository does not currently specify an open-source license.

If you intend to distribute the project under an open-source license, consider adding an appropriate `LICENSE` file.

---

# ⭐ Project Summary

**CodeHelp** is a Python-based LeetCode problem search engine that combines **Selenium web scraping, text preprocessing, TF-IDF-style ranking, inverted indexing, and Flask** to provide fast keyword-based discovery of coding problems.

The project demonstrates how fundamental **information retrieval algorithms** can be combined with a web application to build a practical search system.

```text
🔎 Search
   ↓
🧹 Process
   ↓
🗂️ Index
   ↓
📊 Rank
   ↓
💻 Discover Problems
```

---

### 🔗 Repository

[CodeHelp — GitHub Repository](https://github.com/Sakshiroy2409/CodeHelp?utm_source=chatgpt.com)
