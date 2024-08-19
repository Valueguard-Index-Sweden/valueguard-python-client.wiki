## Post integration

## Example integration
```json
{
"integration": {
    "integration_source": "exampleSource",
    "integration_id": 123,
    "ads_reference_search_criteria": {
        "home_type": ["apartment"],
        "price_reference": 2000000
    },
    "ads_market_share_search_criteria": {
        "home_type": ["apartment"],
        "price_min": 1000000
    },
    "sales_reference_search_criteria": {
        "home_type": ["apartment"],
        "living_area_reference":"78"
    },
    "index_normalized_search_criteria": {
        "id": 1,
        "reference_value": 100.0,
        "reference_date": "2024-01-01"
    },
    "pdf_url": "http://example.com/my-pdf.pdf"
  }
}
```

## Raw request
#### Post
```bash
curl https://api.valueguard.se/v1/integration?access_token={access_token}
```