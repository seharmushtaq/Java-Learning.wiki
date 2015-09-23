Question 1- What is modifier in Java?

Modifiers are the keywords that we add to those definitions to change their meanings. The java language has a wide variety of modifuers, including the following:

Java Access Modifier

Non Access Modifier
To use a modifier we include its kewword in the definition of class, method,or variable. The modifier procedes the rest of statements,as in the following Example:

Public class className{

//...
}
private boolean flag;

static final double weaks=9.5;

protected static final int BOXWIDTH=42;

public static void main(string[] args){

}

Access Control Modifiers:

Java provide a number of access modifiers to set  access level for classes,variables, methods and constructors.The four access level are:

Visible to the package,the default.No modifiers are needed.
Visible to the class only (private).
Visible to the world(public). 
Visible to the package and all subclasses(protected).
Non Access Modifiers:

Java provide a number of non access modifiers to achieve many other functionality.
The static modifier to create class, methods and variables.
The final modifiers for finalizing the implementation of classes, methods and variables.
The abstract modifier for creatingabstract classes and methods.
The synchronized and volatile modifiers,which areused for threads.