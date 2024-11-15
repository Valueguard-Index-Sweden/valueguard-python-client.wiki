
## Get the form of a new project

The code below gives an example of how to use the client to get a unsaved new project.

```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.new_project())
```



## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |
| name | Name of the project | Bergslagsresan 155 |
| created_at | Date when the project was saved | 2023-11-23 |
| updated_at | Date when the project was updated | 2024-01-01 |
| ad_references_search_criteria | Search criteria for ads_references | See ads reference |
| sale_references_search_criteria | Search criteria for sales_references | See sales reference |
| ads_market_share_search_criteria | Search criteria for ads_market_share | See ads market share |
| index_normalized_search_criteria | Search criteria for index_normalized | See index normalized |

## Optional search criteria fields
| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Project ID to reset | a5bb766e-453d-4e85-a92c-f2c51b86c332 |

## Json body

```json
{
    "project": {
        "id": null,
        "name": "Ny värdering",
        "user_id": null,
        "created_at": null,
        "updated_at": null,
        "ad_references_search_criteria": {
            "selected_ids": null,
            "excluded_ids": null,
            "home_type": [
                "apartment"
            ],
            "ownership_type": [
                "co_operative_apartment"
            ],
            "owner_id": null,
            "wgs84lat": 59.325222,
            "wgs84lon": 18.070644,
            "price_reference": null,
            "living_area_reference": 78.0,
            "floor_reference": null,
            "floors_reference": null,
            "rooms_reference": null,
            "ancillary_area_reference": null,
            "construction_year_reference": null,
            "monthly_fee_reference": null,
            "search_limit": null,
            "registered_date_weight": 500,
            "living_area_weight": 500,
            "construction_year_weight": 0,
            "monthly_fee_weight": 0,
            "floor_weight": 0,
            "floors_weight": 0,
            "rooms_weight": 0,
            "population_center_weight": 0,
            "distance_weight": 500,
            "ancillary_area_weight": 0,
            "price_min":null,
            "price_max":null,
            "living_area_min":null,
            "living_area_max":null,
            "rooms_min":null,
            "rooms_max":null,
            "construction_year_min":null,
            "construction_year_max":null,
            "advertising_days_min":null,
            "advertising_days_max":null,
            "error_code":null,
            "is_new_construction":null
        },
        "sale_references_search_criteria": {
            "selected_ids": null,
            "excluded_ids": null,
            "home_type": [
                "apartment"
            ],
            "ownership_type": [
                "co_operative_apartment"
            ],
            "owner_id": null,
            "living_area_reference": 78.0,
            "wgs84lat": 59.325222,
            "wgs84lon": 18.070644,
            "floor_reference": null,
            "floors_reference": null,
            "rooms_reference": null,
            "ancillary_area_reference": null,
            "construction_year_reference": null,
            "monthly_fee_reference": null,
            "estate_agency_group": null,
            "use_fpr_data": null,
            "contract_date_min": "2023-10-24",
            "contract_date_max": "2024-10-24",
            "price_min": null,
            "price_max": null,
            "living_area_min": null,
            "living_area_max": null,
            "rooms_min": null,
            "rooms_max": null,
            "construction_year_min": null,
            "construction_year_max": null,
            "advertising_days_min": null,
            "advertising_days_max": null,
            "monthly_fee_min": null,
            "monthly_fee_max": null, 
            "error_code": null,
            "is_close_to_population_centre": true,
            "is_new_construction": null,
            "search_limit": null,
            "contract_date_weight": 500,
            "living_area_weight": 500,
            "construction_year_weight": 0,
            "monthly_fee_weight": 0,
            "floor_weight": 0,
            "floors_weight": 0,
            "rooms_weight": 0,
            "population_center_weight": 0,
            "distance_weight": 500
        },
        "ads_market_share_search_criteria": {
            "home_type":[],
            "ownership_type":[],
            "rooms_min": null,
            "rooms_max": null,
            "living_area_min": null,
            "living_area_max": null,
            "construction_year_min": null,
            "construction_year_max": null,
            "ancillary_area_min": null,
            "ancillary_area_max": null,
            "price_min": null,
            "price_max": null,
            "monthly_fee_min": null,
            "monthly_fee_max": null,
            "registered_date_min": null,
            "registered_date_max": null,
            "rt90x_min": null,
            "rt90x_max": null,
            "rt90y_min": null,
            "rt90y_max": null
        },
        "index_normalized_search_criteria": {
            "index_id": null,
            "reference_value": null,
            "reference_date": null
        }
    }
}
```

## Raw request
#### GET 
```bash
curl https://api.valueguard.se/v1/projects/new?access_token={access_token}
```

