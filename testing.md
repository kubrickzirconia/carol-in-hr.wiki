# testing

To check that all of the methods were working as expected, I created the following test cases. Together, the test cases test each method created for the OData service.

## Creating a new PA0006 entry for an existing employee

> Employee number 1313 exists in the SAP system, but does not yet have a PA0006 entry. Send a URI request that creates an entry in PA0006 for employee 00015151. This entry should be visible in transactions PA30 and SE16.

## Reading a single entry and Querying multiple entries

> Employee number 1312 has moved house many times, resulting in several delimited PA0006 entries under this employee number. Send 2 URI requests: one which retrieves the most recent PA0006 entry, and one which retrieves several previous, delimited entries. 

This request uses the GET_ENTITY method, retrieving the valid address entry for that employee:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/get%20entity%20single.JPG)

This request uses the GET_ENTITYSET method, retrieving all entries for the employee, including the delimited ones:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/getentityset%20http%20request.JPG)

## Updating a PA0006 entry without delimiting the entry

> Employee number 1311's address was entered incorrectly into the system. Update their PA0006 entry to add the correct mobile number. Do not delimit the entry. 

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/update%20http%20request.JPG)

Using the HTTP request, the TELNR field for the given employee was changed:

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/update%20before.JPG)

![](https://github.com/kubrickzirconia/carol-in-hr/blob/master/images/update%20completed.JPG)

## Delimiting an entry

> Employee number 00099911 is moving house. Delimit their current address data.
