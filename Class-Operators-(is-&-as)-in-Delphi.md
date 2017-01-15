### The is Operator
The **_is_** operator, which performs `**dynamic type checking**`, is used to verify the actual runtime class of an object. The expression:
**_object is class_**
returns **_True_** if object is an instance of the class denoted by class or one of its descendants, and **_False_** otherwise. (If object is **_nil_**, _the result is False_.)
example,
````
if ActiveControl is TEdit then TEdit(ActiveControl).SelectAll;
````
This statement casts the _ActiveControl_ variable to the _TEdit_ type. First it verifies that the object referenced by _ActiveControl_ is an instance of _TEdit_ or one of its descendants.

### The as Operator
The **_as_** operator performs **_checked typecasts_**. The expression
````
object as class
````
`returns a reference to the same object as object`, but with the type given by class. At run time, object must be an _`instance of the class denoted by class or one of its descendants, or be nil`_; otherwise an exception is raised. If the declared type of object is unrelated to class - that is, if the types are distinct and one is not an ancestor of the other - a compilation error results. For example:
````
with Sender as TButton do
  begin
   Caption := '&Ok';
   OnClick := OkClick;
  end;
````
The rules of operator precedence often require as `typecasts to be enclosed in parentheses`. For example:
````
(Sender as TButton).Caption := '&Ok';
````