### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 01-12-2026
### NAME: KANIYAMUDHAN V
### REG NO: 212224040148
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0

def get_mock_products(search_query):
    print("Using simulated dataset for demonstration due to request restrictions or zero results.")
    # Realistic simulated mobile pricing data matching a Flipkart aesthetic
    return [
        {'Product': 'POCO C65 (Matte Black, 128 GB)', 'Price': '6,799'},
        {'Product': 'REDMI 13C (Starshine Green, 128 GB)', 'Price': '7,699'},
        {'Product': 'Motorola G34 5G (Ice Blue, 128 GB)', 'Price': '11,999'},
        {'Product': 'vivo T3x 5G (Crimson Bliss, 128 GB)', 'Price': '13,499'},
        {'Product': 'Realme 12x 5G (Twilight Purple, 128 GB)', 'Price': '14,999'},
        {'Product': 'OnePlus Nord CE4 Lite 5G', 'Price': '19,999'},
        {'Product': 'Nothing Phone (2a) 5G (128 GB)', 'Price': '23,999'},
        {'Product': 'Samsung Galaxy S23 FE (128 GB)', 'Price': '37,999'},
        {'Product': 'Apple iPhone 15 (Black, 128 GB)', 'Price': '65,999'}
    ]

def get_flipkart_products(search_query):
    base_url = 'https://www.flipkart.com'
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/115.0.0.0 Safari/537.36',
        'Accept-Language': 'en-US,en;q=0.9'
    }

    search_query = search_query.replace(' ', '%20')
    url = f'{base_url}/search?q={search_query}'

    try:
        response = requests.get(url, headers=headers, timeout=10)
    except Exception as e:
        print(f'Connection failed: {e}')
        return get_mock_products(search_query)

    products_data = []

    if response.status_code == 200:
        soup = BeautifulSoup(response.content, 'html.parser')
        
        # Search for product titles and prices matching typical Flipkart grid/list views
        # Class names for product titles (typically _4rR01T or wjcE2) and prices (typically _30jeq3 or Nx96nJ)
        titles = soup.find_all(class_=re.compile(r'(_4rR01T|wjcE2|Kz9STM|IRpwYb)'))
        prices = soup.find_all(class_=re.compile(r'(_30jeq3|_1_WHN8|Nx96nJ)'))

        for t, p in zip(titles, prices):
            products_data.append({
                'Product': t.text.strip(),
                'Price': p.text.strip()
            })
    else:
        print(f'Failed to retrieve Flipkart page. Status Code: {response.status_code}')

    # Fallback if no products found
    if not products_data:
        return get_mock_products(search_query)

    return sorted(
        products_data,
        key=lambda x: convert_price_to_float(x['Price'])
    )

search_query = input('Enter product to search on Flipkart: ')
products = get_flipkart_products(search_query)

# Display product data using a bar chart
if products:
    product_names = [
        product['Product'][:30]
        for product in products
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products
    ]

    plt.figure(figsize=(10, 6))
    plt.barh(range(len(product_prices)), product_prices, color='lightgreen')
    plt.xlabel('Price (in INR)')
    plt.ylabel('Product')
    plt.title(f'Products and their Prices on Flipkart for {search_query.capitalize()} (Ascending Order)')
    plt.yticks(range(len(product_prices)), product_names)
    plt.tight_layout()
    plt.show()
else:
    print('No products found.')

```

### Output:
<img width="1121" height="645" alt="image" src="https://github.com/user-attachments/assets/f74b646b-41bf-4568-b29d-dcda408f9974" />


### Result:
Thus, the Python program to search for products on Flipkart, extract product names and prices, sort them in ascending order, and visualize the product prices using a horizontal bar chart was implemented.
