# 311 Service REquest Flex Note Archiving

When we receive a 311 Service Requests record from our CSR integration, we also receive  related "Flex Notes" which contain additional SR attributes specific to each SR type. 

An SR can have as many as seven or eight flex notes, so they start to account for many thousands of records in the Data Tracker.

To save storage space, we have a python script which copies all of flex notes to our PostgreSQL/PostgREST database for warehousing. 

That script lives here:
https://github.com/cityofaustin/transportation-data-publishing/blob/master/transportation-data-publishing/data_tracker/knack_postgrest_pub.py

With the flex notes backed up, we have agreed with business owners that we will **delete** the flex note records from the Data Tracker. 

Flex notes can be deleted under these conditions:

- The service request is closed
- The service request is more than two months old

In the event that a user wants to view andy flex notes which are no longer in the Data Tracker, we have two options:

- a user can use the 311 CSR system to view the record.
- a DTS team member can query our database to extract the flex records.


## How to delete flex notes from Data Tracker

1. Login to production data tracker builder

2. Navigate to the `csr_flex_notes` object.

3. As a precaution, we first filter the object to see how many records need to be deleted. Use the object filters to select records that meet the following criteria:
- `ISSUE_STATUS_CODE` contains closed
- `CREATED_DATE` is before `<two months ago>`

4. After applying the filters, verify tha the results are as expected, and note how many records will be deleted

5. Now it's time to batch delete the flex note records. From the `csr_flex_notes` records view in the builder, click on the **Delete** drop-down, and choose **Batch Delete**

6. Apply the same filters as definied in step 3, and click **Next**. On the next screen you will be prompted to confirm the delete. Verify that the # of records to be deleted matches the results from step 4. Click **Delete Records** to confirm your delete.

7. Lastly, update the [DTS Change Log](http://atd.knack.com/dts#change-log/) and note how many records were deleted.