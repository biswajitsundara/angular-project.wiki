Directives are classes that add additional behavior to elements in the Angular application. 
* There are inbuilt directives  - component, attribute, structural directives
* We can create custom directives as well.
* Some commonly used directives are - `ngFor`, `ngIf`, `ngSwitch`

## Table with *ngFor
NgFor is a built-in template directive that helps to iterate over something like an array.
* In this example we will have an array of product objects
* Then using the ngFor we will iterate over the array
* And then we will fetch the value from each product object and populate in the table cell.

<b>HTML file</b>
<pre>
&lt;p&gt;product works!&lt;/p&gt;

&lt;table&gt;
    &lt;tr&gt;
      &lt;th&gt;Id&lt;/th&gt;
      &lt;th&gt;name&lt;/th&gt;
      &lt;th&gt;brand&lt;/th&gt;
      &lt;th&gt;price&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr <b>*ngFor = 'let product of products'</b>&gt;
      &lt;td&gt;{{product.id}}&lt;/td&gt;
      &lt;td&gt;{{product.name}}&lt;/td&gt;
      &lt;td&gt;{{product.brand}}&lt;/td&gt;
      &lt;td&gt;{{product.price}}&lt;/td&gt;
    &lt;/tr&gt;
    
  &lt;/table&gt;
</pre>

<b>Typescript class file</b>
<pre>
export class ProductComponent implements OnInit {

  public products:any;

  constructor() { 

    this.products = [
      {
          "id": 4563,
          "name":"Milk",
          "brand": "Amul",
          "price": 5000
      },
      {
        "id": 4268,
        "name":"Cheese",
        "brand": "MilkMist",
        "price": 280
    }
    ]
  }
</pre>

## Table with *ngIf
The NgIf directive is used when you want to display or remove an element based on a condition. 
* We define the condition by passing an expression to the directive. 
* The syntax is: *ngIf="condition" 
* Consider the same above example, lets say we don't have any data for the table then also the headers will show
* That will look odd for sure, we are displaying the column headers and there's no data
* We can put a condition on the table header that if there's data then only display it

<pre>
&lt;table&gt;
    &lt;tr <b>*ngIf = 'products.length &gt; 0'</b>&gt;
      &lt;th&gt;Id&lt;/th&gt;
      &lt;th&gt;name&lt;/th&gt;
      &lt;th&gt;brand&lt;/th&gt;
      &lt;th&gt;price&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr *ngFor = 'let product of products'&gt;
      &lt;td&gt;{{product.id}}&lt;/td&gt;
      &lt;td&gt;{{product.name}}&lt;/td&gt;
      &lt;td&gt;{{product.brand}}&lt;/td&gt;
      &lt;td&gt;{{product.price}}&lt;/td&gt;
    &lt;/tr&gt;
 &lt;/table&gt;
</pre>

## Basic *ngIf Example
<pre>
&lt;button (click)="myFunc()"&gt;OK&lt;/button&gt;
&lt;p *ngIf=display&gt;This is demo text&lt;/p&gt; 	
</pre>
Once the button is clicked, we can set the `display` value to true or false. If it is true then the text will appear.
 
## ngSwitch
This is similar to the switch case we use in Java/Typescript, the only difference is here we will manipulate on HTML elements.
* The ngSwitch adds or removes elements from the DOM based on the expression
* For example lets say we have a variable `day` in the component class file.
* Based on the value of day we can add corresponding element to the DOM
* If the value of `day` changes during run time then the earlier element will be removed and the new element will be added.

<b>Component Class file</b>

<pre>
export class OfferComponent implements OnInit {

  public day:string;
  constructor() { 
    this.day = 'sunday';
  }
}
</pre>

<b>HTML File</b>

<pre>
&lt;div [ngSwitch]="day"&gt;
&lt;h1 *ngSwitchCase="'sunday'"&gt;Sunday offers are here&lt;/h1&gt;
&lt;h1 *ngSwitchCase="'monday'"&gt;Monday can be exciting with our offer&lt;/h1&gt;
&lt;h1 *ngSwitchCase="'tuesday'"&gt;Tuesday offers are just for you&lt;/h1&gt;
&lt;h1 *ngSwitchDefault&gt;Pick a day to get offers&lt;/h1&gt;
&lt;/div&gt;
</pre>

<b>OutPut</b>
<br>Sunday offers are here