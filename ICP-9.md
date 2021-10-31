### ICP 9: Developing an application using Android Studio


***


**Name: Pravallika Sai Krothapalli**


**GitHub Repository:**


***

**My partner details**

**Name: Prakhya Srungarapu**

**GitHub Repository:**


***



**Source code**
https://github.com/pravallika0697/Web-Programming/tree/main/Mobile/Mobile_ICP9/Source/PizzaOrderingApp


***

### Task 1
* Create a mobile application(PizzaOrderingApp)
* Create an order page with checked boxes
* After submitting an order, it will auto-navigate the user to the order summary page.
* User can send an email with the summary of the order details.

### MainActivity

The manifest includes both the MainActivity and the primary activities, allowing intentions to travel between them and data to be transmitted. The button summary calls the function submitOrder. Using an explicit purpose in the function, you may shift to the summary activity and transfer data from the input form and the getOrderSummaryMessage method to the summary page.

SummaryOrderActivity and calculatePrice are critical routines for processing user inputs and computing the price of the pizza depending on which topping options have their checks marked. To change the original code (for coffee ordering) to a pizza ordering app and add more topping options, modifications were made to these functions and other parts of the application.



