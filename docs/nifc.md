# nifc

A [dbdcx](https://github.com/dbdcx/dbdc-extension-sdk) extension. The current wildfires of the United States and their perimeters, from the National Interagency Fire Center.

It is a port of the functions for this source in the DuckDB extension [opendata](https://github.com/am2222/duckdb-opendata),
and keeps their names, arguments and columns.

| Function | |
| --- | --- |
| [`nifc_fire_incidents`](#nifc_fire_incidents) | Current wildfires, as points |
| [`nifc_fire_perimeters`](#nifc_fire_perimeters) | The perimeters of current wildfires |

An argument that is left out or NULL has its default. Some names are words of SQL and need quotes, e.g. `"where" => …`.

Geometries are WKT. SQL casts them: `geometry::geography`.

A value that does not have the type of its column is NULL.

Times are as the source has them, many in milliseconds since 1970.

## Access

The host has to grant the functions the origin `https://services3.arcgis.com`. In a browser the source also has to allow requests from other origins (CORS).

## Functions

### nifc_fire_incidents

`nifc_fire_incidents(bbox, where => …, max_allowable_offset => …, page_size => …)`: Current wildfires, as points.

```sql
SELECT * FROM nifc_fire_incidents('-125.0,24.0,-66.0,50.0') LIMIT 10
```

| Argument | Type | Default | |
| --- | --- | --- | --- |
| `bbox` | varchar | required | west,south,east,north in EPSG:4326 |
| `where` | varchar |  | ArcGIS WHERE clause on the layer's fields (not sent when NULL) |
| `max_allowable_offset` | double | 0.0001 | simplify geometry by this many degrees (0.0001 is about 10 m); 0 for full detail; at least 0 |
| `page_size` | bigint | 1000 | features per request (the service's maxRecordCount is 2000); at least 1 |

| Column | Type | |
| --- | --- | --- |
| `OBJECTID` | bigint | Row id assigned by ArcGIS. |
| `SourceOID` | bigint | OBJECTID of the source record in the source dataset providing the attribution. |
| `ABCDMisc` | varchar | USDA Forest Service FireCode used to track and compile initial attack suppression costs for size class A, B, C and D fires on Forest Service lands. |
| `ADSPermissionState` | varchar | IRWIN authoritative-data-source permission state that decides which system may update the record: DEFAULT (CAD), ICS209, FIREREPORTING, CERTIFIED. |
| `ContainmentDateTime` | bigint | Date and time the wildfire was declared contained (ms since epoch, UTC). |
| `ControlDateTime` | bigint | Date and time the wildfire was declared under control (ms since epoch, UTC). |
| `CreatedBySystem` | varchar | ArcGIS Server username of the system that created the IRWIN incident record (e.g. a CAD system, ics209, iffrs, IROC). |
| `IncidentSize` | double | Reported size of the fire in acres; minimum 0.1. Used by the service's fall-off rules. |
| `DiscoveryAcres` | double | Estimated acres burning when the fire was first reported, including unburned and unburnable islands inside the perimeter. |
| `DispatchCenterID` | varchar | Unique identifier of the dispatch center responsible for supporting the incident. |
| `EstimatedCostToDate` | double | Total estimated cost of the incident to date (USD). |
| `FinalAcres` | double | Reported final acreage of the incident. |
| `FinalFireReportApprovedByTitle` | varchar | Title of the person who approved the final fire report for the incident. |
| `FinalFireReportApprovedByUnit` | varchar | NWCG Unit ID of the person who approved the final fire report for the incident. |
| `FinalFireReportApprovedDate` | bigint | Date the final fire report for the incident was approved (ms since epoch, UTC). |
| `FireBehaviorGeneral` | varchar | General category of how the fire is currently reacting to fuel, weather and topography: Minimal, Moderate, Active, Extreme. |
| `FireBehaviorGeneral1` | varchar | More specific category further describing the general fire behavior (first of three). |
| `FireBehaviorGeneral2` | varchar | More specific category further describing the general fire behavior (second of three). |
| `FireBehaviorGeneral3` | varchar | More specific category further describing the general fire behavior (third of three). |
| `FireCause` | varchar | Broad cause classification of the fire: Human, Natural, Undetermined. |
| `FireCauseGeneral` | varchar | General cause of ignition, e.g. Arson, Debris and Open Burning, Equipment and Vehicle Use, Fireworks, Natural, Power Generation/Transmission/Distribution, Smoking, Undetermined, … |
| `FireCauseSpecific` | varchar | Specific cause within the general cause, indicating more precisely the agency or circumstance that started the fire (e.g. Burn Barrel, Aircraft). |
| `FireCode` | varchar | Interagency code used to track and compile emergency fire suppression costs for the incident. |
| `FireDepartmentID` | varchar | U.S. Fire Administration (USFA) national fire department identifier, for departments that have no NWCG Unit ID. |
| `FireDiscoveryDateTime` | bigint | Date and time the fire was reported as discovered or confirmed to exist; may serve as the start date (ms since epoch, UTC). |
| `FireMgmtComplexity` | varchar | Highest management complexity level used to manage the fire: Type 1-5 Incident, Type 1-3 Prescribed Fire, Complex Incident. |
| `FireOutDateTime` | bigint | Date and time the fire was declared out (ms since epoch, UTC). |
| `FireStrategyConfinePercent` | bigint | Percent of the incident area under the "Confine" suppression strategy. |
| `FireStrategyFullSuppPercent` | bigint | Percent of the incident area under the "Full Suppression" strategy. |
| `FireStrategyMonitorPercent` | bigint | Percent of the incident area under the "Monitor" strategy. |
| `FireStrategyPointZonePercent` | bigint | Percent of the incident area under the "Point Zone Protection" strategy. |
| `FSJobCode` | varchar | Forest Service job accounting code for the incident; usually shown as the 2-character prefix of the FireCode. |
| `FSOverrideCode` | varchar | Forest Service override code for the incident, usually the 4-character suffix of the FireCode (e.g. 1502 when the FS assists DOI). |
| `GACC` | varchar | Geographic Area Coordination Center at the point of origin, e.g. AICC (Alaska), EACC, GBCC, NRCC, NWCC, ONCC, OSCC, RMCC, SACC, SWCC, … |
| `ICS209ReportDateTime` | bigint | Date and time of the latest approved ICS-209 report (ms since epoch, UTC). |
| `ICS209ReportForTimePeriodFrom` | bigint | Start of the time period covered by the current ICS-209 submission (ms since epoch, UTC). |
| `ICS209ReportForTimePeriodTo` | bigint | End of the time period covered by the current ICS-209 submission (ms since epoch, UTC). |
| `ICS209ReportStatus` | varchar | Version of the ICS-209 report: I = initial, U = update, F = final. |
| `IncidentManagementOrganization` | varchar | Incident management organization assigned: Type 1/2/3 Team, Complex Incident Management Team, Type 3/4/5 IC, Area Command, NIMO, …; null if no team is assigned. |
| `IncidentName` | varchar | Name assigned to the incident. |
| `IncidentShortDescription` | varchar | General descriptive location of the incident, such as the distance from an identifiable town. |
| `IncidentTypeCategory` | varchar | Event category within the event kind: WF = Wildfire, RX = Prescribed Fire, CX = Incident Complex. |
| `IncidentTypeKind` | varchar | High-level kind of incident or event: FI = Fire (the only kind in this service). |
| `InitialLatitude` | double | Latitude of the initially reported point of origin (decimal degrees). |
| `InitialLongitude` | double | Longitude of the initially reported point of origin (decimal degrees). |
| `InitialResponseAcres` | double | Estimated acres burning when the incident commander arrived and did the initial size-up; minimum 0.1. |
| `InitialResponseDateTime` | bigint | Date and time of the initial response, when the incident commander arrived and did the initial size-up (ms since epoch, UTC). |
| `IrwinID` | varchar | Unique identifier of the incident record in IRWIN (Integrated Reporting of Wildland Fire Information). |
| `IsFireCauseInvestigated` | bigint | Whether an investigation to determine the fire's cause is underway or completed (1 = yes, 0 = no). |
| `IsFireCodeRequested` | bigint | Whether a FireCode needs to be generated for the incident (1 = yes, 0 = no). |
| `IsFSAssisted` | bigint | Whether the Forest Service assisted on an incident outside its jurisdiction (1 = yes, 0 = no). |
| `IsMultiJurisdictional` | bigint | Whether the incident covers multiple jurisdictions (1 = yes, 0 = no). |
| `IsReimbursable` | bigint | Whether the cost of the incident may be another agency's responsibility (1 = yes, 0 = no). |
| `IsTrespass` | bigint | Whether the incident is a trespass claim or a bill will be pursued (1 = yes, 0 = no). |
| `IsUnifiedCommand` | bigint | Whether the incident is managed under Unified Command, with multiple agencies sharing one command post and Incident Action Plan (1 = yes, 0 = no). |
| `LocalIncidentIdentifier` | varchar | Number or code that uniquely identifies the incident for a local fire management organization within a calendar year. |
| `ModifiedBySystem` | varchar | ArcGIS Server username of the system that last modified the IRWIN incident record. |
| `PercentContained` | double | Percent of the incident area that is no longer active. |
| `PercentPerimeterToBeContained` | double | Percent of the perimeter left to be completed; not used for fires managed only under a monitor strategy (not currently passed by ICS-209). |
| `POOCity` | varchar | Closest city to the point of origin. |
| `POOCounty` | varchar | Name of the county or equivalent at the point of origin. |
| `POODispatchCenterID` | varchar | Identifier of the dispatch center whose area contains the point of origin. |
| `POOFips` | varchar | 5-digit county FIPS code at the point of origin (2-digit state code + 3-digit county code). |
| `POOJurisdictionalAgency` | varchar | Agency with land and resource management responsibility for the incident under federal, state or local law. |
| `POOJurisdictionalUnit` | varchar | NWCG Unit ID of the unit with jurisdiction over the land at the point of origin. |
| `POOJurisdictionalUnitParentUnit` | varchar | Unit ID of the parent of the jurisdictional unit, such as a BLM State Office or USFS Regional Office. |
| `POOLandownerCategory` | varchar | Deeded landowner at the point of origin, specific: USFS, BLM, NPS, FWS, BIA, DOD, State, County, City, Tribal, Private, ANC, … |
| `POOLandownerKind` | varchar | Deeded landowner at the point of origin, broad: Federal, State, Local, Private, Sovereign, Foreign, Other. |
| `POOLegalDescPrincipalMeridian` | varchar | Principal meridian of the PLSS legal description (section, township, range) at the point of origin. |
| `POOLegalDescQtr` | varchar | Quarter section of the PLSS legal description at the point of origin. |
| `POOLegalDescQtrQtr` | varchar | Quarter-quarter section of the PLSS legal description at the point of origin. |
| `POOLegalDescRange` | varchar | Range of the PLSS legal description at the point of origin. |
| `POOLegalDescSection` | bigint | Section number of the PLSS legal description at the point of origin. |
| `POOLegalDescTownship` | varchar | Township of the PLSS legal description at the point of origin. |
| `POOPredictiveServiceAreaID` | varchar | Predictive Service Area (area of similar climate based on RAWS weather data) containing the point of origin. |
| `POOProtectingAgency` | varchar | Agency with protection responsibility at the point of origin. |
| `POOProtectingUnit` | varchar | NWCG Unit ID of the unit providing direct incident management at the point of origin, by jurisdiction, law, contract or agreement. |
| `POOState` | varchar | State alpha code at the point of origin (e.g. US-CA). |
| `PredominantFuelGroup` | varchar | Fuel group that best represents fire behavior in the incident area: Grass, Grass/Shrub, Shrub, Brush, Timber Understory, Timber Litter, Slash/Blow Down, Non-Burnable. |
| `PredominantFuelModel` | varchar | Fuel model describing the fuels in most of the incident area (e.g. GS1, TL3). |
| `PrimaryFuelModel` | varchar | Fuel model (Anderson 13, e.g. Short Grass, Chaparral, Closed Timber Litter) that best represents the primary carrier of the fire for the reporting period. |
| `SecondaryFuelModel` | varchar | Fuel model that best represents the secondary carrier of the fire for the reporting period. |
| `TotalIncidentPersonnel` | bigint | Total number of personnel assigned, including overhead, crews, helicopter, engine and camp crew members. |
| `UniqueFireIdentifier` | varchar | Unique wildland fire id in the form yyyy-SSUUUU-xxxxxx: calendar year, point-of-origin protecting unit, local incident identifier. |
| `WFDSSDecisionStatus` | varchar | State of the WFDSS decision for the incident: Approved Decision, Pending Decision, No Decision. |
| `EstimatedFinalCost` | double | Estimated cost of the documented, approved incident strategy (USD); part of the strategic decision. |
| `OrganizationalAssessment` | varchar | Recommended management organization from the Risk and Complexity Assessment, e.g. Type 1/2/3 Team, Type 3/4/5 IC, Complex IMT, NIMO; may differ from the current organization. |
| `StrategicDecisionPublishDate` | bigint | Date agency administrators published (approved) the strategic decision document (ms since epoch, UTC). |
| `CreatedOnDateTime_dt` | bigint | Date and time the IRWIN incident record was created (ms since epoch, UTC). |
| `ModifiedOnDateTime_dt` | bigint | Date and time the IRWIN incident record was last modified (ms since epoch, UTC); used by the service's fall-off rules. |
| `ActiveFireCandidate` | bigint |  |
| `IsCpxChild` | bigint | Whether the incident is part of a complex (1 = yes, 0 = no). |
| `CpxName` | varchar | Incident name of the parent complex. |
| `CpxID` | varchar | IRWIN ID of the parent complex record. |
| `SourceGlobalID` | varchar | GlobalID of the source record in the source dataset. |
| `GlobalID` | varchar | Globally unique row id assigned by ArcGIS. |
| `IncidentComplexityLevel` | varchar | Current management complexity level of the incident, from an incident complexity analysis: Type 1-5 Incident, Complex Incident. |
| `geometry` | varchar (WKT) | esriGeometryPoint, EPSG:4326 |

### nifc_fire_perimeters

`nifc_fire_perimeters(bbox, where => …, max_allowable_offset => …, page_size => …)`: The perimeters of current wildfires.

```sql
SELECT * FROM nifc_fire_perimeters('-125.0,24.0,-66.0,50.0') LIMIT 10
```

| Argument | Type | Default | |
| --- | --- | --- | --- |
| `bbox` | varchar | required | west,south,east,north in EPSG:4326 |
| `where` | varchar |  | ArcGIS WHERE clause on the layer's fields (not sent when NULL) |
| `max_allowable_offset` | double | 0.0001 | simplify geometry by this many degrees (0.0001 is about 10 m); 0 for full detail; at least 0 |
| `page_size` | bigint | 1000 | features per request (the service's maxRecordCount is 2000); at least 1 |

| Column | Type | |
| --- | --- | --- |
| `OBJECTID` | bigint | Row id assigned by ArcGIS. |
| `poly_SourceOID` | bigint | OBJECTID of the source record in the dataset providing the polygon. |
| `poly_IncidentName` | varchar | Incident name as stored in the polygon source record. |
| `poly_FeatureCategory` | varchar | Type of wildland fire polygon (e.g. Wildfire Daily Fire Perimeter). |
| `poly_MapMethod` | varchar | How the polygon was derived, e.g. GPS-Walked, Hand Sketch, Image Interpretation, IR Image Interpretation, Mixed Methods, Modeled, …; a hint at data quality. |
| `poly_GISAcres` | double | Acreage of the polygon as stored in the polygon source record. |
| `poly_DeleteThis` | varchar | Editing flag telling editors to remove a feature added in error: Yes, No. |
| `poly_FeatureAccess` | varchar | Who may view the feature: Public, Cooperators, Incident, Restricted. This service only includes Public polygons. |
| `poly_FeatureStatus` | varchar | Approval status of the source polygon; this service only includes Approved polygons. |
| `poly_IsVisible` | varchar | Map display flag: Yes, No. This service only includes polygons set to Yes. |
| `poly_CreateDate` | bigint | System date and time the source polygon record was created (ms since epoch, UTC). |
| `poly_DateCurrent` | bigint | System date and time the source polygon record was last edited (ms since epoch, UTC). |
| `poly_PolygonDateTime` | bigint | Date and time the polygon data was captured in the field (ms since epoch, UTC). |
| `poly_IRWINID` | varchar | IRWIN ID stored in the polygon record. |
| `poly_FORID` | varchar | FORID (Fire Occurrence Reporting id) stored in the polygon record. |
| `poly_Acres_AutoCalc` | double | System-calculated area of the polygon in geodesic WGS84 acres. |
| `poly_SourceGlobalID` | varchar | GlobalID of the source record in the dataset providing the polygon. |
| `poly_Source` | varchar | Source dataset providing the polygon (e.g. 2026 NIFS). |
| `attr_SourceOID` | bigint | OBJECTID of the source record in the source dataset providing the attribution. |
| `attr_ABCDMisc` | varchar | USDA Forest Service FireCode used to track and compile initial attack suppression costs for size class A, B, C and D fires on Forest Service lands. |
| `attr_ADSPermissionState` | varchar | IRWIN authoritative-data-source permission state that decides which system may update the record: DEFAULT (CAD), ICS209, FIREREPORTING, CERTIFIED. |
| `attr_CalculatedAcres` | double | Acres calculated by technical means (e.g. infrared) from the fire's geospatial perimeter, including unburned and unburnable islands; minimum 0.1. |
| `attr_ContainmentDateTime` | bigint | Date and time the wildfire was declared contained (ms since epoch, UTC). |
| `attr_ControlDateTime` | bigint | Date and time the wildfire was declared under control (ms since epoch, UTC). |
| `attr_CreatedBySystem` | varchar | ArcGIS Server username of the system that created the IRWIN incident record (e.g. a CAD system, ics209, iffrs, IROC). |
| `attr_IncidentSize` | double | Reported size of the fire in acres; minimum 0.1. Used by the service's fall-off rules. |
| `attr_DiscoveryAcres` | double | Estimated acres burning when the fire was first reported, including unburned and unburnable islands inside the perimeter. |
| `attr_DispatchCenterID` | varchar | Unique identifier of the dispatch center responsible for supporting the incident. |
| `attr_EstimatedCostToDate` | double | Total estimated cost of the incident to date (USD). |
| `attr_FinalAcres` | double | Reported final acreage of the incident. |
| `attr_FFReportApprovedByTitle` | varchar | Title of the person who approved the final fire report for the incident. |
| `attr_FFReportApprovedByUnit` | varchar | NWCG Unit ID of the person who approved the final fire report for the incident. |
| `attr_FFReportApprovedDate` | bigint | Date the final fire report for the incident was approved (ms since epoch, UTC). |
| `attr_FireBehaviorGeneral` | varchar | General category of how the fire is currently reacting to fuel, weather and topography: Minimal, Moderate, Active, Extreme. |
| `attr_FireBehaviorGeneral1` | varchar | More specific category further describing the general fire behavior (first of three). |
| `attr_FireBehaviorGeneral2` | varchar | More specific category further describing the general fire behavior (second of three). |
| `attr_FireBehaviorGeneral3` | varchar | More specific category further describing the general fire behavior (third of three). |
| `attr_FireCause` | varchar | Broad cause classification of the fire: Human, Natural, Undetermined. |
| `attr_FireCauseGeneral` | varchar | General cause of ignition, e.g. Arson, Debris and Open Burning, Equipment and Vehicle Use, Fireworks, Natural, Power Generation/Transmission/Distribution, Smoking, Undetermined, … |
| `attr_FireCauseSpecific` | varchar | Specific cause within the general cause, indicating more precisely the agency or circumstance that started the fire (e.g. Burn Barrel, Aircraft). |
| `attr_FireCode` | varchar | Interagency code used to track and compile emergency fire suppression costs for the incident. |
| `attr_FireDepartmentID` | varchar | U.S. Fire Administration (USFA) national fire department identifier, for departments that have no NWCG Unit ID. |
| `attr_FireDiscoveryDateTime` | bigint | Date and time the fire was reported as discovered or confirmed to exist; may serve as the start date (ms since epoch, UTC). |
| `attr_FireMgmtComplexity` | varchar | Highest management complexity level used to manage the fire: Type 1-5 Incident, Type 1-3 Prescribed Fire, Complex Incident. |
| `attr_FireOutDateTime` | bigint | Date and time the fire was declared out (ms since epoch, UTC). |
| `attr_FireStrategyConfinePercent` | bigint | Percent of the incident area under the "Confine" suppression strategy. |
| `attr_FireStrategyFullSuppPrcnt` | bigint | Percent of the incident area under the "Full Suppression" strategy. |
| `attr_FireStrategyMonitorPercent` | bigint | Percent of the incident area under the "Monitor" strategy. |
| `attr_FireStrategyPointZonePrcnt` | bigint | Percent of the incident area under the "Point Zone Protection" strategy. |
| `attr_FSJobCode` | varchar | Forest Service job accounting code for the incident; usually shown as the 2-character prefix of the FireCode. |
| `attr_FSOverrideCode` | varchar | Forest Service override code for the incident, usually the 4-character suffix of the FireCode (e.g. 1502 when the FS assists DOI). |
| `attr_GACC` | varchar | Geographic Area Coordination Center at the point of origin, e.g. AICC (Alaska), EACC, GBCC, NRCC, NWCC, ONCC, OSCC, RMCC, SACC, SWCC, … |
| `attr_ICS209ReportDateTime` | bigint | Date and time of the latest approved ICS-209 report (ms since epoch, UTC). |
| `attr_ICS209RptForTimePeriodFrom` | bigint | Start of the time period covered by the current ICS-209 submission (ms since epoch, UTC). |
| `attr_ICS209RptForTimePeriodTo` | bigint | End of the time period covered by the current ICS-209 submission (ms since epoch, UTC). |
| `attr_ICS209ReportStatus` | varchar | Version of the ICS-209 report: I = initial, U = update, F = final. |
| `attr_IncidentManagementOrg` | varchar | Incident management organization assigned: Type 1/2/3 Team, Complex Incident Management Team, Type 3/4/5 IC, Area Command, NIMO, …; null if no team is assigned. |
| `attr_IncidentName` | varchar | Name assigned to the incident. |
| `attr_IncidentShortDescription` | varchar | General descriptive location of the incident, such as the distance from an identifiable town. |
| `attr_IncidentTypeCategory` | varchar | Event category within the event kind: WF = Wildfire, RX = Prescribed Fire, CX = Incident Complex. |
| `attr_IncidentTypeKind` | varchar | High-level kind of incident or event: FI = Fire (the only kind in this service). |
| `attr_InitialLatitude` | double | Latitude of the initially reported point of origin (decimal degrees). |
| `attr_InitialLongitude` | double | Longitude of the initially reported point of origin (decimal degrees). |
| `attr_InitialResponseAcres` | double | Estimated acres burning when the incident commander arrived and did the initial size-up; minimum 0.1. |
| `attr_InitialResponseDateTime` | bigint | Date and time of the initial response, when the incident commander arrived and did the initial size-up (ms since epoch, UTC). |
| `attr_IrwinID` | varchar | Unique identifier of the incident record in IRWIN (Integrated Reporting of Wildland Fire Information). |
| `attr_IsFireCauseInvestigated` | bigint | Whether an investigation to determine the fire's cause is underway or completed (1 = yes, 0 = no). |
| `attr_IsFireCodeRequested` | bigint | Whether a FireCode needs to be generated for the incident (1 = yes, 0 = no). |
| `attr_IsFSAssisted` | bigint | Whether the Forest Service assisted on an incident outside its jurisdiction (1 = yes, 0 = no). |
| `attr_IsMultiJurisdictional` | bigint | Whether the incident covers multiple jurisdictions (1 = yes, 0 = no). |
| `attr_IsReimbursable` | bigint | Whether the cost of the incident may be another agency's responsibility (1 = yes, 0 = no). |
| `attr_IsTrespass` | bigint | Whether the incident is a trespass claim or a bill will be pursued (1 = yes, 0 = no). |
| `attr_IsUnifiedCommand` | bigint | Whether the incident is managed under Unified Command, with multiple agencies sharing one command post and Incident Action Plan (1 = yes, 0 = no). |
| `attr_LocalIncidentIdentifier` | varchar | Number or code that uniquely identifies the incident for a local fire management organization within a calendar year. |
| `attr_ModifiedBySystem` | varchar | ArcGIS Server username of the system that last modified the IRWIN incident record. |
| `attr_PercentContained` | double | Percent of the incident area that is no longer active. |
| `attr_PercentPerimToBeContained` | double | Percent of the perimeter left to be completed; not used for fires managed only under a monitor strategy (not currently passed by ICS-209). |
| `attr_POOCity` | varchar | Closest city to the point of origin. |
| `attr_POOCounty` | varchar | Name of the county or equivalent at the point of origin. |
| `attr_POODispatchCenterID` | varchar | Identifier of the dispatch center whose area contains the point of origin. |
| `attr_POOFips` | varchar | 5-digit county FIPS code at the point of origin (2-digit state code + 3-digit county code). |
| `attr_POOJurisdictionalAgency` | varchar | Agency with land and resource management responsibility for the incident under federal, state or local law. |
| `attr_POOJurisdictionalUnit` | varchar | NWCG Unit ID of the unit with jurisdiction over the land at the point of origin. |
| `attr_POOJurisdictUnitParentUnit` | varchar | Unit ID of the parent of the jurisdictional unit, such as a BLM State Office or USFS Regional Office. |
| `attr_POOLandownerCategory` | varchar | Deeded landowner at the point of origin, specific: USFS, BLM, NPS, FWS, BIA, DOD, State, County, City, Tribal, Private, ANC, … |
| `attr_POOLandownerKind` | varchar | Deeded landowner at the point of origin, broad: Federal, State, Local, Private, Sovereign, Foreign, Other. |
| `attr_POOLegalDescPrincipalMerid` | varchar | Principal meridian of the PLSS legal description (section, township, range) at the point of origin. |
| `attr_POOLegalDescQtr` | varchar | Quarter section of the PLSS legal description at the point of origin. |
| `attr_POOLegalDescQtrQtr` | varchar | Quarter-quarter section of the PLSS legal description at the point of origin. |
| `attr_POOLegalDescRange` | varchar | Range of the PLSS legal description at the point of origin. |
| `attr_POOLegalDescSection` | bigint | Section number of the PLSS legal description at the point of origin. |
| `attr_POOLegalDescTownship` | varchar | Township of the PLSS legal description at the point of origin. |
| `attr_POOPredictiveServiceAreaID` | varchar | Predictive Service Area (area of similar climate based on RAWS weather data) containing the point of origin. |
| `attr_POOProtectingAgency` | varchar | Agency with protection responsibility at the point of origin. |
| `attr_POOProtectingUnit` | varchar | NWCG Unit ID of the unit providing direct incident management at the point of origin, by jurisdiction, law, contract or agreement. |
| `attr_POOState` | varchar | State alpha code at the point of origin (e.g. US-CA). |
| `attr_PredominantFuelGroup` | varchar | Fuel group that best represents fire behavior in the incident area: Grass, Grass/Shrub, Shrub, Brush, Timber Understory, Timber Litter, Slash/Blow Down, Non-Burnable. |
| `attr_PredominantFuelModel` | varchar | Fuel model describing the fuels in most of the incident area (e.g. GS1, TL3). |
| `attr_PrimaryFuelModel` | varchar | Fuel model (Anderson 13, e.g. Short Grass, Chaparral, Closed Timber Litter) that best represents the primary carrier of the fire for the reporting period. |
| `attr_SecondaryFuelModel` | varchar | Fuel model that best represents the secondary carrier of the fire for the reporting period. |
| `attr_TotalIncidentPersonnel` | bigint | Total number of personnel assigned, including overhead, crews, helicopter, engine and camp crew members. |
| `attr_UniqueFireIdentifier` | varchar | Unique wildland fire id in the form yyyy-SSUUUU-xxxxxx: calendar year, point-of-origin protecting unit, local incident identifier. |
| `attr_FORID` | varchar | Unique identifier of the incident record in the FODR (Fire Occurrence Data Records) database. |
| `attr_WFDSSDecisionStatus` | varchar | State of the WFDSS decision for the incident: Approved Decision, Pending Decision, No Decision. |
| `attr_EstimatedFinalCost` | double | Estimated cost of the documented, approved incident strategy (USD); part of the strategic decision. |
| `attr_OrganizationalAssessment` | varchar | Recommended management organization from the Risk and Complexity Assessment, e.g. Type 1/2/3 Team, Type 3/4/5 IC, Complex IMT, NIMO; may differ from the current organization. |
| `attr_StratDecisionPublishDate` | bigint | Date agency administrators published (approved) the strategic decision document (ms since epoch, UTC). |
| `attr_CreatedOnDateTime_dt` | bigint | Date and time the IRWIN incident record was created (ms since epoch, UTC). |
| `attr_ModifiedOnDateTime_dt` | bigint | Date and time the IRWIN incident record was last modified (ms since epoch, UTC); used by the service's fall-off rules. |
| `attr_Source` | varchar | Source dataset of the record's attribution (e.g. IRWIN). |
| `attr_ActiveFireCandidate` | bigint |  |
| `attr_IsCpxChild` | bigint | Whether the incident is part of a complex (1 = yes, 0 = no). |
| `attr_CpxName` | varchar | Incident name of the parent complex. |
| `attr_CpxID` | varchar | IRWIN ID of the parent complex record. |
| `attr_SourceGlobalID` | varchar | GlobalID of the source record in the source dataset. |
| `GlobalID` | varchar | Globally unique row id assigned by ArcGIS. |
| `Shape__Area` | double | Area of the geometry in the service's spatial reference units. |
| `Shape__Length` | double | Length of the geometry's boundary in the service's spatial reference units. |
| `attr_IncidentComplexityLevel` | varchar | Current management complexity level of the incident, from an incident complexity analysis: Type 1-5 Incident, Complex Incident. |
| `geometry` | varchar (WKT) | esriGeometryPolygon, EPSG:4326 |

## How it reads

Planning sends no requests: the columns are part of the extension, and wrong arguments fail there.

One worker asks the ArcGIS server for pages of GeoJSON with only the columns of the function, or with
all fields if their names are too long for a URL. It asks for one page, then for 2
and 4 at a time, until a page is not full and the server does not say that there is more. Features are parsed one by one, so
the memory has the texts of the pages, but not their parsed features.

Requests are sent up to 3 times if they fail or the server answers 500, 502, 503 or 504. Events for the log of the host are
`read`, with the `rows`, and `retry`, with the `url` and the `status`.

## Build and test

`bazel build //:nifc` builds `bazel-bin/nifc.wasm`. `bazel test //...` runs the tests, rustfmt and clippy:

- `unit_test` tests the parts of the reader.
- `read_test` runs the compiled extension with `dbdcx-driver`, which answers its requests with short excerpts of real answers
  in `tests/`.
- `hyper_test_chromium` installs the extension in Hyper and plans the functions there. It sends no requests.

### How this repository uses the SDK

The SDK is the Bazel module `dbdcx`, pinned to a commit in `MODULE.bazel`. It brings the rule `dbdcx_rust`, the crate
`dbdcx` with its Arrow crates, the test hosts and the lint tests. Bazel reads some things only from the root module, so
this repository repeats them and has to update them with the pin:

- the Rust toolchain (`MODULE.bazel`)
- `.bazelversion`, and the flags of `.bazelrc`, e.g. for the isolated crates of the SDK
- the SDK workflow commit in `.github/workflows/build.yml` and `.github/workflows/release.yml`

To change the SDK and the extension together, point Bazel to a local checkout in `.bazelrc.user`, which git ignores:

```
common --override_module=dbdcx=/absolute/path/to/dbdc-extension-sdk
```

Afterwards push the SDK, update `commit` in `MODULE.bazel` and in both workflows, and test without the override.

## License

The functions are from [duckdb-opendata](https://github.com/am2222/duckdb-opendata), which is under the
[MIT license](../LICENSE-duckdb-opendata). The data:

| Source | License | Attribution |
| --- | --- | --- |
| [nifc_fire_incidents](https://data-nifc.opendata.arcgis.com/) | Public Domain (U.S. Government work) | National Interagency Fire Center, Wildland Fire Interagency Geospatial Services (WFIGS) |
| [nifc_fire_perimeters](https://data-nifc.opendata.arcgis.com/) | Public Domain (U.S. Government work) | National Interagency Fire Center, Wildland Fire Interagency Geospatial Services (WFIGS) |
