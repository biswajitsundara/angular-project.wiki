Angular uses the `services` concept to increase more modularity and reusability
* The component delegates certain tasks to services like fetching data from server, capturing console logs.
* The services are usually common to all components and we can inject the service to any component and use the same.

## Creating the Service
* Use this command to create a service `ng g s product`
* Here `product` is the service name

## Check app.module
Check and update the app.module file. The new service needs to be registered in app module -> Providers.
<pre>
providers: [ProductService],
</pre>

## The Service Class
Lets say this product service returns all the products.

<pre>
@Injectable({
  providedIn: 'root'
})
export class ProductService {

  getproducts() {

    return [
      {
        "id": 4563,
        "name": "Milk",
        "brand": "Amul",
        "price": 5000
      },
      {
        "id": 4268,
        "name": "Cheese",
        "brand": "MilkMist",
        "price": 2800
      }
    ]
  }
  constructor() { }
}
</pre>

## The Component class
<pre>

export class ProductComponent implements OnInit {

  public products:any;

  constructor(service : ProductService) { 
    this.products = service.getproducts();
  }

}
</pre>

## Service on ngInit
Instead of having the service at constructor level we can have it on ngInit also.

<pre>
export class ProductComponent implements OnInit {

  public products:any;
  constructor(private service : ProductService) { 
  }

  ngOnInit(): void {
    this.products = this.service.getproducts();
  }

}
</pre>
