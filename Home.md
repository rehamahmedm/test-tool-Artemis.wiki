
Test Case _Artemis 7 Test Sequence
Preconditions:


<Part 1> 
Test steps:
1.	Click on "Options" - "License/Configuration".
2.	Click "Configuration" tab.
3.	Check checkbox "Allow Operational Items?" 
4.	Click "Save".
5.	Click on "Administration" -  "Data Types".
6.	Click "Operational Types" tab.
7.	Click "New" button.
8.	Type "Operational Type 1" in "Name" <RED Asterisk> textbox then click "Apply" button.
9.	Type "Operational Type 2" in "Name" <RED Asterisk> textbox then click "Save" button.
10.	Click "Resource Types" tab.
11.	Click "All" button. Click "New" button.
12.	Type "SGS Resource Type 1" in "Name" <RED Asterisk> textbox. Click "Apply" button.
13.	Type "SGS Resource Type 2" in "Name" <RED Asterisk> textbox. Click "Save" button.
Validation steps:
1.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Artemis" PANEL = CONTAINS(LINK: "Options" = CONTAINS (LINK: "License/Configuration”))).
2.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("License & Configuration Settings" PANEL = CONTAINS (TAB: "Configuration" ))
3.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("License & Configuration Settings" PANEL = CONTAINS (TAB: "Configuration" = CONTAINS (CHECKBOX: "Allow Operational Items?"= UNCHECKED; BUTTON: "Save"))).
4.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("License & Configuration Settings" PANEL = CONTAINS (TAB: "Configuration" = CONTAINS (CHECKBOX: "Allow Operational Items?"= CHECKED; BUTTON: "Save"))).
5.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS (LINK: "Administration" = CONTAINS (LINK: "Data Types").
6.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Data Types – Operational Types" PANEL = CONTAINS(TAB: "Operational Types")).
7.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Data Types – Operational Types" PANEL = CONTAINS(TAB: "Operational Types" = CONTAINS( BUTTON: "New"))).
8.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Types" PANEL = CONTAINS(TEXTBOX: "Name" ; BUTTON: "Apply")
9.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Types" PANEL = CONTAINS(TEXTBOX: "Name" = NULL ; BUTTON: "Save")			
10.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Data Types – Operational Types " PANEL = CONTAINS (DATAGRID: "Operational Types" (ROW[Any] COLUMN["Name"] = "Operational Type 1", ROW[Any] COLUMN["Name"] = "Operational Type 2")); TAB: "Resource Types")).
11.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Data Types - Resource Types" PANEL = CONTAINS(BUTTON: "New", "All").
12.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Resource Type" PANEL  = CONTAINS (TEXTBOX: "Name"; BUTTON: "Apply").
13.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Resource Type" PANEL  = CONTAINS (TEXTBOX: "Name"; BUTTON: "Save").			
14.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS (DATAGRID: "Resource Types" (ROW[ANY] COLUMN[Name] = " SGS Resource Type 1"), ROW[ANY] COLUMN[Name] = " SGS Resource Type 2"))
<Part 2> 
Test steps:
1.	 Click on "Organization" - "Departments".
2.	 Select "SIMETRA Bank" from Treeview items. 
3.	 Click "Add" button in the "Properties" tab on the form.
4.	 Click "New SGS Department" in "Name" <RED Asterisk> textbox. then Click "Save" button.
5.	 Click "New SGS Department" at the end of the "SIMETRA Bank" Treeview items.
6.	 Click "Operational Tasks" tab. click "Add" button to create new program under "Operational Type 1".
7.	 Select dropdown "Operational Type"="Operational Type 1",dropdown "Lifecycle Stage"="IN progress",spinbox "Start Year"="2012" in Start year spinbox , Click "Save" button.
8.	 Click "Add" button again to create new program under "Operational Type 2".
9.	 Check dropdown "Operational Type" != "Operational Type 1" as an option.
10.	 Select dropdown "Operational Type" = "Operational Type 2",dropdown "Lifecycle Stage" = "IN progress", Click "Apply" button.
11.	 Verify that we have "Operational Cost", "Operational Headcount", "Operational Programs","Executive Views and the details" in the "Details" treeview.
12.	 Click "Close" button.
13.	 Click "Operational Type 1" from "New SGS Department - Operational Tasks" PANAL.
14.	 Click on "Operational Programs"  from "Details" treeview at the end of "New SGS Department - Operational Tasks" window to view "Program - Summary".
15.	 Click "New" button in "Program- Summary" window.
16.	 Type "OP Program 2012" in "Name" <RED Asterisk> textbox, Click "Apply" button.
17.	 Click "OK" button in the Massage "Mendatory Field" displayed.
Validation steps:
1.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Artemis" PANEL = CONTAINS(LINK: "Organization" = CONTAINS (LINK: "Departments"))).
2.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "+SIMETRA Bank")).
3.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "+SIMETRA Bank" = CONTAINS (TAB: "Properties" = CONTAINS(BUTTON: "Add")))).
4.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS (TREEVIEW: "+SIMETRA Bank" = CONTAINS (TAB: "Properties" = CONTAINS(TEXTBOX: "Name" = "New SGS Department" ;  BUTTON: "Save")))).
5.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "+SIMETRA Bank" = CONTAINS (ITEM: "New SGS Department"))).
6.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "New SGS Department" = CONTAINS (TAB: "Operational Tasks" = CONTAINS(BUTTON: "Add")))).
7.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (SPINBOX: = "2012" ; DROPDOWN: = "Operational Type:" = "Operational Type 1","Lifecycle Stage:"="IN progress" ; BUTTON: "Save")).
8.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "New SGS Department" = CONTAINS (TAB: "Operational Tasks" = CONTAINS(BUTTON: "Add")))).
9.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (DROPDOWN: = "Operational Type" != "Operational Type 1")).
10.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (SPINBOX: = "2012" ; DROPDOWN: = "Operational Type:" = "Operational Type 2","Lifecycle Stage:"="IN progress" ; BUTTON: "Apply" )).
11.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (TREEVIEW: "Details" = CONTAINS(ITEM: "Operational Cost", "Operational Headcount", "Operational Programs","+Executive Views" = CONTAINS(ITEM: "Cost Capacity","Resource Capacity"))).
12.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks"  PANEL = CONTAINS (BUTTON: "Close")).
13.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "New SGS Department" = CONTAINS (DATAGRID: "Operational Tasks"  (ROW[Any] COLUMN["Name"] = "Operational Type 1", ROW[Any] COLUMN["Name"] = "Operational Type 2")); TAB: "Operational Tasks")). 
14.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (TREEVIEW: "Details" = CONTAINS (ITEM: "Operational Programs")).
15.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Programs" PANAL = CONTAINS (TAB: "Summary" = CONTAIN (TREEVIEW: "New SGS Department/Operational Type 1" ; BUTTON: "New")).
16.      "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS (""Operational Programs - Summary" PANEL = CONTAINS(DATAGRID (ROW[Any], COLUMN["Name"] = "OP Program 2012" ; BUTTON: "Apply").
17.    "Message"  DIALOG = CONTAINS(TEXT: "Mendatory field"; BUTTON: “Ok”). 
<Part 3> 
Test steps:
1.      Select "1-January-12" in "Start Dates" time picker and "30-November-12" in "Finish Date" time picker. and Click "Save" button.
2.      Click "Close" button twise.
3.      Click on "Organization" - "Departments".
4.      Select "New SGS Department" at the end of the "SIMETRA Bank" Treeview items, Click "Operational Tasks" tab.
5.      click "Operational Type 2" from "Operational Tasks" panel.
6.      Click on "Operational Programs"  from "Details" treeview in "Programs" tab at the end of "New SGS Department - Operational Tasks" window to view "Program - Summary".
7.      Right Click "New SGS Department - Operational Type 2" and select "New Program".
8.      Type "OP Program 2013" in "Name" <RED Asterisk> textbox.
9.      Click on "Dates" Tab and Select "1-January-13" in "Start Dates" time picker and "31-December-13" in "Finish Date" time picker. and Click "Save" button.
10.     Verify that the new program added and Click "Close" button twise.
Validation steps:
1.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS (""Operational Programs - Summary" PANEL = CONTAINS (TAB: "Dates" = CONTAINS (SECTION: "Planned" = CONTAINS (TEXTBOX: "Start Dates" = "1-January-12", "Finish Dates" = "30-November-12"; BUTTON: "Save"))).
2.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS (""Operational Programs - Summary" PANEL = CONTAINS (BUTTON: "Close")).

3.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Artemis" PANEL = CONTAINS(LINK: "Organization" = CONTAINS (LINK: "Departments"))).

4.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "New SGS Department" = CONTAINS (TAB: "Operational Tasks"))).
5.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Organization - Departments" PANEL = CONTAINS(TREEVIEW: "New SGS Department" = CONTAINS (DATAGRID: "Operational Tasks" ROW[Any] COLUMN["Name"] = "Operational Type 2")); TAB: "Operational Tasks")). 
6.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Tasks" PANEL = CONTAINS (TREEVIEW: "Details" = CONTAINS (ITEM: "Operational Programs")).
7.	"Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Programs" PANAL = CONTAINS (TAB: "Summary" = CONTAIN (TREEVIEW: "New SGS Department/Operational Type 1" POPUP MENU = CONTAINS("New Program"))). 
8.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Programs - Summary" PANEL = CONTAINS(DATAGRID (ROW[Any], COLUMN["Name"] = "OP Program 2013").
9.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Programs - Summary" PANEL = CONTAINS (TAB: "Dates" = CONTAINS (SECTION: "Planned" = CONTAINS (TEXTBOX: "Start Dates" = "1-January-13", "Finish Dates" = "31-December-13"; BUTTON: "Save"))).
10.    "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Operational Programs" PANAL = CONTAINS (TAB: "Summary" = CONTAIN (TREEVIEW: "+New SGS Department/Operational Type 1" = CONTAINS (ITEM: "OP Program 2013"); BUTTON: "Close"))).

