I chose to do the Food Checker case as my final assignment. I chose this one because it seemed like a good challenge and to learn new things.

## Step one

Before I had figured out how I was going to build my web application. I first started sketching out what my application was going to look like. I used several apps on my phone as a source of inspiration. 

| Albert Heijn | JD | Open Food Facts |
|---|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/inspiration/albert.jpg" alt="Screenshot of the Albert heijn app"/> |   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/inspiration/jd.jpg" alt="Screenshot of the JD app"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/inspiration/off.jpg" alt="Screenshot of the Open Food factss app"/> |

Based on the chosen case, I started thinking about what all I wanted in me app so I could finish my design further. From this I made a requirement list which you can find in the requirement page.
After having that defined for myself and also coming up with a user story for me case, I knew exactly what I wanted. Here I started at a with a Low-fi sketch which I took to a High-fi design.

### Low-fi

| Sketch 1  | Sketch 2 |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/design/sketch1.jpg" alt="First sketch of the  Goodie-Foodie app"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/design/sketch2.jpg" alt="Second sketch of the  Goodie-Foodie app"/> |

### High-fi

<img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/design/app-design.PNG" alt="Goodie-Foodie basic app design"/>


## Step two

After I made my design I started programming the pages based on the styles of my design. For this I started coding provisionally with the languages HTML, CSS and Sass.

| Welcome screen | Home screen | List screen  | Shopping card screen  |
|---|---|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/screen/welome.PNG" alt="Welcome screen Goodie-Foodie"/> |   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/screen/home.PNG" alt="Home screen Goodie-Foodie"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/screen/list.PNG" alt="List screen Goodie-Foodie"/> |    <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/wireflow/shopping-card.PNG" alt="Shopping card screen"/> |


## Step three

Since the assignment was to make a one pager. The page could not be refreshed, so I had to work a lot with "display: none". I put this in a class and through javascript I switched through the pages.
To create my app, I needed a barcode scanner. For this I started researching how and what I need to use it.

