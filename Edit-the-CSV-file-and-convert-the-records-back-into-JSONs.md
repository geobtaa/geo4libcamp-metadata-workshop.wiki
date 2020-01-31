# Activity 2a

## Part 1: Edit the CSV

#### 1.)  Open the newly created CSV file in a spreadsheet editor

### Change a field name
    > Scenario: The name of an element in the BTAA Metadata Profile has since been changed

   * Look for the column named `b1g_collection_sm`

   * Change the name of the field from `b1g_collection_sm` to `b1g_code_s`

### Spell out an acronym
    > Scenario: Your team decides that all acronyms in titles should be spelled out 

   * Look for titles that start with the acronym **PLSS**

   * Change the titles to begin with the phrase **Public Land Survey System (PLSS)**

### Normalize a value
    > Scenario: This metadata has several variations for spelling out the USGS

   * Look for records with a value under `dc_creator_sm` of **USGS**

   * Change these values from **USGS** to **U.S. Geological Survey**

#### 2.) Save the file as `02a-01_edited.csv`


***


## Part 2: Convert the CSV back to GeoBlacklight JSONs

1.  Return to the Dashboard, navigate to `gblCsv_to_gblJson.ipynb`, and open it

2.  Make sure the filename specified in the 5th code cell matches the name you used for the the CSV file. `(csvfile = open('02a-01_edited.csv', 'r')`

3.  Click on **Cell -> Run All** to run the script.

4.  Return to the Dashboard and look for the new folder called json. Open one of the JSONs in the Notebook and scan the content and check for errors.