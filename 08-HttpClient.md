Angular provides an inbuilt service HttpClient to interact with REST services.

## AppModule
* Register the service in app module
* Import the http client module package
* Add the http client module in the import array
<pre>
import { HttpClientModule } from '@angular/common/http';

imports: [
    HttpClientModule
  ]
</pre>

## Example
In this example we will do this
* Create an user component `user`
* Make a GET call to the API - https://jsonplaceholder.typicode.com/users
* display the data in a HTML table on user component html file.

## Create User Component
Create user component using the command - `ng g c user`

## User Component Class
<pre>
import { HttpClient } from '@angular/common/http';
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})

export class UserComponent implements OnInit {

  public users: any;
  constructor(private http: HttpClient) {
  }

  ngOnInit(): void {
    let resp = this.http.get("https://jsonplaceholder.typicode.com/users");
    resp.subscribe((data) => {
      this.users = data;
    })
  }
}
</pre>

## User Component HTML file
<pre>
&lt;table&gt;
    &lt;tr *ngIf = 'users.length &gt; 0'&gt;
      &lt;th&gt;Id&lt;/th&gt;
      &lt;th&gt;name&lt;/th&gt;
      &lt;th&gt;email&lt;/th&gt;
      &lt;th&gt;Phone&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr *ngFor = 'let user of users'&gt;
      &lt;td&gt;{{user.id}}&lt;/td&gt;
      &lt;td&gt;{{user.name}}&lt;/td&gt;
      &lt;td&gt;{{user.email}}&lt;/td&gt;
      &lt;td&gt;{{user.phone}}&lt;/td&gt;
    &lt;/tr&gt;
&lt;/table&gt;
</pre>