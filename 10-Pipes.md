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