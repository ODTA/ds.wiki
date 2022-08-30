This is additional information for 13 issues related to RC (Request for Comments) for the Request for Domain Specifications (RDS) on certain types (13 of them) containing the screenshot of data in Onlim editor and JSON format.

# Introduction

Each DS section has the original name from [Issues](https://github.com/ODTA/ds/issues) containing the name and the number of issues with `#` sign. Each DS section starts with Github link of the given issue, where the tabular representation of each RC can be checked, followed by a list of properties, classes, and enumerations that serves as a quick overview of given DS components (a detailed explanation can be seen at the links in each issue). Additionally, for each DS section, the data were generated in Onlim editor (BMS). The generated data is exported in JSON format and appended for the given DS section along with a screenshot of data in Onlim editor.

## 1 [RC] Accommodation/LodgingBusiness #3 
   * 1.1 Fact sheet
   * 1.1.1 Native schema.org
   * 1.1.2 Ontology extensions (odta)
   * 1.2 Screenshot of data in BMS
   * 1.3 Example JSON-LD of data
## 2 [RC] Besuchermanagement #4
   * 2.1 Fact sheet
   * 2.1.1 Native Schema.org
   * 2.1.2 Ontology extensions (odta)
   * 2.2 Screenshot of data in BMS
   * 2.3 Example JSON-LD of data
## 3 [RC] Events #5
   * 3.1 Fact sheet
   * 3.1.1 Native Schema.org
   * 3.1.2 Ontology extensions (odta)
   * 3.2 Screenshot of data in BMS
   * 3.3 Example JSON-LD of data
## 4 [RC] PostalAddress #6
   * 4.1 Fact sheet
   * 4.1.1 Native Schema.org
   * 4.1.2 Ontology extensions (odta)
   * 4.2 Screenshot of data in BMS
   * 4.3 Example JSON-LD of data
## 5 [RC] TouristAttraction #7
   * 5.1 Fact sheet
   * 5.1.1 Native Schema.org
   * 5.1.2 Ontology extensions (odta)
   * 5.2 Screenshot of data in BMS
   * 5.3 Example JSON-LD of data
## 6 [RC] TouristTrip #8
   * 6.1 Fact sheet
   * 6.1.1 Native Schema.org
   * 6.1.2 Ontology extensions (odta)
   * 6.2 Screenshot of data in BMS
   * 6.3 Example JSON-LD of data
## 7 [RC] City #9
   * 7.1 Fact sheet
   * 7.1.1 Native Schema.org
   * 7.1.2 Ontology extensions (odta)
   * 7.2 Screenshot of data in BMS
   * 7.3 Example JSON-LD of data
## 8 [RC] FoodEstablishment #10
   * 8.1 Fact sheet
   * 8.1.1 Native Schema.org
   * 8.1.2 Ontology extensions (odta)
   * 8.2 Screenshot of data in BMS
   * 8.3 Example JSON-LD of data
## 9 [RC] LodgingBusiness #11
   * 9.1 Fact sheet
   * 9.1.1 Native Schema.org
   * 9.1.2 Ontology extensions (odta)
   * 9.2 Screenshot of data in BMS
   * 9.3 Example JSON-LD of data
## 10 [RC] Offer #12
   * 10.1 Fact sheet
   * 10.1.1 Native Schema.org
   * 10.1.2 Ontology extensions (odta)
   * 10.2 Screenshot of data in BMS
   * 10.3 Example JSON-LD of data
## 11 [RC] POI #13
   * 11.1 Fact sheet
   * 11.1.1 Native Schema.org
   * 11.1.2 Ontology extensions (odta)
   * 11.2 Screenshot of data in BMS
   * 11.3 Example JSON-LD of data
## 12 [RC] Trail #14
   * 12.1 Fact sheet
   * 12.1.1 Native Schema.org
   * 12.1.2 Ontology extensions (odta)
   * 12.2 Screenshot of data in BMS
   * 12.3 Example JSON-LD of data
## 13 [RC] Event #15
   * 13.1 Fact sheet
   * 13.1.1 Native Schema.org
   * 13.1.2 Ontology extensions (schema)
   * 13.2 Screenshot of data in BMS
   * 13.3 Example JSON-LD of data

# 1 [RC] Accommodation/LodgingBusiness #3

 

Link to Github: https://github.com/ODTA/ds/issues/3

 
### 1.1 Fact sheet:
### 1.1.1 Native Schema.org 

Properties:

    schema:address
    schema:addressRegion
    schema:contactType
    schema:hasCredential
    schema:image
    schema:copyrightHolder
    schema:makesOffer
    schema:containsPlace
    schema:accommodationCategory
    schema:currenciesAccepted
    schema:image
    schema:license
    schema:paymentAccepted
    schema:containsPlace
    schema:bed
    schema:amenityFeature

Types:

    schema:Offer
    schema:CreativeWork


### 1.1.2 Ontology extensions (odta):

Properties:

    odta:accessibilityFeature
    odta:theme
    odta:kindOfLodgingBusiness

Enumerations for schema:BedType:

    odta:DoubleBed
    odta:KingSizeBed
    odta:SingleBed


### 1.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186424893-93313772-1ba0-411b-a305-adfad6d9145b.png)
 
### 1.3 Example JSON-LD of data

```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_e922f5d0-99df-4579-8a65-a1502d9bf63a",
            "@type": "schema:LodgingBusiness",
            "schema:address": {
                "@id": "http://onlim.com/entity/genID_390a0ef7-45ec-425c-a4d9-98ff65c6b1a7",
                "@type": "schema:PostalAddress",
                "schema:addressCountry": "Austria",
                "schema:addressLocality": "Vienna",
                "schema:postalCode": "1300",
                "schema:streetAddress": "Einfahrtsstrasse 1- 3"
            },
            "schema:availableLanguage": {
                "@id": "http://onlim.com/entity/genID_fedcf843-4e0d-4eb7-864f-d5b4db6f0754",
                "@type": "schema:Language",
                "schema:name": "German, English, Italian, Franch"
            },
            "schema:checkinTime": {
                "@type": "xsd:dateTime",
                "@value": "2022-01-01T14:00:00.000Z"
            },
            "schema:checkoutTime": {
                "@type": "xsd:dateTime",
                "@value": "2022-12-31T11:00:00.000Z"
            },
            "schema:currenciesAccepted": "EUR, GBP, USD, CHF",
            "schema:description": "Keeping both our guests and staff safe is one of our biggest priorities. For this reason certain services or amenities may not be available, or only available on request, at this hotel during your stay. For specific information on these restrictions, please contact the hotel directly. We apologize for any inconveniences this may cause. Learn more about what NH Hotel Group is doing to make all our guests, employees and suppliers feel safe by clicking on the link below.",
            "schema:email": "nhviennaairport@nh-hotels.com",
            "schema:faxNumber": "+49 30 22388599",
            "schema:geo": {
                "@id": "http://onlim.com/entity/genID_68491ac1-374e-4d52-84c2-2bb3ce81f93a",
                "@type": "schema:GeoCoordinates",
                "schema:latitude": {
                    "@type": "xsd:double",
                    "@value": "48.1216278"
                },
                "schema:longitude": {
                    "@type": "xsd:double",
                    "@value": "16.5630415"
                }
            },
            "schema:hasMap": {
                "@type": "xsd:anyURI",
                "@value": "https://www.google.at/maps/place/Flughafen+Wien,+Einfahrts+Str.+1-3,+1300+Wien/@48.1216278,16.5630415,17z/data=!3m1!4b1!4m5!3m4!1s0x476c55ab46e052ab:0x8ed4a106abc9783e!8m2!3d48.1216278!4d16.5630415"
            },
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://img.nh-hotels.net/AYX3/pKyq3/original/F_NH_wien-airport_006_2000x805-0_400.jpg?output-quality=80&resize=1110:*&composite-to=center,center%7C1110:380&background-color=white"
            },
            "schema:name": "NH Vienna Airport Conference Center",
            "schema:paymentAccepted": "Cash, VISA, MASTERCARD",
            "schema:petsAllowed": "Allowed",
            "schema:priceRange": "75-400 EUR",
            "schema:starRating": {
                "@id": "http://onlim.com/entity/genID_fa244361-73c0-463d-9f9a-bec754ee1fe2",
                "@type": "schema:Rating",
                "schema:bestRating": {
                    "@type": "xsd:double",
                    "@value": "5"
                },
                "schema:description": "Tripadvisor Traveler Rating",
                "schema:ratingValue": {
                    "@type": "xsd:double",
                    "@value": "4.2"
                },
                "schema:url": {
                    "@type": "xsd:anyURI",
                    "@value": "https://www.nh-hotels.de/hotel/nh-vienna-airport-conference-center/hotelbewertungen"
                },
                "schema:worstRating": {
                    "@type": "xsd:double",
                    "@value": "1"
                }
            },
            "schema:telephone": "+43 1 701510",
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.nh-hotels.com/hotel/nh-vienna-airport-conference-center"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/1ygSIMu-J"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
``` 
# 2 [RC] Besuchermanagement #4

 

Link to Github: https://github.com/ODTA/ds/issues/4

 
### 2.1 Fact sheet:
### 2.1.1 Native Schema.org

Properties:

    schema:openingHoursSpecification
    schema:additionalProperty
    schema:measurementTechnique
    schema:value
    schema:unitCode
    schema:measurementArea
    schema:maximumAttendeeCapacity

 
Types:

    schema:PropertyValue
    odta:OccupancyMeasurementSpecification

### 2.1.2 Ontology extensions (odta):

Properties:

    odta:occupancyMeasurement
    odta:condition
    odta:kindOfMeasurement
    odta:measurementInterpretation
    odta:precision
    odta:measurementProcess
    odta:measurementTime
    odta:measurementStartTime
    odta:measurementEndTime
    odta:measurementInterval
    odta:validity

 
Enumerations for odta:OccupancyMeasurementEnumeration:

    ActualMeasurement
    ForecastMeasurement

 
Enumerations for odta:MeasurementInterpretationEnum:

    Red
    Yellow
    Green

 
Enumerations for odta:MeasurementProcessEnumeration:

    ContinuousMeasurement
    AreaMeasurement

 

Enumerations for odta:MeasurementTechniqueEnumeration:

    HardwareBased
    SoftwareBased

 
### 2.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186428298-dc2f6fd4-38a8-429b-8bd2-7751bf3ba1e6.png)
 
### 2.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_9bd80a4c-1715-4db9-b043-067fe18225fe",
            "@type": "schema:Place",
            "odta:occupancyMeasurement": {
                "@id": "http://onlim.com/entity/genID_03a185bd-1994-45ed-8e97-ee3f0489c67a",
                "@type": "odta:OccupancyMeasurementSpecification",
                "odta:kindOfMeasurement": {
                    "@id": "odta:OccupancyMeasurementEnumerationActualMeasurement"
                },
                "odta:measurementInterpretation": {
                    "@id": "odta:MeasurementInterpretationEnumRed"
                },
                "odta:measurementProcess": {
                    "@id": "odta:MeasurementProcessEnumerationContinuousMeasurement"
                },
                "odta:precision": {
                    "@type": "xsd:double",
                    "@value": "70"
                },
                "odta:validity": {
                    "@type": "xsd:double",
                    "@value": "23"
                },
                "schema:measurementTechnique": {
                    "@id": "odta:MeasurementTechniqueEnumerationSoftwareBased"
                },
                "schema:value": {
                    "@type": "xsd:double",
                    "@value": "29"
                }
            },
            "schema:additionalProperty": {
                "@id": "http://onlim.com/entity/genID_c350abd9-6216-44f7-b517-c70c1a491d78",
                "@type": "schema:PropertyValue",
                "schema:name": "Wetter",
                "schema:value": "Sunny"
            },
            "schema:maximumAttendeeCapacity": {
                "@type": "xsd:double",
                "@value": "432"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/OVSmEHDSb"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
# 3 [RC] Events #5

Link to Github: https://github.com/ODTA/ds/issues/5
 
### 3.1 Fact sheet:
### 3.1.1 Native Schema.org

Properties:

    schema:location
    schema:offers
    schema:advanceBookingRequirement

Types:
    None

### 3.1.2 Ontology extensions (odta):

Properties:

    odta:theme

Enumeration for DanceEvent:

    Ball
    CostumeBall
    DanceClub
    DancePerformance
    Disco
    MaskedBall
    OperaBall
    Party

 
Enumeration for EducationEvent:

    Colloquium
    Excursion
    FurtherEducation
    LanguageCourse
    PaintingCourse
    Seminar
    Workshop
 

Enumeration for Event instances:

    AnnualMeeting
    Conference
    Congress
    Convention
    ChurchService
    DoItTogetherEvent
    GeneralAssembly
    Meeting
    MeetingOfMembers
    Symposium
    TaskForce
    WorkingGroup

 

Enumeration for Event instances:

    ConsumerFair
    ExhibitionClosing
    ExhibitionOpening
    Fair
    Midissage
    PermanentExhibition
    ShipExhibition
    TradeFair

 
Enumeration for Festival instances:

    CarnivalParade
    CarnivalSession
    CityFestival
    FestivalOfLights
    Fireworks
    Funfair
    Kirmes
    HistoricalParade
    Illumination
    StreetFestival
    TraditionalCostumeParade

 

Enumeration for FoodEvent instances:

    CookingClass
    CookingCompetition
    FoodMarket
    LiteraryDinner
    MusicalDinner
    PubCrawl
    StreetFoodFestival
    Tasting

 
Enumeration for SreeningEvent instances:

    CinemaEvent

 
Enumeration for SportsEvent instances:

    Athletics
    Basketball Basketball Basketball
    Bouldering
    Callisthenics
    Canoe
    Climbing
    Cycling
    CyclingTour
    Dancing
    ESports
    Fitness
    Football
    Golf
    Gymnastic
    Handball
    HangGliding
    Hockey
    HorseRiding
    IceHockey
    InLineSkating
    Kayak
    KiteSurfing
    MartialArts
    Motorsport
    Paragliding
    Parcours
    Pilates
    Regtta
    Running
    Sailing
    Skateboardingng
    Snowboarding
    SportCourse
    tandUpPaddling
    Standup
    Paddling
    Swimming
    Tennis
    Volleyball
    WaterSports
    WinterSports
    Yoga

     
Enumeration for TheaterEvent instances

    Ballet
    hildrenTheater
    Comedy Comedy
    DanceTheatre
    Drama


Enumeration for SaleEvent instances

    AdventMarket
    ArtsAndCraftsFair
    AutumnMarket
    ChristmasMarket
    EasterMarket
    FarmersMarket
    FleaMarke
    HistoricalMarket
    MedievalMarket
    SpringMarket
    WeddingFair

### 3.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186428537-d4c2712d-be4b-4729-9524-eb0c6281360f.png)

### 3.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_76ef3e53-1328-4fcd-bb4e-d64ae900a8a8",
            "@type": "schema:Event",
            "odta:kindOfEvent": {
                "@id": "odta:EventEnumerationDanceClub"
            },
            "odta:theme": {
                "@id": "odta:EventThemeEnumerationPlaceholder"
            },
            "schema:location": [
                {
                    "@id": "http://onlim.com/entity/genID_46458bc3-1b4d-4d73-990f-dae6fdb2963c",
                    "@type": "schema:PostalAddress",
                    "schema:name": "Mollgasse"
                },
                {
                    "@id": "http://onlim.com/entity/genID_e03e0818-b92b-431c-b7f3-8dba5d17d3c1",
                    "@type": "schema:Place",
                    "schema:name": "Vienna"
                }
            ],
            "schema:offers": {
                "@id": "http://onlim.com/entity/genID_872716ea-9184-4d8b-9b74-97ad64e8ca71",
                "@type": "schema:Offer",
                "schema:advanceBookingRequirement": {
                    "@id": "http://onlim.com/entity/genID_a1752f58-3ea8-4457-9ed9-4ec0e3bc975f",
                    "@type": "schema:QuantitativeValue",
                    "schema:name": "Advance Booking Requiremen"
                }
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/w_YPPr7kF"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
# 4 [RC] PostalAddress #6

Link to Github: https://github.com/ODTA/ds/issues/6
 
### 4.1 Fact sheet:
### 4.1.1 Native Schema.org

Properties: 
     None

Types:
      
     schema:PostalAddress

### 4.1.2 Ontology extensions (odta):

Properties:
      
     odta:addressDistrict

Enumeration:
     None

### 4.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186428719-a9b5d3f3-597f-48f1-8690-023158be473c.png)

### 4.3 Example JSON-LD of data
```json 
{
    "@graph": [{
      "@id": "http://onlim.com/entity/genID_7cf3d101-f246-43bf-b13a-cf4e8465cb1f",
      "@type": "schema:PostalAddress",
      "odta:addressDistrict": "Project 32",
      "ds:compliesWith": {
        "@id": "https://semantify.it/ds/UwNDemJG4"
      }
    }
  ],
  "@context": {
    "ds": "https://vocab.sti2.at/ds/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "schema": "https://schema.org/",
    "sh": "http://www.w3.org/ns/shacl#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "odta": "https://example-vocab.ex/",
    "rdfs:subClassOf": {
      "@id": "rdfs:subClassOf",
      "@type": "@id"
    },
    "schema:domainIncludes": {
      "@id": "schema:domainIncludes",
      "@type": "@id"
    },
    "schema:rangeIncludes": {
      "@id": "schema:rangeIncludes",
      "@type": "@id"
    },
    "brick": "https://brickschema.org/schema/Brick#",
    "csvw": "http://www.w3.org/ns/csvw#",
    "dc": "http://purl.org/dc/elements/1.1/",
    "dcam": "http://purl.org/dc/dcam/",
    "dcat": "http://www.w3.org/ns/dcat#",
    "dcmitype": "http://purl.org/dc/dcmitype/",
    "dcterms": "http://purl.org/dc/terms/",
    "doap": "http://usefulinc.com/ns/doap#",
    "foaf": "http://xmlns.com/foaf/0.1/",
    "odrl": "http://www.w3.org/ns/odrl/2/",
    "org": "http://www.w3.org/ns/org#",
    "owl": "http://www.w3.org/2002/07/owl#",
    "prof": "http://www.w3.org/ns/dx/prof/",
    "prov": "http://www.w3.org/ns/prov#",
    "qb": "http://purl.org/linked-data/cube#",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "sosa": "http://www.w3.org/ns/sosa/",
    "ssn": "http://www.w3.org/ns/ssn/",
    "time": "http://www.w3.org/2006/time#",
    "vann": "http://purl.org/vocab/vann/",
    "void": "http://rdfs.org/ns/void#"
  }
}
```

# 5 [RC] TouristAttraction #7

Link to Github: https://github.com/ODTA/ds/issues/7

### 5.1 Fact sheet:
### 5.1.1 Native Schema.org

Properties:

    schema:additionalType
    schema:additionalProperty
    schema:amenityFeature
    schema:containedInPlace
    schema:containsPlace
    schema:makesOffer
    schema:paymentAccepted
    schema:contactPoint
    schema:contactType
    schema:petsAllowed
    schema:photo
    schema:slogan
    schema:specialOpeningHoursSpecification
    schema:subjectOf
    schema:typicalAgeRange
    schema:hasOfferCatalog
    schema:url
    schema:roleName
    schema:maximumAttendeeCapacity

 
### 5.1.2 Ontology extensions (odta):

Properties:

    odta:architect
    odta:architecturalStyle
    odta:hasRuins
    odta:kindOfPOI
    odta:accessModality
    odta:numberOfLevels
    odta:numberOfStairs
    odta:pathCondition
    odta:undergroundDripActivity
    odta:undergroundHumidity
    odta:undergroundTemperature
    odta:focusedHealthIssues
    odta:naturalRemedy
    odta:treatmentModality
    odta:finnishSauna
    odta:steamBath
    odta:bathtubsAndShowers
    schema:hasOfferCatalog
    odta:transportationMode
    odta:relatedPerson
    odta:theme

 
Types:

    odta:CongressCenter
    odta:HealthResort
    odta:NatureAttraction
    odta:Sauna
    odta:EventVenue

 
Enumeration for odta:TransportationModeEnumeration:

    ByBus
    OnFoot
    ByBicycle
    ByCar
    ByCarriage
    ByBoat
    ByShip
    ByCanoe
    BySegway
    ByEScooter

### 5.2 Screenshots of data in BMS

LandmarksOrHistoricalBuilding

![Image](https://user-images.githubusercontent.com/59933743/186428966-cff299cb-25cd-480e-b40b-d4ee278c1aae.png)

CaveOrMine

![Image](https://user-images.githubusercontent.com/59933743/186429037-c695c8d5-f710-49fe-aa42-15389bcf5667.png)

CongressCenter

![Image](https://user-images.githubusercontent.com/59933743/186429101-ddf83286-68af-4cc8-bea0-185e48ed92ec.png)

HealthResort

![Image](https://user-images.githubusercontent.com/59933743/186429136-e431a503-6d66-4a1f-ac78-9b2836e457a6.png)

NatureAttraction

![Image](https://user-images.githubusercontent.com/59933743/186429182-710ed735-2960-46cc-a7ab-2af32a39e110.png)

Sauna

![Image](https://user-images.githubusercontent.com/59933743/186429230-557fa923-791e-433f-ae27-f403f191e395.png)

TechnicalTouristAttraction

![Image](https://user-images.githubusercontent.com/59933743/186429301-ced9bf09-846f-4d35-ad01-3a44bb5500a5.png)

PublicSwimmingPool

![Image](https://user-images.githubusercontent.com/59933743/186429338-eb37b63a-0a57-4570-919a-13a7f552efd7.png)

EventVenue

![Image](https://user-images.githubusercontent.com/59933743/186429386-511657c9-4204-47d9-97ee-4e0aa36a97ee.png)

TouristAttraction

![Image](https://user-images.githubusercontent.com/59933743/186429438-8995f69e-b13f-423c-abce-29e389701bd0.png)

TouristAttraction as MTE Place & LocalBusiness

![Image](https://user-images.githubusercontent.com/59933743/186429507-89bebd01-fe52-4186-a191-b75b788f63cf.png)

### 5.3 Example JSON-LD of data

 
LandmarksOrHistoricalBuilding
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_123a1938-9209-43e7-9297-009713c9445a",
            "@type": "schema:LandmarksOrHistoricalBuildings",
            "odta:architect": {
                "@id": "http://onlim.com/entity/genID_a3effa61-dc23-4bae-8bed-20d6559988fa",
                "@type": "schema:Person",
                "schema:name": "Max Muster"
            },
            "odta:architecturalStyle": "Secession",
            "odta:hasRuins": {
                "@type": "xsd:boolean",
                "@value": "true"
            },
            "schema:additionalProperty": {
                "@id": "http://onlim.com/entity/genID_5265e5ca-dd82-4146-8a1f-07632fd14264",
                "@type": "schema:PropertyValue",
                "schema:name": "Year of restauration",
                "schema:value": "1993"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/guaBlSkyH"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://example-vocab.ex/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
CaveOrMine
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_ce37c8dc-81d7-4777-9649-028fbe1c1ee3",
            "@type": "odta:CaveOrMine",
            "odta:accessModality": "accessModality 2",
            "odta:kindOfPOI": {
                "@id": "odta:CaveOrMineEnumerationPlaceholder"
            },
            "odta:numberOfLevels": {
                "@type": "xsd:integer",
                "@value": "12"
            },
            "odta:numberOfStairs": {
                "@type": "xsd:integer",
                "@value": "27"
            },
            "odta:pathCondition": "good",
            "odta:undergroundTemperature": {
                "@id": "http://onlim.com/entity/genID_963a30ec-ece1-429f-9fd0-3652b090136f",
                "@type": "schema:QuantitativeValue",
                "schema:name": "Celsius",
                "schema:value": "17"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/Ti_PjxjAl"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
CongressCenter
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_a816f1e4-839c-45e5-8c8b-118b667bb091",
            "@type": "odta:CongressCenter",
            "odta:kindOfPOI": {
                "@id": "odta:CongressCenterEnumerationPlaceholder"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/Wfk11lXlr"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
``` 
HealthResort
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_7999feb1-8df9-46e0-beba-5817367709d9",
            "@type": "odta:HealthResort",
            "odta:focusedHealthIssues": "focusedHealthIssues 1",
            "odta:kindOfPOI": {
                "@id": "odta:HealthResortEnumerationPlaceholder"
            },
            "odta:naturalRemedy": "naturalRemedy 1",
            "odta:treatmentModality": "treatmentModality 1",
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/NZhbC_tHS"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
NatureAttraction
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_049451d6-4676-4733-b12a-2e3499a57ec6",
            "@type": "odta:NatureAttraction",
            "odta:kindOfPOI": {
                "@id": "odta:NatureAttractionEnumerationPlaceholder"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/I4hdRYk1B"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
Sauna
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_113ff202-fd48-4a8d-93c3-aafc99756b8f",
            "@type": "odta:Sauna",
            "odta:bathtubsAndShowers": "bathtubsAndShowers 23",
            "odta:finnishSauna": "finnishSauna 1",
            "odta:kindOfPOI": {
                "@id": "odta:SaunaEnumerationPlaceholder"
            },
            "odta:steamBath": "steamBath 1",
            "schema:hasOfferCatalog": {
                "@id": "http://onlim.com/entity/genID_50664843-a519-4598-b820-739f89d983e1",
                "@type": "schema:OfferCatalog",
                "schema:name": "Perfect catalog"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/cxxiy3Cvv"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
TechnicalTouristAttraction
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_84279c7d-cc70-4a20-b86f-5bdbe62dc68c",
            "@type": "odta:TechnicalTouristAttraction",
            "schema:additionalType": {
                "@type": "xsd:anyURI",
                "@value": "http://stravelandtourism.weebly.com/visitor-attractions.html"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/PCD34n4UZ"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://example-vocab.ex/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
PublicSwimmingPool
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_4cecaca3-0678-4180-8b81-64dcea8c92f5",
            "@type": "schema:PublicSwimmingPool",
            "odta:kindOfPOI": {
                "@id": "odta:PublicSwimmingPoolEnumerationPlaceholder"
            },
            "schema:amenityFeature": {
                "@id": "http://onlim.com/entity/genID_dbbbc472-889a-4deb-9443-258b0f0b5561",
                "@type": "schema:LocationFeatureSpecification",
                "schema:name": "Vienna",
                "schema:value": "23"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/ovzm_dJ-t"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
``` 

EventVenue
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_f9f5d09d-7674-4157-9fcf-5de52c8a1b1b",
            "@type": "schema:EventVenue",
            "odta:kindOfPOI": {
                "@id": "odta:EventVenueEnumerationPlaceholder"
            },
            "schema:additionalProperty": {
                "@id": "http://onlim.com/entity/genID_334b9ef8-b41d-41a8-8fc4-203a7b4e3993",
                "@type": "schema:PropertyValue",
                "schema:name": "Forcasted temperature",
                "schema:value": "33"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/DNaXQ6Aqe"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```

TouristAttraction
```json  
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_fd764d1b-d226-445e-8c89-df8435d345eb",
            "@type": "schema:TouristAttraction",
            "odta:relatedPerson": {
                "@id": "http://onlim.com/entity/genID_2fa028a4-7483-4d3d-81f1-9b0a22a98cad",
                "@type": "schema:Person",
                "schema:name": "Max Maximilius"
            },
            "schema:amenityFeature": {
                "@id": "http://onlim.com/entity/genID_8970a7ff-811a-41a4-a332-0d375a78fb46",
                "@type": "schema:LocationFeatureSpecification",
                "schema:name": "City",
                "schema:value": "Vienna"
            },
            "schema:containsPlace": {
                "@id": "http://onlim.com/entity/genID_3ed6fc5f-73ec-4d86-9853-86bf4d671336",
                "@type": "schema:Place",
                "schema:name": "Vienna"
            },
            "schema:maximumAttendeeCapacity": {
                "@type": "xsd:integer",
                "@value": "7"
            },
            "schema:petsAllowed": "Yes",
            "schema:photo": {
                "@id": "http://onlim.com/entity/genID_c4543f43-2947-47e2-95bc-3c6af5bc35e1",
                "@type": "schema:Photograph",
                "schema:name": "Tommy a.k.a image"
            },
            "schema:subjectOf": {
                "@id": "http://onlim.com/entity/genID_05cf3b97-84ec-4847-9999-f2d51fc9e21c",
                "@type": "schema:Event",
                "schema:name": "New event"
            },
            "schema:typicalAgeRange": "18-35",
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/CabI68ZJN"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://example-vocab.ex/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```

TouristAttraction as MTE Place & LocalBusiness
```json  
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_4c603e98-c51c-46cf-bd66-992245f76672",
            "@type": [
                "schema:TouristAttraction",
                "schema:LocalBusiness"
            ],
            "schema:amenityFeature": {
                "@id": "http://onlim.com/entity/genID_47840b8c-3e9c-49d7-88a5-ec3ca142cb4d",
                "@type": "schema:LocationFeatureSpecification",
                "schema:name": "City",
                "schema:value": "Vienna"
            },
            "schema:containsPlace": {
                "@id": "http://onlim.com/entity/genID_1c423a5b-2291-448c-8d91-4325f9746069",
                "@type": "schema:Place",
                "schema:name": "Vienna"
            },
            "schema:makesOffer": {
                "@id": "http://onlim.com/entity/genID_aa05969f-c66b-49bb-8fd7-0fcb98defcbd",
                "@type": "schema:Offer",
                "schema:name": "Best offer"
            },
            "schema:maximumAttendeeCapacity": {
                "@type": "xsd:integer",
                "@value": "15"
            },
            "schema:paymentAccepted": "Cash and cards",
            "schema:petsAllowed": "Yes",
            "schema:slogan": "Yes we IMAGinE",
            "schema:subjectOf": {
                "@id": "http://onlim.com/entity/genID_f091b753-c6fc-4c70-8647-fe51f1176e5c",
                "@type": "schema:Event",
                "schema:name": "The very new event"
            },
            "schema:typicalAgeRange": "18-65",
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/Qb2vaHx80"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://example-vocab.ex/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
# 6 [RC] TouristTrip #8

Link to Github: https://github.com/ODTA/ds/issues/8
 
### 6.1 Fact sheet:
### 6.1.1 Native Schema.org

Properties:

    schema:offers
    schema:advanceBookingRequirement

Types:
     
    None
 
### 6.1.2 Ontology extensions (odta):

Properties:

    odta:accessibilityFeature
    odta:guideSpecification
    odta:guidanceSupport
    odta:inLanguage
    odta:theme
    odta:transportationMode


Enumeration for TouristTripGuidenceEnumeration:

    Guided
    NotGuided
    SelfGuided

 
Enumeration for TouristTripGuidenceSupportEnumeration:

    TourGuide
    Audioguide
    Booklet

 
Enumeration for TranportationModeEnumeration:

    ByBus
    OnFoot
    ByBicycle
    ByCar
    ByCarriage
    ByBoat
    ByShip
    ByCanoe
    BySegway
    ByEScooter

### 6.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186429874-5722e08e-20e9-4d86-8e89-dc51f1d197ac.png)


### 6.3 Example JSON-LD of data
```json  
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_6f5db5ae-d663-46ff-9eca-766893d98712",
            "@type": [
                "schema:Event",
                "schema:TouristTrip"
            ],
            "odta:guideSpecification": {
                "@id": "odta:TouristTripGuidanceEnumerationGuided"
            },
            "odta:theme": {
                "@id": "odta:EventThemeEnumerationPlaceholder"
            },
            "odta:transportationMode": {
                "@id": "odta:TransportationModeEnumerationByBus"
            },
            "schema:accessibilityFeature": {
                "@id": "http://onlim.com/entity/genID_4e2a48de-b7c6-46e4-a9fe-e6d944f699e6",
                "@type": "schema:LocationFeatureSpecification",
                "schema:name": "LFS Name"
            },
            "schema:offers": {
                "@id": "http://onlim.com/entity/genID_d14b888c-46d2-44d1-a219-dc0a98af21c2",
                "@type": "schema:Offer",
                "schema:advanceBookingRequirement": {
                    "@id": "http://onlim.com/entity/genID_4dc9ddd0-ab6b-4ba1-a758-8c561180c836",
                    "@type": "schema:QuantitativeValue",
                    "schema:name": "Best offer"
                }
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/cxCP_hQ94"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/",
        "rdfs:subClassOf": {
            "@id": "rdfs:subClassOf",
            "@type": "@id"
        },
        "schema:domainIncludes": {
            "@id": "schema:domainIncludes",
            "@type": "@id"
        },
        "schema:rangeIncludes": {
            "@id": "schema:rangeIncludes",
            "@type": "@id"
        },
        "brick": "https://brickschema.org/schema/Brick#",
        "csvw": "http://www.w3.org/ns/csvw#",
        "dc": "http://purl.org/dc/elements/1.1/",
        "dcam": "http://purl.org/dc/dcam/",
        "dcat": "http://www.w3.org/ns/dcat#",
        "dcmitype": "http://purl.org/dc/dcmitype/",
        "dcterms": "http://purl.org/dc/terms/",
        "doap": "http://usefulinc.com/ns/doap#",
        "foaf": "http://xmlns.com/foaf/0.1/",
        "odrl": "http://www.w3.org/ns/odrl/2/",
        "org": "http://www.w3.org/ns/org#",
        "owl": "http://www.w3.org/2002/07/owl#",
        "prof": "http://www.w3.org/ns/dx/prof/",
        "prov": "http://www.w3.org/ns/prov#",
        "qb": "http://purl.org/linked-data/cube#",
        "skos": "http://www.w3.org/2004/02/skos/core#",
        "sosa": "http://www.w3.org/ns/sosa/",
        "ssn": "http://www.w3.org/ns/ssn/",
        "time": "http://www.w3.org/2006/time#",
        "vann": "http://purl.org/vocab/vann/",
        "void": "http://rdfs.org/ns/void#"
    }
}
```
 
# 7 [RC] City #9

Link to Github: https://github.com/ODTA/ds/issues/9

### 7.1 Fact sheet:

### 7.1.1 Native Schema.org

Properties:

    schema:additionalProperty
    schema:address
    schema:alternateName
    schema:containsPlace
    schema:description
    schema:event
    schema:geo
    schema:hasMap
    schema:identifier
    schema:image
    schema:mainEntityOfPage
    schema:name
    schema:sameAs
    schema:sdLicense
    schema:slogan
    schema:tourBookingPage
    schema:url

Types:
    None

### 7.1.2 Ontology extensions (odta):

Properties:
    None

Enumeration for:
    None

### 7.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186430090-c486bf73-fe21-43fb-8981-86ae61cc7801.png)
 
### 7.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_5b655dc7-d439-41c2-90b4-3c022656f365",
            "@type": "schema:City",
            "schema:address": {
                "@id": "http://onlim.com/entity/genID_c36498ac-707e-4d87-88a7-82b0914ae510",
                "@type": "schema:PostalAddress",
                "schema:addressCountry": "Austria",
                "schema:addressLocality": "Vienna",
                "schema:addressRegion": "Vienna",
                "schema:postalCode": "1010",
                "schema:streetAddress": "Walfischgasse 5/4"
            },
            "schema:description": "Our Vienna bus tours provide the perfect introduction to the city and the best photo opportunities of iconic landmarks from the top deck",
            "schema:hasMap": {
                "@type": "xsd:anyURI",
                "@value": "https://www.google.at/maps/place/Walfischgasse+5/4,+A,+1010+Wien/@48.2035957,16.3709974,17z/data=!3m1!4b1!4m5!3m4!1s0x476d079c4453fee7:0x284b8e8bbeef3517!8m2!3d48.2035957!4d16.3709974"
            },
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://d3iso9mq9tb10q.cloudfront.net/citylandingherocomp/image/Big-Bus-Tours_Vienna_by_Museum_of_Fine_Arts_desktop_2.jpg"
            },
            "schema:name": "The City of Vienna",
            "schema:sdLicense": {
                "@type": "xsd:anyURI",
                "@value": "https://creativecommons.org/licenses/by/4.0/"
            },
            "schema:slogan": "The best tour in Vienna",
            "schema:tourBookingPage": {
                "@type": "xsd:anyURI",
                "@value": "https://www.bigbustours.com/en/vienna/vienna-bus-tours"
            },
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.bigbustours.com/en/vienna/vienna-bus-tours"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/c0hPHrBj4"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
```
 
# 8 [RC] FoodEstablishment #10

Link to Github: https://github.com/ODTA/ds/issues/10

### 8.1 Fact sheet:

### 8.1.1 Native Schema.org

Properties:

    schema:acceptsReservations
    schema:address
    schema:aggregateRating
    schema:contactPoint
    schema:currenciesAccepted
    schema:description
    schema:email
    schema:faxNumber
    schema:founder
    schema:foundingDate
    schema:geo
    schema:hasMap
    schema:hasMenu
    schema:identifier
    schema:image
    schema:name
    schema:openingHoursSpecification
    schema:priceRange
    schema:review
    schema:sameAs
    schema:sdLicense
    schema:servesCuisine
    schema:smokingAllowed
    schema:starRating
    schema:telephone
    schema:url

Types:
    None
 
### 8.1.2 Ontology extensions (odta):

Properties:
    None

Enumeration for:
    None

### 8.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186430285-e27c60d1-2ee1-4330-8065-f96ef07a6b47.png)
 
### 8.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_a269bcb5-17d9-4bd8-b953-9c593fc3caa4",
            "@type": "schema:FoodEstablishment",
            "schema:acceptsReservations": "Yes",
            "schema:address": {
                "@id": "http://onlim.com/entity/genID_9838ba8c-0458-4ba9-92cd-4cc682e5df93",
                "@type": "schema:PostalAddress",
                "schema:addressCountry": "Deutschland",
                "schema:addressLocality": "München",
                "schema:postalCode": "80807",
                "schema:streetAddress": "Otl-Aicher-Str. 60"
            },
            "schema:currenciesAccepted": "EUR",
            "schema:description": "In der L’Osteria geht die Türe auf und schon fühlt man sich wie in einer typisch italienischen Osteria: Hier kommen Menschen – Familien, Freunde, Pärchen, Jung und Alt – zusammen, um gut zu essen. Es ist ein bisschen laut, lebhaft und über allem schwebt der köstliche Duft der echten italienischen Küche. Ein offener, herzlicher Ort, an dem man so sein darf, wie man ist und sich wie zu Hause fühlt.",
            "schema:email": "office@losteria.de",
            "schema:geo": {
                "@id": "http://onlim.com/entity/genID_19c1a054-3932-4715-84db-745e36c707e2",
                "@type": "schema:GeoCoordinates",
                "schema:latitude": {
                    "@type": "xsd:double",
                    "@value": "48.1838775"
                },
                "schema:longitude": {
                    "@type": "xsd:double",
                    "@value": "11.5865617"
                }
            },
            "schema:hasMenu": {
                "@id": "http://onlim.com/entity/genID_a0ef0eac-5843-45cd-b2f5-0af0b7b55d3d",
                "@type": "schema:Menu",
                "schema:description": "Lust auf etwas ganz Besonderes? Dann bist du hier genau richtig. Im monatlichen Wechsel überrascht dich unser Menu della Casa mit ausgewählten, saisonal inspirierten, kulinarischen Kreationen. Typisch L’Osteria bereiten unsere Köche diese, wie immer, mit ganz viel amore und frisch für dich zu.\nEgal, wann du kommst – unsere Freude auf dich ist mindestens so riesig wie unsere Portionen.",
                "schema:hasMenuSection": {
                    "@id": "http://onlim.com/entity/genID_8fb88459-8563-4606-865d-741112eec80e",
                    "@type": "schema:MenuSection",
                    "schema:hasMenuSection": {
                        "@id": "http://onlim.com/entity/genID_d02f3672-4697-47d0-af5d-fd213f77f25e",
                        "@type": "schema:MenuSection",
                        "schema:description": "Am liebsten leckere, herrlich frische Antipasti. Diese Köstlichkeiten bereiten wir bei L’Osteria übrigens jeden Morgen mit viel Liebe selbst zu. Anders gesagt: Von Aubergine bis Zucchini wird geschnitten und gegrillt, was das Zeug hält. In der Vitrine unserer CUCINA kannst du dir einen Überblick verschaffen, was wir heute für dich vorbereitet haben – oder du liest einfach hier online, bzw. in unserer Speisenkarte vor Ort nach.",
                        "schema:hasMenuItem": {
                            "@id": "http://onlim.com/entity/genID_73e2017c-d284-4002-8847-2f6fe8228ad2",
                            "@type": "schema:MenuItem",
                            "schema:name": "Antipasti",
                            "schema:nutrition": {
                                "@id": "http://onlim.com/entity/genID_6981ef8c-e60d-4a01-8495-c328cbe66770",
                                "@type": "schema:NutritionInformation",
                                "schema:calories": {
                                    "@id": "http://onlim.com/entity/genID_f7805858-a726-4d8d-abb9-7163b55d577c",
                                    "@type": "schema:Energy",
                                    "schema:description": "1000"
                                },
                                "schema:servingSize": "Big"
                            },
                            "schema:offers": {
                                "@id": "http://onlim.com/entity/genID_0f71f23d-a7ed-4f70-93b9-12f99a57d57f",
                                "@type": "schema:Offer",
                                "schema:price": {
                                    "@type": "xsd:double",
                                    "@value": "10"
                                },
                                "schema:priceCurrency": "EURO"
                            }
                        },
                        "schema:image": {
                            "@type": "xsd:anyURI",
                            "@value": "https://losteria.net/fileadmin/_processed_/2/d/csm_losteria-antipasti_c5f5254b52.jpg"
                        },
                        "schema:name": "Antipasti"
                    }
                },
                "schema:inLanguage": "Deutsch, English"
            },
            "schema:logo": {
                "@id": "http://onlim.com/entity/genID_8df72e1e-7c2b-4ebf-8632-758a261d42cb",
                "@type": "schema:ImageObject",
                "schema:contentUrl": {
                    "@type": "xsd:anyURI",
                    "@value": "https://losteria.net/typo3conf/ext/losteria/Resources/Public/img/2x/losteria_logo_2x.png"
                }
            },
            "schema:name": "L'Osteria",
            "schema:openingHoursSpecification": {
                "@id": "http://onlim.com/entity/genID_1b0f36a4-7816-409d-983b-b8c66b81287c",
                "@type": "schema:OpeningHoursSpecification",
                "schema:closes": {
                    "@type": "xsd:time",
                    "@value": "23:59:00"
                },
                "schema:dayOfWeek": [
                    {
                        "@id": "schema:Saturday"
                    },
                    {
                        "@id": "schema:Sunday"
                    },
                    {
                        "@id": "schema:Wednesday"
                    },
                    {
                        "@id": "schema:Friday"
                    },
                    {
                        "@id": "schema:Thursday"
                    },
                    {
                        "@id": "schema:Tuesday"
                    },
                    {
                        "@id": "schema:Monday"
                    }
                ],
                "schema:opens": {
                    "@type": "xsd:time",
                    "@value": "08:00:00"
                }
            },
            "schema:priceRange": "5-35 EUR",
            "schema:servesCuisine": "Italian",
            "schema:smokingAllowed": {
                "@type": "xsd:boolean",
                "@value": "false"
            },
            "schema:telephone": "+49 (0) 89/389 89 89 0",
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://losteria.net/at/"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/gme6FjdcK"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
```
 
# 9 [RC] LodgingBusiness #11

Link to Github: https://github.com/ODTA/ds/issues/11

### 9.1 Fact sheet:
### 9.1.1 Native Schema.org

Properties:

    schema:address
    schema:aggregateRating
    schema:availableLanguage
    schema:checkinTime
    schema:checkoutTime
    schema:contactPoint
    schema:containsPlace
    schema:currenciesAccepted
    schema:department
    schema:description
    schema:email
    schema:faxNumber
    schema:founder
    schema:foundingDate
    schema:geo
    schema:hasMap
    schema:identifier
    schema:image
    schema:makesOffer
    schema:name
    schema:openingHoursSpecification
    schema:paymentAccepted
    schema:petsAllowed
    schema:photo
    schema:priceRange
    schema:review
    schema:sameAs
    schema:sdLicense
    schema:starRating
    schema:telephone
    schema:url

Types:
    None
 
### 9.1.2 Ontology extensions (odta):

Properties:
    None

Enumeration for:
    None

### 9.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186430425-9bb831ec-07fa-406d-969e-a47569a74a72.png)

### 9.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_2edb9189-9adf-481c-8823-3f3575e4fbea",
            "@type": "schema:LodgingBusiness",
            "schema:address": {
                "@id": "http://onlim.com/entity/genID_aeba63c4-881a-445e-a7c6-bda50328f3a2",
                "@type": "schema:PostalAddress",
                "schema:addressCountry": "Österreich",
                "schema:addressLocality": "Wien",
                "schema:postalCode": "1100",
                "schema:streetAddress": "Sonnwendgasse 11"
            },
            "schema:availableLanguage": {
                "@id": "http://onlim.com/entity/genID_2ed3da9e-472d-486a-a91f-01086b5fed49",
                "@type": "schema:Language",
                "schema:name": "Deutsch, Englisch"
            },
            "schema:checkinTime": {
                "@type": "xsd:dateTime",
                "@value": "2022-01-01T15:00:00"
            },
            "schema:checkoutTime": {
                "@type": "xsd:dateTime",
                "@value": "2022-01-01T10:00:00"
            },
            "schema:currenciesAccepted": "EUR",
            "schema:description": "The a&o Wien Hauptbahnhof offers modern furnished rooms in various categories. The usual a&o standard promises our guests spacious single, double and practical multi-bed rooms with 4 or 6 beds. With its ideal location, close to the Belvedere Palace at the main station, our hotel is perfect for an exciting city break. In good weather you should enjoy the Vienna skyline from our roof terrace!",
            "schema:email": "feedback@aohostels.com",
            "schema:geo": {
                "@id": "http://onlim.com/entity/genID_1f751abb-79d8-4afb-8a9a-06d10d900da2",
                "@type": "schema:GeoCoordinates",
                "schema:latitude": {
                    "@type": "xsd:double",
                    "@value": "48.182878"
                },
                "schema:longitude": {
                    "@type": "xsd:double",
                    "@value": "16.3786342"
                }
            },
            "schema:hasMap": {
                "@type": "xsd:anyURI",
                "@value": "https://www.google.at/maps/place/Sonnwendgasse+11,+1100+Wien/@48.182878,16.3786342,17z/data=!3m1!4b1!4m5!3m4!1s0x476da9da12aca7f9:0x30443d9c29c177cb!8m2!3d48.182878!4d16.3786342"
            },
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://cdn.aohostels.com/img/house/header/webp/26.webp"
            },
            "schema:name": "a&o Wien Hauptbahnhof",
            "schema:openingHoursSpecification": {
                "@id": "http://onlim.com/entity/genID_57906218-4b67-46cf-ad56-0e6ebd72e6ea",
                "@type": "schema:OpeningHoursSpecification",
                "schema:closes": {
                    "@type": "xsd:time",
                    "@value": "24:00:00"
                },
                "schema:dayOfWeek": [
                    {
                        "@id": "schema:Saturday"
                    },
                    {
                        "@id": "schema:Sunday"
                    },
                    {
                        "@id": "schema:Wednesday"
                    },
                    {
                        "@id": "schema:Friday"
                    },
                    {
                        "@id": "schema:Thursday"
                    },
                    {
                        "@id": "schema:Tuesday"
                    },
                    {
                        "@id": "schema:Monday"
                    }
                ],
                "schema:opens": {
                    "@type": "xsd:time",
                    "@value": "00:00:00"
                }
            },
            "schema:petsAllowed": "Nicht erlaubt",
            "schema:priceRange": "15-100 EUR",
            "schema:sdLicense": {
                "@type": "xsd:anyURI",
                "@value": "https://creativecommons.org/licenses/by/4.0/"
            },
            "schema:starRating": {
                "@id": "http://onlim.com/entity/genID_7798643b-354d-4bd9-980f-077e39d03fd4",
                "@type": "schema:Rating",
                "schema:bestRating": {
                    "@type": "xsd:double",
                    "@value": "10"
                },
                "schema:description": "-",
                "schema:ratingValue": {
                    "@type": "xsd:double",
                    "@value": "8"
                },
                "schema:url": {
                    "@type": "xsd:anyURI",
                    "@value": "https://www.aohostels.com/at/wien/wien-hauptbahnhof/"
                },
                "schema:worstRating": {
                    "@type": "xsd:double",
                    "@value": "1"
                }
            },
            "schema:telephone": "+43 1 602 0617 3800",
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.aohostels.com/at/wien/wien-hauptbahnhof/"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/1ygSIMu-J"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
```
 
# 10 [RC] Offer #12

Link to Github: https://github.com/ODTA/ds/issues/12

### 10.1 Fact sheet:
### 10.1.1 Native Schema.org

Properties:

    schema:availability
    schema:availabilityEnds
    schema:availabilityStarts
    schema:availableAtOrFrom
    schema:description
    schema:identifier
    schema:image
    schema:itemOffered
    schema:mainEntityOfPage
    schema:name
    schema:priceSpecification
    schema:sameAs
    schema:sdLicense
    schema:url
    schema:validFrom
    schema:validThrough

Types:
    None
 
### 10.1.2 Ontology extensions (odta):

Properties:
    None

Enumeration for:
    None

### 10.2 Screenshot of data in BMS 

![Image](https://user-images.githubusercontent.com/59933743/186430565-f8b9074a-fccd-46ba-9235-534264d121da.png)

### 10.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_db379deb-2771-41b5-a5ae-ddde492beffb",
            "@type": "schema:Offer",
            "schema:availability": {
                "@id": "schema:InStock"
            },
            "schema:description": "Es beginnt nicht beim Brot. Und nicht bei uns. Es beginnt nicht bei der Frage, ob Hand oder Maschine. Es beginnt nicht beim Ofen, nicht beim Rezept und nicht beim Sauerteig. Es beginnt woanders. Es beginnt dort, wo die Angst aufhört. Bei der Bäuerin, die plötzlich stehen bleibt. Die am Feld steht und fragt: Was ist Wachstum?",
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://thumbor.apps.unitecms.io/unsafe/2560x1440/https:/sos-at-vie-1.exo.io/oefferl-prod/6130c97770fe7/_dsf0705.jpg"
            },
            "schema:itemOffered": {
                "@id": "http://onlim.com/entity/genID_19e40419-f0fe-4bcd-a53c-46f2d1656772",
                "@type": "schema:Service",
                "schema:description": "Als wir begonnen haben, haben wir einfach mal alles in Frage gestellt. Warum muss man Dinge so machen? Warum nicht ganz anders? Wer alles hinterfragt, muss am Boden der Tatsachen beginnen. Auf welchem Grund wächst das Getreide für unser Brot? Deshalb ist Bio für uns selbstverständlich und die Basis von allem, was wir tun.",
                "schema:image": {
                    "@type": "xsd:anyURI",
                    "@value": "https://www.oefferl.bio/de/brot"
                },
                "schema:name": "Brote mit Charakter",
                "schema:provider": {
                    "@id": "http://onlim.com/entity/genID_01688328-4683-4854-83ea-b0a5a9f81468",
                    "@type": "schema:Organization",
                    "schema:name": "Brot",
                    "schema:url": {
                        "@type": "xsd:anyURI",
                        "@value": "https://www.oefferl.bio/de/brot"
                    }
                },
                "schema:serviceOutput": {
                    "@id": "http://onlim.com/entity/genID_3f2f7964-4dcc-4356-9c85-27c6344b44ab",
                    "@type": "schema:Thing",
                    "schema:name": "Brotprodukte"
                },
                "schema:serviceType": "Bäckerei",
                "schema:url": {
                    "@type": "xsd:anyURI",
                    "@value": "https://www.oefferl.bio/de/brot"
                }
            },
            "schema:name": "Öfferl",
            "schema:price": {
                "@type": "xsd:double",
                "@value": "10"
            },
            "schema:priceCurrency": "EUR",
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.oefferl.bio/"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/SPAVch5-h"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
```
 
# 11 [RC] POI #13

Link to Github: https://github.com/ODTA/ds/issues/13
 
### 11.1 Fact sheet:
### 11.1.1 Native Schema.org

Properties:

    schema:additionalProperty
    schema:additionalType
    schema:address
    schema:description
    schema:event
    schema:faxNumber
    schema:geo
    schema:hasMap
    schema:identifier
    schema:image
    schema:isAccessibleForFree
    schema:maximumAttendeeCapacity
    schema:name
    schema:openingHoursSpecification
    schema:publicAccess
    schema:sameAs
    schema:sdLicense
    schema:smokingAllowed
    schema:telephone
    schema:url

Types:
    None
 
### 11.1.2 Ontology extensions (odta):

Properties:
    None

Enumeration for:
    None

### 11.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186430683-24eb5268-13a7-4256-b71e-ff61a43b55d0.png)
 
### 11.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_2834c7bb-af8b-472d-8e92-ee5126a65158",
            "@type": "odta:PointOfInterest",
            "schema:address": {
                "@id": "http://onlim.com/entity/genID_4827a06c-da0f-419f-a9d4-88734c3da646",
                "@type": "schema:PostalAddress",
                "schema:addressCountry": "Austria",
                "schema:addressLocality": "Vienna",
                "schema:addressRegion": "Vienna",
                "schema:postalCode": "1010",
                "schema:streetAddress": "Stephansplatz 3"
            },
            "schema:description": "St. Stephen's Cathedral is the mother church of the Roman Catholic Archdiocese of Vienna and the seat of the Archbishop of Vienna, Christoph Cardinal Schönborn, OP. The current Romanesque and Gothic form of the cathedral, seen today in the Stephansplatz, was largely initiated by Duke Rudolf IV and stands on the ruins of two earlier churches, the first a parish church consecrated in 1147. The most important religious building in Vienna, St. Stephen's Cathedral has borne witness to many important events in Habsburg and Austrian history and has, with its multi-coloured tile roof, become one of the city's most recognizable symbols",
            "schema:faxNumber": "+43 (0)1 / 51552 - 3164",
            "schema:geo": {
                "@id": "http://onlim.com/entity/genID_d20ba73c-d6b9-480c-9ee9-5dad4e408f81",
                "@type": "schema:GeoCoordinates",
                "schema:latitude": {
                    "@type": "xsd:double",
                    "@value": "48.2085"
                },
                "schema:longitude": {
                    "@type": "xsd:double",
                    "@value": "16.373"
                }
            },
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://upload.wikimedia.org/wikipedia/commons/d/dd/Wien_-_Stephansdom_(1).JPG"
            },
            "schema:isAccessibleForFree": {
                "@type": "xsd:boolean",
                "@value": "true"
            },
            "schema:maximumAttendeeCapacity": {
                "@type": "xsd:integer",
                "@value": "200"
            },
            "schema:name": "St. Stephen's Cathedral",
            "schema:openingHoursSpecification": {
                "@id": "http://onlim.com/entity/genID_3de9781f-a6e4-42a2-beb4-19e0d16faa60",
                "@type": "schema:OpeningHoursSpecification",
                "schema:closes": {
                    "@type": "xsd:time",
                    "@value": "23:00:00"
                },
                "schema:dayOfWeek": [
                    {
                        "@id": "schema:Saturday"
                    },
                    {
                        "@id": "schema:Sunday"
                    },
                    {
                        "@id": "schema:Wednesday"
                    },
                    {
                        "@id": "schema:Friday"
                    },
                    {
                        "@id": "schema:Thursday"
                    },
                    {
                        "@id": "schema:Tuesday"
                    },
                    {
                        "@id": "schema:Monday"
                    }
                ],
                "schema:opens": {
                    "@type": "xsd:time",
                    "@value": "08:00:00"
                }
            },
            "schema:publicAccess": {
                "@type": "xsd:boolean",
                "@value": "true"
            },
            "schema:smokingAllowed": {
                "@type": "xsd:boolean",
                "@value": "false"
            },
            "schema:telephone": "+43 (0)1 / 51552 - 3767",
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.stephanskirche.at/index.php"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/Vcw4gpF9s"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/"
    }
}
```
 
# 12 [RC] Trail #14

Link to Github: https://github.com/ODTA/ds/issues/3

### 12.1 Fact sheet:
### 12.1.1 Native Schema.org

Properties:

    schema:additionalProperty
    schema:address
    schema:aggregateRating
    schema:containedInPlace
    schema:containsPlace
    schema:description
    schema:geo
    schema:hasMap
    schema:identifier
    schema:image
    schema:name
    schema:potentialAction
    schema:sameAs
    schema:sdLicense
    schema:url

Types:
    None
 
### 12.1.2 Ontology extensions (odta):

Properties:

    odta:Trail
    odta:endLocation
    odta:startLocation
    odta:typeOfTrail
    odta:wayPoint

Enumeration for:
    None

### 12.2 Screenshot of data in BMS
 
![Image](https://user-images.githubusercontent.com/59933743/186430807-fd14767e-7552-4b63-9b98-2a12f8d19ae3.png)

### 12.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_f02a13bc-c3d8-4b45-92be-c51d6b2a8eed",
            "@type": "odta:Trail",
            "odta:endLocation": {
                "@id": "http://onlim.com/entity/genID_6e9668a8-5d4d-45fd-9bb4-ca8895ce0300",
                "@type": "schema:Place",
                "schema:name": "Schneeberg Gipfel"
            },
            "odta:startLocation": {
                "@id": "http://onlim.com/entity/genID_9ea2ec25-d23b-4f7b-8727-43a7300bc594",
                "@type": "schema:Place",
                "schema:name": "Puchberg am Schneeberg"
            },
            "odta:typeOfTrail": {
                "@language": "en",
                "@value": "Hiking"
            },
            "schema:description": "Wandern\n\nEinfach in Bewegung sein und die Natur entdecken - mit mehr als 80 km Wanderwegen und Alpinsteigen zählt Puchberg zu einem der schönsten Wandergebiete Niederösterreichs. Der Wanderlust sind keine Grenzen gesetzt. Der herrliche Panoramablick in den Talkessel Puchbergs und bis hin zum Neusiedlersee entführt Sie aus dem Alltag.\n\nDer Bergbahnhof Hochschneeberg - ist ein idealer Ausgangspunkt für die vielen wunderschönen Wanderungen auf und um den Schneeberg!\n\nGenießen Sie die Ruhe, wenn Sie durch die herrliche Landschaft wandern und erfreuen Sie sich an den blühenden Gebirgsblumen. Hin und wieder kreuzen auch Gämse, Steinböcke oder Rotwild Ihre Wanderroute.",
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://www.schneebergbahn.at/images/j6cgjgccbyo-/unterwegs-im-paradies-der-blicke.webp"
            },
            "schema:name": "Wandern am Schneeberg",
            "schema:sdLicense": {
                "@type": "xsd:anyURI",
                "@value": "https://creativecommons.org/licenses/by/4.0/"
            },
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://www.schneebergbahn.at/wanderwege"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/5cIVs0k-I"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#",
        "odta": "https://odta.io/voc/"
    }
}
```

# 13 [RC] Event #15

Link to Github: https://github.com/ODTA/ds/issues/3

### 13.1 Fact sheet:
### 13.1.1 Native Schema.org

Properties:

    schema:additionalType
    schema:audience
    schema:contributor
    schema:description
    schema:doorTime
    schema:duration
    schema:endDate
    schema:eventAttendanceMode
    schema:eventSchedule
    schema:eventStatus
    schema:identifier
    schema:image
    schema:inLanguage
    schema:isAccessibleForFree
    schema:location
    schema:name
    schema:offers
    schema:organizer
    schema:performer
    schema:potentialAction
    schema:previousStartDate
    schema:review
    schema:sameAs
    schema:sponsor
    schema:startDate
    schema:subEvent
    schema:superEvent
    schema:typicalAgeRange
    schema:url

### 13.1.2 Ontology extensions (schema):

Properties:

    schema:sdLicense

### 13.2 Screenshot of data in BMS

![Image](https://user-images.githubusercontent.com/59933743/186430967-03a07167-b68f-43c3-aa3e-9b6e4eee4b5e.png)

### 13.3 Example JSON-LD of data
```json 
{
    "@graph": [
        {
            "@id": "http://onlim.com/entity/genID_42a9698b-73ee-4f0c-838c-8600d98b1df5",
            "@type": "schema:Event",
            "schema:description": "Zwischen 2. Juli und 4. September 2022 entsteht im Herzen Wiens wieder Europas größtes Kultur- und Kulinarik-Festival.\nFreuen Sie sich auf einen unbeschwert sommerlichen Event, der höchste kulinarische Genüsse mit nie dagewesenen musikalischen Highlights verbindet!",
            "schema:endDate": {
                "@type": "xsd:dateTime",
                "@value": "2022-09-04T00:00:00"
            },
            "schema:image": {
                "@type": "xsd:anyURI",
                "@value": "https://filmfestival-rathausplatz.at/wp-content/uploads/sites/6/2020/06/Film-Festival-2019-Montage-2022-cstadtwienmarketing_Johannes-Wiedl_frischgruen_goldgelb-scaled.jpg"
            },
            "schema:inLanguage": "Deutsch",
            "schema:location": {
                "@id": "http://onlim.com/entity/genID_77861fd0-f749-4258-a095-721f3f55cd1a",
                "@type": "schema:Place",
                "schema:address": "Rathausplatz, 1010 Wien",
                "schema:geo": {
                    "@id": "http://onlim.com/entity/genID_e182bcf4-709b-4358-a17e-ad64d761dd1a",
                    "@type": "schema:GeoCoordinates",
                    "schema:latitude": {
                        "@type": "xsd:double",
                        "@value": "48.2105989"
                    },
                    "schema:longitude": {
                        "@type": "xsd:double",
                        "@value": "16.3582672"
                    }
                },
                "schema:hasMap": {
                    "@type": "xsd:anyURI",
                    "@value": "https://www.google.at/maps/place/Rathauspl.,+1010+Wien/@48.2105989,16.3582672,17z/data=!3m1!4b1!4m5!3m4!1s0x476d07966c0a9a4f:0xb9f73b19061a4935!8m2!3d48.2105989!4d16.3582672"
                },
                "schema:name": "Vienna"
            },
            "schema:name": "32. Film Festival auf dem Wiener RathausplatzRathausplatz",
            "schema:startDate": {
                "@type": "xsd:dateTime",
                "@value": "2022-07-02T00:00:00"
            },
            "schema:url": {
                "@type": "xsd:anyURI",
                "@value": "https://filmfestival-rathausplatz.at/de/"
            },
            "ds:compliesWith": {
                "@id": "https://semantify.it/ds/7EFu1oAZC"
            }
        }
    ],
    "@context": {
        "ds": "https://vocab.sti2.at/ds/",
        "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
        "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
        "schema": "https://schema.org/",
        "sh": "http://www.w3.org/ns/shacl#",
        "xsd": "http://www.w3.org/2001/XMLSchema#"
    }
}
```