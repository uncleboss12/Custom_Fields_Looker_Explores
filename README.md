# Using Custom Fields in Looker Explores

## Task 1. Create a custom measure
In this section, you will create a custom measure based on an existing dimension.

<img width="1900" height="911" alt="Screenshot 2025-08-01 12 24 53 PM" src="https://github.com/user-attachments/assets/5dcb773d-7b48-4cce-b7bc-ccee4440b636" />

Using the dimension's three-dot Options menu
First, on the bottom left of the Looker User Interface, click the toggle button to enter Development mode.

Click the Explore tab and then select E-Commerce Training > Order Items.

Expand the Inventory Items section.

Click More (More icon) next to the Cost dimension to review the custom fields you can add.

Select the Aggregate > Average custom field to create a measure that calculates the average of an order item’s cost.

Expanded More dropdown menu with Average option highlighted in the Aggregate submenu

The suggested functions vary based on the type of dimension you’ve chosen (such as number, text, and date). If you select count, a count distinct is executed in the generated SQL. Your new field is automatically added to the query.

Expand the Custom Fields section to see your new field.

As with other fields, you can click a custom field’s name to add or remove it from a query. You can also hover over the field to reveal more options available for that field, including clicking its Filter by field icon to use it as a filter in a query.

Average of Cost custom field with more options displayed

Using the Custom Fields section
If you want to define a format or a filter for your custom measure while creating it, start with the + Add button on the Custom Fields section.

<img width="1900" height="911" alt="Screenshot 2025-08-01 12 25 10 PM" src="https://github.com/user-attachments/assets/2c30e6f0-a164-4160-aaea-3b0d362c4a10" />

Expand the Custom Fields section.

Click + Add and then select Custom Measure.

Expanded Add dropdown menu with Custom Measure option highlighted

Set the Field to measure to Inventory Items > Cost.

Set the Measure type to Average.

Set the Name to Average of Cost.

On the Field details tab set the following:

Format: U.S. Dollars
Decimals: 2
Click Save.
<img width="1900" height="911" alt="Screenshot 2025-08-01 12 28 58 PM" src="https://github.com/user-attachments/assets/1a1ae478-57c9-45bf-8a3e-71b13be70049" />


## Task 2. Create a custom grouping
The Group custom field type lets you create ad hoc custom groups for dimensions and custom dimensions without needing to use logical functions in Looker expressions or needing to develop CASE WHEN logic in sql parameters or type: case fields.

This can be helpful when you want to assign fixed labels or category names to values that match specific conditions, for example, by grouping specific states or countries into regions or order costs into categories.

You should now see two Average of Cost custom fields in the Custom Fields section. Select just the bottom one to add it to the query.

Expand the Inventory Items section and select the Product Name dimension to add it to the query.

Expand the Users section and select the Filter by field icon for the Country dimension and set the drop down to is equal to and the value to USA.

Next, click More (More icon) next to State under the Users section and select Group.

Expanded More dropdown menu for State with Group option highlighted

In the Group By State dialog, set the Add group name to Pacific Northwest.

Click the is any value input box and add Oregon, Idaho and Washington to the list independently.

Check the Group remaining values checkbox then click Save.

Group By State dialog box

Select the newly create State Groups custom field to add it to the Explore and click Run in the top right of the page.
The result will be a view of the average cost of various product names grouped by Pacific Northwest and Other.

<img width="1914" height="918" alt="Screenshot 2025-08-01 12 33 46 PM" src="https://github.com/user-attachments/assets/f83e1879-3bae-49f6-aac6-200885abfa88" />



## Task 3. Adding a filter to a custom measure
Now that you have a view of the average cost of various product names grouped by Pacific Northwest and Other, say you wanted to only view products with an average cost greater than $200 (USD).

To enhance the current view do the following:

Under the Custom Fields section select the Filter by field icon for the bottom Average of Cost under Measures.
Custom Fields section with Filter by field icon highlighted

Set the drop down to is greater than and set its value to 200.

Re-run the query by clicking on the Run button in the top right of the page to view the results.

You will now see a filtered view with only the average of cost products greater than $200 (USD).



## Task 4. Using table calculations
Say you wanted to understand the count of orders for each item in the view from the last section. To filter the view further you could add the Order Count and use the Percentage of Column quick calculation to get an idea of how popular a product is by the State Groups custom field created earlier in this lab.

Under Order Items section, click Order Count to add it to the view.

In the data view, click Settings (settings gear icon) on the Order Count column.

Click Calculations > % of column.

Expanded settings dropdown menu with the % of column option highlighted in the Calculations submenu

A new table calculation column with the percentage of Order Count should be populated into the Explore.

Click Run at the top right hand side of the page. This will re-run the previous query and the result will display the order item count and percentage of the table that each row represents in the resulting view. This will give an analyst insights into what product is popular by the State Grouping group created earlier.
<img width="1910" height="911" alt="Screenshot 2025-08-01 12 49 43 PM" src="https://github.com/user-attachments/assets/8ed1eee6-cc25-4252-9427-8eb4854a4f5c" />


