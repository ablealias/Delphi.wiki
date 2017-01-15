Sometimes operations are performed on a class itself, rather than on instances of a class (that is, objects). This happens, for example, when you call a _constructor_ method using a **_class reference_**. You can always refer to a specific class using its name, but sometimes it is necessary to declare variables or parameters that take classes as values, and in these situations you need **_class-reference types_**. A class-reference type, sometimes called a **_metaclass_**, is denoted by a construction of the form:

**`class of type`**
where _type_ is any class type. The identifier _type_ itself denotes a value whose type is _class of type_.
````
 type TClass = class of TObject;
 var AnyObj: TClass;
````
declares a variable called _AnyObj_ that can hold a reference to any class. You can assign the value _nil_ to a variable of any class-reference type.
````
type TCollectionItemClass = class of TCollectionItem;      ...
 TCollection = class(TPersistent)      ...
 constructor Create(ItemClass: TCollectionItemClass);
````
A _constructor_ can be called using a variable of a _class-reference type_. This allows construction of objects whose type isn't known at compile time. For example:
````
 type TControlClass = class of TControl;
 
 function CreateControl(ControlClass: TControlClass;
     const ControlName: string; X, Y, W, H: Integer): TControl;
   begin
     Result := ControlClass.Create(MainForm);
     with Result do
       begin
         Parent := MainForm;
         Name := ControlName;
         SetBounds(X, Y, W, H);
         Visible := True;
       end;
   end;
````