In this project we are using SCSS as the CSS preprocessor, which will be explained below as will what I think we should do with the design of the site. But feel free to submit pull requests with whatever you happen to think looks good and I will integrate it barring it being something that breaks the site. 

## Table Of Contents

- [CSS Preprocessors](#CSS-Preprocessors)
- [Layout of Project Stylesheet](#Layout-of-Project-Stylesheet)


## CSS Preprocesors
One of the things that plagues many about CSS is not the layout of the page, the margins nor even the padding, its that it lacks many of the powerful features of other programming languages and requires redundant amounts of rewriting the same properties to make a consistent website front end across various classes, ids and element tags. Variables would enable the value to be defined once then called each time that value was needed within the code of the stylesheet. 
### Enter Preprocessors 
Preprocessors allow for exactly what it sounds like, processing before the CSS is rendered by a website. Essentially a program, called a file watcher, or a terminal command cause the files written in the preprocessing script to be turned into CSS, replacing the variables called with their values and turning the preprocessor markup into the CSS the browser can read. This is another task **Gatsby** is handling for us with a *plugin* and something that **Webstorm** does automatically for the user if affirmed to do so when opening a file in that markup. 

Several preprocessors exist for CSS, we are using the most commonly used of the bunch that is called SCSS/SASS primarily due to its CSS like syntax and optimization to function essentially as a stand in for CSS that makes it relatively easy to dive into. 

### SCSS/SASS Are Actually Two Separate MarkUps
While related and developed by the same people, SASS and SCSS are actually different markups that vary in the syntax that is used. SASS uses Yaml like syntax that determines relationships and nesting by indentation. This makes copy-pasting a real nightmare, at least in my experience, so we are using SCSS which uses curly braces to determine those relationships and otherwise is entirely synonymous with the workflow of CSS and its syntax which makes for a really smooth development experience for those who have some knowledge of CSS.

### The Power of Nesting
SCSS has a distinct advantage over CSS in terms of nesting and insuring inheritance of various traits. Selectors may be nested inside of one another, which means that if you have a body selector you could put the main selector within it. This would mean all of the rules of body would be applied to any main tag found within the body. Below is a figure to illuminate the difference and the power of SCSS 
```css
li{
font-family: monospace;
background: #343a40
}
li a{
  color: #fafafa;
   font-weight:400;
}
li a:hover{
  color: #6FFFFF;
    font-weight: 900;
}
```

```scss
//SCSS 
li{
font-family: monospace;
background: #343a40
   a {
   color: #fafafa;
   font-weight:400;
   }
  a:hover{
   color: #6FFFFF;
    font-weight: 900;
  }
}
```

## Layout of Project Stylesheet

This project's stylesheet is scaffold prepared by a [BASH shell script I wrote](https://github.com/Thomashighbaugh/dotfiles/tree/master/bin) that creates a series of directories based on the content they style or their origin. Each directory has a file named `_all.scss` that imports the other files within that directory. If you add files to a directory, you will need to import them within the `_all.scss` file of that directory for them to have any effect and in case of contradictory rules, the later one called will be the one displayed over the others (like CSS or any scripting language). Each of these all files is then imported into the `main.scss` file which is itself called by the application through the `Layout` component. This strategy is called `nesting` and is the workflow I have tended to prefer in using CSS and now its various preprocessors primarily because of its organizational pattern and universal application, which is the whole point of using variables within SCSS. 

The order that the `_all.scss` files are called is such that the variables are imported before they are called, thus we do not need to include import statements in the other scss files, which most IDEs will complain about but it is fully functional this way. This is known as implicit importing.

### Directory of Directories
| Directory Name | What It Does   |
| -------------- | -------------- |
| base | This is where normalize is called in to reset the browser defaults and can hold generalized stylesheets while you are parsing the selectors into the other directories within their own files |
| components | for styles relating to react components, or specific aspects of the site not handled better elsewhere | 
| helpers | for variables and other universal values called elsewhere by the SCSS like mixins for responsiveness |
| layout | styles for the aspects of the site that are consistent across the site like header, footer, etc |
| pages | styles specific to a page or type of page |
| vendors | imports libraries written by other teams, other than normalize | 

### Creating New Files Checklist
#### Before You Begin 
- [ ] Familiarize yourself with the order things are imported
- [ ] Check out SCSS/SASS' features [here](https://sass-lang.com/)
- [ ] Make sure no rules already exist for what you are styling 
- [ ] Look within the JS to see if the thing you are trying to style has a class or id that would specifically target it
- [ ] Is it something a bootstrap class could do better? Checkout [Bootstrap's Documentation](https://getbootstrap.com/docs/4.4/components/alerts/) first. 

##### While Styling
- [ ] Use variable values when necessary
- [ ] Consider making variables if you use the same value over and over 

##### After You Finish
- [ ] add it to the `_all.scss` file 
- [ ] test it by running the development server 

## Additional Considerations 
- For purposes of responsiveness, I ask that you use `rem` units or percentages within the SCSS for sizing purposes as they scale the best of the units available. 
- We are using both Bulima and Bootstrap to simplify a lot of the styling and layout aspects of the site, make sure that you try to first use these powerful external libraries if at all possible for purposes of debugging should your changes have unexpected consequences. 

