Components are the UI building blocks of an Angular app. The app usually contains a tree of components.

## Create The Component
* For creating a custom component, we need to use the command `ng generate component login`
* Here `login` is the name of the component
* We can use the short hand to create this component `ng g c login`
* The component folder will be added under `src/app`

## Component Registration
* Check the component is added in app.module.ts -> @NgModule -> Declarations
* When we create through command line, the component gets added automaticaly.
* If we create the component manually then we will have to add the component in app module manually.

## Add Component to UI
* Go to the type script file `login.component.ts` -> Take the text from the selector field
* The text is the html tag using which we can call the component
* Go to app.component.html -> add the selector
<pre>
//login.component.ts
 @Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {

  constructor() {
   }

  ngOnInit(): void {
  }
}
</pre>

<pre>
//app.component.html
-----
----
  &lt;body>
   &lt;app-login&gt;   &lt;/app-login&gt;
  &lt;/body&gt;
</pre>

## How it works
* During run time, the app.component.html is loaded first
* It has the selector for login component, so through the selector the login component typescript file will be called
* The component typescript file will then map to the corresponding html file and that will render on the UI