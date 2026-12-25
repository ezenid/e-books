# E-Books

An online Ethiopian bookstore.

---

## Project Directory Structure

```text
e-books/
├── index.html
├── style.css
├── home.css
├── README.md
├── about/
│   └── index.html
├── contact/
│   └── index.html
└── order/ 
    └── index.html

```
### Why this Project structure?

I organized each page into its own folder with an index.html file so the site gets clean URLs (like /order/ instead of /order.html), keeps relative links consistent across every subpage

---

## Layout & W3C Validator Notes

Because using CSS is not allowed, table elements and attributes like (width, cellpadding, cellspacing, valign, align ...etc) were intentionally used to handle multi-column layouts, spacing, and alignment across the screen (such as the featured books grid and footer column s). 

~~Running the pages through [validator.w3.org](https://validator.w3.org/) will flag warnings about these attributes being obsolete in HTML5 in favor of CSS. Those warnings are expected.
~~
### Update Made on HTML While Adding CSS
reconfigure the nav to ul/li items
the table on the home that was used for layouting is chnaged to div[article....] for grid layouting
I added approprate class names and reconfigure some elemnets to make them handled by the css file properly

## Featurs that aren't on our material
- i used 'aria-current' attributes for making selective styling on the navigation items (as current page identifire for styling) with attribute selector(.nav-link[aria-current="page"]) on the 'style.css'.

### Note
- all the html and css codes are auto formated using 'prettier formater' on save

## AI Disclosure
- some of the class, css variable names
- the :root section of the style.css for selecting background colors,accents and --font-fml fallback fonts value are AI generated
- to change the table layouting html code on the home screen to article elments (setting it up for grid styling)
- box-shadows and transition values are AI generated
- some commit messeges
