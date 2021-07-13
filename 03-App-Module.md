The app module file `app.module.ts` describes how the different components are connected to the application.

* <b>bootstrap: </b> This component loads to the DOM first as the application launches. By default AppComponent is used here.
* <b>providers: </b> This is an array of services used in the application
* <b>@NgModule</b> Here all the components need to be registered under the declarations.
* <b>imports:</b> This is an array of all the external modules those are imported to the project e.g BrowserModule, FormModule, HttpClientModule etc.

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

## Points To Remember
* App Module is the key component of the angular application
* Any component, external module, services that we use in the application has to be registered here.