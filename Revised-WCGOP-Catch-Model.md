### Summary
The WCGOP catch typescript interface serves as template used to store data related to sampling done within each haul of a WCGOP-observed trip.  Under the revised catch model, catch data is stored in an array under the [WcgopOperation](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-operation.ts) interface.  Each catch document in the operations array should have a top-level document that conforms to the [dispWMGroup](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/dispWMGroup.ts) interface, which groups catch data based on the weight method and disposition recorded.  Each top-level catch document in this array will also contain an array of sub-catch items using the [WcgopCatchNew](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-catch-new.ts) interface, where data related to sampling will be stored.  WcgopCatchNew extends the [BaseCatch](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/_base/base-catch.ts) interface, making base attributes from that interface available as well.  The option to make these sub-catch items recursive is still available.  Whether recursion is needed for WCGOP catch data is TBD.

General structure is:

```js
{
    "type": "wcgop-operation",  // parent operation doc
    "operationNum": 1,
    //...
    "catches": [ // parent array of catch docs
        {
            "type": "disp-wm-group",  // disposition & weight method grouping
            "disposition": "Retained
            "weightMethod": "Visual Experience"
            //...
            "catchItems": [  // sub-level array of catch docs
                {
                    "type": "wcgop-catch-new",
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    "catchNum": 1,
                    "weight": {
                        "measurementType": "weight",
                        "value": 100,
                        "units": "lbs"
                    },
                    "count": 10,
                    "children": [] // needed?
                },
                //...
            ]
        }
    ]
}
```

***

### Catch Weight Methods

The weight methods used by observers in the field will determine what attributes will be stored in the sub-level catch documents.  These attributes will be used to calculate the total weight for each sub-level catch, as well as the total weight for each dispWmGroup.

The following are the available weight methods and corresponding catch weight calculations:

| Weight Method | WM ID | Catch Weight Equation | Gear | Description |
| ------------- | ------| -------- | ----------- | ------------ |
| Actual Weight - Whole Haul | 20 | = SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS) | TRAWL | Sum of all weights taken |
| Actual Weight - Subsample | 21 | = SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS) | TRAWL | |
| Basket Weight Determination | 3 | = AVG(WEIGHT FULL BASKETS) * COUNT(FULL BASKETS) + PARTIAL BASKET WEIGHT | TRAWL | Find average basket weight, apply to unweighed baskets, then total |
| Obs. Total Catch - Retained | 5 | = OTC - SUM(RETAINED WEIGHT) | TRAWL | Take estimated total for catch and subtract retained |
| Other | 6 | Direct Entry (No Calculation) | TRAWL & FIXED | |
| Vessel Estimate | 7 | Direct Entry (No Calculation) | TRAWL | |
| Extrapolation | 8 | = SUM(CATCH ITEM WEIGHTS) / COUNT(FISH WEIGHED) X COUNT(TOTAL FISH) | TRAWL | Count and weigh subsample, extrapolate out |
| Extrapolation | 8 | = SUM(CATCH ITEM WEIGHTS) / COUNT(HOOKS SAMPLED) X TOTAL HOOKS SAMPLED | FIXED | |
| PHLB - Length/Weight | 9 | Length of PHLB converted to weight | TRAWL | Lengths of Halibut taken, then converted w/ ratio |
| Tally Sample | 13 | TBD | TRAWL | |
| Visual Experience | 14 | Direct Entry (No Calculation) | TRAWL & FIXED | |
| Visual Spatial | 15 | = (SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS)) / COUNT(SECTIONS SAMPLED) X COUNT(TOTAL SECTIONS) | TRAWL | |
| PHLB Length Weight Extrapolation | 19 | TBD | TRAWL | Too many PHLB to lenght all, extrapolate out |

*Need to determine how certain weight methods that use parameters like Observer Total Weight, retained etc will work within suggested design

***

### Catch Examples Using Different Weight Methods

***

#### Actual Weight - Whole Haul
This weight method is used primarily with the ZMIS Catch Category in the legacy system and is a sum of all species weight.  Observers use this method when they are able to weigh the entire grouping.  However, some sorted samples may be weighed, but count of fish is not taken (see last wcgop-catch-new):

