| Navn | Kortnavn | Eksempelverdi | Beskrivelse |
| --- | --- | --- | --- |
| http://nhn.no/identity/claims/nnid | nhn.identity.nnin | 04048900181 | Norwegian national identification number - fødselsnummer |
| http://nhn.no/identity/claims/lastname | nhn.identity.last_name | Nordmann | |
| http://nhn.no/identity/claims/firstname | nhn.identity.first_name | Ola | |
| http://nhn.no/identity/claims/middlename | nhn.identity.middle_name | Olsen | |
| http://nhn.no/identity/claims/securitylevel | nhn.identity.security_level | 3 | Definert i eller iht. identitetstilbyder |
| http://nhn.no/hpr/claims/hprnumber | nhn.hpr.hpr_number | 181000001 | |
| http://nhn.no/hpr/claims/profession | nhn.hpr.profession | AU | Verdier iht. NHNs kodeverk |
| http://nhn.no/hpr/claims/authorization | nhn.hpr.authorization | | JSON-struktur iht. NHNs kodeverk |

### authorization

```json
{
  "profession": "LE",
  "authorization": {
    "value": "1",
    "description": "Autorisasjon"
  },
  "requisition_rights": [
    {
  	"value": "1",
  	"description": "Full rekvisisjonsrett"
    }
  ],
  "specialities": [
    {
  	"Value": "1",
  	"Description": "Allmennmedisin"
    }
  ]
}
```