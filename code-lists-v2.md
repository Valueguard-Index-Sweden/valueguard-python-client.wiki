Codes and values for the fields in the [Residential Registry](residential-registry-v2) and the [Markups](residential-registry-markups-v2). Fields marked "(code)" are numbers in the API; fields marked "(text)" contain the text value. Differences from v1 are described in [Migrating from v1 to v2](migration-v1-to-v2#changes-in-field-content).

## Homes

### kitchen_type (code)
| Code | Meaning |
|---:|---|
| 1 | Kitchen: at least 7 sqm with direct or indirect daylight |
| 2 | Kitchenette: below 7 sqm or without daylight |
| 3 | Kitchen cabinet: only water, drain and refrigerator |
| 4 | No kitchen equipment |
| 9 | Unknown |

### apartment_category (code)
| Code | Meaning |
|---:|---|
| 1 | Ordinary apartment |
| 2 | Special apartment customized for elderly or disabled |
| 3 | Student residence |
| 4 | Other special residence |
| 9 | Missing |

### home_type (text)
Villa (house), Radhus (townhouse), Kedjehus (terraced house), Lägenhet (apartment), Småhus med flera lägenheter (small house with several apartments), Ospecificerad (unspecified), Övrig (other). `Lägenhet` is given to every residence that has an apartment number.

### house_type (text)
SCB's classification of the housing stock.

| Value | Meaning |
|---|---|
| Småhus | detached one- and two-dwelling houses and semi-detached, terraced and chain houses (holiday homes are included in the Valueguard registry, but excluded by SCB) |
| Flerbostadshus | residential buildings with three or more apartments, including access-balcony buildings |
| Övriga hus | buildings not mainly intended for housing but that contain ordinary apartments, for example buildings for business or public services |
| Specialbostäder | housing for elderly/disabled, student housing and other special housing |

### ownership_type (text)
Tenure according to SCB's definition.

| Value | Meaning |
|---|---|
| Bostadsrätt | apartments owned by housing co-operatives (bostadsrättsföreningar) or housing associations (bostadsföreningar) |
| Äganderätt | small houses owned by private individuals or estates of deceased persons. Owner-occupied apartments (ägarlägenheter) are not identified |
| Hyresrätt | rented apartments: all other homes |
| Uppgift saknas | unknown (does not occur in v2) |

Site leaseholds (tomträtt) are not a tenure in v2. See `land_lease_yn`.

### owner_category (text)
SCB's owner category. The owner is the site leaseholder if there is one, otherwise the registered owner.

| Value | Meaning |
|---|---|
| Fysiska personer | private individuals, including estates of deceased persons |
| Bostadsrättsföreningar | housing co-operatives |
| Allmännyttiga bostadsföretag | companies, co-operatives or foundations that mainly manage rented apartments and have been approved as municipal housing companies |
| Stat, kommun, region | state, municipalities and regions |
| Kooperativa hyresrättsföreningar | co-operative rental associations |
| Svenska aktiebolag | Swedish limited companies, excluding municipal housing companies |
| Övriga ägare | other owners, including housing associations (bostadsföreningar) |
| Uppgift saknas | no legal form is known for the owner |

### owner_type (text)
`Bostadsrättsförening` or `Bostadsförening` when the owner is a housing co-operative or housing association, otherwise empty.

### vacation_like_home (code)
| Code | Meaning |
|---:|---|
| 1 | Estimated to be a vacation home |
| 0 | Estimated to not be a vacation home |

### land_lease_yn (code)
1 = site leasehold (tomträtt), 0 = not.

### type_code (code)
Legacy field from the tax register, copied from v1. **No longer updated with new information**; empty for homes that did not exist in v1.

| Code | Meaning |
|---:|---|
| 113 | farm unit (building value < 50000 SEK) |
| 120 | farm unit (built-up) |
| 213 | house (building value < 50000 SEK) |
| 220 | house (built-up) |
| 221* | house (cottage) |
| 222* | house (3 or more residence buildings) |
| 320 | rental (residences) |
| 321 | rental (residences & local places) |
| 325 | rental (local places) |
| 823 | special unit |

\* type code ended in 2015 but is in the register. Complete list can be found at the Swedish Tax Agency.

## Address

### address_type (code)
| Code | Meaning |
|---:|---|
| 1 | Street address (Gatuadressplats) |
| 2 | Meter address (Metertalsadressplats): the number is of type "302-12". Replaces `is_meter_address` |
| 3 | Village address (Byadressplats) |
| 4 | Farm address (Gårdsadressplats): the farm name (`farm_name`) is part of the address |

## Building

### building_purpose (code)
| Code | Meaning |
|---:|---|
| 1 | Bostad |
| 2 | Industri |
| 3 | Samhällsfunktion |
| 4 | Verksamhet |
| 5 | Ekonomibyggnad |
| 6 | Komplementbyggnad |
| 7 | Övrig byggnad |

### building_type (code)
The codes follow Lantmäteriet's building type. The list contains the types that occur in the registry.

| Code | Meaning | Code | Meaning |
|---:|---|---:|---|
| 1 | Badhus (bathhouse) | 18 | Sjukhus (hospital) |
| 2 | Brandstation (fire station) | 19 | Skola (school) |
| 3 | Busstation (bus station) | 20 | Sporthall (sports hall) |
| 5 | Djursjukhus (veterinary hospital) | 21 | Universitet (university) |
| 7 | Vårdcentral (health care center) | 24 | Multiarena (multi arena) |
| 8 | Högskola (college) | 30 | Småhus friliggande (detached house) |
| 10 | Järnvägsstation (railway station) | 31 | Småhus kedjehus (terraced house) |
| 11 | Kommunhus (municipality building) | 32 | Småhus radhus (townhouse) |
| 12 | Kriminalvårdsanstalt (correctional institution) | 33 | Flerfamiljshus (block of apartments) |
| 13 | Kulturbyggnad (cultural building) | 35 | Småhus med flera lägenheter (house with several apartments) |
| 14 | Polisstation (police station) | 40 | Tillverkning (production industry) |
| 16 | Ridhus (riding hall) | 99 | Ospecificerad (unspecified) |
| 17 | Samfund (community) | | |

### entrance_type (code)
| Code | Meaning |
|---:|---|
| 1 | Bostadsadress (residential address) |
| 2 | Bostadsadress med registrerad lägenhet (residential address with registered apartment) |
| 4 | Besöksadress (visiting address) |
| 5 | Leveransadress (delivery address) |
| 9 | Uppgift saknas (unknown) |

## error_code and error_description
`error_code` is the data quality of the row. If several reasons apply, `error_code` is the most severe level, and `error_description` lists the reasons, the most severe first, at most three, separated by `; `. `error_description` is empty when `error_code` is 0.

| error_code | Meaning | error_description |
|---:|---|---|
| 0 | OK. Corrected values and review notices do not give an error code | empty |
| 1 | Warning: a link is uncertain or not decided, or a field is suspected to be wrong | `Adresskoppling osäker`, `Entrékoppling osäker`, `Registerkoppling osäker`, `Adresskoppling ej avgjord`, `Entrékoppling ej avgjord`, `Enskilt fält misstänkt` |
| 2 | A field has been blocked (removed) because it is not credible | `Enskilt fält blockerat` |
| 3 | A link to address, entrance, building or property unit is missing | `Adresskoppling saknas`, `Entrékoppling saknas`, `Registerkoppling saknas`, `Byggnadskoppling saknas` |

The names of blocked and suspected fields are not part of the description.

## change_type (markups only)
`BASE`, `INSERT`, `UPDATE` or `DELETE`. See [Markups](residential-registry-markups-v2#what-a-markup-row-is).
