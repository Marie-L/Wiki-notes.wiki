Everything Drupal!!

[Vagrant](https://github.com/Marie-L/Intro/wiki/Vagrant)

### Training session 09/08/18
### Theme Hook

Using a Base theme and create a new sub-theme

the child theme is the one which you change to override the base theme

Naming conventions

    block--[module]--[delta].html.twig

....

Drupal needs the naming conventions to look for the right template, so for example it will look for a block based on the naming convention.

So it will allow the dev to target this particular block for customisation (similar to how an ID is targeted in styling languages). 

### Template Directories
Its good practice to separate the templates into different directories
also its good practice to use the comments in each file

Nodes Patterns

node--[type|nodeid]--[viewmode].html.twig

[Twig naming conventions](https://www.drupal.org/docs/8/theming/twig/twig-template-naming-conventions)

## Twig Exercises

to add a function to the second block

    <span>{{label|upper}}</span>

to remove the number 2 in the block

    {{label|trim('2')}}

example: renders a list of numbers (1,2,3)

    {% for i in range (low=1,high=3)%}
    {{i}}
    {% endfor %}

Drupal & Twig have different concepts regarding 'blocks'