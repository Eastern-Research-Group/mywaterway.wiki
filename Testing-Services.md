### ATTAINS

* DOMAINS
  * [Get all domain values](https://attains.epa.gov/attains-public/api/domains)
  * [Get all domain SourceNames](https://attains.epa.gov/attains-public/api/domains?domainName=SourceName)
  * [Get all domain PollutantSourceType](https://attains.epa.gov/attains-public/api/domains?domainName=PollutantSourceType)
  * [Get all domain ParameterGroupCodeType](https://attains.epa.gov/attains-public/api/domains?domainName=ParameterGroupCodeType)
  * [Get all domain ParameterName](https://attains.epa.gov/attains-public/api/domains?domainName=ParameterName)
  * [Get Domain value for ReportingCycleStatusCode](https://attains.epa.gov/attains-public/api/domains?domainName=ReportingCycleStatusCode)
  * [Get Domain values for Use Names for an Organization](https://attains.epa.gov/attains-public/api/domains?domainName=UseName&context=TDECWR)

* Assessments
  * [Assessments Service - using Reporting Cycle and Assessment ID](https://attains.epa.gov/attains-public/api/assessments?organizationId=SDDENR&reportingCycle=2016&assessmentUnitIdentifier=SD-CH-R-BOX_ELDER_02)
  * [AssessmentUnits for entire State](https://attains.epa.gov/attains-public/api/assessmentUnits?stateCode=SD)
  * [AssessmentUnits for one assessmentUnitIdentifier](https://attains.epa.gov/attains-public/api/assessmentUnits?assessmentUnitIdentifier=TN05130203023_0310)

* Plans/Actions
  * [By HUC - e.g. 051302030106](https://attains.epa.gov/attains-public/api/plans?huc=051302030106)
  * [By State](https://attains.epa.gov/attains-public/api/actions?stateCode=SD)
  * [By ID](https://attains.epa.gov/attains-public/api/actions?ActionIdentifier=41180)

* [States](https://attains.epa.gov/attains-public/api/states)

* County
  * [Get County related data from ATTAINS for a State](https://attains.epa.gov/attains-public/api/impairments/SDDENR/2016/County)

* Organizations
  * [Get Organizations for a State](https://attains.epa.gov/attains-public/api/states/OK/organizations)
  * [Get reporting cycles for ATTAINS ORG](https://attains.epa.gov/attains-public/api/cycles/SDDENR)

* [Uses by ORG and Reporting Cycle](https://attains.epa.gov/attains-public/api/uses/TDECWR/2016)

* GeoSpatial
  * [ATTAINS_TIER1_Export LINE Query by Assessment ID](https://inlandwaters.geoplatform.gov/arcgis/rest/services/BETA/ATTAINS_TIER1_Export/MapServer/1/query?where=ASSESSMENT_UNIT_ID%3D%27TN05130203023_0310%27&text=&objectIds=&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&relationParam=&outFields=*&returnGeometry=true&returnTrueCurves=false&maxAllowableOffset=&geometryPrecision=&outSR=&returnIdsOnly=false&returnCountOnly=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&returnZ=false&returnM=false&gdbVersion=&returnDistinctValues=false&resultOffset=&resultRecordCount=&queryByDistance=&returnExtentsOnly=false&datumTransformation=&parameterValues=&rangeValues=&f=html)

### WATERS

### WQP

### GRTS

### WSIO
  * [Get WSIO field descriptions](https://gispub.epa.gov/arcgis/rest/services/r4/wsio/MapServer/2/query?where=Field_Name+in+%28%27NAME_HUC12%27%2C%27NAME_HUC06%27%2C%27LAND_PCT_WS%27%2C%27WATER_PCT_WS%27%2C%27STATE_MAJ_2013%27%2C%27TRIBE_PCT%27%2C%27COUNTY_MAJ%27%2C%27ECOREGION2013L3_1STCODE%27%2C%27FOREST_CDLNLCD11_PCT_WS%27%2C%27LC152_CDLNLCD11_PCT_WS%27%2C%27LC171_CDLNLCD11_PCT_WS%27%2C%27WETLANDS_CDLNLCD11_PCT_WS%27%2C%27LC131_CDLNLCD11_PCT_WS%27%2C%27N_INDEX_CDLNLCD11_PCT_WS%27%2C%27N_INDEX_CDLNLCD11_PCT_RZ%27%2C%27N_INDEX_CHG_2001_11_PCT_WS%27%2C%27PHWA_HEALTH_NDX_ST_2016%27%2C%27PHWA_HEALTH_NDX_ER_2016%27%2C%27URBAN_CDLNLCD11_PCT_WS%27%2C%27LC124_CDLNLCD11_PCT_WS%27%2C%27LC123_CDLNLCD11_PCT_WS%27%2C%27LC122_CDLNLCD11_PCT_WS%27%2C%27AG_CDLNLCD11_PCT_WS%27%2C%27CROP_CDLNLCD11_PCT_WS%27%2C%27PASTURE_CDLNLCD11_PCT_WS%27%2C%27MINET_CNT%27%2C%27ROADS_RAILS_LENGTH_2014_WS%27%2C%27U_INDEX_CDLNLCD11_PCT_WS%27%2C%27U_INDEX_CDLNLCD11_PCT_RZ%27%2C%27DASYMETRIC_POPULATION_DEN_WS%27%2C%27DASYMETRIC_POPULATION_DEN_RZ%27%2C%27HU_DENS_2010_WS%27%2C%27DW14_SWPA_PCTAREA_WS%27%2C%27CNT_TMDL_WATERS%27%2C%27NPS_319_PROJECTS_COUNT%27%29&text=&objectIds=&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&relationParam=&outFields=*&returnGeometry=true&returnTrueCurves=false&maxAllowableOffset=&geometryPrecision=&outSR=&returnIdsOnly=false&returnCountOnly=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&returnZ=false&returnM=false&gdbVersion=&returnDistinctValues=false&resultOffset=&resultRecordCount=&queryByDistance=&returnExtentsOnly=false&datumTransformation=&parameterValues=&rangeValues=&f=pjson)
  * [Get WSIO values based on HUC12](https://gispub.epa.gov/arcgis/rest/services/r4/wsio/MapServer/3/query?where=HUC12_TEXT%3D%27051302030106%27&text=&objectIds=&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&relationParam=&outFields=NAME_HUC12%2C+NAME_HUC06%2C+LAND_PCT_WS%2C+WATER_PCT_WS%2C+STATE_MAJ_2013%2C+TRIBE_PCT%2C+COUNTY_MAJ%2C+ECOREGION2013L3_1STCODE%2C+FOREST_CDLNLCD11_PCT_WS%2C+LC152_CDLNLCD11_PCT_WS%2C+LC171_CDLNLCD11_PCT_WS%2C+WETLANDS_CDLNLCD11_PCT_WS%2C+LC131_CDLNLCD11_PCT_WS%2C+N_INDEX_CDLNLCD11_PCT_WS%2C+N_INDEX_CDLNLCD11_PCT_RZ%2C+N_INDEX_CHG_2001_11_PCT_WS%2C+PHWA_HEALTH_NDX_ST_2016%2C+PHWA_HEALTH_NDX_ER_2016%2C+URBAN_CDLNLCD11_PCT_WS%2C+LC124_CDLNLCD11_PCT_WS%2C+LC123_CDLNLCD11_PCT_WS%2C+LC122_CDLNLCD11_PCT_WS%2C+AG_CDLNLCD11_PCT_WS%2C+CROP_CDLNLCD11_PCT_WS%2C+PASTURE_CDLNLCD11_PCT_WS%2C+MINET_CNT%2C+ROADS_RAILS_LENGTH_2014_WS%2C+U_INDEX_CDLNLCD11_PCT_WS%2C+U_INDEX_CDLNLCD11_PCT_RZ%2C+DASYMETRIC_POPULATION_DEN_WS%2C+DASYMETRIC_POPULATION_DEN_RZ%2C+HU_DENS_2010_WS%2C+DW14_SWPA_PCTAREA_WS%2C+CNT_TMDL_WATERS%2C+NPS_319_PROJECTS_COUNT&returnGeometry=false&returnTrueCurves=false&maxAllowableOffset=&geometryPrecision=&outSR=&returnIdsOnly=false&returnCountOnly=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&returnZ=false&returnM=false&gdbVersion=&returnDistinctValues=false&resultOffset=&resultRecordCount=&queryByDistance=&returnExtentsOnly=false&datumTransformation=&parameterValues=&rangeValues=&f=pjson)