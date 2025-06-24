# Traffic Signal Optimization

## Enhancements in Scripts
Connected the SDW database to get the `SDW.trfSignalizedIntersection`, and `SDW.trpROADYORK`

Categorized the traffic signals into regional, local, and provincial ownership.

Added all local road names that intersect with each regional road segment.


## Traffic Signal Opportunity Map
![map screenshot](Images/map%20screenshot.png)

Yellow represents a low opportunity score, and red represents a high opportunity score.

Black indicates either a missing record in the `SDW.trfSignalizedIntersection` dataset or no matching entry in` SDW.trpROADSEGMENTID` for the corresponding record in `SDW.trpROADYORK`


### TODO1:
Too Many Missing Values.

Explore other datasets in SDW, different datasets may produce similar outcomes but with less missing values. eg. `SDW.trpROADINTERSECTION`.

### TODO2:
Need an invitation to ArcGIS Online if migrating to Power BI.
<img src="Images/img.png" alt="Map Screenshot" width="300"/>


