Disclaimer: This assumes you have a Notion account and are familiar with the concept of Databases. If you need a rundown on Databases, head on over [here](https://www.notion.so/help/category/databases).

Read time: 3 minutes

# What we're making
I've been on the lookout for a tool that lets me create a grocery list that actually helps me before and during a grocery run.
I dug into a bunch of notes and "productivity" apps. I landed on Notion. And so far,  I really like it. It's not perfect, but it's really close.
Here's how mine looks:

<img width="908" alt="Screenshot 2024-10-18 at 17 01 41" src="https://github.com/user-attachments/assets/44f466b5-2ebd-45e2-a4ac-4d010b8f0e74">

Here's what it gives me:
1. Reusable repository or list of things I buy
2. Items in list can be added to or removed from a current grocery list
3. Items are easy to find in the list — I'd prefer them to be sorted alphabetically

Notion can be a bit overwhelming, so I made this write-up to make it only whelming. We're going to use the Database feature to create an easy-to-follow, easy-to-update grocery list. Let's do this.

## Setting up your space for your list
Once you'd got an account, head up to the top left and select **Create a new page**.

<img width="366" alt="Screenshot 2024-10-18 at 15 44 08" src="https://github.com/user-attachments/assets/cce2cdc0-5dde-4424-a7ec-81a7c58072c0">

Then go to the three-dot menu icon and choose **Tables**.

<img width="657" alt="Screenshot 2024-10-18 at 15 37 42" src="https://github.com/user-attachments/assets/0386b1a1-6054-4338-9651-4b423771232e">

Your page should now look like this:

<img width="1265" alt="Screenshot 2024-10-18 at 15 43 35" src="https://github.com/user-attachments/assets/a49e9395-553d-4d54-bf1d-e1c4399bf645">

Click where it says "Untitled" to give your Notion page a name. I called mine "Groceries", but feel free to call it whatever you want.


## The columns
This is where you can pick and choose how much info you want your grocery list to have.

The essential columns are **items**, **types**, and the **checkbox**.
| Column | Description |
| --- | --- |
| Item | The grocery items |
| Type | The type of grocery, usually where you'll find the item in the store |
| Checkbox | Tells you if you need to buy an item of not. Unchecked = item you need. Checked = item you don't need. |

The rest just give you some more info.

| Column | Description |
| --- | --- |
| Where to buy | The grocery stores you can get the item at |
| Usual price | How much the item usually costs |
| Price difference | How much more the item costs at another location |
| % difference | How much more the item costs at another location, as a percentage |
| Grams | How much you get based on the price |

## The "Item" column
Click on "Name" in the first column and change it to "Item".

To add an item, simply click a row and start typing. For example, you could add "Bananas", "Whipped cream", and "Ice cream".

Hot tip: Hit Enter after adding an item to jump to the next row.

## The "Type" column
Click on "Tags" to open a menu. Change the name to "Type". 

Then click on "Edit property" then "Type". Finally, choose "Select" from the drop-down menu. 

Now click on "Add an option" to type in grocery type. Hit "Enter" when you're finished. For example, you could add "Produce", "Dairy", and "Frozen." I chose my grocery types based on how they're organized at the store. So even though whipped cream and ice cream are both dairy, they're usually not sold in the same spot at the store.

Notion automatically assigns a color to each type. Just click on the type to get a drop-down menu where you can edit the colors. I chose colors that best aligned with the item. Produce = green. Dairy = light gray. Frozen = blue. And so on.

Click on the empty cell in the "Type" column and in the row of one of your items. Then pick from the drop-down menu that shows your list of types.

## The "Checkbox" column
Now we're going to add a new column. Click on the "+" in the top row to open up a menu and scroll down to choose "Checkbox". Click on "Checkbox" and change the name to whatever you want. I chose to delete the title and leave it empty.

To use this column, you click on the square to add or remove the checkmark. If you already have the item, make sure it has a checkmark. If you need the item from the store, make sure it is empty.

## Arranging your columns
Let's clean things up. We'll start by rearranging the order of the columns. Click and hold on the title row of a column to move the whole column left or right. Let's drag the checkbox column to the left of "Item", and then "Type" in between those two.
GIF

Adjust the column width by clicking and holding on the line between the title rows of two columns, and dragging left or right to stretch or shrink the size of the column. Choose whatever width works for you. I recommend making the checkbox row as thin as possible.

## Setting up how to sort
Sorting lets you choose how rows automatically look when you add or interact with an item.

Click ⇅ at the top of your database.
Click on the checkbox column title from the dropdown menu that appears. Leave the order as "Ascending". Now items with no checkmark will appear at the top of your database. This makes it easy to know which items you need to get.

Click on "Add sort" and then choose "Type" from the dropdown menu. Leave the order as "Ascending". Now items will sort by grocery type. Produce will line up by produce, frozen by frozen, etc. Now when you're in the store, you can be a little more effective and systematic by getting all the items from one type while you're in the relevant section.

Finally, click on "Add sort" and choose "Item" from the dropdown menu. Again, leave the order as "Ascending". Now items in each grocery type will be sorted alphabetically.

Make sure the order of the sorts is checkbox, then "Type", then "Item".

## [Optional] The "Where to buy" column
If you go to different grocery stores for different items, I recommend creating this column.

Add a new column and choose "Multi-select" from the dropdown menu. Type in the column name: "Where to buy".
Click on "Add an option" and start typing to add a grocery store you regularly go to. Hit Enter when finished and add any more stores.
Again, Notion automatically assigns a color. And again, you can change it by clicking on the name. I chose a color associated with the store branding.
Now you can go through each row, clicking on the cell in this column to add which stores you'd buy this item from. You can choose multiple stores if you could get it at a few different places.

<img width="312" alt="Screenshot 2024-10-21 at 17 27 42" src="https://github.com/user-attachments/assets/e6f247bf-476e-4b7e-b81b-7c7223387454">


## [Optional] Setting up a formula for price differences
If you want to have quick access to how much you usually pay for an item, follow this step.

Add a new column and choose "Number" from the dropdown menu. Type in the column name: "Usual price".
Click on Number format and choose your local currency.

To edit an item's usual price, click on the row in the column, type in the number, and hit Enter. Any number you type in will automatically change to your chosen currency with its symbol and two decimal places.
Example if you chose US Dollar. If you type in "20" and hit Enter, the number will change to "$20.00".

<img width="289" alt="Screenshot 2024-10-21 at 17 32 34" src="https://github.com/user-attachments/assets/08262ce2-a69a-4f5e-89ca-98e058776574">
<img width="288" alt="Screenshot 2024-10-21 at 17 32 51" src="https://github.com/user-attachments/assets/2617fa29-a05f-4cfb-9c7b-e8fd07b83d35">

If you're diligent and excited about filling out this column, feel free to add all of these. For me, I just add when I'm at the store or feeling particularly hyped about organization.

Check out this section to see what features I'd like to be added here.

## [Optional] The "Price difference" and "% difference" columns
Note, the instructions here work if you have two stores that you shop at, and one generally is more expensive. If you want to quickly see the price difference the stores, this is the step for you. You can obviously adjust based on your needs.

Add a new column and choose "Number" from the dropdown menu. Type in the column name: "Price difference".
Click on Number format and choose your local currency.
Now add how much more expensive the one store is over the other.
For example if one store sells bananas for $1.59 and the other for $1.70, you would type in ".11".

Now add another column. But this time choose "Formula" from the dropdown menu and name it "% difference".
Click on `Edit formula`
Paste in this formula:
`round(divide(prop("Price difference"),prop("Usual price"))*10000)/10000`
Hit `Save`
How to set the formula without copy/paste, and how it works.
Click on "Number format" and choose "Percent".

### How to set the formula:
1. Type in "round" and hit `Enter`
2. Type in "divide" and hit `Enter`
3. Click on "Price difference", type a comma, and then click on "Usual price"
4. Click to the right of the first parenthesis and type in "*10000"
5. Click to the right of the next parenthesis and type "/10000"

### The why of the formula:
Let's go through what the functions do, and why we do them.

The first problem: we need to divide one number by another number.
| The step | The reason |
| --- | --- |
| #2 | `divide` is a function with two inputs: the first is divided by the second |

Example
Usual price: $19.00
Price difference: $1.53
After step #2: 8.0526315789%

New problem: division can leave us with a whole load of decimal points
| The step | The reason |
| --- | --- |
| #3 | `round` is a function that rounds a number to the nearest integer |

From our previous example
After step #3: 0%

New problem: now everything rounds to 0% or 100% 
| The step | The reason |
| --- | --- |
| #4 | Multiplying the value from step #2 by 10000 lets the value be rounded to a helpful number |

From our previous example
After step #4: 80500%

New problem: now everything rounds to 0% or 100% 
| The step | The reason |
| --- | --- |
| #5 | Dividing the rounded number by 10000 brings it back to its true value, but now rounded to two decimal places |

From our previous example
After step #5: 8.05%

## [Optional] Setting up tables for each store

## [Optional] Where to go from here

## Features I'd like to see added