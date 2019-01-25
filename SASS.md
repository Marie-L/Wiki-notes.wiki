## To run compiler

    npm run watch:sass

## Ampersand

![ampersand](https://css-tricks.com/wp-content/uploads/2016/01/scss-to-css.gif)

## Using `&` with pseudo classes 
 in sass this is written 👇

    .button {
      &:visited { }
      &:hover { }
      &:active { }
    }

 in css this compiles as👇

    .button:visited { }
    .button:hover { }
    .button:active { }