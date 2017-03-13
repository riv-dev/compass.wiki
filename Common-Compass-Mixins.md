# Must use Compass Mixins

| No | CSS             | Compass Mixin Example                                                                                                                   |   |
|----|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------|---|
| 1  | border-radius   | @include border-radius(1px 3px 5px 7px)                                                                                                 |   |
| 2  | box-shadow      | @include box-shadow(0 2px 4px 1px rgba(#000, .3), 5px 5px 10px 3px rgba(orange ,0.1) inset);                                            |   |
| 3  | text-shadow     | @include text-shadow(rgba(blue, 0.2) 1px 1px 0, rgba(blue, 0.2) 2px 2px 0, rgba(blue, 0.2) 3px 3px 0);                                  |   |
| 4  | linear-gradient | @include background-image(linear-gradient(#FFF, #999));                                                                                 |   |
| 5  | radial-gradient | @include background-image(radial-gradient(#FFF, #999));   @include background-image(radial-gradient(yellow 0%, orange 50%, pink 100%)); |   |
| 7  | rotate          | @include rotate(15deg);                                                                                                                 |   |
| 8  | skew            | @include skew(-20deg, -20deg);                                                                                                          |   |
| 9  | scale           | @include scale(2);                                                                                                                      |   |
| 10 | translate       | @include translate(20px, 20px);                                                                                                         |   |
| 11 | opacity         | @include opacity(0.5);                                                                                                                  |   |                                                                                                                 
| 12 | background-size | @include background-size(100px 25px); 
|    |
| 13 | transition | @include transition(0.2s);                                                                                                  |    |
| 14 | inline-block(optional)    | @include inline-block; 
|    |
| 15 | clearfix(optional)        | @include clearfix;                                                                                                                      |    |

Refs: http://www.webdesignleaves.com/wp/htmlcss/675/