```js
{
    // CS trip 38407, haul 8, ZMIS
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Actual Weight - Whole Haul",
            "catchWeight": {
                "value": 176.1,  // sum of all catch item weights in array below, store?
                "units": "lbs"
            },
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Squalus suckleyi",
                        "commonNames": ["Pacific Spiny Dogfish"]
                    },
                    "weight": {
                        "value": 139.45,
                        "units": "lbs"
                    },
                    "count": 15,
                    "avgWeight": { //derived value, should we store this?
                        "value": 9.3,
                        "units": "lbs"
                    },
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "weight": {
                        "value": 3.05,
                        "units": "lbs"
                    },
                    "count": 1,
                    "avgWeight": { //derived value, should we store this?
                        "value": 3.05,
                        "units": "lbs"
                    },
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Bathyraja kincaidii",
                        "commonNames": ["Sandpaper Skate"]
                    },
                    "weight": 33.6,  // sum of basket wts
                    "count": 15, // derived here using fish avg weight, = 33.6 / 2.22
                    "avgWeight": 2.22, // comes from first basket, = 25.6 / 12
                    "baskets": [
                        {
                            "type": "sorted-basket",  // made these baskets up as an example
                            "weight": 25.6, // made up number,
                            "count": 12 // made up number
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 8.2
                            // basket count was not collected
                        }
                    ],
                    "discardReason": "Market"
                }
            ]
        }
    ]
}
```

Open Questions:
* Should the weights always be tucked into baskets?  Even if there's a single basket, it would allow for storing a flexible number of baskets.  In some cases the observer will take a single basket, count and weigh.  In other instances the observer will take multiple, and only count for a single basket.
* Should be store derived Catch Weight val (sum of all item weights) in the top-level grouping?
* Should add another level that groups by catch num?  Grouping by WM & disposition effectively eliminates the need for catchNum...

Other Notes
* CAB is never used with this WM in Oracle
* Almost always used with ZMIS
* These may have baskets, which will add up to the sub-level catch weight

***

#### Actual Weight - Subsample
This weight method is identical to Actual Weight - Whole Haul, except the observer does not sort the entire catch.  Instead, part of the catch is sorted, counted, and weighed, while the unsorted catch is weighed in bulk.  The below example demonstrates how a combination of Catch Grouping and Taxonomy can be used in a parent-child scenario.  The example also labels the "sorted" samples as single baskets, whether or not they are actually are "basketed" samples:

```js
{
    // cs trip 38540, haul 4, catch 2 (THDS)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Actual Weight - Subsample",
            "groupingWeight": 81.45, // SUM(UNSORTED BASKET WEIGHT) + SUM(SORTED BASKET WEIGHT), for total groupings
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchWeight": 81.45,  // SUM(UNSORTED BASKET WEIGHT) + SUM(SORTED BASKET WEIGHT), only for specific catch
                    "catchContent": {
                        'type': 'catch-grouping',
                        'code': 'THDS',
                        'name': 'Thornyhead Unspecified',
                    },
                    'baskets':[  // equivalent to Catch Additional Baskets
                        {
                            "type": "unsorted-basket-full",
                            "weight": 23.55
                        },
                        {
                            "type": "unsorted-basket-full",
                            "weight": 30.25
                        },
                        {
                            "type": "unsorted-basket-full",
                            "weight": 11.95
                        }
                    ],
                    'children': [
                        {
                            "type": "wcgop-catch-new",
                            "catchContent": {
                                "type": "taxonomy-alias",
                                "taxonomy": "Sebastolobus alascanus",
                                "commonNames": ["Shortspine Thornyhead"],
                            },
                            "baskets": [
                                {
                                    "type": "sorted-basket",
                                    "weight": 7,
                                    "count": 24
                                }
                            ],
                            "discardReason": "Market"
                            
                        },
                        {
                            "type": "wcgop-catch-new",
                            "catchContent": {
                                "type": "taxonomyAlias",
                                "taxonomy": "Sebastolobus altivelis",
                                "commonNames": ["Longspine Thornyhead"]
                            },
                            "baskets": [
                                {
                                    "type": "sorted-basket",
                                    "weight": 8.7,
                                    "count": 49
                                }
                            ],
                        }
                    ]        
                }
            ]
        }
    ]
}
```

***

