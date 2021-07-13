AppComponent is the root component and it is the entry point for the angular application. 
* Angular loads this component into the DOM as the application launches


## Component Structure
App component is also a component and all angular components have the below files
* <b>HTML File</b> (app.component.html) --> This is the page that renders on the UI
* <b>CSS File</b> (app.component.css) --> This is the file that applies styling on the HTML elements for the component
* <b>Typescript File</b> (app.component.ts) --> This class file defines the behavior, all the core processing is done here.



## App Component Class
This typescript file has the basic component structure
<pre>
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'BisBank';
}
</pre>

Here we can notice few things
* @Component decorator is used for annotation.
* selector is the html tag and `app-root` is the tag for app component
* template url is the path to the html file 
* style url is the path to the css file
* Please note we can write inline html or css codes also but having external files is the best practice
* Now all the custom component selectors will be added to the `app.component.html` file
* The `index.html` is the file that loads first and it has the app component selector `<app-root></app-root>`
