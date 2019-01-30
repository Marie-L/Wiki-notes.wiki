**problem based learning**

## task 
* work out how it works and then work out removing or reducing it
* look into media queries css, check with jason and work out if its necessary
* possibly the pager is necessary - could add 60 pixels
* check _include-pager.scss, find out if we can do it without javascript - theres a rule
* maybe can check if it can be done in the drupal template

This worked in the linting testing

`function responsivePagination (settings, item){


  if (window.innerWidth < settings.gridBreakpont.xs + 50 && '.pager'.children.length > 7)
  { item.classList.add('.item-list');
  } else {
    item.classList.remove('.item-list');
  }
}
responsivePagination();
`


* must re write in vanilla javascript

// template.php - you can you see how the function
// must finish javascript
// must import utils which is a node selector helper function - look into array es6 functions must rsearch
// re write it in vanilla js and not in jquery - focus on add and removing the classes

suggested 3rd line
`import { nodeSelector, addClass, removeClass } from '../../utils/utils.js'`

    const responsivePagination = () => {
      console.log($('.pager').children().length > 7);
      console.log(nodeSelector('.pager'))
      if (window.innerWidth < (Settings.gridBreakpoint.xs + 50) && $('.pager').children().length > 7) {
        $('.item-list').addClass('responsive-pagination');
      } else {
        $('.item-list').removeClass('responsive-pagination');
      }
    };
    export default responsivePagination;

## Refactoring Jquery to Vanilla JS 

below is my first attempt:

    function responsivePagination (w,settings, pager, item){

       var w = window.innerWidth ;
      var settings = { gridBreakpont: { xs:500, s: 768, m:               
       1024, ml: 1200, l: 1280, xl: 1440 },
         }
        var pager = document.getElementById('.pager');
       var item = document.getElementById('.item-list');

         if (w < settings.gridBreakpont.xs + 50 && 
         pager.children.length > 7){ 
        item.classList.add;
       } else {	  
	    item.classList.remove;
	  }
       	}
         export default responsivePagination;

first school girl error

    var pager = document.getElementById('.pager');	

I used `getElementById` but specified a class. so after converting this in ES6 syntax, this should look like:

    const pager = document.getElementsByClassName('pager');

Instead of declaring this:

    var settings = { gridBreakpont: { xs:500, s: 768, m: 1024, 
    ml: 1200, l: 1280, xl: 1440 },

I should instead import the js module : 

     import Settings from './../../settings';

and capitalise `settings.gridB...` to `Settings.gridB...` to prevent one error

 