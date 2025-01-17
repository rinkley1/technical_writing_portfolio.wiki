Note, the instructions here work if you have two stores that you shop at, and one generally is more expensive. If you want to quickly see the price difference the stores, this is the step for you. You can obviously adjust based on your needs. For example if one store sells bananas for $1.59 and the other for $1.70, you would type in ".11".

1. Add a new column and choose `Number` from the drop-down menu.
1. Type in the column name: "Price difference".
1. Click on `Number format` and choose your local currency.
1. Now add how much more expensive the one store is over the other.

Now for the second column.

1. Add another column. This time, choose `Formula` from the drop-down menu.

    <img width="750" src="https://github.com/user-attachments/assets/4f8b2e88-0656-429d-99f1-f22045993ea0">

1. Name this column "% difference".
1. Click on `Edit formula`.

    <img width="750" src="https://github.com/user-attachments/assets/9515dc4e-8956-49f8-a8f2-1b605ed61b6d">

1. Where it says `Notion formula`, paste in this formula:
`round(divide(prop("Price difference"),prop("Usual price"))*10000)/10000`

    <img width="750" src="https://github.com/user-attachments/assets/9167eb9d-67f2-495a-b900-a363e4822557">

5. Click `Save`.
6. Click on `Number format` and choose `Percent`.

    <img width="750" src="https://github.com/user-attachments/assets/79f4155a-cbcf-467f-9be3-14ff0222a505">

[Learn how the formula works](https://github.com/rinkley1/technical_writing_portfolio/wiki/Appendix:-Breaking-down-the-formula).

Learn how to create [tables with filters by store](https://github.com/rinkley1/technical_writing_portfolio/wiki/Tables-filtered-by-store).