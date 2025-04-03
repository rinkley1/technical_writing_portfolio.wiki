> This documentation shows how to prep data for a program I wrote in Python for ESPN Fantasy Baseball. The program shows you how your record changed throughout the year. Check out the [README](https://github.com/rinkley1/fantasy-baseball) if you want to understand the what and why.

_Read time: 4 minutes_

<details>
  <summary>

### In this article

</summary>

  * [Setup](https://github.com/rinkley1/technical_writing_portfolio/wiki/Track-your-Fantasy-Baseball-Record#setup)  
  * [Gathering the data](https://github.com/rinkley1/technical_writing_portfolio/wiki/Track-your-Fantasy-Baseball-Record#gather-the-data)  
  *  [Cleaning up the data](https://github.com/rinkley1/technical_writing_portfolio/wiki/Track-your-Fantasy-Baseball-Record#cleaning-up-the-data)  
  *  [Setting up an auto sort](https://github.com/rinkley1/technical_writing_portfolio/wiki/Setting-up-an-auto-sort)  
  
</details>

# Setup
You will need an account for [ESPN Fantasy Baseball](https://www.espn.com/fantasy/baseball/) and [Google Sheets](https://docs.google.com/spreadsheets/create). Choose any browser and open two tabs: one for your baseball team, the other with a new sheet.

# Gather the data
1.  In your ESPN tab, go to `Scoreboard`.
1.  Click on the Matchups button and choose `Matchup 1` from the drop-down menu.
  
<img src="https://github.com/user-attachments/assets/da379dc5-7478-494a-83d3-f58e8889a055" alt="Choosing matchup" width="750">
  
3.  Highlight all the text on the page with `CTRL+A` on PC and `CMD+A` on Mac.
4.  Copy the highlighted text with `CTRL+C` on PC and `CMD+C` on Mac.
5.  Open your Google Sheets tab and paste the text with `CTRL+V` on PC and `CMD+V` on Mac.  
  
<img src="https://github.com/user-attachments/assets/ecbee736-f2fb-45ba-ab42-ad5798c1ea99" alt="Choosing matchup" width="750">  
  
6.  Repeat steps 2-5 for every matchup, pasting respectively in the first cell of M, Y, AK, AW, BI, BU, CG, CS, DE, DQ, EA, EM, EY, FK, FW, GI, GU, HG, HS, IE, IQ, and JA.

# Cleaning up the data
1.  Select the row headers for rows 1-58.
1.  Right click and choose `Delete rows 1-58`.  
  
<img src="https://github.com/user-attachments/assets/206b006e-4205-4a9a-8fe8-2af7024e3d8c" alt="Deleting top rows" width="750">  
  
3.  Select the row headers for rows 56-71.
4.  Right click the headers and choose `Delete rows 56-71`.
5.  Select the row headers for rows 2, 5, 7-11, 13, 16, 18-22, 24, 27, 29-33, 35, 38, 40-44, 46, 49, and 51-55.
  
<img src="https://github.com/user-attachments/assets/8bec02ba-c8bb-4510-9b07-75bfa54f193a" alt="Rows" width="750">  
  
6.  Go to `Edit` and choose `Delete` from the drop-down menu. Finally choose `Selected rows` from the drop-down menu.  
  
<img src="https://github.com/user-attachments/assets/39d431c8-4bba-4ac3-86e4-18db58ee5f26" alt="Deleting rows" width="750">  
  
7.  Select the column headers for columns B-L.
8.  Right click the headers and choose `Delete columns B-L`.
  
<img src="https://github.com/user-attachments/assets/5561927e-c877-462a-99f0-ca97dfafa07a" alt="Deleting columns" width="750">
  
9.  Do the same for columns C-M, D-N, E-O, F-P, G-Q, H-R, I-S, J-T, and K-U.
10.  Highlight all the text on the sheet with `CTRL+A` on PC and `CMD+A` on Mac.

# Time to run it
Download this sheet as a CSV with the name: `FantasySeason_Sheet.csv`. You are now ready to load it into your editor and run it through the program.  
  
<img src="https://github.com/user-attachments/assets/fdacfda6-bf59-4022-aea7-6fe21fc4f3dc" alt="Final" width="750">