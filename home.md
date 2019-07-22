# carol-in-hr wiki

[Step by Step Building the Service][5]

[Testing the Service][6]

[Functional Specification][1]

[Technical Specification][7]

[PowerPoint Presentation][4]

[ABAP Method Implementations][3]

[Repository Wiki][2]

This repository details the steps taken to create an SAP Gateway OData service with code based implementation. The OData service will be able to create, read, update, and delete HR employee address data, which is stored in PA0006. 

For this particular functional specification, only Permanent employee addresses are stored in PA0006, so subtypes do not need to be utilised.

The OData service should be capable of the following operations, as service implementations:

1.	Get address details for a given employee number
2.	Modify the address details for a given employee number

As such, the OData service must have functionality to allow a filter by employee number. 

[1]: https://github.com/kubrickzirconia/carol-in-hr/blob/master/Functional%20Specification.pdf
[2]: https://github.com/kubrickzirconia/carol-in-hr/wiki
[3]: https://github.com/kubrickzirconia/carol-in-hr/tree/master/methods
[4]: https://github.com/kubrickzirconia/carol-in-hr/blob/master/OData%20Service%20presentation.pdf
[5]: https://github.com/kubrickzirconia/carol-in-hr/wiki/step-by-step
[6]: https://github.com/kubrickzirconia/carol-in-hr/wiki/testing
[7]: https://github.com/kubrickzirconia/carol-in-hr/blob/master/Technical%20Specification.pdf
