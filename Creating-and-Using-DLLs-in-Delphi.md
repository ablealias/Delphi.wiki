A **`Dynamic Link library`**, or DLL, is a collection of routines (small programs) that can be called by applications
and by other DLLs. Like units, DLLs contain sharable code or resources, they provide the ability for multiple
applications to share a single copy of a routine they have in common. The concept of DLLs is the core of the
Windows architectural design, and for the most part Windows is simply a collection of DLLs. Naturally, using
Delphi, we can write and use our own DLLs, and we can call functions in DLLs developed with other systems /
by other developers (like Visual Basic, or C/C++).
### Creating a Dynamic Link Library
The following few lines will demonstrate how to create a simple DLL using Delphi.
For the beginning start Delphi and select File | New ... DLL. This will create a new DLL template in the editor
window. Select the default text and replace it with the next piece of code.
````
library TestLibrary;
uses SysUtils, Classes, Dialogs;
procedure DllMessage; export;
begin
  ShowMessage('Hello world from a Delphi DLL') ;
end;
  exports DllMessage;
begin
end.
````
If you look at the project file of any Delphi application, you’ll see that it starts with the reserved word
`Program`. By contrast, DLLs always begin with the reserved word `Library`. This is then followed by a uses
clause for any needed units. In this simple example, there then follows a procedure called _DllMessage_ which
does nothing except showing a simple message. At the end of the source code we find an `exports` statement.
This lists the routines that are actually exported from the DLL in a way that they can be called by another
application. What this means is that we can have, let's say, 5 procedures in a DLL and only 2 of them (listed in
the exports section) can be called from an external program (the remaining 3 are "sub procedures" in a DLL).
To import a procedure contained in a DLL, we use the keyword **`external`** in the procedure declaration. For
example, given the DllMessage procedure shown earlier, the declaration in the calling application would look
like :
`procedure DllMessage; external 'SimpleMessageDLL.dll'`
the actual call to a procedure will be nothing more than **`DllMessage;'**
The entire code for a Delphi form (name: Form1) with a TButton on it (name: Button1) that's calls the
_DLLMessage_ function could be:
````
unit Unit1;
interface
uses
Windows, Messages, SysUtils, Variants, Classes,
Graphics, Controls, Forms, Dialogs, StdCtrls;
type
TForm1 = class(TForm)
Button1: TButton;
procedure Button1Click(Sender: TObject) ;
private
{ Private declarations }
public
{ Public declarations }
end;
var
Form1: TForm1;
procedure DllMessage; external 'SimpleMessageDLL.dll'
implementation
{$R *.dfm}
procedure TForm1.Button1Click(Sender: TObject) ;
begin
  DllMessage;
end;
end.
````
### Dynamically Loading DLL's
There are various reasons for using DLL's this way, with the main cost being that of additional coding. By
dynamically loading a DLL you `decide at runtime which DLL to use`. This means you can give your program
different functionality depending on which DLL's are present (freeware or shareware versions of a program). A
use I have found for this in the past is to include each report that is required by a program in a different DLL
and then scan a directory and build up a list of the available reports. This makes adding and modifying reports
very easy. This tutorial will use the DLL created in Adding forms to a DLL, this DLL exports one function and
one procedure which were declared like:
`procedure ShowDllForm;stdcall;`
`function ShowDllFormModal:integer;stdcall;`
In order to call these from our application we need to declare two new types which correspond to those in the
DLL, these are declared like this:
````
TShowForm = procedure;stdcall;
TShowFormModal = function :integer;stdcall;
````