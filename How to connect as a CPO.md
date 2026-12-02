# Connect as a CPO

ich-tanke-strom.ch collects charging infrastructure data from Charge Point Operators (CPOs) across Switzerland and makes it publicly available. If you operate charging points and want to connect to the data infrastructure, you deliver your data to ich-tanke-strom.ch.

ich-tanke-strom.ch requires data that complies with the **Open Charge Point Interface (OCPI)**. OCPI is a standardised, open communication protocol for electric mobility that enables data exchange between the different players in the charging infrastructure sector.

## Guide for CPOs

The guide describes how to connect and deliver your data. It is available in four languages:

* [English](https://pubdb.bfe.admin.ch/en/publication/download/12784)
* [Deutsch](https://pubdb.bfe.admin.ch/de/publication/download/12784)
* [Français](https://pubdb.bfe.admin.ch/fr/publication/download/12784)
* [Italiano](https://pubdb.bfe.admin.ch/it/publication/download/12784)

## Connecting via a hub or platform

If you deliver data for several CPOs, for example as a roaming hub or a data platform, you register once and list every CPO you deliver data for in `roles` of your credentials object:

* One entry per CPO with `"role": "CPO"`, the CPO's own `party_id` and `country_code`, and its name in `business_details.name`.
* You can keep a role for your own platform in the list. A list that only contains `"role": "HUB"` is not accepted for data delivery.

This follows OCPI 2.3.0, where hubs list the parties reachable through them in `roles`. ich-tanke-strom.ch expects the same for connections via OCPI 2.2.1.

```json
"roles": [
  {
    "role": "CPO",
    "party_id": "ABC",
    "country_code": "CH",
    "business_details": { "name": "Example Charging AG" }
  },
  {
    "role": "CPO",
    "party_id": "XYZ",
    "country_code": "DE",
    "business_details": { "name": "Example Energie GmbH" }
  }
]
```

To add CPOs to an existing registration, send `PUT /ocpi/{version}/credentials` with your complete credentials object. The roles you send replace the registered ones, so include all of them. The response contains a new token for all further requests, and the previous token stops working immediately.

## Contact

For questions about connecting, contact [ich-tanke-strom@bfe.admin.ch](mailto:ich-tanke-strom@bfe.admin.ch).
