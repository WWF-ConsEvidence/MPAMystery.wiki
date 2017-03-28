Open Database Connectivity (ODBC) is an open standard application programming interface (API) for accessing a database. By using ODBC statements in a program, you can access files in a number of different databases, including Access, dBase, DB2, Excel, and Text.

To safeguard against outdated data being used in analysis (and to prevent a build-up of .txt or .csv file clutter in shared folders), the codes housed in the WWF-conservation-evidence repository rely on ODBCs to fetch data.  Once an ODBC for a specific filepath is established on your computer, you will not have to re-establish one ever again (unless the filepath for the database you're connecting is changed).  **You _will_ have to establish an ODBC on every computer on which you would like to use code from the repository.**

# There are two options for establishing an ODBC:
## Option 1 
_This has been the option that has been most successful for me._

### List of instructions
1.  Open database in MS Access (can be any database)
1.  Click "External Data" tab
1.  Under "Import & Link" section, click on "ODBC Database"
1.  Choose "Link to the Data source by creating a linked table"
1.  Click "Machine Data Source" tab, and press button that says "New..."
1.  The new window that appears should have the choice of "User Data Source" selected.  Keep it selected.
1.  Select the driver named "Microsoft Access Driver (*.mdb, *.accdb)" 
1.  Click "Finish"
1.  A new window titled "ODBC Microsoft Access Setup" should appear.  Fill in "Data Source Name" accordingly:
    * Social MPA Mystery databases:
      * Bird's Head Seascape = __"BHS.MPAMysteryDB"__
      * Sunda Banda Seascape = __"SBS.MPAMysteryDB"__
    * Ecological MPA Mystery database = __"EcoMPAMysteryDB"__
    * Dashboard database = TBD
1.  In the same window, underneath "Database:", click "Select..." and find the folder containing your database in the Directories list.  Highlight you database in the list under "Database Name" (all Access files in this folder will appear under "Database Name", so be sure to highlight the correct one!).
1.  Click "OK" in the "Select Database" window, the "ODBC Microsoft Access Setup" window, and the "Select Data Source" window (once you highlight the newly created Data Source Name from the list).
1.  You will receive an error from Microsoft Access saying "You cannot use ODBC to import from, export to, or link an external Microsoft Access or ISAM database table to your database." Just click "OK".  Your ODBC is all set up!

### Screenshot instructions

      
