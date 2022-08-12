### Prune Spreadsheet
* Delete all columns to the right of the "Survey Use Code" column, these extra columns will show up in the output if you don't delete them.
* Delete all extra rows at the bottom of the spreadsheet, these extra rows will show up in the output if you don't delete them.
* Sort the document by state. This step is just to make the actual changes in Git more obvious.
* Save the spreadsheet as a csv.

### Convert the csv
* Go to [convertcsv.com](http://www.convertcsv.com/csv-to-json.htm)
* Copy/paste the contents of the csv file.
* Expand "Step 2: Choose input options"
* Uncheck the "First row is column names" option
* Put 1 in for the "Skip # of Lines" option
* Expand "Step 4: Create Custom Output via Template"
* Enter the following into "Top"
> [{br}
* Copy and paste the following into "Repeating Section for each line of CSV"
> {lb} "region": {(f1)==""? "null" : f1}, "state": {(f2)==""? "null" : "'" + f2 + "'"}, "orgType": {(f3)==""? "null" : "'" + f3 + "'"}, "orgId": {(f4)==""? "null" : "'" + f4 + "'"}, "name": {(f5)==""? "null" : "'" + f5 + "'"}, "category": {(f6)==""? "null" : "'" + f6 + "'"}, "surveyuseCode": {(f7)==""? "''" : "'" + f7 + "'"}, {rb}
* Enter the following into "Bottom"
> {br}]
* Click the "Convert CSV to JSON via Template" button
### Update stateNationalUses.js
* Copy and paste the contents of "Result Data" into stateNationalUses.js
* Scan through the file and fix any of the following
1. Remove any leading or trailing spaces
* Check the changes and test.