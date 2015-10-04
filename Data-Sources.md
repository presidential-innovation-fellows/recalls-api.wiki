The existing [recalls.gov](https://recalls.gov) website references the following organiations as owning recall data:

* [Consumer Product Safety Commission (CPSC)](#consumer-product-safety-commission-cpsc)
* [Food and Drug Administration (FDA)](#food-and-drug-administration-fda)
* [National Highway Traffic Safety Administration (NHTSA)](#national-highway-traffic-safety-administration-nhtsa)
* [U.S. Coast Guard (USCG)](#us-coast-guard-uscg)
* [Food Safety and Inspection Service (FSIS)](#food-safety-and-inspection-service-fsis)
* [Centers for Disease Control and Prevention (CDC)](#centers-for-disease-control-and-prevention-cdc)
* [Department of Health and Human Services (HHS)](#department-of-health-and-human-services-hhs)
* [Environmental Protection Agency (EPA)](#environmental-protection-agency-epa)

# Consumer Product Safety Commission (CPSC)

### Docs

* http://www.cpsc.gov/en/Recalls/CPSC-Recalls-Application-Program-Interface-API-Information/
* http://www.cpsc.gov/Global/info/Recall/CPSC-Recalls-Retrieval-Web-Services-Programmers-Guide_3-25-2015.pdf

### Formats

* XML
* JSON

### Search parameters

* RecallNumber
* RecallDateStart
* RecallDateEnd
* LastPublishDateStart
* LastPublishDateEnd
* RecallURL
* RecallTitle
* ConsumerContact
* RecallDescription
* ProductName
* ProductDescription
* ProductModel
* ProductType
* RecallInconjunctionCountry
* ImageURL
* Injury
* ManufacturerCountry
* UPC – _see caveat below_
* Hazard
* Manufacturer
* Remedy
* Retailer

### Returned data

Always returned:

* RecallNumber
* RecallDate
* Description
* URL
* Title
* ConsumerContact
* LastPublishDate

Optionally returned:

* Products:
 * Product:
  * Name
  * Description
  * Model
  * Type
  * CategoryID
  * NumberOfUnits
* Inconjunctions:
 * Inconjunction
  * Country
* Images
 * Image
  * URL
* Injuries
 * Injury
  * Name
* Manufacturers
 * Manufacturer
  * Name
  * CompanyID
* ManufacturerCountries
 * ManufacturerCountry
  * Country
* ProductUPCs
 * ProductUPC
  * UPC
* Hazards
 * Hazard
  * Name
  * HazardTypeID
* Remedies
 * Remedy
  * Name
* Retailers
 * Retailer
  * Name
  * CompanyID

### Example:

http://www.saferproducts.gov/RestWebServices/Recall?RecallNumber=14189&format=json

```JSON
[
  {
    "RecallID":1691,
    "RecallNumber":"14189",
    "RecallDate":"2014-05-22T00:00:00",
    "Description":"The recall includes the Bristle Builders® for Toddlers sets sold with 52 plastic pieces consisting of building pieces and three animal figures. The animal figures include a yellow duck with a purple round base, a brown horse with a blue round base and a pink pig with a round green base. The building pieces include circle, rectangle, square and triangle-shaped pieces in different colors with a green 8” by 4.5” rectangle base. Pieces are covered with plastic bristle pegs which allow all the pieces to connect. Production number EC559597 is printed on the smooth side of the green baseplate.",
    "URL":"http://www.cpsc.gov/en/Recalls/2014/Lakeshore-Learning-Materials-Recalls-Bristle-Builders-for-Toddlers-Play-Sets/",
    "Title":"Lakeshore Learning Materials Recalls Bristle Builders for Toddlers Play Sets Due to Choking Hazard",
    "ConsumerContact":"Lakeshore Learning Materials at (800) 428-4414 from 8 a.m. to 5 p.m. PT Monday through Friday or online at www.lakeshorelearning.com and click on “Product Safety” for more information.",
    "LastPublishDate":"2015-01-09T00:00:00",
    "Products":[
      {
        "Name":"Lakeshore Bristle Builders® for Toddlers",
        "Description":"",
        "Model":"",
        "Type":"Toy Play Sets/Activity Sets",
        "CategoryID":"2201",
        "NumberOfUnits":"About 2,000"
      }
    ],
    "Inconjunctions":[

    ],
    "Images":[
      {
        "URL":"http://www.cpsc.gov/Global/Images/Recall/2014/14189/Bristle Builders play setsLARGE.jpg"
      }
    ],
    "Injuries":[
      {
        "Name":"None reported."
      }
    ],
    "Manufacturers":[
      {
        "Name":"Bosswin",
        "CompanyID":""
      }
    ],
    "ManufacturerCountries":[
      {
        "Country":"China"
      }
    ],
    "ProductUPCs":[

    ],
    "Hazards":[
      {
        "Name":"The base of the three animal figures can detach, posing a choking hazard to young children.",
        "HazardTypeID":"40"
      }
    ],
    "Remedies":[
      {
        "Name":"Consumers should immediately take the three animal figures away from children and contact the company to receive a free replacement set of the three animal figures."
      }
    ],
    "Retailers":[
      {
        "Name":"Lakeshore retail stores, Lakeshore Learning Materials’ Early Childhood catalog and online at www.lakeshorelearning.com from December 2013 to April 2014 for about $30.",
        "CompanyID":""
      }
    ]
  }
]
```

### Caveats

> Note: Searches by UPC can be problematic for several reasons: CPSC does not have UPCs for every
product recalled and companies use and re-use UPCs differently. For these reasons, a search by UPC
can lead to false positive or false negative results. Although CPSC provides a Search by UPC method, we
strongly recommend using the RecallDescription or ProductName search for more complete and
accurate recall information

### Notes

A second response format is supported using the `RecallDelimited/` endpoint, which looks like it just flattens all nested structures.

The docs describe this as a "non-normalized bar-delimited data format," which doesn't seem accurate—the results are still returned in an XML or JSON structure, not as bar-delimited text rows.

So, we'll just ignore this endpoint as it seems inconsistent with its documentation and doesn't seem to offer any benefit over structured JSON/XML.

# Food and Drug Administration (FDA)

### Docs

* https://open.fda.gov/api/reference/
* https://open.fda.gov/device/recall/
* https://open.fda.gov/drug/event/
* https://open.fda.gov/food/enforcement/

### Formats

* JSON

### Search parameters

TODO

### Returned data

Common meta data:
* meta.disclaimer
* meta.license
* meta.last_updated
* meta.results.skip
* meta.results.limit
* meta.results.total

## Food

### Example:

```JSON
{
  "meta": {
    "disclaimer": "openFDA is a beta research project and not for clinical use. While we make every effort to ensure that data is accurate, you should assume all results are unvalidated.",
    "license": "http://open.fda.gov/license",
    "last_updated": "2014-08-01",
    "results": {
      "skip": 0,
      "limit": 1,
      "total": 1355
    }
  },
  "results": [
    {
      "reason_for_recall": "Cass-Clay Creamery is voluntarily recalling a number of ice cream products because they may contain undeclared soy (lecithin).",
      "status": "Ongoing",
      "distribution_pattern": "ND, AZ, MN, SD, KS",
      "product_quantity": "81 containers",
      "recall_initiation_date": "20120720",
      "state": "ND",
      "event_id": "62644",
      "product_type": "Food",
      "product_description": "Cass-Clay   , Swiss Chip, 3 Gallon(11.34 L).",
      "country": "US",
      "city": "Fargo",
      "recalling_firm": "Cass Clay Creamery AMPI Fargo Division",
      "report_date": "20120905",
      "voluntary_mandated": "Voluntary: Firm Initiated",
      "classification": "Class II",
      "code_info": "all products that has a plant code of \"38-25\".",
      "openfda": {},
      "initial_firm_notification": "Two or more of the following: Email, Fax, Letter, Press Release, Telephone, Visit"
    }
  ]
}
```

## Drugs

### Example

```JSON
{
  "meta": {
    "disclaimer": "openFDA is a beta research project and not for clinical use. While we make every effort to ensure that data is accurate, you should assume all results are unvalidated.",
    "license": "http://open.fda.gov/license",
    "last_updated": "2014-08-01",
    "results": {
      "skip": 0,
      "limit": 1,
      "total": 1355
    }
  },
  "results": [
    {
      "reason_for_recall": "Labeling: Incorrect or Missing Lot and/or Expiration date; The Lot and/or Expiration date on the tube may not be legible in this lot..",
      "status": "Ongoing",
      "distribution_pattern": "Nationwide and Puerto Rico, and Panama.\nMilitary distribution made.",
      "product_quantity": "99,660  tubes",
      "recall_initiation_date": "2013-02-19",
      "state": "NE",
      "event_id": "64372",
      "product_type": "Drugs",
      "product_description": "Target Up & Up, athlete's foot cream, full prescription strength, terbinafine hydrochloride 1% antifungal, 30 g (1 oz), compare to active ingredient in Lamisil, NDC 0067-6382-30 & UPC code: 300676382302 (Novartis) Target NDC 1167-3401-04, Distributed by Target Corp., Minneapolis, MN.",
      "country": "US",
      "city": "Lincoln",
      "recalling_firm": "Novartis Consumer Health",
      "report_date": "2013-06-12",
      "voluntary_mandated": "Voluntary: Firm Initiated",
      "classification": "Class III",
      "code_info": "Lot numbers and exp dates:  10108716  31-Mar-2013, \n10111510  30-Apr-2013, 10113801  31-May-2013, 10113839  30-Apr-2013, 10115616  31-Aug-2013",
      "openfda": {},
      "initial_firm_notification": "Letter"
    }
  ]
}
```

## Devices

### Example:

```JSON
{
  "meta": {
    "disclaimer": "openFDA is a beta research project and not for clinical use. While we make every effort to ensure that data is accurate, you should assume all results are unvalidated.",
    "license": "http://open.fda.gov/license",
    "last_updated": "2014-08-01",
    "results": {
      "skip": 0,
      "limit": 1,
      "total": 1355
    }
  },
  "results": [
  {
      "reason_for_recall": "One lot of the 010-55-030, 6.5 mm Cancellous Bone Screw was recalled because a product complaint identified a mislabeling of the device.  Although the package label indicates Size 30mm, the screw dimension is actually 25mm.",
      "status": "Ongoing",
      "distribution_pattern": "Nationwide Distribution including AR, CA, FL, ID, OK, PA, TX, and UT.",
      "product_quantity": "18 devices",
      "recall_initiation_date": "20120716",
      "state": "TX",
      "event_id": "62561",
      "product_type": "Devices",
      "product_description": "djo surgical Screw 6.5 mm, Sz 25mm, low profile.\n\nProduct is intended for the fixation of the acetabular shell or fracture repair",
      "country": "US",
      "city": "Austin",
      "recalling_firm": "Encore Medical, Lp",
      "report_date": "20120815",
      "voluntary_mandated": "Voluntary: Firm Initiated",
      "classification": "Class II",
      "code_info": "Lot 007A1037, Ref 010-55-25.",
      "openfda": {},
      "initial_firm_notification": "Letter"
    }
  ]
}
```

### Caveats

> openFDA is a beta research project and not for clinical use. We may limit or otherwise restrict your access to the API in line with our Terms of Service.

### Notes

API key not required but increases rate limiting (per IP address)
 * might not need a key?
 * might want a global key with limiting arranged to be removed / performed upstream by this project?

Attribution requested:

> While not required, when using content, data, documentation, code, and related materials from openFDA in your own work, we ask that proper credit be given. An example citation is provided below: Data provided by the U.S. Food and Drug Administration (https://open.fda.gov)

# National Highway Traffic Safety Administration (NHTSA)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO

# U.S. Coast Guard (USCG)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO

# Food Safety and Inspection Service (FSIS)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO

# Centers for Disease Control and Prevention (CDC)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO

# Department of Health and Human Services (HHS)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO

# Environmental Protection Agency (EPA)

### Docs

TODO

### Formats

TODO

### Search parameters

TODO

### Returned data

TODO

### Example:

TODO

### Caveats

TODO

### Notes

TODO