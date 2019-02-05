## **Converting "Created Date" to Month Name**
1. Create Field: **CREATED_MONTH_FORMULA** - "equation" field type
formula: getDateMonth({CREATED_DATE})

2. Create Field: **CREATED_MONTH_NUMBER** - "number" field type
Add conditional rule
* When every record
* Set record to [value] - **CREATED_MONTH_FORMULA**

3. Create field: **CREATED_MONTH_NAME** - "text formula" field type
formula: getDateMonthOfYearName({CREATED_DATE}) 