#### Basket Weight Determination
The BWD weight method uses "unsorted CATCH ADDITIONAL BASKETS" to calculate the weight of the catch.  This is confusing, as in most cases the catch category is species specific, or ZMIS is used and specific species are identified, so effectively these baskets are sorted.  For example, if ZMIS is used as a catch category in Oracle, species are identified, the catch additional baskets are assumed to consist of only the species specified...
```js
{
    // CS trip 40247, haul 1, catch 1 (SABL)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Basket Weight Determination",
            "catchWeight": {
                "value": 1262.72,  // sum of all catch item weights in array below, only one in this example
                "units": "lbs"
            },
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    "fullBasketCount": 17,  //derived value
                    "avgFullBasketWeight": 70.93, //derived value
                    "partialBasketWeight": 56.85, //derived value
                    "weight": 1262.72,  // = 17 * 70.93333333 + 56.85, derived value
                    "baskets": [  // !!!NOTE: Catch Additional Basket Data appears to be only available for OPTECS-entered data!
                        {
                            "type": "unsorted-basket-full",
                            "weight": 82.9,
                            "count": 32
                        },
                        {
                            "basketType": "unsorted-basket-full",
                            "weight": 58.85,
                            "count": 18
                        },
                        {
                            "basketType": "unsorted-basket-full",
                            "weight": 71.05,
                            "count": 28
                        },
                        {
                            "basketType": "unsorted-basket-partial",
                            "weight": 56.85,
                            "count": 24
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        },
                        {
                            "basketType": "unsorted-basket-full",
                        }
                    ],
                    "discardReason": "Market"
                },
            ]
        }
    ]
}
```
#### Open Questions
* How do we differentiate between "unsorted baskets" from the CATCH_ADDITIONAL_BASKETS table, and species-specific baskets from species comps?

***

#### Obs. Total Catch - Retained
OTC - Retained is used when the observer is unable to sample effectively.  The observer takes a visual estimate of the entire haul, estimates the weight of retained fish using another sample method, and subtracts the retained from the whole haul visual estimate.  We'll need to figure out how to store this value, because it depends on other retained catch values outside of the immediate catch document.  There may be sorted species composition samples associated with this catch, but these weights are not used to arrive at total catch weight for the sample.
```js
{   //cs trip 28604, haul 2, catch 1 (ZMIS)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "OTC - Retained",
            "catchWeight": 4678.03,  // hoping this can be a direct entry by the observer
            "catchItems": [
                { // there may be samples, but they do not contribute to catch weight
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Atheresthes stomias",
                        "commonNames": ["Arrowtooth Flounder"]
                    },
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 27.15,
                            "count": 12
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Raja rhina",
                        "commonNames": ["Longnose Skate"]
                    },
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 1.35,
                            "count": 1
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 1.3,
                            "count": 1
                        }
                    ]
                },
            ]
        }
    ]
}
```

Open Questions:
* can there be any other discard catch samples in a haul if this WM is present? need to investigate.
* If ZMIS is used, is the total catch weight applied to the species in SPECIES_COMP, or is a purely generic catch weight?  It's common to not have any species specified
* We have OTC - Retained Catch records where disposition = Retained, doesn't seem to make sense...

***

#### Other
Other weight method covers all other circumstances where the observer was unable to follow a set weight method, for whatever reason.  Usually this entry is accompanied by a note describing the observers actions.  The example below lists several catches with "Other" WM in the same haul.  The catch weight is a directly entered value, and is not calculated, hence the need for a "recordedWeight" attribute to denote this value is not dependent on any other parameters:
```js
{   // CS trip 35247, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Other",
            "notes": "I was not able to turn the scale on. To estimate the weights of the discard, I sorted a sub-set of the discard and visually estimated the weight of it. Then, I visually estimated the weight of one basket of unsorted discard and counted baskets of unsorted discard. Finally, I applied the proportions obtained  from the sorted discard to the total estimated discard weight to get an estimate of the weight of each discard category. This comment also applies to all other WM 6 in this trip.",
            "groupWeight": 3405, // sum of catches below, probably don't store this
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 6,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "recordedWeight": 2990,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 7,
                    "catchContent": {
                        "type": "catch-grouping", // not sure, could be an order-level taxonomy?
                        "code": "SQID",
                        "name": "Squid Unid"
                    },
                    "recordedWeight": 83,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Longnose Skate",
                        "commonNames": ["Raja rhina"]
                    },
                    "recordedWeight": 166,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 9,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Atheresthes stomias",
                        "commonNames": ["Arrowtooth Flounder"]
                    },
                    "recordedWeight": 166,
                    "discardReason": "Market"
                },
            ]
        }
    ]
}
```
***

#### Vessel Estimate
Vessel estimates contain data taken straight from the vessel skipper or from the vessel logbook.  Appears to be used predominantly for retained catch, and is not allowed for use with IFQ rockfish species:
```js
{   // cs trip 42036, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Retained",
            "weightMethod": "Vessel Estimate",
            // "groupingWeight": 150,
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Microstomus pacificus",
                        "commonNames": ["Dover Sole"]
                    },
                    "recordedWeight": 50,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 3,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Eopsetta jordani",
                        "commonNames": ["Petrale Sole"]
                    },
                    "recordedWeight": 100,
                },
            ]
        }
    ]
}
```
***

