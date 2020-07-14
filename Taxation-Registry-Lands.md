## Get taxation lands registry data

The code below gives an example of how you would use the client to fetch data from the taxation lands registry

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"

print(vgClient.taxation_registry_lands(offset=i, limit=limit, search_criteria={"property_key":property_key}))
```

## Field List

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- |
| property_key* | FNR | varchar(9) |  FASTIGHETSNYCKEL |
| year* | AR | varchar(4) |  ÅRTAL(Fastighetslängdsår plus 1) Det år uppgifterna skall hållas tillgängliga i fastighetsregistret. Exempel : 2004 hålls 2003 års fastighetslängd tillgänglig. (2003 års fastighetslängd  innehåller fastighetsbeståndet 1 jan. 2003). |
| id_taxation_unit* | ID-TAXENHET* | varchar(8) |  SKATTEVERKETS RIKSNYCKEL FÖR TAXERINGSENHET |
| id_valuation_unit* | ID-VE* | bigint(10) |  SKATTEVERKETS IDENTITET PÅ VÄRDERINGSENHET |
| assessed_value_plot | JVARDE  | int(7) |   Taxvärde i tkr efter justering.
| adjustment_code_plot  | JUSTKOD  |  varchar(3) |   Kod för justeringsorsak på en värderingsenhet
| no_identical_val_units   | VEANTLIK  | int(5)  |   Antalet sammanslagna värderingsenheter med identiskt inne-håll.   
| plot_area  | AREALTMT | int(7)  |   Arealuppgift för tomtmark i kvm
| subdivision_type | FASTFOR | varchar(2)  |   Fastighetsrättsliga förhållan den på småhusmark: <br> 00 = Uppgift saknas <br>01 = Självständig <br>02 = Avstyckningsbar <br>03 = Ej avstyckningsbar 
| detached_house_type | TYPBEBY | varchar(2)  |   Typ av bebyggelse på småhusmark: <br>00 = Uppgift saknas <br>01 = Friliggande <br>02 = Kedjehus <br>03 = Radhus 
| water_sewerage_type  | KODVA | varchar(2)  |    Tillgång till vatten och avloppTiotalssiffran : <br>1 = Kommunalt vatten året om   <br>2 = Enskilt vatten året om  <br>3 = Kommunalt/Enskilt sommarv. <br>4 = Vatten saknas <br>Entalssiffran :  <br>1 = Kommunalt avlopp  <br>2 = Enskilt avlopp  <br>3 = Avlopp saknas
| shore_distance_type  | KODBEL | varchar(2)  |   (Belägenhetsklass)  Byggnadsplatsens avstånd från strandlinjen <br>01 = (Strand) högst 75 m och egen strand <br>02 = (Strandnära)  högst 75 m utan egen strand <br>03 = (Strandnära)  mer än 75 m men högst 150 m  <br>04 = (Inte strand eller strandnära) mer än 150 m  
| taxation_area  | RIKTVOMR | varchar(7)  |   Riktvärdeområde
|  value_before_adjustment  | VARDEFJUST | int(9)  |   Värde i tkr före ev justering
