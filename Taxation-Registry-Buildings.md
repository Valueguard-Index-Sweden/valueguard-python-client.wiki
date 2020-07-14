## Get taxation buildings registry data

The code below gives an example of how you would use the client to fetch data from the taxation buildings registry

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"
id_valuation_unit = "16398446"

print(vgClient.taxation_registry_buildings(offset=i, limit=limit, search_criteria={"id_valuation_unit":id_valuation_unit}))
print(vgClient.taxation_registry_buildings(offset=i, limit=limit, search_criteria={"property_key":property_key}))
```

## Field List

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- |
| property_key* | FNR | varchar(9) |  FASTIGHETSNYCKEL |
| year* | AR | varchar(4) | ÅRTAL(Fastighetslängdsår plus 1) Det år uppgifterna skall hållas tillgängliga i fastighetsregistret. Exempel : 2004 hålls 2003 års fastighetslängd tillgänglig. (2003 års fastighetslängd  innehåller fastighetsbeståndet 1 jan. 2003). |
| id_taxation_unit* | ID-TAXENHET | varchar(8) |  SKATTEVERKETS RIKSNYCKEL FÖR TAXERINGSENHET |
| id_valuation_unit* | ID-VE | bigint(10) |  SKATTEVERKETS IDENTITET PÅ VÄRDERINGSENHET |
| assessed_value_plot | JVARDE  | int(7) |   Taxvärde i tkr efter justering |
| adjustment_code_plot  | JUSTKOD  |  varchar(3)  | Kod för justeringsorsak på en värderingsenhet |
| no_identical_val_units   | VEANTLIK  | int(5)  |   Antalet sammanslagna värderingsenheter med identiskt innehåll. | 
| detached_house_type  | TYPBEBY  | varchar(2)   | Typ av bebyggelse på småhusmark <br> 00 = Uppgift saknas <br> 01 = Friliggande <br> 02 = Kedjehus <br> 03 = Radhus | 
| living_space | YTABOST  | int(5) |  Boyta enligt svensk standard |
| ancillary_area | YTABI  | int(5)  | Biarea enligt svensk standard |
| total_valuation_area  | YTAVARDE  | int(5)  | Sammanlagd värdegrundande yta | 
| construction_year  | BYGGAR  | varchar(4) | Årtal för nybyggnad |
| alteration_year  | TILLBYAR  | varchar(4)  |  Årtal för om- eller tillbyggnad |
| valuation_year  | ARVARDE  | varchar(4)  | Årtal som ligger till grund för värdering | 
| alteration_area  | YTATILLB  | int(5) | Till- eller ombyggnadsyta som påverkar boytans storlek | 
| subdivision_type | FASTFOR  | varchar(2)  | Fastighetsrättsliga förhållanden på småhusmark <br> 00 = Uppgift saknas <br>  01 = Självständig <br>  02 = Avstyckningsbar <br>  03 = Ej avstyckningsbar | 
| standard_points  | STDSUM  | int(3) |  Summa standardpoäng för en småhusbyggnad |
| under_construction  | KODUBYGG  | varchar(1)  | Under byggnad eller ej. <br>  J = ja <br>N = nej | 
| value_before_adjustment  | VARDEFJUST  | int(9)  | Värde i tkr före ev justering |
| id_valuation_unit_land  | IDVEMARK  | int(10) | Koppling till värderingsenhet mark |