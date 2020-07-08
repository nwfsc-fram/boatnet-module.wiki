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

### Catch Weight Methods

The weight methods used by observers in the field will determine what attributes will be stored in the sub-level catch documents.  These attributes will be used to calculate the total weight for each sub-level catch, as well as the total weight for each dispWmGroup.

The following are the available weight methods and corresponding catch weight calculations:

| Weight Method | WM ID | Catch Weight Equation | Gear | Description |
| ------------- | ------| -------- | ----------- | ------------ |
| Actual Weight - Whole Haul | 20 | = SUM(CATCH ITEM WEIGHTS) + SUM(BASKET WEIGHTS) | TRAWL | Sum of all weights taken |
| Actual Weight - Subsample | 21 | TBD | TRAWL | |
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

### Catch Examples Using Different Weight Methods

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
                            "type": "sorted-basket",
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
* Should the weights be tucked into baskets?  This might make things more seamless with other weight methods...
* Should be store derived Catch Weight val (sum of all item weights) in the top-level grouping?
* Do these records ever have "baskets" / CAB / species_comp_baskets?
* Should add another level that groups by catch num?  Grouping by WM & disposition effectively eliminates the need for catchNum...

Other Notes
* CAB is never used with this WM in Oracle
* Almost always used with ZMIS
* These may have baskets, which will add up to the sub-level catch weight

#### Actual Weight - Subsample
#### Basket Weight Determination
#### Obs. Total Catch - Retained
#### Other
#### Vessel Estimate
#### Extrapolation
#### Extrapolation
#### PHLB - Length/Weight
#### Tally Sample
#### Visual Experience
#### Visual Spatial
#### PHLB Length Weight Extrapolation