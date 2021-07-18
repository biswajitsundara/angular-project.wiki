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