<Part 4> 
Test steps:
1.      Click on "Executive Views" - "Resource Capacity".
2.      Click "Program Capacity" Tab.
3.      Check checkbox "Show Operational Tasks?". 
4.      Click "view" button ,Verify "Operational Type 1","Operational Type 1" listed are values 0.00
5.      Click on "Work Managment" -  "My Programs". 
6.      Click on "OP Program 2013".
7.      Click on "HeadCounts" on "Site Map" tree view panel.
8.      Click "Yes" in the massage displayied  to set Prederences.
9.      Check checkbox check "SGS Resource Type 2".
10.      Expend department "SIMETRA Bank" from the tree view and select "New SGS Department".
11.      Check checkbox check "SGS Resource Type 1", Click "Ok" button.
12.      Edit into "Bugeted HeadCounts" for all quarters  to "10.00” in  "SGS Resource Type 2"
13.      Enter "100.00" for all quarters in "SGS Resource Type 1", Click "Save" button.
14.      Click "close" button twise.


Validation steps:

1.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Artemis" PANEL = CONTAINS(LINK: "Executive Views" = CONTAINS (LINK: "Resource Capacity"))). 
2.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Executive Views - Resource Capacity" PANEL = CONTAINS (TAB: "Program Capacity")).
3.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Executive Views - Resource Capacity" PANEL = CONTAINS (TAB: "Program Capacity" = CONTAINS (CHECKBOX: "Show Operational Tasks?"= UNCHECKED; BUTTON: "View"))).
4.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Executive Views - Resource Capacity" PANEL = CONTAINS (TAB: "Program Capacity" = CONTAINS (CHECKBOX: "Show Operational Tasks?"= CHECKED; BUTTON: "View"))).
5.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Artemis" PANEL = CONTAINS(LINK: "Work Managment" = CONTAINS (LINK: "My Programs"))).
6.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("Work Managment - My Programs" PANEL = CONTAINS (TAB: "Summary" = CONTAINS (TREEVIEW: "+My Progams" = CONTAINS (ITEM: "OP Program 2013"))).
7.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("My Programs - Summary" PANEL = CONTAINS(TREEVIEW: "+Site Map" = CONTAINS (ITEM: "HeadCounts"))).
8.     Security DIALOG = CONTAINS(BUTTONS: "Yes", "No"; TEXT: "Security message" ). 
9.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts Prefrences" PANEL = CONTAINS (TREEVIEW: "+Select Types" = CONTAINS (ITEM: "SGS Resource Type 2") ;  CHECKBOX: "SGS Resource Type 2"= CHECKED)).
10.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts Prefrences" PANEL = CONTAINS (TREEVIEW: "+SIMETRA Bank" = CONTAINS (ITEM: "New SGS Department"))).
11.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts Prefrences" PANEL = CONTAINS (TREEVIEW: "+Select Types" = CONTAINS (ITEM: "SGS Resource Type 1") ; CHECKBOX: "SGS Resource Type 1"= CHECKED; BUTTON: "OK")).
12     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts - OP Program 2013" PANEL =  CONTAINS (DATAGRID: (ROW["SGS Resource Type 2"] COLUMN["1 2013"] = "10.00" COLUMN["2 2013"] = "10.00" COLUMN["3 2013"] = "10.00" COULMN["4 2013"]= "10.00" COULMN["Total"]= "40.00"))).
13.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts - OP  Program  2013" PANEL =  CONTAINS (DATAGRID: (ROW["SGS Resource Type 1"]  COLUMN["1 2013"] = "100.00" COLUMN["2 2013"] = "100.00" COLUMN["3 2013"] = "100.00" COULMN["4 2013"]= "100.00" COULMN["Total"]= "400.00"); BUTTON: "Save")).
14.     "Artemis 7 (ARTEMIS7)  - Windows Internet Explorer" FORM = CONTAINS ("HeadCounts - OP Program 2013" PANEL =  CONTAINS (BUTTON :"Close").
