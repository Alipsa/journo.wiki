# Paging

When using named page directives, the layout gets distorted due to some issue in flying saucer. You can fix this by adjusting the body as follows:

```css
        body {
        /* For a5 portrait
            margin-top: 0;
            margin-left: -50px;
            padding-left: 58px; 
            padding-right: 180px; 
        */

        /* for a4 portrait
            margin-top: 0;
            margin-left: -50px;
            margin-right: -46px;
            padding-left: 58px; 
        */

        /* for letter portrait */
            margin-top: 0;
            margin-left: -50px;
            margin-right: -68px;
            padding-left: 58px; 
        }
```