#### Extrapolation (Trawl)
Extrapolation is used on sorted samples, where the observer weighs a random subset of individual fish, determines the average weight per fish, and then applies that average to the total count of fish to arrive at a catch weight value.  Need to confirm, but it appears observers may do the calculation on their own, in which case only a weight and count are entered into the database:
```js
{   // cs trip 37953, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Extrapolation",
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 6,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Squalus suckleyi",
                        "commonNames": ["Pacific Spiny Dogfish"]
                    },
                    "recordedWeight": 9.6,
                    "recordedCount": 6,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 7,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes elongatus",
                        "commonNames": ["Greenstriped Rockfish"]
                    },
                    "recordedWeight": 28.33,
                    "recordedCount": 32,
                    "discardReason": "Market"
                }
            ]
        }
    ]
}
```

More commonly, observers may also take species compositions and record more granular data using sorted baskets.  Data from these baskets can then be used to extrapolate out to arrive at catch weight:
```js
{   // cs trip 41366, haul 10
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Extrapolation",
            // "groupWeight": 2182.6 + 684.9 = 2867.5
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 3,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    //"calculatedWeight": 2182.6,  // // = RECORDED FISH COUNT * AVG(WEIGHT PER FISH)
                    "recordedCount": 910,
                    "baskets": [
                        {
                            "type": "sorted-basket", 
                            "weight": 51.5,
                            "count": 20
                        },
                        {
                            "type": "sorted-basket", 
                            "weight": 59.1,
                            "count": 30
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 50.9,
                            "count": 21
                        },
                        {
                            "type": "sorted-basket",  
                            "weight": 51.7, 
                            "count": 20 
                        },
                        {
                            "type": "sorted-basket",  
                            "weight": 38.5,
                            "count": 14
                        },
                        {
                            "type": "sorted-basket",  
                            "weight": 60.1, 
                            "count": 25 
                        },
                    ],
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 12,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    // calculatedWeight: 684.9  // = RECORDED FISH COUNT * AVG(WEIGHT PER FISH)
                    "recordedCount": 576,
                    "baskets": [
                        {
                            "type": "sorted-basket",  // made these baskets up as an example
                            "weight": 23.1, // made up number,
                            "count": 17 // made up number
                        },
                        {
                            "type": "sorted-basket",  // made these baskets up as an example
                            "weight": 44.4, // made up number,
                            "count": 39 // made up number
                        },
                        {
                            "type": "sorted-basket",  // made these baskets up as an example
                            "weight": 8.6, // made up number,
                            "count": 8 // made up number
                        }
                    ],
                    "discardReason": "Market"
                }
            ]
        }
    ]
}
```

***

#### Extrapolation (Fixed Gear)
Didn't find any examples where fixed gear used this weight method after 2005

***

#### PHLB - Length/Weight
Pacific Halibut lengths are used to determine the weight of the fish using a standardized length-to-weight ratio.  Individual fish lengths are stored in the specimens array under wcgop-catch-new:

```js
{   // open access trip 41814, haul 13
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            //"groupWeight": 115.3 + 23.59 = 138.89
            "weightMethod": "PHLB - Length/Weight",
            "catches": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    //"calculatedWeight": 115.3  // uses PHLB length to weight ratio conversion
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hippoglossus stenolepis",
                        "commonNames": ["Pacific Halibut"]
                    },
                    "discardReason": "Regulation",
                    "specimens": [
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "P",
                            "length": 92
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "P",
                            "length": 101
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "E",
                            "length": 104
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "E",
                            "length": 106
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 16,
                    //"calculatedWeight": 23.59  // uses PHLB length to weight ratio conversion
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hippoglossus stenolepis",
                        "commonNames": ["Pacific Halibut"]
                    },
                    "discardReason": "Regulation",
                    "specimens": [
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "PHLB Visual Length Estimate",
                            "length": 95
                        }
                    ]
                }
            ]
        }
    ]
}
```

#### Open Questions
* Should we group specimens by bio sample method similar to catch weight method - disposition?

***

#### Tally Sample

***

#### Visual Experience
The Visual Experience method is a directly recorded estimate by the observer.  This method is used when the haul or individual animal is too large to sample, the haul is dumped overboard, for a retained IFQ rockfish species, or some other reason the observer cannot do a more specific sample.  Used for both Fixed Gear and Trawl.  Species compositions may exist, but are not used to calculate total catch weight.

