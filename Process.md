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

## Setp five