## Meaningful Names
* Choosing good names takes time but saves more than it takes. So take care with your names and change them when you find better ones.
````
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
````
* Choosing names that reveal intent can make it much easier to understand and change code.
**Don’t be afraid to make a name long. A long descriptive name is better than a short enigmatic name. A long descriptive name is better than a long descriptive comment.**

👍  the zeroth subscript is the location of a status value and that a status value of 4 means “flagged.” Just
by giving these concepts names we can improve the code considerably
````
if (x[0] == 4)
list1.add(x);

if (cell[STATUS_VALUE] == FLAGGED)
flaggedCells.add(cell);
````
* Programmers must avoid leaving false clues that obscure the meaning of code. We should avoid words whose entrenched meanings vary from our intended meaning. For example, hp, aix, and sco would be poor variable names because they are the names of Unix platforms
or variants.

**Make Meaningful Distinctions**
* Distinguish names in such a way that the reader knows what the differences offer.

**Use Pronounceable Names**
````
class DtaRcrd102 {
private Date genymdhms;
private Date modymdhms;
private final String pszqint = "102";
/* ... */
};
to
class Customer {
private Date generationTimestamp;
private Date modificationTimestamp;;
private final String recordId = "102";
/* ... */
};
````

**Use Searchable Names**
* the name e is a poor choice for any variable for which a programmer might need to search
* single-letter names can ONLY be used as local variables inside short methods
* The length of a name should correspond to the size of its scope
````
for (int j=0; j<34; j++) {
   s += (t[j]*4)/5;
}
to
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j=0; j < NUMBER_OF_TASKS; j++) {
   int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
   int realTaskWeeks = (realdays / WORK_DAYS_PER_WEEK);
   sum += realTaskWeeks;
}
````

**Member Prefixes**
You also don’t need to prefix member variables with m_ anymore. Your classes and functions
should be small enough that you don’t need them. And you should be using an editing
environment that highlights or colorizes members to make them distinct.
````
public class Part {
  private String m_dsc; // The textual description
   void setName(String name) {
     m_dsc = name;
   }
}
_________________________________________________
public class Part {
  String description;
  void setDescription(String description) {
    this.description = description;
  }
}
````

**Interfaces and Implementations**
Calling it ShapeFactoryImp, or even the hideous CShapeFactory, is preferable to encoding the interface.

### Class Names
Classes and objects should have noun or noun phrase names like Customer, WikiPage,
Account, and AddressParser. Avoid words like Manager, Processor, Data, or Info in the name
of a class. A class name should not be a verb.

### Method Names
Methods should have verb or verb phrase names like postPayment, deletePage, or save.
Accessors, mutators, and predicates should be named for their value and prefixed with get,
set, and is according to the javabean standard.
````
string name = employee.getName();
customer.setName("mike");
if (paycheck.isPosted())...
````
When constructors are overloaded, use static factory methods with names that describe the arguments. For example,
```` Complex fulcrumPoint = Complex.FromRealNumber(23.0); ````
is generally better than
```` Complex fulcrumPoint = new Complex(23.0); ````
Consider enforcing their use by making the corresponding constructors private.

**Choosing technical names for those things is usually the most appropriate course.**

**Don’t Add Gratuitous Context**
In an imaginary application called “Gas Station Deluxe,” it is a bad idea to prefix every class with GSD. Frankly, you are working against your tools. You type G and press the completion key and are rewarded with a mile-long list of every class in the system. Is that wise? Why make it hard for the IDE to help you?
Likewise, say you invented a MailingAddress class in GSD’s accounting module, and you named it GSDAccountAddress. Later, you need a mailing address for your customer contact application. Do you use GSDAccountAddress? Does it sound like the right name? Ten of 17 characters are redundant or irrelevant.