Fixed Gear:
```js
{   // LE FG Trip 42006, haul 1
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Visual Experience",
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 5,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    "recordedWeight": 2,
                    "recordedCount": 1,
                    "hooksSampled": 2234,  //the same for all catches, should this be stored a level up?
                    "discardReason": "Drop-off"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 5,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastolobus alascanus",
                        "commonNames": ["Shortspine Thornyhead"]
                    },
                    "recordedWeight": 2,
                    "recordedCount": 1,
                    "hooksSampled": 2234,  //the same for all catches, should this be stored a level up?
                    "discardReason": "Predation"
                }
            ]
        }
    ]
}
```
#### Open Questions
* Where should hooksSampled be stored for fixed gear?

CS Trawl Rockfish:
```js
{   // CS Trawl Trip 42036, haul 1
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Retained",
            "weightMethod": "Visual Experience",
            //groupWeight: 1000  // derived value
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 9,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes goodei",
                        "commonNames": ["Chilipepper Rockfish"]
                    },
                    "recordedWeight": 700,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 10,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes elongatus",
                        "commonNames": ["Greenstriped Rockfish"]
                    },
                    "recordedWeight": 200,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 11,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes pinniger",
                        "commonNames": ["Canary Rockfish"]
                    },
                    "recordedWeight": 100,
                }
            ]
        }
    ]
}
```
***

#### Visual Spatial
The visual spatial method allows the observer to split the entire trawl alley into sections and sample one or more of the sections, instead of the entire haul.  The ratio value indicates the proportion of sections sampled, e.g. if the alley was divided into 4 sections and 1 was sampled the ratio = 0.25.  The total catch weight for a sample is then SUM(WEIGHTS COLLECTED) * 1/RATIO.  To maintain a flexible model, it seems this ratio should be stored with the sub-level catch items documents, unless it can be determined that, if there are multiple samples with WM 15, they must always have the same ratio.

```js
{   //41913 haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Visual Spatial",
            // groupWeight: 2014.8  // = SUM(ALL BASKET WEIGHTS) / SAMPLING RATIO OR SUM(CALCULATED WEIGHTS)
            // "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 104.95 / .333333333 = 314.85
                    //"recordedWeight": 104.95  // sum of baskets
                    "recordedCount": 56,  // total fish count taken by observer
                    //avgWeight: 1.87 // derived from counted basket
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 62.4,
                            "count": 33
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 42.55,
                        },
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 211.65 / .333333333 = 634.95
                    //"recordedWeight": 211.65  // sum of baskets
                    "recordedCount": 155,  // total fish count taken by observer
                    //avgWeight: 1.37 // derived from counted basket
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes diploproa",
                        "commonNames": ["Splitnose Rockfish"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 62.85,
                            "count": 46
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 59.05,
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 57.85,
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 31.9,
                        },
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 48.65 / .333333333 = 145.95
                    //"recordedWeight": 48.65  // sum of baskets
                    "recordedCount": 24,  // total fish count taken by observer
                    //avgWeight: 2.03
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 48.65,
                            "count": 24
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 116.95 / .33333333 = 350.85
                    //"recordedWeight": 116.95  // sum of baskets
                    "recordedCount": 49,  // total fish count taken by observer
                    //avgWeight: 2.39
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Atheresthes stomias",
                        "commonNames": ["Arrowtooth Flounder"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 64.1,
                            "count": 27
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 52.85
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 28.05 / .3333333333 = 84.15
                    //"recordedWeight": 28.05  // sum of baskets
                    "recordedCount": 20,  // total fish count taken by observer
                    //avgWeight: 1.4
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hydrolagus colliei",
                        "commonNames": ["Spotted Ratfish"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 28.05,
                            "count": 20
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 161.35 / .333333333 = 484.05
                    //"recordedWeight": 161.35  // sum of baskets
                    "recordedCount": 103,  // total fish count taken by observer
                    //avgWeight: 1.57
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes crameri",
                        "commonNames": ["Darkblotched Rockfish"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "weight": 64.5,
                            "count": 41
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 59.25
                        },
                        {
                            "type": "sorted-basket",
                            "weight": 37.5
                        }
                    ]
                },
            ]
        }
    ]
}
```
#### Open Questions
* How do we store calculated weights?  Seems like we shouldn't store them, but up for debate...
* Where should the ratio value be stored?  at the disp-wm grouping, or underneath?
***



#### PHLB Length Weight Extrapolation