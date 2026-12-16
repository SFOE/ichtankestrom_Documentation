# How to query the ich-tanke-strom-API

> **Note**: The information on this page applies from December 2026. Until then, please use the [current API documentation](https://github.com/SFOE/ichtankestrom_Documentation/blob/main/ich-tanke-strom-old/How%20to%20query%20ich%20tanke%20strom%20old.md).
>
> 
## Table of contents

- [General information](#general-information)
- [Data flow](#data-flow)
- [Access](#access)
- [Conventions](#conventions)
  - [OCPI response wrapper](#ocpi-response-wrapper)
  - [Pagination](#pagination)
  - [Origin and uniqueness](#origin-and-uniqueness)
- [Locations API](#locations-api)
  - [Endpoints](#endpoints)
  - [Get list](#get-list)
  - [Get single object](#get-single-object)
  - [Minimal data model](#minimal-data-model)
- [Tariffs API](#tariffs-api)
  - [Endpoints](#endpoints-1)
  - [Get list](#get-list-1)
  - [Get single object](#get-single-object-1)
  - [Minimal data model](#minimal-data-model-1)
- [EVSE Status API](#evse-status-api)
  - [Endpoints](#endpoints-2)
  - [Get single status](#get-single-status)
  - [Get status values since a point in time](#get-status-values-since-a-point-in-time)
- [Bookings API](#bookings-api)
- [Error examples](#error-examples)
  - [Object not found](#object-not-found)
  - [Invalid parameter](#invalid-parameter)
  - [Rate limit](#rate-limit)
- [Data quality and publication rules](#data-quality-and-publication-rules)
- [Example client workflow](#example-client-workflow)
  - [Example requests](#example-requests)
- [Non-functional requirements](#non-functional-requirements)
- [References](#references)

ich-tanke-strom.ch is the central platform for collecting and providing information on charging infrastructure in Switzerland. The platform receives OCPI data from various Charge Point Operators (CPOs), in particular on locations with their EVSEs, on tariffs and on booking information.

The data is received by ich-tanke-strom.ch, aggregated, converted into the target format OCPI 2.3 and prepared for distribution. Charging point, tariff and booking information from different sources can therefore be queried and processed in a uniform structure.

The consolidated data is provided **read-only**. Data consumers can obtain it either via the interface described in this document (OCPI-based JSON) or as GeoJSON. Write access for external data consumers is not intended. Data ownership remains with the respective CPOs.

**Responsible**: Swiss Federal Office of Energy (SFOE), Mobility Section<br>
**Contact**: [ich-tanke-strom@bfe.admin.ch](mailto:ich-tanke-strom@bfe.admin.ch).

## General information

| Topic | Specification |
|---|---|
| Base URL | https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/ |
| API style | REST/JSON, OCPI-based |
| Role of the NAP (SFOE) | Aggregator and read-only sender |
| Modules | Locations, tariffs and current EVSE status |
| Access | Public, no authentication |
| Timestamps | ISO 8601 / UTC, e.g. `2026-08-20T10:15:30Z` |
| Character set | UTF-8 |
| Transport | HTTPS, TLS 1.2 or higher |

## Data flow

```mermaid
flowchart LR
    CPO["CPO"] -- "OCPI PUT/PATCH<br>locations / tariffs" --> NAP["NAP<br>(ich-tanke-strom.ch)"]
    NAP -- "GET<br>aggregated read-only data" --> C["External data consumers"]
```

The interface provides the charging point and tariff data of various CPOs, aggregated by ich-tanke-strom.ch, read-only to external data consumers. Three APIs are available:

* Locations API
* Tariffs API
* EVSE Status API

**Important**: External data consumers cannot modify locations or tariffs. Data ownership remains with the respective CPO.

## Access

The interface is publicly accessible. No authentication and no `Authorization` header are required.

```
Accept: application/json
```

The interface can also be called directly from browser code on any website (CORS). All responses contain `Access-Control-Allow-Origin: *` and expose the pagination headers `Link`, `X-Total-Count` and `X-Limit` (`Access-Control-Expose-Headers`), so browser code can read them.

ich-tanke-strom.ch returns the following status codes:

| Situation | HTTP | OCPI status_code |
|---|---|---|
| Success | 200 | 1000 |
| Object not found | 404 | 2003 |
| Invalid parameter | 400 | 2001 |
| Internal error | 500 | 3000 |

## Conventions

### OCPI response wrapper

Every request returns a JSON object with the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| data | Object or array | Yes, on success | Payload |
| status_code | Integer | Yes | Four-digit OCPI status code |
| status_message | String | No | Additional information |
| timestamp | DateTime | Yes | Time of the response |

```json
{
  "data": [],
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-08-20T10:15:30Z"
}
```


### Pagination

Lists are delivered page by page (pagination according to OCPI). The page size is controlled with `limit`, the position with `offset`. With `date_from`, locations and tariffs can be limited to changes since a given point in time.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| limit | Integer | 1000 | Maximum number of objects per page, 1 to 1000. For the EVSE Status API 1 to 5000 (default 5000). |
| offset | Integer | 0 | Number of objects to skip (locations, tariffs) |
| date_from | DateTime | – | Only objects with `last_updated` greater than or equal to this UTC timestamp (locations, tariffs). Mandatory for the EVSE Status API, see [Get status values since a point in time](#get-status-values-since-a-point-in-time). |

#### Response
A list response also contains the following headers:

| Header | Type | Present | Meaning |
|---|---|---|---|
| Link | String | If more pages follow | `<URL of the next page>; rel="next"` |
| X-Total-Count | Integer | Always | Total number of matching objects |
| X-Limit | Integer | Always | Applied limit |

If the `Link` header is missing, the last page has been reached. A page can contain fewer than `limit` objects, e.g. for very large objects.

Since `X-Total-Count` is known after the first page, a client can also request the remaining pages in parallel (offsets `limit`, `2 × limit`, … up to `X-Total-Count`). In that case, check every page: if a page that is not the last one contains fewer than `limit` objects, request the missing objects from `offset` + number of returned objects, otherwise they are skipped. Keep the number of parallel requests small: all requests count towards the [rate limit](#rate-limit).

#### Example
Example with 2500 locations: every response contains `X-Total-Count: 2500` and `X-Limit: 1000`. The client follows the `Link` header until there is none.

| Page | Request | Objects | Link header of the response |
|---|---|---|---|
| 1 | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?limit=1000` | 1–1000 | `<…/ocpi/locations?offset=1000&limit=1000>; rel="next"` |
| 2 | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?offset=1000&limit=1000` | 1001–2000 | `<…/ocpi/locations?offset=2000&limit=1000>; rel="next"` |
| 3 | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?offset=2000&limit=1000` | 2001–2500 | No Link header: last page |

Locations and tariffs are updated several times a day. `last_updated` is the timestamp of the change at the CPO. A change can therefore only be retrieved after the next update, but with its original `last_updated`. If a CPO delivers late, the change appears later accordingly. If you synchronise with `date_from`, choose an overlap of 24 to 48 hours (e.g. `date_from` = last sync minus 24 hours).


### Origin and uniqueness

Since ich-tanke-strom.ch aggregates data from several CPOs, an ID alone is not globally unique. An object is therefore identified by `country_code` + `party_id` + `id`. These values come from the original CPO data record and are not changed.

## Locations API

A location describes a physical charging site with one or more charging points (EVSEs), each of which has one or more connectors. The endpoint returns complete location objects including EVSEs and connectors.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations` | List of all visible locations |
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations/{country_code}/{party_id}/{location_id}` | Single location of a CPO |


### Get list

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?limit=1000
```

#### Response

* **Success**: HTTP 200. The field `data` contains an array of location objects.
* **No results**: HTTP 200. An empty array is returned.
* **Error**: HTTP 40x (see [Error examples](#error-examples)).
* **Server error**: HTTP 500.

#### Example

```json
{
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-09-11T08:30:00Z",
  "data": [
    {
      "country_code": "CH",
      "party_id": "GFS",
      "id": "101543",
      "publish": true,
      "name": "Ladestation Bahnhof Bern",
      "address": "Bahnhofplatz 1",
      "city": "Bern",
      "postal_code": "3011",
      "country": "CHE",
      "coordinates": {
        "latitude": "46.948090",
        "longitude": "7.447440"
      },
      "parking_type": "ON_STREET",
      "evses": [
        {
          "uid": "CH*GFS*E101543*1",
          "evse_id": "CH*GFS*E101543*1",
          "status": "AVAILABLE",
          "capabilities": [
            "REMOTE_START_STOP_CAPABLE"
          ],
          "connectors": [
            {
              "id": "1",
              "standard": "IEC_62196_T2",
              "format": "CABLE",
              "power_type": "AC_3_PHASE",
              "max_voltage": 400,
              "max_amperage": 32,
              "max_electric_power": 22000,
              "tariff_ids": [
                "STANDARD_CH"
              ],
              "last_updated": "2026-09-11T08:29:30Z"
            }
          ],
          "last_updated": "2026-09-11T08:29:30Z"
        }
      ],
      "time_zone": "Europe/Zurich",
      "last_updated": "2026-09-11T08:29:30Z"
    },
    {
      "country_code": "CH",
      "party_id": "ABC",
      "id": "LOC-2001",
      "publish": true,
      "name": "Ladestation Zürich Zentrum",
      "address": "Bahnhofstrasse 10",
      "city": "Zürich",
      "postal_code": "8001",
      "country": "CHE",
      "coordinates": {
        "latitude": "47.376887",
        "longitude": "8.541694"
      },
      "parking_type": "PARKING_LOT",
      "evses": [
        {
          "uid": "CH*ABC*E2001*1",
          "evse_id": "CH*ABC*E2001*1",
          "status": "CHARGING",
          "connectors": [
            {
              "id": "1",
              "standard": "IEC_62196_T2_COMBO",
              "format": "CABLE",
              "power_type": "DC",
              "max_voltage": 800,
              "max_amperage": 250,
              "max_electric_power": 150000,
              "tariff_ids": [
                "FAST_CH"
              ],
              "last_updated": "2026-09-11T08:28:15Z"
            }
          ],
          "last_updated": "2026-09-11T08:28:15Z"
        }
      ],
      "time_zone": "Europe/Zurich",
      "last_updated": "2026-09-11T08:28:15Z"
    }
  ]
}
```

### Get single object

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations/CH/ABC/LOC-001
```

| Path parameter | Format | Description |
|---|---|---|
| country_code | 2 characters | ISO 3166-1 alpha-2 of the CPO |
| party_id | 3 characters | OCPI party ID of the CPO |
| location_id | max. 36 characters | Location.id at the CPO |

#### Response

```json
{
  "data": {
    "country_code": "CH",
    "party_id": "ABC",
    "id": "LOC-001",
    "publish": true,
    "name": "Bahnhof Musterstadt",
    "address": "Bahnhofplatz 1",
    "city": "Musterstadt",
    "postal_code": "8000",
    "country": "CHE",
    "coordinates": { "latitude": "47.376887", "longitude": "8.541694" },
    "evses": [{
      "uid": "EVSE-001",
      "evse_id": "CH*ABC*E000001",
      "status": "AVAILABLE",
      "connectors": [{
        "id": "1",
        "standard": "IEC_62196_T2_COMBO",
        "format": "CABLE",
        "power_type": "DC",
        "max_voltage": 400,
        "max_amperage": 125,
        "max_electric_power": 50000,
        "tariff_ids": ["TARIFF-DC-01"],
        "last_updated": "2026-08-20T10:14:55Z"
      }],
      "last_updated": "2026-08-20T10:14:55Z"
    }],
    "time_zone": "Europe/Zurich",
    "last_updated": "2026-08-20T10:14:55Z"
  },
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-08-20T10:15:30Z"
}
```

**Note on tariff linking**: `connector.tariff_ids` refers to `Tariff.id` of the same CPO. The client therefore combines `country_code` and `party_id` of the location with the respective `tariff_id`.

### Minimal data model

| Field | Type | Required | Note |
|---|---|---|---|
| country_code | String | Yes | Origin of the CPO |
| party_id | String | Yes | Origin of the CPO |
| id | String | Yes | Location ID |
| publish | Boolean | Yes | Only `true` is published |
| name | String | No | Display name |
| address | String | Yes | Address according to OCPI |
| city | String | Yes | |
| postal_code | String | No | |
| country | String | Yes | |
| coordinates | GeoLocation | Yes | latitude and longitude as strings |
| evses | EVSE[] | No | Charging points at the location |
| last_updated | DateTime | Yes | Last change of content |

Required fields are defined conclusively by OCPI 2.3.0. This table only shows a subset of the fields.

## Tariffs API

A tariff describes the pricing logic a CPO uses to charge for charging at a connector, including the energy price, any time or blocking fees and VAT. Tariffs are delivered separately from locations and are referenced via `Connector.tariff_ids`, so that one tariff can be shared by several connectors.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs` | List of all valid tariffs |
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs/{country_code}/{party_id}/{tariff_id}` | Single tariff of a CPO |

### Get list

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs?limit=100
```

#### Response

* **Success**: HTTP 200. The field `data` contains an array of tariff objects. The `limit` parameter works the same way as for locations.
* **Error**: HTTP 40x (see [Error examples](#error-examples)).
* **Server error**: HTTP 500.

#### Example

```json
{
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-09-11T08:30:00Z",
  "data": [
    {
      "country_code": "CH",
      "party_id": "GFS",
      "id": "STANDARD_CH",
      "currency": "CHF",
      "type": "REGULAR",
      "elements": [
        {
          "price_components": [
            {
              "type": "ENERGY",
              "price": 0.49,
              "vat": 8.1,
              "step_size": 1
            }
          ]
        }
      ],
      "last_updated": "2026-09-10T14:00:00Z"
    },
    {
      "country_code": "CH",
      "party_id": "ABC",
      "id": "FAST_CH",
      "currency": "CHF",
      "type": "REGULAR",
      "elements": [
        {
          "price_components": [
            {
              "type": "ENERGY",
              "price": 0.69,
              "vat": 8.1,
              "step_size": 1
            },
            {
              "type": "TIME",
              "price": 0.1,
              "vat": 8.1,
              "step_size": 60
            }
          ]
        }
      ],
      "start_date_time": "2026-01-01T00:00:00Z",
      "last_updated": "2026-09-10T15:30:00Z"
    }
  ]
}
```

### Get single object

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs/CH/ABC/TARIFF-DC-01
```

| Path parameter | Format | Description |
|---|---|---|
| country_code | 2 characters | ISO 3166-1 alpha-2 of the CPO |
| party_id | 3 characters | OCPI party ID of the CPO |
| tariff_id | max. 36 characters | Tariff.id at the CPO |

#### Response

```json
{
  "data": {
    "country_code": "CH",
    "party_id": "ABC",
    "id": "TARIFF-DC-01",
    "currency": "CHF",
    "type": "AD_HOC_PAYMENT",
    "tariff_alt_text": [{ "language": "de", "text": "DC-Schnellladen" }],
    "elements": [{
      "price_components": [{
        "type": "ENERGY",
        "price": 0.59,
        "vat": 8.1,
        "step_size": 1
      }]
    }],
    "last_updated": "2026-08-18T08:30:00Z"
  },
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-08-20T10:15:30Z"
}
```

**Interpretation of the example**: The price is CHF 0.59 per kWh. For `ENERGY`, `step_size: 1` means billing in steps of 1 Wh. VAT is 8.1 percent. More complex tariffs can contain several elements, time prices, parking prices and restrictions.

**No price calculation by the NAP**: The NAP passes on the tariff objects delivered by the CPO. It does not calculate final charging costs and does not guarantee that a tariff applies to every possible charging situation.

### Minimal data model

| Field | Type | Required | Note |
|---|---|---|---|
| country_code | String | Yes | Origin of the CPO |
| party_id | String | Yes | Origin of the CPO |
| id | String | Yes | Tariff ID |
| currency | String | Yes | ISO 4217, e.g. CHF |
| type | TariffType | No | e.g. AD_HOC_PAYMENT |
| elements | TariffElement[] | Yes | Price components and restrictions |
| start_date_time | DateTime | No | Start of validity |
| end_date_time | DateTime | No | End of validity |
| last_updated | DateTime | Yes | Last change of content |

## EVSE Status API

This module provides the current occupancy or operating status of individual EVSEs (e.g. `AVAILABLE`, `CHARGING`, `OUTOFORDER`). While locations and tariffs describe the static master data of a charging point, this module makes the dynamic availability accessible in real time. The API supports direct access to a status via location and EVSE, as well as querying all current status values received since a given point in time.

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status/{country_code}/{party_id}/{location_id}/evses/{evse_uid}` | Get the current status of an EVSE |
| GET | `https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status?date_from={date_from}&limit={limit}` | Current status values since `date_from` |


### Get single status

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status/CH/GFS/78594/evses/251674
```

#### Response

* **Success**: HTTP 200. The response contains the currently stored status record of the EVSE.
* **Error**: HTTP 40x (see [Error examples](#error-examples)).
* **Server error**: HTTP 500.

#### Example

```json
{
  "data": {
    "status": "AVAILABLE",
    "last_updated": "2026-08-20T15:36:40Z"
  },
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-08-20T10:15:30Z"
}
```

### Get status values since a point in time

#### Request

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status?date_from=2026-08-20T15:30:00Z&limit=100
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| date_from | DateTime | Yes | Only records with `_received_at` greater than or equal to this UTC timestamp |
| limit | Integer | No | Maximum number |

#### Response

* **Success**: HTTP 200. The response contains an array of the currently stored EVSE status records whose `received_at` is at or after `date_from`.
* **Error**: HTTP 40x (see [Error examples](#error-examples)).
* **Server error**: HTTP 500.

#### Example

```json
{
  "data": [
    {
      "country_code": "CH",
      "party_id": "GFS",
      "location_id": "78594",
      "evse_uid": "251674",
      "status": "AVAILABLE",
      "last_updated": "2026-08-20T15:36:40Z"
    },
    {
      "country_code": "CH",
      "party_id": "GFS",
      "location_id": "78594",
      "evse_uid": "251675",
      "status": "AVAILABLE",
      "last_updated": "2026-08-20T15:36:41Z"
    }
  ],
  "status_code": 1000,
  "status_message": "Success",
  "timestamp": "2026-08-20T10:15:30Z"
}
```

## Bookings API

A BookingLocation describes whether and how a charging reservation can be made at a location: which booking offer exists, whether a reservation is mandatory and which tariffs it is linked to.

*This module is not yet implemented. It is planned for future versions.*

## Error examples

### Object not found

```
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "data": null,
  "status_code": 2003,
  "status_message": "Location not found",
  "timestamp": "2026-08-20T10:16:02Z"
}
```

### Invalid parameter

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "data": null,
  "status_code": 2001,
  "status_message": "limit must be between 1 and 1000",
  "timestamp": "2026-08-20T10:16:15Z"
}
```

### Rate limit

The API currently allows 2000 requests per 5 minutes per IP address. 
If this limit is exceeded, the request is blocked by the WAF in 
front of the API, and the response is HTTP 403 without an OCPI response body and 
without a `Retry-After` header. Requests are accepted again as soon as the rate over 
the last 5 minutes falls below the limit. Clients should therefore wait a few minutes 
before retrying instead of retrying immediately.

```
HTTP/1.1 403 Forbidden
```

## Data quality and publication rules

| Rule | Behaviour of the NAP API |
|---|---|
| Public data only | Private or non-publishable locations are not returned. |
| CPO origin | `country_code` and `party_id` are kept unchanged. |
| Up-to-dateness | `last_updated` is taken from the object whose content changed. |
| Removed EVSEs | Status `REMOVED`; the EVSE may still be included for synchronisation. |
| Deleted tariffs | Tariffs that are no longer valid are no longer included in lists once the CPO deletion has been processed. |
| Unknown optional fields | Clients should tolerate and ignore additional OCPI fields. |

## Example client workflow

```mermaid
sequenceDiagram
    participant C as Client
    participant N as ich-tanke-strom
 
    Note over C,N: 1. Load locations
    C->>N: GET /locations?limit=100
    N-->>C: List of locations
 
    Note over C,N: 2. Load tariffs
    C->>N: GET /tariffs?limit=100
    N-->>C: List of tariffs
 
    Note over C,N: 3. Link
    C->>C: Map Connector.tariff_ids to tariffs using the CPO identity
 
    Note over C,N: 4. Get single status
    C->>N: GET /status/CH/GFS/78594/evses/251674
    N-->>C: Status of the EVSE
 
    Note over C,N: 5. Get status changes
    C->>N: GET /status?date_from=2026-08-20T15:30:00Z&limit=100
    N-->>C: Changed status since last sync
```

| Step | Request / action | Description |
|---|---|---|
| 1. Load locations | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?limit=100` | Query all location data from ich-tanke-strom.ch. The location data also contains the initial status information. |
| 2. Load tariffs | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs?limit=100` | Query all tariff data from ich-tanke-strom.ch. |
| 3. Link | Map `Connector.tariff_ids` to tariffs using the CPO identity | Link the tariffs to the locations via the CPO identity so that tariffs are shown at the right place. |
| 4. Single status | Get status via location and EVSE UID | Query the status of a specific EVSE of a location. |
| 5. Status changes | `GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status?date_from={last_sync}&limit=100` | Get status changes since a defined point in time to keep the status information up to date. |

### Example requests

```
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/locations?limit=100
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/tariffs?limit=100
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status/CH/GFS/78594/evses/251674
GET https://api.emobility-prod.prometheon.bfe.admin.ch/ocpi/status?date_from=2026-08-20T15:30:00Z&limit=100
```

## Non-functional requirements

| Topic | Initial value / target |
|---|---|
| Response format | `application/json; charset=utf-8` |
| Compression | gzip via `Accept-Encoding` |
| Timeout | At least 30 seconds recommended on the client side |
| Versioning | Currently no version segment in the URL |

## References

* Open Charge Point Interface 2.3.0, EVRoaming Foundation: general conventions and modules 8 (Locations) and 11 (Tariffs): [OCPI-2.3.0.pdf](https://evroaming.org/wp-content/uploads/2025/02/OCPI-2.3.0.pdf)
* [OCPI 2.3.0 OpenAPI specification](https://ocpi.github.io/openapi-specification/ocpi/2.3.0/)

**Note**: This document is a project-specific, simplified API specification and does not replace the full OCPI specification.