This is where I first came across [npm's](https://www.npmjs.com/package/html5-qrcode) html5-qrcode. With this I only had to import the link as a script and put a div with a class in me html. This was very beneficial because I then had a working barcode scanner. Because everything was already written for me, I didn't have to do much myself but I was also really limited in styling the barcode scanner. 

I discussed my progress with classmates who had also chosen the same case as their final assignment. From this I received advice to better use a different variant of it. The "pro" version via github. With this library I could assemble and style the scanner all by myself.


## Step four

The barcode scanner scans a given barcode and extracts the barcode number from it. This was the barcode bunner of the scanned product. With this number I can check if it exists in the [Open Food API](https://nl.openfoodfacts.org/data). I pass the barcode into the url and if it exists I get the product information back.

``` js

fetch(`https://world.openfoodfacts.org/api/v0/product/${barcode}.json`)
    .then((response) => response.json())
    .then(( data => {
        console.log(data);
    }));

```
I can then manipulate this data and use it in my HTML.


## Step five

After retrieving the product information I can fill in the placeholders with the actual information. Because I am sending a lot of information back and forth, I used ES Modules.

### Modules
What that means is splitting up code and importing it as you need it. Instead of 1 long script file. This also ensures that I only need to import one file into my code.

ES modules are designed to be statically analyzable, while CommonJS modules are not. This means that the import and export statements can be analyzed at build time, enabling tools to optimize the code and generate smaller, more efficient bundles.

### Router

To make sure I'm pulling in or sending the right information I can include it in the URL. For that I work with the #hash router.

In my *'router.js'* I trade me has routs. I retrieve my url and I split it iop the hash. Whereby I get different link pieces. This I put a switch case and based on my result I send my user to the right page and call the right function. This is an example of how I approach it:

``` js

function GetRouter() {
    const hash = window.location.hash; // Get the hash from the URL
    const linkParts = hash.split('/'); // Split the hash into an array of parts

    switch (linkParts[1]) { // Check which part of the hash we're dealing with 
        case "#home":
            // Link to page + right function
        break;

        default:
            // If there is nothing found
    }
}

export { GetRouter };

```

Because I export the function, I can call and execute the function from another script. I run this function from my main script and then with the event listener listening when the hash is changed.


## Step six

After I created the basics of my application, I moved on to add features such as adding items to a list and the ability to add your bonus card to the application.

When the user first uses the application, the user has no items or shopping card. For this I created empty states. So that the user gets feedback that there are no items or shopping card present. And that the user should add them.

| Empty state list | Empty state shopping card |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/screen/list.PNG" alt="Empty state grocerie list" />   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/screen/shopping-card.PNG" alt="Empty state shopping card" /> |

### Shopping card

For the shopping card, I use a barcode API-. This API reads the barcode and generates a barcode png with the scanned barcode number. De functie die ik hiervoor gebuik is *'CreateCard()'*.

``` js

function CreateBarcodeImage(barcode) {
    document.getElementById('card-code').src = `https://barcodeapi.org/api/${barcode}`;
}

 export {
    CreateBarcodeImage
 }

```

### Grocery list

If the user wants to save a product then the "Add to list" button is clicked. The function behind this checks if a number has been given at all. If not, nothing is saved and the user gets feedback that he should give a quantity. If so, the product code and quantity is put into an object and then into an array. To keep the list of products, I push the array to the user's Local Storage.

If the user wants to retrieve the information then based on the product code it is fetched to get the item information. This is done per item. And per item also a html block is created with the required information. This feature is built up from more than 3 functions.


## Step seven

After creating the shopping list, I wanted the user to be able to filter through the list.  The user can filter the list by sugars, carbohydrates, salt and protein. This way the user can see exactly what the total values are in their grocery list.

This itself was not so difficult. I used 4 variables to bark the total value. Each time an item is added to the list , their values are also stored and summed. This way I automatically add up all the values so I can show it to the user.

``` js

totalSugars =   totalSugars + productInfo.nutriments.sugars;
totalSalt =     totalSalt + productInfo.nutriments.salt;
totalProteins = totalProteins + productInfo.nutriments.proteins;
totalCarb =     totalCarb + productInfo.nutriments.carbohydrates;

```

When a filter is selected it is put in the URL. To know which filter is enabled the .... function is used. Here parts of the URL are extracted and the filter name is split from the filter. This is thrown into a switch case and checked to see what the filter is.

``` js

function FilterProduct(filterlink) {

    const groceriesList = JSON.parse(localStorage.getItem("groceries") || "[]");
    const linkParts = filterlink.split('0'); // Split the hash into an array of parts


    if (linkParts.length > 1 && groceriesList.length > 0) {
        const filterName = linkParts[1]; // Get the ID from the hash
        filter.title.textContent = filterName;

        switch (filterName) { // Check which filter we're dealing with
            case "sugar":
                filter.value.textContent = Math.round(totalSugars) + " g"  
            break; 

            case "salt":
                filter.value.textContent = Math.round(totalSalt) + " g"
            break;        
            
            case "carb":
            filter.value.textContent = Math.round(totalCarb) + " g"
            break;   
            
            case "proteine":
                filter.value.textContent = Math.round(totalProteins) + " g"
            break;        
            
            default:
                console.log("nothing found");
        }

    } else filter.value.textContent = 0 + " products";
}

```


## Step eight

While creating, I kept noticing little things and wanted to improve the app and give more feedback to the user. I created pop-up notifications that give the user feedback when something happens.

| Welcome pop-up | Camera pop-up | Loading pop-up  | Succes pop-up  |  Error pop-up  |
|---|---|---|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/welcome.PNG" alt="Welcome pop-up"/> |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/camera.PNG" alt="Camera pop-up"/>   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/loading.PNG" alt="Loading pop-up"/> |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/succes.PNG" alt="Succes pop-up"/> |   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/popup/error.PNG" alt="Error pop-up"/> |


### User

I also wanted to add something extra namely a user account. This would allow different users to use the app and add their own items to a list.

### Register

I created a registration form that I validate with my *'validate-register.js'* scrtipt. This is where I check if the information entered is valid and if the password meets the requirements. If the registration is valid the user data is saved and the user is automatically redirected to the login screen.

### Login

The user logs in with his email address and password. It loops through the list of users and kekks which one's email matches. If the email matches, it checks to see if the password is correct, and the user enters the application. If one of the passwords does not match, the user receives an error message. This will be that one of the two information entered is incorrect. It does not say which one. Because a hacker can so easily hack an account.


## Step nine

My last step involved refactoring my code. Cutting out all unnecessary lines of code and writing functions smaller and more efficiently. Here are a few examples of them:

| Before  | After |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/refactor/router-ref1.PNG" alt="Screenshot my code before refactoring" />   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/refactor/router-ref2.PNG" alt="Screenshot my code after refactoring" /> |

| Before  | After |
|---|---|
|   <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/refactor/fetch-ref1.PNG" alt="Screenshot my code before refactoring" />   |  <img src="https://github.com/davidsd29/Goodie-Foodie/blob/main/img/wiki/refactor/fetch-ref2.PNG" alt="Screenshot my code after refactoring" /> |


## What didn't work out?

Unfortunately, not everything had worked out or gone as planned.
I wanted to add more features to my applicartion and improve its formatting. Due to lack of time not everything worked out

### Custom list

I wanted to add a feature. The feature was that the user could create a custom list with products in it. This allowed the user to create a list for a food schedule, a snack day or a recipe for a dish, you name it. Unfortunately I did not have enough time for this anymore. But will be a plan for the future.

### Profiel

I wanted the user to have a profile when he pressed the profile icon. Here the grbuiker could see and change his data. This is also a feature that will be included in the next update of the app.

### Home page

I would like to create a comprehensive home page for the user. The home page would have several useful tips and tricks, possible advertisements and other features. This was not a high priority of the app and will unfortunately also be pushed to the next update.

### Edit products

In my application, the user has the ability to change information of products. When the user clicks on the edit button, the data of the product is retrieved and displayed in a form, where the user can edit the information. The code behind it is already completely written as well as the POST method. However after reading the documentation of the Open Food API I found out that you need to have an account to send information. I had decided to leave this feautre because it would not work out in time. This would be discussed with owners of the API and see if it can be done ibn the next update.



## Reflection

This case was fun to do. especially since this is also something you can expect in work life. It wasn't easy, but it wasn't too difficult either. This was a perfect challenge to expand my knowledge again and test my skilss.

Personally, I think I could have made my code a little neater and maybe with fewer lines. Unfortunately there is also a bug that I could not fish out in time. This is something I am not proud of but is also a learning moment.