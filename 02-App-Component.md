AppComponent is the root component and it is the entry point for the angular. 
* Angular loads this component into the DOM as the application launches
* By default the App Component is the boot strap component and that's why it is considered root component
* If we want to change the root component then we can change it in app.module -> bootstrap

<pre>
@NgModule({
  declarations: [
    AppComponent,
    DashboardComponent,
    UserComponent,
    LoginComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [UserService],
  bootstrap: [AppComponent]
})
</pre>

## Overview
App component is also a component and all angular components have the below files
* HTML File (app.component.html) --> This is the page that renders on the UI
* CSS File (app.component.css) --> This is the file that applies styling on the HTML elements for the component
* Typescript 