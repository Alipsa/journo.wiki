# Paging

When using named page directives, the layout gets distorted due to some issue in flying saucer. You can fix this by adjusting the body as follows (adjust depending on margin/padding settings in the page definition) :

```css

  @page defaultPage {
     size: letter portrait;
     margin: 20px;
     padding: 0;
  }
        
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
      padding-left: 58px;
      margin-right: -46px;       
    */

    /* for letter portrait */
      margin-top: 0;
      margin-left: -50px;
      padding-left: 58px;
      margin-right: -68px; 
    }

    /* for letter landscape 
      margin-top: 0;
      margin-left: -50px;
      padding-left: 58px;
      margin-right: -308px;
    */

    /* for a4 landscape 
      margin-top: 0;
      margin-left: -50px;
      padding-left: 58px;
      margin-right: -375px; 
    */

    /* for a5 landscape   
      margin-top: 0;
      margin-left: -50px;
      padding-left: 58px;
      margin-right: -46px;
    */
```