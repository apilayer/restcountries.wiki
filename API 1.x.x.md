### Available Data
* code ISO 3166-1 alpha-2 ``"alpha2Code": "EE"``
* code ISO 3166-1 alpha-3 ``"alpha3Code": "EST"``
* alternative spellings ``"altSpellings": ["EE, Eesti"]``
* area in Km2 ``"area": 45227``
* calling codes ``"callingCodes": ["372"]``
* capital city ``"capital": "Tallinn"``
* currencies ``"currencies": ["EUR"]``
* gini ``"gini": 36.0``
* ISO 639-1 languages ``"languages": ["et"]``
* latitude and longitude ``"latlng": [59,26]``
* name ``"name": "Estonia"``
* demonym ``"demonym": "Estonian"``
* population ``"population": 1286540``
* region ``"region": "Europe"``
* relevance ``"relevance": "0"``
* subregion ``"subregion": "Northern Europe"``
* timezones ``"timezones": ["UTC+02:00"]``
* top-level domain ``"topLevelDomain": ".ee"``
* translations ``"translations": { "de": "Estland", "en": "Estonia", "es": "Estonia", "fr": "Estonie"}``
* borders ``"borders": [ "LVA", "RUS"]``
* native name ``"nativeName": "العربية السعودية"``

### REST Services
- By code ISO 3166-1 alpha-2 http://restcountries.eu/rest/v1/alpha/NO
- By code ISO 3166-1 alpha-3 http://restcountries.eu/rest/v1/alpha/NOR
- By different country codes http://restcountries.eu/rest/v1/alpha?codes=EE;COL;NO
- By currency http://restcountries.eu/rest/v1/currency/NOK
- By callingcode http://restcountries.eu/rest/v1/callingcode/47
- By name http://restcountries.eu/rest/v1/name/norway
- By capital city http://restcountries.eu/rest/v1/capital/oslo
- By region http://restcountries.eu/rest/v1/region/americas
- By subregion http://restcountries.eu/rest/v1/subregion/southern%20asia
- By language http://restcountries.eu/rest/v1/lang/et
- By name full-text http://restcountries.eu/rest/v1/name/aruba?fullText=true

### Differences from previous version
* "altSpellings" is now array of strings
* "callingcode" is now "callingCodes" and is array of string
* "currency" is now "currencies" and is array of strings
* "nationality" is now "demonym"
* "borders" contains data about a country's land borders
* "nativeName" contains the name of country in its native language
* option of full-text search by name