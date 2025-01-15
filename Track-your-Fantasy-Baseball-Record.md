> This documentation shows how to use a program I wrote in Python for ESPN Fantasy Baseball. It shows how your record changed throughout the year. Check out the README [here](https://github.com/rinkley1/fantasy-baseball).

# Setup
1.  Open your browser and log in to your [ESPN Fantasy Baseball account](https://www.espn.com/fantasy/baseball/).
1.  In a new tab, log in to [Google Drive](https://docs.google.com/spreadsheets/create).
1.  Click on `New` and choose `Google Sheets`.

# Gathering the data
1.  In your ESPN tab, go to `Scoreboard`.
1.  Click on the Matchups button and choose `Matchup 1` from the dropdown menu.
![Choosing matchup](https://github.com/user-attachments/assets/da379dc5-7478-494a-83d3-f58e8889a055)  
1.  Highlight all the text on the page with `CTRL+A` on PC and `CMD+A` on Mac.
1.  Copy the highlighted text with `CTRL+C` on PC and `CMD+C` on Mac.
1.  Open your Google Sheets tab and paste the text with `CTRL+V` on PC and `CMD+V` on Mac.
1.  Go back to ESPN, click on the Matchups button, and now choose `Matchup 2`.
1.  Repeat steps 3-4.
1.  Return to Sheets, select the cell at M1 and paste the text.
1.  Repeat steps 6-8 for every matchup, pasting respectively in the first cell of Y, AK, AW, BI, BU, CG, CS, DE, DQ, EA, EM, EY, FK, FW, GI, GU, HG, HS, IE, IQ, and JA.

# Cleaning up the data
1.  Select the row headers for rows 1-58.
1.  Right click and choose `Delete rows 1-58`.  
![Deleting top rows](https://github.com/user-attachments/assets/206b006e-4205-4a9a-8fe8-2af7024e3d8c)  
1.  Select the row headers for rows 56-71.
1.  Right click the headers and choose `Delete rows 56-71`.
1.  Select the row headers for rows 2, 5, 7-11, 13, 16, 18-22, 24, 27, 29-33, 35, 38, 40-44, 46, 49, and 51-55.
![3](https://github.com/user-attachments/assets/8bec02ba-c8bb-4510-9b07-75bfa54f193a)  
1.  Go to `Edit` and choose `Delete` from the dropdown menu. Finally choose `Selected rows` from the dropdown menu.
![Deleting rows](https://github.com/user-attachments/assets/39d431c8-4bba-4ac3-86e4-18db58ee5f26)
1.  Select the column headers for columns B-L.
1.  Right click the headers and choose `Delete columns B-L`.
![Deleting columns](https://github.com/user-attachments/assets/5561927e-c877-462a-99f0-ca97dfafa07a)
1.  Do the same for columns C-M, D-N, E-O, F-P, G-Q, H-R, I-S, J-T, and K-U.
1.  Highlight all the text on the sheet with `CTRL+A` on PC and `CMD+A` on Mac.
1.  Change the text color to black and change the fill color to white.

# Prepping data for the program
1.  Select the header for column A.
1.  Right click and choose `Insert 1 column left`.
1.  Select the header for row 1.
1.  Right click and choose `Insert 1 row above`.
1.  Select cell 1 in column B and type in "Week 1".
1.  Select cell 1 in column C and type in "Week 2".
1.  Continue this through the final week.
1.  Select column A in row 2 and type in "Team 1".
1.  Select column A in row 3 and type in "Result 1".
1.  Select column A in row 4 and type in "Team 2".
1.  Select column A in row 5 and type in "Result 2".
1.  Continue this through the final team.
1.  Download this sheet as a CSV.

You are now ready to load this CSV into your editor and run it through the program.  
![Final](https://github.com/user-attachments/assets/f36be7f7-f3a7-4bf6-8ff9-91b74056f670)