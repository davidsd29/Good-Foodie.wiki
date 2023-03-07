Goodie foodie has several feautures that provide user interaction. In the following paragraphs I will explain which features these are and how they are used.

## Functions

Some features is a combination of multiple functions that send information to each other to ultimately deliver to the user what is requested.

### Scan and displaying products

This feature is divided into multiple functions. First, the barcode libary is used to read the barcode of the product. The result of the feature is a barcode number. 
Of course, it can also happen that the scanner cannot find a barcode or cannot read it. In this case, the user also gets feedback back. The app apologizes and explains the problem to the user.

<!-- FOTO VAN HOME PAGINA -->
| Zero state  | Pop-Up |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/home-page.jpg" alt="Screenshot of the home page in the app" width="200" height="200"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/error.PNG" alt="Error pop up message" width="200" height="200"/> |

The barcode number is placed in the url. This means that the url is changed. Every time the url is changed the function 'GetRouter' is called. It checks what is in the url and sends the user to the correct page. If the barcode number is in the url it will be passed to the function 'GetProductData'.

The feature fetches to the Open Food Facts API to see if the barcode matches a barcode in their database. If it does, the product data is retrieved. This information is passed back to another function. Which renders the data and presents it to the user. This allows the user to see the product in the app and the relevant information about it.

### Shopping card 

This feature uses a barcode API. This API generates a barcode for you passed on the barcode number of your pass. This is stored and displayed in the app as your shopping card.

The barcode is retrieved by the barcode libary. It scans the card and checks for a barcode. If it is found it is sent to the CreateBarcodeImage function and the function gets the barcode as a parameter.
With that parameter an image is generated which becomes the code of your shopping card.

``` js

function CreateBarcodeImage(barcode) {
    document.getElementById('card-code').src = `https://barcodeapi.org/api/${barcode}`;
}

```

### Edit products

In the app, you can view the details of a product. But it also allows you to change the product information. The ID of the product is grabbed and the information that can be edited is displayed. Here the user can enter and change the appropriate information. The information is fetched and sent with a method POST.

### Filter product in your groceries

The filter function works if there are items in the list. The filter function allows the user to see the total values of the products. Here you can think of sugars, carbohydrates, salt and protein.  When an item is added, these values are added automatically. This allows me to easily tone it down to the user.

### Add items to groceries list

When a product is scanned and the user is taken to the details page. The user is given the option to add x number of the product to the shopping list. Note! To perform this action the user must enter a quantity of the product to add it to the list.

Suppose the user forgot to do it. Does the quantity indication get a red boarder. To alert the user that the index number is still at 0.


| Zero state  | No amount given |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/detail-page.PNG" alt="Screenshot of the detail page in the app" width="200" height="200"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/error/index-error.PNG" alt="Screenshot of the detail page in the app where there issn't a amount given of the product" width="200" height="200"/> |

When the number of a product is given and it is added to the list, the user will see a pop-up that saving the product was successful. 
At the bottom right of the shopping cart is also an indication of how many items are in the cart.

| Pop-up  | Cart indication |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/succes.PNG" alt="Image of succes pop-up" width="200" height="200"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/shopping-cart.PNG" alt="Shopping cart indication" width="200" height="200"/> |