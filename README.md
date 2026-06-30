# web-scraping-python-lab

Python web scraping lab using BeautifulSoup, Requests, and Pandas — covers HTML parsing, tag navigation/filtering, and extracting tables from live websites into DataFrames.

A hands-on project demonstrating core web scraping techniques in Python. Uses BeautifulSoup to parse and navigate HTML (tags, attributes, parent/child/sibling relationships) and `find`/`find_all` for filtering elements. Includes a real-world pipeline: downloading live web pages, scraping links and images, and extracting HTML tables into structured pandas DataFrames using three different methods (manual parsing, `pd.read_html`, and BeautifulSoup+pandas combined). Tested on live sites including IBM.com and Wikipedia.