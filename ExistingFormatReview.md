
Global field name: field name in JSON

Global field name (foreseen) | Description | format | field name origin|Public
-----------------------------|-------------|--------|------------------|------
shortteamname |Short team name| string | TI, FIRST, OAS | Public
officialteamname |Complete team name| string |TI, FIRST, OAS | Public
postaladdress|Complete address | string | TI | Public
countrycode |ISO 3166-1 alpha-3 code| string | TI, FIRST, OAS | Public
postalcountry |Postal country name if diff than countrycode | string | TI (set but not used?) | Public 
additionalcountrycode |ISO 3166-1 alpha-3 code| array of strings |TI | Public 
website|URL in RFC3986 format| string | TI (field:Contact), FIRST, OAS | Public
email| email address (RFC5322 format)  | string | TI, FIRST, OAS | Public (FIRST) Public/Private/Restricted (TI)
mandate|Official or None| string | ENISA | Public
host|Host organization| string | TI, FIRST | Public
establishment|Date (ISO 8601) when CERT established|  string |TI, FIRST| Public
phonenumbers| Tag, Number E.164 format, TZ, TZ DST, Number details (junk?), Visibility | array of dict| TI | Public / Private via visibility
enckeys| Tag, Method, KeyID, Visibility | array of dict | TI | Public / Private via visibility

Global membership field name (foreseen) | Description | format | field name origin|Public
-----------------------------|-------------|--------|------------------|------
tistatus|Listed, Accredited, Certified| string | TI | Public
tiregistration| Date (ISO 8601) when first in TI | string | TI | Public
certtype| National, Governmental, Private, Research, Sector | string | ENISA, TI | Public
firstmembertype|Full (FIRST Member)|  FIRST | Public


Global source field name (foreseen) | Description | format | field name origin |Public
------------------------------------|-------------|--------|-------------------|------
sourcename|Name of the source| string | All | Public
last-update|Date (ISO 8601) most recent update seen | string | All | Public

