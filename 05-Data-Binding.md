Data binding refers to the communication between the `component class` (type script file) and the `template` (the html file)
* This will help to make the data dynamic on the html page
* Basic types are - `one way` & `two way` data binding
* For example, we can make service calls and whatever data is fetched we can store it in an array
* Then in the html file we can consume the data array and populate table etc.

## One Way Data Binding
This is one way communication. So if the data changes in the class file -> Then the changes will reflect in the html file.
* We need to declare the variable in the class file e.g title = 'BisBank'
* Then in the html file wrap the variable name this way `{{title}}`

<pre>
export class LoginComponent implements OnInit {

   title:string;

  constructor() {
    this.title = 'BisBank';
   }

  ngOnInit(): void {
  }
}
</pre>

<pre>
//Login.component.html

&lt;h2 style="text-align:center"&gt;Login To {{title}}&lt;/h2&gt;
</pre>

## Two Way Data Binding
This is two way communication. So if anything changes in the html file then the same data goes back to the class file also. 
* Lets say we are passing the user name value from class file to the html element 
* And the same value is used in some other places on the html file
* Now if the user changes the user name then it should reflect the changes at all the places
* This can be achieved using the two way data binding.

<pre>
export class DashboardComponent implements OnInit {

  public username:string;

  constructor() {
    this.username = 'Biswajit Sundara';
   }

  ngOnInit(): void {
    this.username = 'Biswajit Sundara';
  }
}
</pre>

<pre>
//dashboard.html file

&lt;p&gt;Welcome {{username}}&lt;/p&gt;

&lt;input type="text" [(ngModel)] = "username"&gt;
</pre>

Now on the UI if we change the text in the textbox, it will immediately reflect on the Welcome text.

## Further Reading
* String Interpolation
* Property Binding
* Event Binding