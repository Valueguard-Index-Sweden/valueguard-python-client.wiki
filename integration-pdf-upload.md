# Uploading the PDF to Your System

### Download from Your Side

The pdf can be downloaded with the use of the fields below.

## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| access_token | access token | eyJhbGciOiskizI1NiIsoPSqcCI6IkFOSIsIm |
| project_id | id of the project | 086f8sc2-as69-4f02-abl2-7h889p22b026 |
| file_name | name of the file | test.pdf |
| ads | if ads page should be in the pdf | true |
| sold | if ads page should be in the pdf | false |
| ads | if ads page should be in the pdf | true |
| market | if market page should be in the pdf | true |
| price_development | if price development should be in the pdf | true |
| comment | comment under the comments section of the pdf | Monthly+Report |


## Raw request
#### Get
```bash
curl https://api-dev.valueguard.se/v1/integration/pdf?&access_token={access_token}&project_id={project_id}&file_name={file_name}&ads={ads}&sold={sold}&market={market}&price_development={price_development}&comment={comment}
```