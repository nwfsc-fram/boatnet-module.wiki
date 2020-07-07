### Summary
The WCGOP catch typescript interface serves as template used to store data related to sampling done within each haul of a WCGOP-observed trip.  Under the revised catch model, catch data is stored in an array under the [WcgopOperation](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-operation.ts) interface.  Each catch document in the operations array should have a top-level document that conforms to the [dispWMGroup](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/dispWMGroup.ts) interface, which groups catch data based on the weight method and disposition recorded.  Each top-level document will also contain an array of catch items using the [WcgopCatchNew](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/wcgop/wcgop-catch-new.ts) interface, where data related to sampling will be stored.  WcgopCatchNew extends the [BaseCatch](https://github.com/nwfsc-fram/boatnet-module/blob/bn-models/bn-models/src/models/_base/base-catch.ts) interface, making attributes from that interface available as well.  

General structure is:

```js
{
    "type": "wcgop-operation",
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

| Weight Method | WM ID | Equation |
| ------------- | ------| -------- |
| Actual Weight | 1 | Direct Entry (No Calculation) |


