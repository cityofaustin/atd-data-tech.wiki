## **Reporting Examples**
- Reference [Data Tracker - TCP Tracking]
- Reference [Signs and Markings Operations app]
- Reference [Parking Enterprise Reporting Portal]
- Reference [Finance and Purchasing System]
## **Reporting Examples**
- Reference [Data Tracker - TCP Tracking]
- Reference [Signs and Markings Operations app]
- Reference [Parking Enterprise Reporting Portal]
- Reference [Finance and Purchasing System]
## **Converting "Created Date" to Month Name**
1. Create Field: `CREATED_MONTH_FORMULA` 
- "equation" field type
- formula: `getDateMonth({CREATED_DATE})`

2. Create Field: `CREATED_MONTH_NUMBER` 
- "number" field type 
- **Add conditional rule**
  - When every record
  - Set record to [value] - `CREATED_MONTH_FORMULA`

3. Create field: `CREATED_MONTH_NAME` 
- "text formula" field type
  - formula: `getDateMonthOfYearName({CREATED_DATE})`

## **Approval Workflow Process**
- Reference [Finance and Purchasing System]

## **Comment functionality**
- Reference [Signs and Markings Operations app]

## **Copy table records onto table**
- Reference [Finance and Purchasing System] - Line Items

## **Copy Record Details**
- Reference [Finance and Purchasing System] - _when PR is Closed/Cancelled_

## **Location & Asset relationship**
- Reference [Data Tracker - Signals]

## **Work Order Management**
- Reference [Signs and Markings Operations app]
