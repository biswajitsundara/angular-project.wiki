Pipes in Angular are used to transform values in the template. 
* This is used in the template (HTML) file.
* There are built in pipes available
* We can create our own custom pipes also.
* A pipe takes in a value or values and then returns a value.

## Inbuilt Pipes
<pre>
SL     Type          Class File                           HTML File
-----------------------------------------------------------------------------------------------
1.     uppercase     bankName = 'Bisbank';                &lt;h1&gt;{{bankName | uppercase}}&lt;/h1&gt;
2.     lowercase     bankName = 'Bisbank';                &lt;h1&gt;{{bankName | lowercase}}&lt;/h1&gt;
3.     titlecase     bankName = 'bisbank';                &lt;h1&gt;{{bankName | titlecase}}&lt;/h1&gt;
4.     short         duedate = new Date(Date.now());      &lt;h1&gt;{{duedate  | date:"short"}}&lt;/h1&gt;
5.     shortDate     duedate = new Date(Date.now());      &lt;h1&gt;{{duedate  | date:"shortDate"}}&lt;/h1&gt;
6.     shortTime     duedate = new Date(Date.now());      &lt;h1&gt;{{duedate  | date:"shortTime"}}&lt;/h1&gt;
7.     Currency      amount = 2000;                       &lt;h1&gt;{{amount   | currency:"USD"}}&lt;/h1&gt;
8.     json          accounts = API response              &lt;p&gt;{{accounts  | json}}&lt;/p&gt;
</pre>


## Non Parameterized Pipe (Age Pipe)
<b>Create Pipe</b>
* To create a custom pipe we need to use command `ng g p age`
* Here age is the pipe name

<br><b>The Pipe</b>
<br>value is what comes from the html file.
<pre>
@Pipe({
  name: 'age'
})
export class AgePipe implements PipeTransform {

  transform(value: string, ...args: any[]): number {
    let currentYear = new Date().getFullYear();
    let birthYear = new Date(value).getFullYear();
    let age = currentYear - birthYear;
    console.log(birthYear);
    return age;
  }
}
</pre>

<b>HTML File
<pre>
&lt;table&gt;
    &lt;tr *ngIf = 'students.length &gt; 0'&gt;
      &lt;th&gt;name&lt;/th&gt;
      &lt;th&gt;class&lt;/th&gt;
      &lt;th&gt;dob&lt;/th&gt;
      &lt;th&gt;age&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr *ngFor = 'let student of students'&gt;
      &lt;td&gt;{{student.name}}&lt;/td&gt;
      &lt;td&gt;{{student.class}}&lt;/td&gt;
      &lt;td&gt;{{student.dob}}&lt;/td&gt;
      &lt;td&gt;{{student.dob | age}}&lt;/td&gt;
    &lt;/tr&gt;
&lt;/table&gt;
</pre>

## Parameterized Pipe (Filter)
* Lets say we have a table where we are displaying the data. 
* Now we can have an input box where we can type the name
* Then based on the name it will filter the rows in the table.

<br><b>Component Class</b>
<pre>
export class StudentComponent implements OnInit {
  public searchName='';   //This varaible will be used as two way data binding
  public students: any;  //In the constructor return the data array
}
</pre>

<b>HTML File </b>
<pre>
&lt;div&gt;
&lt;input type="text" name="search"  [(ngModel)] = "searchName"&gt; 
&lt;p&gt;{{searchName}}&lt;/p&gt;
&lt;/div&gt;
&lt;table&gt;
    &lt;tr *ngIf = 'students.length &gt; 0'&gt;
      &lt;th&gt;name&lt;/th&gt;
      &lt;th&gt;class&lt;/th&gt;
      &lt;th&gt;dob&lt;/th&gt;
    &lt;/tr&gt;
    &lt;tr *ngFor = "let student of ( students | filter : searchName ) "&gt;
      &lt;td&gt;{{student.name}}&lt;/td&gt;
      &lt;td&gt;{{student.class}}&lt;/td&gt;
      &lt;td&gt;{{student.dob}}&lt;/td&gt;
    &lt;/tr&gt;
&lt;/table&gt;
</pre>

<b>The Pipe</b>
<pre>
@Pipe({
  name: 'filter'
})
export class FilterPipe implements PipeTransform {

  transform(value: Array<any>, sName:string): any {

    if(sName == ''){
      return value;
    }
    let studentArray: any[] = [];

    for(let i=0;i&lt;value.length;i++){
      let student = value[i];

      if(student.name.startsWith(sName)){
        studentArray.push(student);
      }
    }

    if(studentArray.length > 0){
      return studentArray;
    }
    
      return value;
  }
}
</pre>