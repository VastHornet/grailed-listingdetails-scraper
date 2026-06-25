[Grailed Listingdetails Scraper](https://apify.com/nifty.codes/grailed-listingdetails-scraper?fpr=data)

This actor extracts Listing Details from Grailed. It retrieves specific product information from individual listing pages including pricing history, seller reputation, and shipping costs. It is designed for market research and price monitoring.

### Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Title | Name of the item | Vintage 90s Band Tee |
| Price | Current listing price | 150 |
| Original Price | Price before discounts | 200 |
| Description | Text description of the item | Rare shirt in good condition |
| Size | Item size | L |
| Category | Product category | Tops/T-Shirts |
| Designer Names | Brand or designer | Vintage |
| Condition | State of the item | Gently Used |
| Color | Primary color | Black |
| Created Date | When the item was listed | 2023-10-01T12:00:00Z |
| Last Price Update | Last time price changed | 2023-10-15T08:30:00Z |
| Is Sold | Boolean status of sale | false |
| Sold Date | Date of sale if applicable | null |
| Sold Price | Final sale price | null |
| Follower Count | Number of users watching | 45 |
| All Photos | Array of image URLs | ["[https://images.grailed.com/1.jpg](https://images.grailed.com/1.jpg)"] |
| Seller Username | Username of the seller | grailseller99 |
| Seller Location | City or country | New York, US |
| Seller Rating | Average star rating | 4.9 |
| Seller Rating Count | Total number of reviews | 120 |
| Seller Total Sales | Total items sold | 150 |
| Seller Join Date | When seller joined | 2020-05-20 |
| Seller Trusted | Verified seller status | true |
| Seller Quick Responder | Badge for fast replies | true |
| Shipping US | Shipping cost to USA | 10 |
| Shipping CA | Shipping cost to Canada | 25 |
| Shipping UK | Shipping cost to UK | 35 |
| Shipping EU | Shipping cost to Europe | 35 |
| Shipping Asia | Shipping cost to Asia | 40 |
| Shipping AU | Shipping cost to Australia | 40 |
| Shipping Other | Other shipping costs | 50 |
| Listing URL | Direct link to item | [https://www.grailed.com/listings/12345](https://www.grailed.com/listings/12345) |

### Input

- `urls`: Array of Grailed listing URL strings. Only individual product pages are supported.
- `maxItems`: Maximum number of items to process per URL. Default is 100.

### Example Input

```
{
  "urls": ["https://www.grailed.com/listings/12345678"],
  "maxItems": 1
}
```

### Example Output

```
[
  {
    "Title": "Rick Owens Ramones",
    "Price": 650,
    "Original Price": 800,
    "Description": "Mainline leather ramones. No box.",
    "Size": "42",
    "Category": "Footwear/Sneakers",
    "Designer Names": "Rick Owens",
    "Condition": "Used",
    "Color": "Black/White",
    "Created Date": "2023-11-01T10:00:00Z",
    "Last Price Update": "2023-11-05T14:00:00Z",
    "Is Sold": false,
    "Sold Date": null,
    "Sold Price": null,
    "Follower Count": 12,
    "All Photos": ["https://images.grailed.com/a.jpg", "https://images.grailed.com/b.jpg"],
    "Seller Username": "fashion_finds",
    "Seller Location": "Berlin, DE",
    "Seller Rating": 5.0,
    "Seller Rating Count": 10,
    "Seller Total Sales": 15,
    "Seller Join Date": "2022-01-10",
    "Seller Trusted": true,
    "Seller Quick Responder": true,
    "Shipping US": 40,
    "Shipping CA": 35,
    "Shipping UK": 20,
    "Shipping EU": 15,
    "Shipping Asia": 50,
    "Shipping AU": 50,
    "Shipping Other": 60,
    "Listing URL": "https://www.grailed.com/listings/12345678"
  },
  {
    "Title": "Supreme Box Logo Hoodie",
    "Price": 400,
    "Original Price": 400,
    "Description": "Brand new in plastic.",
    "Size": "M",
    "Category": "Tops/Hoodies",
    "Designer Names": "Supreme",
    "Condition": "New",
    "Color": "Grey",
    "Created Date": "2023-11-10T09:00:00Z",
    "Last Price Update": "2023-11-10T09:00:00Z",
    "Is Sold": true,
    "Sold Date": "2023-11-11T15:00:00Z",
    "Sold Price": 400,
    "Follower Count": 88,
    "All Photos": ["https://images.grailed.com/c.jpg"],
    "Seller Username": "hype_vault",
    "Seller Location": "Los Angeles, US",
    "Seller Rating": 4.8,
    "Seller Rating Count": 500,
    "Seller Total Sales": 1200,
    "Seller Join Date": "2018-03-15",
    "Seller Trusted": true,
    "Seller Quick Responder": false,
    "Shipping US": 15,
    "Shipping CA": 30,
    "Shipping UK": 45,
    "Shipping EU": 45,
    "Shipping Asia": 50,
    "Shipping AU": 55,
    "Shipping Other": 60,
    "Listing URL": "https://www.grailed.com/listings/87654321"
  }
]
```

### Want more from Grailed?

This actor only covers **Listing Details**. The full **Grailed Scraper** browser extension also includes **Products in a List, Seller Profile Details, Seller Reviews, Seller Followers/Following** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Grailed Scraper extension](https://nifty.codes/e/grailed-scraper)**

### Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.