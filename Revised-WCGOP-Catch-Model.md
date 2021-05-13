### Table of Contents  
[Summary](#summary)   
[Design Considerations](#designconsiderations)    
[Summary Table](#tbl)    
[WM Examples](#egs)
* [WM1: Actual Weight](#1)    
* [WM2: Bin/trawl alley estimate](#2)    
* [WM3: Basket Weight Determination](#3)    
* [WM4: Visual Estimate](#4)    
* [WM5: OTC Minus Retained](#5)    
* [WM6: Other](#6)    
* [WM7: Vessel Estimate](#7)    
* [WM8: Extrapolation (Trawl)](#8a)    
* [WM8: Extrapolation (Fixed Gear)](#8b)  
* [WM9: Length/Weight (PHLB)](#9)    
* [WM10: Codend](#10)    
* [WM11: Retained + Discard](#11)    
* [WM12: Delivery Weights](#12)    
* [WM 13: Tally Sample](#13)    
* [WM14: Visual Experience](#14)    
* [WM15: Visual Spatial](#15)    
* [WM16: Visual Temporal](#16)    
* [WM17: Visual Baskets](#17)        
* [WM19: PHLB Length/Weight Extrapolation](#19)    
* [WM20: Actual Weight - Whole Haul](#20)    
* [WM21: Actual Weight - Subsample](#21)
* [Catch Model V3?](#22)

<a name="summary"/>

### Summary   
Under the revised catch model, catch data is still stored in an array under the [WcgopOperation](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-operation.ts) interface.  Each catch document in the operations array should have a top-level document that conforms to the [dispWMGroup](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/dispWMGroup.ts) interface, which groups catch data based on the weight method and disposition recorded.  Each top-level catch document in this array will also contain an array of sub-catch items using the [WcgopCatchNew](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-catch-new.ts) interface, where data related to sampling will be stored.  WcgopCatchNew extends the [BaseCatch](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/_base/base-catch.ts) interface, making base attributes from that interface available as well.  The option to make these sub-catch items recursive is still available.  Whether recursion is needed for WCGOP catch data is TBD.

An abbreviated structure is as follows:

```js
{
    "type": "wcgop-operation",  // parent operation doc
    "operationNum": 1,
    //...
    "catches": [ // parent array of catch docs
        {
            "type": "disp-wm-group",  // disposition & weight method grouping
            "disposition": CatchDisposition,  // retained or discarded
            "weightMethod": WeightMethod,  // sampling method used; store description of calculation in here?
            "totalWeight": Measurement  // sum of all calculated weights for child catch items; multi-species; necessary?
            "totalCount": Measurement  // sum of all calculated counts for child catch items; multi-species; necessary?
            //...
            "catchItems": [  // sub-level array of catch docs
                {
                    "type": "wcgop-catch-new",
                    "catchContent": CatchContent  // indicates the species or taxonomic group of interest
                    "catchNum": 1,
                    "discardReason": WcgopDiscardReason,  // market value, drop-off, predated etc
                    "measuredWeight": Measurement,  // direct entry from observer, not dependent on other params
                    "calculatedWeight": Measurement,  // derived using WM equation from other values, may not store...
                    "measuredCount": number,  // direct fish count from observer
                    "calculatedCount": number,  // derived from other counts, may not store...
                    "baskets": Basket[],  // may be sorted (species specific) or unsorted (Catch Additional Baskets)
                    "specimens": Specimen[],  // only PHLB specimens contribute to catch weights
                    "children": WcgopCatchNew[] // when a catch grouping is used, and has species-specific samples as children
                }
                //...
            ]
        }
    ]
}
```

<a name="designconsiderations"/>

### Design Considerations

#### Disposition-WeightMethod Grouping
The decision to create a top level grouping document containing disposition and weight method was decided in largely to reflect an observer's typical data collection workflow.  This workflow often involves separating out fish based on their disposition (Discarded/Retained) and how they will be measured (weight method).

#### Naming Conventions
The naming of existing interfaces could be improved to be more intuitive.  Referring to anything as a "Catch Category" may be off limits due to its negative connotations from previous data structures.  

Current format is as follows:
```js
DispWMGroup {
    ...
    WcgopCatches[
        ...
        {
            WcgopCatches[]
        }
    ]
}
```

Suggestions?
```js
WcgopCatch {
    ...
    CatchSamples[
        ...
        {
            CatchSamples[]
        }
    ]
}
```

#### Storing Calculated Values
Currently the decision has been made to store calculated values in addition to actual measured values taken by the observer.  In past applications, Observers have done calculations by hand or the calculations have been handled programmatically through the app, without recording important pieces of the said calculation.  Storing calculated values and all inputs will allow us to retrace how all values were derived and improve debugging, data quality, reporting etc.

Consequently, updates to calculation inputs must coincide with updates to the related derived data, and vice versa. Auto-updating all related data will be handled by the client/app accessing the data, or some form of a calculation engine/database trigger.

#### Current Outstanding Questions:
* Should DispWMGroup have weights?  Often this grouping will contain several species / catch groupings; storing weights here may not make sense...
* Do we need both sampleWeight, sampleCount, count, weight?  How many different weight/count attributes do we need at each level?
* Do old deactivated weight methods fit withhin new model?
* Are we getting rid of Mix/ZMIS?  Its still possible for an observer to do a visual estimate and not specify CC or species...
* Are there any catch weight methods that can't be calculated with the values inside the catch docs (e.g. retained weight for WM5)?
***

<a name="tbl"/>

## Weight Methods Table

The weight methods used by observers in the field will determine what attributes will be stored in the sub-level catch documents.  These attributes will be used to calculate the total weight for each sub-level catch, as well as the total weight for each dispWmGroup.

The following are the available weight methods and corresponding catch weight calculations:

| Weight Method | WM ID | Catch Weight Equation | Gear | Active |
| ------------- | ------| -------- | ----------- | ------------ |
| Actual Weight | 1 | | | NO |
| Bin/trawl alley estimate | 2 | | | Don't think so |
| Basket Weight Determination | 3 | = AVG(WEIGHT FULL BASKETS) * COUNT(FULL BASKETS) + PARTIAL BASKET WEIGHT | TRAWL | YES |
| Obs. Total Catch - Retained | 5 | = OTC - SUM(RETAINED WEIGHT) | TRAWL | YES |
| Other | 6 | Direct Entry (No Calculation) | TRAWL & FIXED | YES |
| Vessel Estimate | 7 | Direct Entry (No Calculation) | TRAWL | YES |
| Extrapolation | 8 | = SUM(CATCH ITEM WEIGHTS) / COUNT(FISH WEIGHED) X COUNT(TOTAL FISH) | TRAWL | YES |
| Extrapolation | 8 | = SUM(CATCH ITEM WEIGHTS) / COUNT(HOOKS SAMPLED) X TOTAL HOOKS SAMPLED | FIXED | MAYBE |
| PHLB - Length/Weight | 9 | Length of PHLB converted to weight | TRAWL | YES |
| Codend | 10 |  | | NO |
| Retained + Discard | 11 |  | | MAYBE |
| Delivery weights | 12 |  | | NO |
| Tally Sample | 13 | TBD | TRAWL | YES |
| Visual Experience | 14 | Direct Entry (No Calculation) | TRAWL & FIXED | YES |
| Visual Spatial | 15 | = (SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS)) / COUNT(SECTIONS SAMPLED) X COUNT(TOTAL SECTIONS) | TRAWL | YES |
| Visual Temporal | 16 | TBD | TBD | NO |
| Visual Baskets | 17 | TBD | TBD | NO |
| PHLB Length Weight Extrapolation | 19 | TBD | TRAWL | YES |
| Actual Weight - Whole Haul | 20 | = SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS) | TRAWL | YES |
| Actual Weight - Subsample | 21 | = SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS) | TRAWL | YES |


***

<a name="egs"/>

### Catch Examples Using Different Weight Methods

***

<a name="1"/>

#### WM1: Actual Weight
Deactivated

***

<a name="2"/>

#### WM2: Bin/trawl alley estimate
Deactivated
***

<a name="3"/>

#### WM3: Basket Weight Determination
The BWD weight method uses CATCH ADDITIONAL BASKETS to calculate the weight of the catch.  The contents of these unsorted baskets are assumed to be specific to the catch category used.  In the example below, SABL is the category, which effectively means these baskets are sorted as Sablefish.  If ZMIS is used in Oracle, the contents are assumed to be whatever mixture of species are identified in the species compositions below. 
```js
{
    // CS trip 40247, haul 1, catch 1 (SABL)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Basket Weight Determination",
            "totalWeight": 1262.72, // sum of all catch item weights in array below
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    "calculatedWeight": 1262.72  // = 17 (full basket count) * 70.93333333 (avg full basket wt) + 56.85 (partial basket wt)
                    "fullBasketCount": 17,  //derived value
                    "avgFullBasketWeight": 70.93, //derived value
                    //"partialBasketWeight": 56.85, //derived value
                    "baskets": [  // !!!NOTE: Catch Additional Basket Data appears to be only available for OPTECS-entered data!
                        {
                            "type": "basket",  // should this still be labeled as "sorted"?
                            "measuredWeight": 82.9,
                            "measuredCount": 32,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 58.85,
                            "measuredCount": 18,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 71.05,
                            "measuredCount": 28,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 56.85,
                            "measuredCount": 24,
                            "isPartial": true
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "isPartial": false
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

<a name="4"/>

#### WM4: Visual Estimate
Deactivated

***

<a name="5"/>

#### WM5: OTC Minus Retained

OTC - Retained is used when the observer is unable to sample effectively.  The observer takes a visual estimate of the entire haul, estimates the weight of retained fish using another sample method, and subtracts the retained from the whole haul visual estimate.  We'll need to figure out how to store this value, because it depends on other retained catch values outside of the immediate catch document.  There may be sorted species composition samples associated with this catch, but these weights are not used to arrive at total catch weight for the sample.
```js
{   //cs trip 28604, haul 2, catch 1 (ZMIS)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "OTC - Retained",
            "measuredWeight": 4678.03,  // hoping this can be a direct entry by the observer
            "catchItems": [
                { // there may be samples, but they do not contribute to total catch weight calculation
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Atheresthes stomias",
                        "commonNames": ["Arrowtooth Flounder"]
                    },
                    "measuredWeight: 27.15,
                    "measuredCount": 12
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Raja rhina",
                        "commonNames": ["Longnose Skate"]
                    },
                    "measuredWeight: 1.35,
                    "measuredCount": 1
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "measuredWeight: 1.3,
                    "measuredCount": 1
                },
            ]
        }
    ]
}
```

Open Questions:
* This WM is almost always the only discarded catch sample in a single haul when present; need to confirm...
* If ZMIS is used, is the total catch weight applied to the species in SPECIES_COMP, or is a purely generic catch weight?  It's common to not have any species specified
* We have OTC - Retained Catch records where disposition = Retained, doesn't seem to make sense...

***

<a name="6"/>

#### WM6: Other

Other weight method covers all other circumstances where the observer was unable to follow a set weight method, for whatever reason.  Usually this entry is accompanied by a note describing the observers actions.  The example below lists several catches with "Other" WM in the same haul.  The catch weight is a directly entered value, and is not calculated, hence the need for a "recordedWeight" attribute to denote this value is not dependent on any other parameters:
```js
{   // CS trip 35247, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Other",
            "notes": "I was not able to turn the scale on. To estimate the weights of the discard, I sorted a sub-set of the discard and visually estimated the weight of it. Then, I visually estimated the weight of one basket of unsorted discard and counted baskets of unsorted discard. Finally, I applied the proportions obtained  from the sorted discard to the total estimated discard weight to get an estimate of the weight of each discard category. This comment also applies to all other WM 6 in this trip.",
            "calculatedWeight": 3405, // sum of catches below, probably don't store this
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 6,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "measuredWeight": 2990,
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
                    "measuredWeight": 83,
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
                    "measuredWeight": 166,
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
                    "measuredWeight": 166,
                    "discardReason": "Market"
                },
            ]
        }
    ]
}
```

***

<a name="7"/>

#### WM7: Vessel Estimate
Vessel estimates contain data taken straight from the vessel skipper or from the vessel logbook.  Appears to be used predominantly for retained catch, and is not allowed for use with IFQ rockfish species:
```js
{   // cs trip 42036, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Retained",
            "weightMethod": "Vessel Estimate",
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Microstomus pacificus",
                        "commonNames": ["Dover Sole"]
                    },
                    "measuredWeight": 50,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 3,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Eopsetta jordani",
                        "commonNames": ["Petrale Sole"]
                    },
                    "measuredWeight": 100,
                },
            ]
        }
    ]
}
```

***

<a name="8a"/>

#### 8: Extrapolation (Trawl)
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
                    "measuredWeight": 9.6,
                    "measuredCount": 6,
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
                    "measuredWeight": 28.33,
                    "measuredCount": 32,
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
            // "calcualtedWeight": 2182.6 + 684.9 = 2867.5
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
                    "measuredCount": 910,  // total count from observer
                    "baskets": [
                        {
                            "type": "basket", 
                            "measuredWeight": 51.5,
                            "measuredCount": 20,
                            "isPartial": false

                        },
                        {
                            "type": "basket", 
                            "measuredWeight": 59.1,
                            "measuredCount": 30,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 50.9,
                            "measuredCount": 21,
                            "isPartial": false
                        },
                        {
                            "type": "basket",  
                            "measuredWeight": 51.7, 
                            "measuredCount": 20,
                            "isPartial": false
                        },
                        {
                            "type": "basket",  
                            "measuredWeight": 38.5,
                            "measuredCount": 14,
                            "isPartial": false
                        },
                        {
                            "type": "basket",  
                            "measuredWeight": 60.1, 
                            "measuredCount": 25,
                            "isPartial": false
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
                    "measuredCount": 576,
                    "baskets": [
                        {
                            "type": "basket",  // made these baskets up as an example
                            "measuredWeight": 23.1, // made up number,
                            "measuredCount": 17 // made up number,
                            "isPartial": false
                        },
                        {
                            "type": "basket",  // made these baskets up as an example
                            "measuredWeight": 44.4, // made up number,
                            "measuredCount": 39 // made up number,
                            "isPartial": false
                        },
                        {
                            "type": "basket",  // made these baskets up as an example
                            "measuredWeight": 8.6, // made up number,
                            "measuredCount": 8 // made up number,
                            "isPartial": false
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

<a name="8b"/>

#### WM8: Extrapolation (Fixed Gear)
Didn't find any examples where fixed gear used this weight method after 2005

***

<a name="9"/>

#### 9: Length/Weight (PHLB)
Pacific Halibut lengths are used to determine the weight of the fish using a standardized length-to-weight ratio.  Individual fish lengths are stored in the specimens array under wcgop-catch-new:

```js
{   // open access trip 41814, haul 13
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            //"calculatedWeight": 115.3 + 23.59 = 138.89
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
                            "length": 92  //convertedWeight: 21.2
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "P",
                            "length": 101  //convertedWeight: 28.7
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "E",
                            "length": 104  //convertedWeight: 31.6
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Random",
                            "viability": "E",
                            "length": 106  //convertedWeight: 33.6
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
                            "length": 95  //convertedWeight: 23.59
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

<a name="10"/>

#### WM10: Codend
Deactivated

***

<a name="11"/>

#### WM11: Retained + Discard
Deactivated?

***

<a name="12"/>

#### WM12: Delivery Weights
Deactivated

***

<a name="13"/>

#### WM13: Tally Sample
Fixed gear weight method, seems like this is just as simple as counting and weighing all individual fish, sorted by species.  Not a lot of information in the WCGOP manual:

```js
{   // oa trip 42038, haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Tally Sample",
            //"calculatedWeight": 10  // sum of item weights
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes melanops",
                        "commonNames": ["Black Rockfish"]
                    },
                    "measuredWeight": 3,
                    "measuredCount": 3,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hexagrammos decagrammus",
                        "commonNames": ["Kelp Greenling"]
                    },
                    "measuredWeight": 4,
                    "measuredCount": 3,
                    "discardReason": "Market"
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Ophiodon elongatus",
                        "commonNames": ["Lingcod"]
                    },
                    "measuredWeight": 3,
                    "measuredCount": 2,
                    "discardReason": "Market"
                }
            ]
        },
        {
            "type": "disp-wm-group",
            "disposition": "Retained",
            "weightMethod": "Tally Sample",
            //"calculatedWeight": 170.1  // sum of item weights
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes melanops",
                        "commonNames": ["Black Rockfish"]
                    },
                    "measuredWeight": 135.1,
                    "measuredCount": 56
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hexagrammos decagrammus",
                        "commonNames": ["Kelp Greenling"]
                    },
                    "measuredWeight": 2,
                    "measuredCount": 1
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Ophiodon elongatus",
                        "commonNames": ["Lingcod"]
                    },
                    "measuredWeight": 33,
                    "measuredCount": 3
                }
            ]
        }
    ]
}
```

***

<a name="14"/>

#### WM14: Visual Experience
The Visual Experience method is a directly recorded estimate by the observer.  This method is used when the haul or individual organism is too large to sample, the haul is dumped overboard, for a retained IFQ rockfish species, or some other reason the observer cannot do a more specific sample.  Used for both Fixed Gear and Trawl.  Species compositions may exist, but are not used to calculate total catch weight.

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
                    "measuredWeight": 2,
                    "measuredCount": 1,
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
                    "measuredWeight": 2,
                    "measuredCount": 1,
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
            //calculatedWeight: 1000  // derived value, sum of below
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 9,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes goodei",
                        "commonNames": ["Chilipepper Rockfish"]
                    },
                    "measuredWeight": 700,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 10,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes elongatus",
                        "commonNames": ["Greenstriped Rockfish"]
                    },
                    "measuredWeight": 200,
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 11,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes pinniger",
                        "commonNames": ["Canary Rockfish"]
                    },
                    "measuredWeight": 100,
                }
            ]
        }
    ]
}
```

***

<a name="15"/>

#### WM15: Visual Spatial
The visual spatial method allows the observer to split the entire trawl alley into sections and sample one or more of the sections, instead of the entire haul.  The ratio value indicates the proportion of sections sampled, e.g. if the alley was divided into 4 sections and 1 was sampled the ratio = 0.25.  The total catch weight for a sample is then SUM(WEIGHTS COLLECTED) * 1/RATIO.  To maintain a flexible model, it seems this ratio should be stored with the sub-level catch items documents, unless it can be determined that, if there are multiple samples with WM 15, they must always have the same ratio.

```js
{   //41913 haul 2
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Visual Spatial",
            // calculatedWeight: 2014.8  // = SUM(ALL BASKET WEIGHTS) / SAMPLING RATIO OR SUM(CALCULATED WEIGHTS)
            // "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 104.95 / .333333333 = 314.85
                    //"measuredWeight": 104.95  // sum of baskets
                    "measuredCount": 56,  // total fish count taken by observer
                    //avgWeight: 1.87 // derived from counted basket
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Merluccius productus",
                        "commonNames": ["Pacific Hake"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "basket",
                            "measuredWeight": 62.4,
                            "measuredCount": 33,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 42.55,
                            "isPartial": false
                        },
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 211.65 / .333333333 = 634.95
                    //"recordedWeight": 211.65  // sum of baskets
                    "measuredCount": 155,  // total fish count taken by observer
                    //avgWeight: 1.37 // derived from counted basket
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes diploproa",
                        "commonNames": ["Splitnose Rockfish"]
                    },
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "basket",
                            "measuredWeight": 62.85,
                            "measuredCount": 46,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 59.05,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "weight": 57.85,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "weight": 31.9,
                            "isPartial": false
                        },
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    "samplingRatio": 0.3333333333333,  // e.g. trawl alley split into 3 sections, 1 was sampled
                    //"calculatedWeight": 48.65 / .333333333 = 145.95
                    //"recordedWeight": 48.65  // sum of baskets
                    "measuredCount": 24,  // total fish count taken by observer
                    //avgWeight: 2.03
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Anoplopoma fimbria",
                        "commonNames": ["Sablefish", "Sablefish (Blackcod)"]
                    },
                    "aliasSelected": "Sablefish (Blackcod)",
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "sorted-basket",
                            "measuredWeight": 48.65,
                            "measuredCount": 24
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 116.95 / .33333333 = 350.85
                    //"recordedWeight": 116.95  // sum of baskets
                    "measuredCount": 49,  // total fish count taken by observer
                    //avgWeight: 2.39
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Atheresthes stomias",
                        "commonNames": ["Arrowtooth Flounder"]
                    },
                    "aliasSelected": "Arrowtooth Flounder",
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "basket",
                            "measuredWeight": 64.1,
                            "measuredCount": 27,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 52.85,
                            "isPartial": false
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 28.05 / .3333333333 = 84.15
                    //"recordedWeight": 28.05  // sum of baskets
                    "measuredCount": 20,  // total fish count taken by observer
                    //avgWeight: 1.4
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hydrolagus colliei",
                        "commonNames": ["Spotted Ratfish"]
                    },
                    "aliasSelected": "Spotted Ratfish",
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "basket",
                            "measuredWeight": 28.05,
                            "measuredCount": 20,
                            "isPartial": false
                        }
                    ]
                },
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 8,
                    //"calculatedWeight": 161.35 / .333333333 = 484.05
                    //"recordedWeight": 161.35  // sum of baskets
                    "measuredCount": 103,  // total fish count taken by observer
                    //avgWeight: 1.57
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Sebastes crameri",
                        "commonNames": ["Darkblotched Rockfish"]
                    },
                    "aliasSelected": "Darkblotched Rockfish",
                    "discardReason": "Market",
                    "baskets": [
                        {
                            "type": "basket",
                            "measuredWeight": 64.5,
                            "measuredCount": 41,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 59.25,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 37.5,
                            "isPartial": false
                        }
                    ]
                },
            ]
        }
    ]
}
```
#### Open Questions
* Where should the ratio value be stored?  at the disp-wm grouping, or underneath?

***

<a name="16"/>

#### WM16: Visual Temporal
Deactivated

***

<a name="17"/>

#### WM17: Visual Baskets
Deactivated

***

<a name="19"/>

#### WM19: PHLB length weight extrapolation
WM 19 is identical to to WM 9, except is used when the observer is unable to length all the halibut caught.  Instead, the observer counts all halibut and (usually) enters a viability for each, and then attempts to randomly measure at least 10 halibut.  Catch weight is calculated by using the average length of the measured fish to arrive an extrapolated weight for the fish not measured.  Fish actually measured are weighted using the length-to-weight conversion factor:
```js
{   // le trip 40380, haul 1
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "PHLB length weight extrapolation",
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 3,
                    //calculatedWeight: 114.82  // SUM(CONVERTED WEIGHTS) + SUM(EXTRAPOLATED WEIGHTS)
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Hippoglossus stenolepis",
                        "commonNames": ["Pacific Halibut"]
                    },
                    "aliasSelected": "Pacific Halibut"
                    "discardReason": "Regulation",
                    "measuredCount": 9,
                    "specimens": [
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Outside and Random",
                            "viability": "MI",
                            "length": 80  //converted weight: 13.5 lbs
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Outside and Random",
                            "viability": "MI",
                            "length": 83 //converted weight: 15.2 lbs
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Outside and Random",
                            "viability": "MI",
                            "length": 69 //converted weight: 8.4 lbs
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Outside and Random",
                            "viability": "MI",
                            "length": 83 //converted weight: 15.2 lbs
                        },
                        {
                            "type": "wcgop-specimen",
                            "biosampleMethod": "Outside and Random",
                            "viability": "MI",
                            "length": 76 //converted weight: 11.4 lbs
                        },
                    ]
                }
            ]
        }
    ]
}
```

***

<a name="20"/>

#### WM20: Actual Weight - Whole Haul

This weight method is used primarily with the ZMIS Catch Category in the legacy system and is a sum of all species weight.  Observers use this method when they are able to weigh the entire grouping.  However, some sorted samples may be weighed, but count of fish is not taken (see last wcgop-catch-new):

```js
{
    // CS trip 38407, haul 8, ZMIS
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Actual Weight - Whole Haul",
            //"calculatedWeight": 176.1,  // sum of weights below
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 1,
                    "catchContent": {
                        "type": "taxonomy-alias",
                        "taxonomy": "Squalus suckleyi",
                        "commonNames": ["Pacific Spiny Dogfish"]
                    },
                    ,aliasSelected: "Pacific Spiny Dogfish"
                    "measuredWeight": 139.45,
                    "measuredCount": 15,
                    //"avgWeight": 9.3 //derived value, should we store this?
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
                    ,aliasSelected: "Pacific Hake"
                    "measuredWeight": 3.05,
                    "measuredCount": 1,
                    "avgWeight": 3.05 //derived value, should we store this?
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
                    ,aliasSelected: "Sandpaper Skate"
                    // "calculatedWeight": 33.6,  // sum of basket wts
                    // "calculatedCount": 15, // derived here using fish avg weight, = 33.6 / 2.22
                    // "avgWeight": 2.22, // comes from first basket, = 25.6 / 12
                    "baskets": [
                        {
                            "type": "basket",  // made these baskets up as an example
                            "measuredWeight": 25.6, // made up number,
                            "measuredCount": 12 // made up number,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 8.2
                            // basket count was not collected,
                            "isPartial": false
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

<a name="21"/>

#### WM21: Actual Weight - Subsample

This weight method is identical to Actual Weight - Whole Haul, except the observer does not sort the entire catch.  Instead, part of the catch is sorted, counted, and weighed, while the unsorted catch is weighed in bulk.  The below example demonstrates how a combination of Catch Grouping and Taxonomy can be used in a parent-child scenario:

```js
{
    // cs trip 38540, haul 4, catch 2 (THDS)
    "catches": [
        {
            "type": "disp-wm-group",
            "disposition": "Discarded",
            "weightMethod": "Actual Weight - Subsample",
            // "calculatedWeight": 81.45, // SUM(CIHLD CATCH WEIGHTS), for total groupings
            "catchItems": [
                {
                    "type": "wcgop-catch-new",
                    "catchNum": 2,
                    //"calculatedWeight": 81.45,  // SUM(UNSORTED BASKET WEIGHT) + SUM(SORTED BASKET WEIGHT), only for specific catch
                    "catchContent": {
                        'type': 'catch-grouping',
                        'code': 'THDS',
                        'name': 'Thornyhead Unspecified',
                    },
                    'baskets':[  // equivalent to Catch Additional Baskets
                        {
                            "type": "basket",
                            "measuredWeight": 23.55,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 30.25,
                            "isPartial": false
                        },
                        {
                            "type": "basket",
                            "measuredWeight": 11.95,
                            "isPartial": false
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
                            ,aliasSelected: "Shortspine Thornyhead"
                            "measuredWeight": 7,
                            "measuredCount": 24
                            "discardReason": "Market"
                            
                        },
                        {
                            "type": "wcgop-catch-new",
                            "catchContent": {
                                "type": "taxonomyAlias",
                                "taxonomy": "Sebastolobus altivelis",
                                "commonNames": ["Longspine Thornyhead"]
                            },
                            ,aliasSelected: "Longspine Thornyhead"
                            "measuredWeight": 8.7,
                            "measuredCount": 49
                        }
                    ]        
                }
            ]
        }
    ]
}
```
<a name="22"/>

### Catch Version 3?
I'm curious about why we've decided to use weight method and disposition as a parent grouping for our catch structure.  Not to say that our approach there is incorrect, but I don't have a good answer for why the data has been structure in this manner.  Assuming the observers are not changing how they collect their data when we switch to a NoSQL system, grouping by disposition and weight method seems somewhat counterintuitive.  For example, an observer might (I think) switch back and forth between weight methods as they work through sampling a given haul, meaning you might group catch #1, start a new group with catch #2, then regroup catch #3 with #1 if they had the same values.  A more linear modeling approach might be to throw out the disposition-weight method grouping, and instead label each catch sample with whatever values it has as the samples are collected.  This results in repeating subdocuments, but I think we're ok to do so with NoSQL.

Example below:

#### Existing Grouped Structure (Abbreviated):
```js
{
    type: 'operation';
    catches: [
        {
            type: 'disp-wm-group', // everything grouped under this parent
            disposition: 'Discarded',
            weightMethod: 'Actual Weight - Whole Haul', // observer weighs everything
            catchItems: [
                {
                    type: 'wcgop-catch',
                    catchNum: 1,
                    catchContent: {
                        taxonomyAlias: {
                            // abbreviated version
                            commonNames: ['Sablefish', 'Black Cod'],
                            taxonomy: 'Anoplopoma fimbria',
                        },
                    },
                    weight: 20, // could be split out into sorted baskets array here too
                    count: 15,
                },
                {
                    type: 'wcgop-catch',
                    catchNum: 3,
                    catchContent: {
                        taxonomyAlias: {
                            // abbreviated version
                            commonNames: ['Canary Rockfish'],
                            taxonomy: 'Sebastes pinniger',
                        },
                    },
                    weight: 10,
                    count: 3,
                },
            ],
        },
        {
            type: 'disp-wm-group',
            disposition: 'Discarded',
            weightMethod: 'Actual Weight - Subsample',
            catchItems: [
                {
                    type: 'wcgop-catch',
                    catchNum: 2,
                    catchContent: {unsorted: true},  // observer cant sort everything, so weighs mixed species together
                    baskets: [
                        // we know this is UNSORTED because of the catch content here
                        {
                            count: 10,
                            weight: 15,
                        },
                        {
                            count: 2,
                            weight: 4,
                            isPartial: true, // flag if observer doesn't fill up last basket
                        },
                    ],
                    children: [
                        {
                            type: 'wcgop-catch',
                            catchContent: {
                                taxonomyAlias: {
                                    // abbreviated version
                                    commonName: ['Arrowtooth Flounder'],
                                    taxonomy: 'Atheresthes stomias',
                                },
                            },
                            baskets: [
                                // we know this is SORTED because of catch content here
                                {
                                    count: 10,
                                    weight: 10,
                                },
                            ],
                        },
                    ],
                },
            ],
        },
    ];
}
```

#### Possible Ungrouped Structure:
```js
{
    type: 'operation';
    catches: [
        {
            type: 'wcgop-catch',
            catchNum: 1,
            disposition: 'Discarded',
            weightMethod: 'Actual Weight - Whole Haul',
            catchContent: {
                taxonomyAlias: {
                    // abbreviated version
                    commonNames: ['Sablefish', 'Black Cod'],
                    taxonomy: 'Anoplopoma fimbria',
                },
            },
            weight: 20, // could be split out into sorted baskets array here too
            count: 15,
        },
        {
            type: 'wcgop-catch',
            catchNum: 2,
            disposition: 'Discarded',
            weightMethod: 'Actual Weight - Subsample',
            catchContent: {unsorted: true},  // observer cant sort everything, so weighs mixed species together
            baskets: [
                // we know this is UNSORTED because of the catch content here
                {
                    count: 10,
                    weight: 15,
                },
                {
                    count: 2,
                    weight: 4,
                    isPartial: true, // flag if observer doesn't fill up last basket
                },
            ],
            subsamples: [
                {
                    type: 'wcgop-catch',
                    catchContent: {
                        taxonomyAlias: {
                            // abbreviated version
                            commonName: ['Arrowtooth Flounder'],
                            taxonomy: 'Atheresthes stomias',
                        },
                    },
                    baskets: [
                        // we know this is SORTED because of catch content here
                        {
                            count: 10,
                            weight: 10,
                        },
                    ],
                },
                {
                    type: 'wcgop-catch',
                    catchContent: {
                        taxonomyAlias: {
                            // abbreviated version
                            commonName: ['Eulachon'],
                            taxonomy: 'Thaleichthys pacificus',
                        },
                    },
                    baskets: [
                        // we know this is SORTED because of catch content here
                        {
                            count: 30,
                            weight: 25,
                        },
                    ],
                },
            ],
        },
        {
            type: 'wcgop-catch',
            catchNum: 3,
            disposition: 'Discarded',
            weightMethod: 'Actual Weight - Whole Haul',
            catchContent: {
                taxonomyAlias: {
                    // abbreviated version
                    commonNames: ['Canary Rockfish'],
                    taxonomy: 'Sebastes pinniger',
                },
            },
            weight: 10, // could be split out into sorted baskets array here too
            count: 3,
        }
    ];
}
```




