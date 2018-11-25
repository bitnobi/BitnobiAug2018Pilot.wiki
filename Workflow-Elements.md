A Bitnobi Workflow starts with one or more `Datasource` elements, performs an optional sequence of `Operations` and ends with a `Result` element. Below is a description of each of the element types.
When you drag a workflow element onto the canvas and then click on it, the properties are displayed in the right-hand pane. After you set the properties, clicking on the "Apply" button will populate a preview of a few rows of the result of this workflow element in the "Properties" pane at the bottom of the screen.

*** 
### Datasources
**Audit Log**
* only accessible to an admin user. 
* records timestamped events and the user requesting it for 
  * user signin/signup/signout or modification, 
  * policy, report and workflow creation, modification deletion
  * workflow start, end, 
  * datasource access

**Datasource**
* takes the result of a workflow execution as input to another workflow
* displays a  
**Importer**

**Jupyter**

**SQL**

**Workflow**

*** 
### Operations
**Alter**

**Custom Query**

**Group**

**Join**

**MapReduce**

**Python**

**Select**

*** 
### Result
**Result**
* Each `Result` must have one or more `Policies` attached to it and the result is shared with users that match one of the policies.


