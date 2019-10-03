3.10.2019 Solved Major Bug

- don't add '-' in the patient name because the XML cannot read it and gibberish characters are generate which leads to the XML being impossible to open --> no  CT SeriesInstnaceUID can be read --> no matching between the segmentation and source CT images
Example 
- Patient_ID : "B01"
- Patient_Name: "MAVB01" or "B01"
- Patient_Date of Birth: 19470101