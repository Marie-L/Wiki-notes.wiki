## Structure

Contains three expressions separated by `;` inside the parentheses `(``)`:

1. an **initialisation** starts the loop and can also be used to declare the iterator variable `var i = 0`.

1. a **stopping condition** is the condition that the iterator variable is evaluated against— if the condition evaluates to true the code block will run, and if it evaluates to false the code will stop.

1. an **iteration statement** is used to update the iterator variable on each loop.

    for (let counter = 0; counter < 4; counter++) {
      console.log(counter);
    }