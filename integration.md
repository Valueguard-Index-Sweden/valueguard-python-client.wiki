## Example integration
```json
{
    "integration_source": "exampleSource",
    "integration_id": 123,
    "ads_reference": {
        "home_type": "apartment",
        "price_reference": 2000000
    },
    "ads_market_share": {
        "home_type": "apartment",
        "price_min": 1000000
    },
    "sales_reference": {
        "home_type": "apartment",
        "living_area_reference":"78"
    },
    "index_normalized": {
        "id": 1,
        "reference_value": 100.0,
        "reference_date": "2024-01-01"
    },
    "customer_report_url": "http://example.com/my-customer-report.pdf",
    "report_url": "http://example.com/my-report.pdf"
}
```

## Raw request
#### Post
```bash
curl https://api.valueguard.se/v1/integration?access_token={access_token}
```