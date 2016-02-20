The #static#  keyword mainly has three use contexts

1. static variable in function
Variable remain in memory until function exits. Static variables are stored in the DATA segment in memory. 

2. static member in a class. 
If a member variable is declared as a static member variable, then all objects of that class share one single instance of that variable

3. static member function in class. 
A static member function is accessed via class name, and do not need a instance of class to access. Therefore, static member function can only access static member variables