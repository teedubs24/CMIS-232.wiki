## Lab 10 - 35 Points C-Sharp Lunch Orders

C-Sharp University needs you to create a form that accepts a lunch order from the student and then calculates the order subtotal and total.

![](https://github.com/teedubs24/CMIS-232/blob/Lab-10/Lunch%20Order.PNG)

The Application should provide for these main courses and add-ons:

![](https://github.com/teedubs24/CMIS-232/blob/Lab-10/Main%20Courses.PNG)

1. Start Visual Studio.
2. Click the Create Project hyperlink or use the File-New-Project menu option.
3. In the New Project dialog box type a name for the project—name the project **Lab10-SectionTime-YourLastName-YourFirstName** –for example, if your name is Jill LaFreniere and you are in the 3:00pm class section, name the project **Lab10-300-Doe-John**.
4. Change the form's **File Name** property from **Form1.vb** to a new name - **Lab10.cs**
5. Change the title of the form as shown above.
6. Add labels, text boxes, and buttons to the default form and set the properties of the form and its controls so they appear as shown above. When the user presses the Esc key, the Click event of the Exit button should fire. When the user presses the Enter key, the Click event for the Place Order button should fire.
7. Add three radio buttons to the Main Course group box, and set their properties so they appear as shown above. The Hamburger option should be selected by default.
8. Add a group for the add-on items. Then, add three check boxes to this group box as shown above. None of the check boxes should be selected be default.
9. Code a method name ClearTotals that clears the three text boxes and a method named ClearAddOns that removes the check marks from the three check boxes.
10. Code an event handler (this will reference the three radio button checked changed event listed on the form) that changes the text that’s displayed for the Add-ons group box and the three check boxes when the user selects a different main course.

    ![](https://github.com/teedubs24/CMIS-232/blob/Lab-10/Hambuger%2C%20Pizza%2C%20Salad.PNG)

     * Create a MainCourse CheckedChanged event that references all three radio buttons
     * Use If Else statements to test each radio to see if it is checked and if so the text property of each add on item will change. Example below:

    ![](https://github.com/teedubs24/CMIS-232/blob/Lab-10/Example%20Code.PNG)
     * Clear the Add on check boxes by calling the ClearAddOns() method and Clear the totals by calling the CLearTotal() method
     * Test the application to be sure this work correctly
11. Code the Place Order event handle that calculates and displays the subtotal, tax, and order total when the user clicks the Place Order button. Test the application to be sure this works correctly
     * User a series of If statements to test to see if each add on item  check box is checked and if so accumulate the total
     *Use a series of If Else statements to test to see if each Main course radio button is check and if so charge the price of the main course + (add on item amount times the price of $.75, $.50, $.25). this is the subtotal amount.
     * The tax is 7.50% of the subtotal.
     * And the order total is the subtotal plus the tax
12. Code an event handler called ChangeAddOns that clear the order totals when the user checks or unchecks an add-on. You will have 3 checked changed references created for the each checkbox add ons. Call the ClearTotals method you have already created. Then, test the application one more time.

