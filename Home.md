# Semaphores  
Semaphore is a built-in class which is provided in the built-in std package of System Verilog. A semaphore allows you to control access to a resource. Conceptually, a semaphore is a bucket. When a semaphore is allocated, a bucket that contains a fixed number of keys is created. With help of semaphore method key can be gets or puts key into the bucket(semaphores).     
In an analogy, semaphore can be understood as a bike rentals shop from where we can use bikes(keys) and the other person(thread/process) can only use the bikes if they are available. And they(thread/process) should wait till the previous bikes are returned.

Now we'll see how to use semaphores in System Verilog.  

**Syntax:**

`semaphore semaphore_name;`   

## Methods:  
Semaphore is a built-in class that provides the following methods:  

![semaphore method drawio](https://user-images.githubusercontent.com/110447489/194543557-971464cd-a7ac-42b8-8f5e-6d606652a2ec.png)

I. new()  
II. get()  
III. put()  
IV. try_get()    

### I-new() :  
This method is used to create a semaphore with particular number of keys.

**Syntax:**  

`semaphore_name=new(n);`

Here, key count(i.e., n) is an integer.
By default, n=0.
If a semaphore is not created properly it returns null.  

> Key count is the value that is initially given to the semaphore. If wanted, one can also increase the keys in semaphore by putting more keys (using put() method) into semaphore than the removed number of keys.  

---------------------------------------------------------------------------------------------------------------------------------------------------
### II-get()  

get() is used to get specified number of keys from the semaphore.  

**Syntax:**  

`semaphore_name.get(m);`

By default, m=1.

> If the keys are not available for a thread/process(i.e., if any other thread/process is using the keys of semaphore), it will wait till the keys get back to the semaphore and then executes it's action.  

--------------------------------------------------------------------------------------------------------------------------------

### III-put()

This method is used to return it's keys to the semaphore.  

**Syntax:**  

`semaphore_name.put(k);`

By default, k=1.  
 
-------------------------------------------------------------------------------------
**Example:** 
 
Below is the example of how to create a handle of semaphore and keys in it and how to get and put keys into the semaphore using the above mentioned methods.

**Code snippet:**  
  
In the below example we try to find what would happen if a process returns only some of the keys it procured and put the remaining later.  

```
  module semaphore_example_1;
 
     semaphore sem=new(6);
 
     initial begin :BEGIN_I
        $display("In first initial block At time=[%0t] ",$time);
        sem.get(4);
        $display("Thread 1:Accessing 4 keys from semaphore At time=[%0t] ",$time);
        #5;
        sem.put(4);
        $display("Thread 1:Done using 4 keys At time=[%0t] ",$time);
     end :BEGIN_I
 
     initial begin :BEGIN_II
        $display("In second initial block At time=[%0t] ",$time);
        sem.get(2);
        $display("Thread 2:Accessing 2 keys from semaphore At time=[%0t] ",$time);
        #10;
        sem.put(2);
        $display("Thread 2:Done using 2 keys At time=[%0t] ",$time);
     end :BEGIN_II
 
  endmodule :semaphore_example_1
``` 
**Output:**  
On above code we create 6 key. At a 0ns time in process-1 get 4 keys from semaphore and in process-2 get 2 keys.Then after time 5ns in process-1 we put 4 keys in semaphore and at time 10ns process-2 put 2 keys in semaphore.   


![sema1 drawio](https://user-images.githubusercontent.com/110447489/194524979-78eb7194-8049-4f7c-9cba-348b472956fe.png)



**Github lab link:**  
**Githhub logfile link:**  

**Example-2:**  

**code snippet:**  

In below code we try to explain what happen if we try to get more key than the available key 

```
  module semaphore_exm_2;
 
     semaphore sem=new(6);
 
     initial begin :BEGIN_I
        $display("In first initial block At time=[%0t]",$time);
        sem.get(4);
        $display("Thread 1:Accessing 4 keys from semaphore  At time=[%0t]",$time);
        #5;
        sem.put(2);
        $display("Thread 1:Done using 2 keys  At time=[%0t]",$time);
        #20;
        $display("Thread 1:Still using the remaining 2 keys  At time=[%0t]",$time);
     end :BEGIN_I
 
     initial begin :BEGIN_II
        $display("In second initial block  At time=[%0t]",$time);
        sem.get(5);
        $display("Thread 2:Accessing 5 keys from semaphore  At time=[%0t]",$time);
        #10;
        sem.put(5);
        $display("Thread 2:Done using 5 keys  At time=[%0t]",$time);
    end :BEGIN_II
 
  endmodule :semaphore_exm_2
```  
**Output:**  

On above code we create 6 keys. At time 0ns process-1 get 4 keys from semaphore and process-2 try to get 5 key from semaphore but at a time only 2 keys are available so it block the next statement until 5 keys are available in semaphore. Then at 5ns time process-1 put 2 keys in semaphore and at time 4 keys are available in semaphore so process-2 again wait. At a 25ns time process-1 still using keys and process-1 is end but in semaphore only 4 keys are
available so process-2 can not be execute.  

![sema2_1-Page-2 drawio](https://user-images.githubusercontent.com/110447489/194525639-cd05f923-b415-4d45-897b-52ae4e80b0dd.png)


**Github lab link:**  
**Github logfile link:**  

----------------------------------------------------------------------------------------------------------------------------------
### IV-try_get() 

This method is also used to get specified number of keys from the semaphore. But unlike get() method, if keys are unavailable it will not wait and returns 0 and the next step executes.  

**Syntax:**  

`semaphore_name.try_get(j);`

By default, j=1.
  
> If the specified number of keys are available, the method returns 1 and execution continues  
If the specified number of keys are not available, the method returns 0 and execution continues  

**code snippet:**  

This code helps in understanding how to use try_get() method and what makes it different from get() method.  

```
 module semaphore_exa_get_try;
 
     semaphore car_key = new(1);
 
     initial begin :BEGIN_I
 
        fork
 
         begin :BEGIN_I_FORK
            $display("person A Waiting for car, time=%0t", $time);
            car_key.get(1);
            $display("person A Got the car, time=%0t", $time);
            #10;
            car_key.put(1);
            $display("person A Returning back car, time=%0t", $time);
         end :BEGIN_I_FORK
 
         begin :BEGIN_II_FORK
            #1;
            $display("person B Waiting for car, time=%0t", $time);
            void'(car_key.try_get(1));
            $display("person B Got the car, time=%0t", $time);
            #10;
            car_key.put(1);
            $display("person B Returning back car, time=%0t", $time);
         end :BEGIN_II_FORK
 
       join
 
    end :BEGIN_I
 
  endmodule:semaphore_exa_get_try
```  

**Output:**  

On above code we create a 1 key. At time 0ns person A waiting for key and get a key from semaphore. At 1ns time person B waiting for key and 1ns there no key in semphore but here use try_get methos so it do not block the next statement so at 1ns it display person B Got the car.At the 10ns time in process-1 put the key and dispaly Person A returning back car.At 11ns time in process-2 put the key and display person B returning back car.  


![sema3-Page-3 drawio](https://user-images.githubusercontent.com/110447489/194525059-95e9264a-cf5f-4643-bd03-0458bff8f58a.png)

**Github lab link:**  
**Github logfile link:**  

----------------------------------------------------------------------------------------------------------------  
# Scope Resolution Operator  

Scope Resolution operator is denoted as :: It is used to refer an identifier within the scope of the class. Left side of an scope resolution operator must be class type name, package name, typedef name  and right hand side should be like variable name of any method name(task/function).  

In System Verilog, Scope resolution operator (::) being used in following cases :  

**1.Defining Extern class methods**  

With help of scope resolution operator we can define a class method outside the body of class  

**Code snippet :**  

```
 class my_class;
  
      int a=5;
      int b=10;
  
      extern function void sum();
      extern function void sub();
  
   endclass:my_class
 
      function void my_class::sum();
         int result1;
         result1=a+b;
         $display("After summation the result1 is =%0d",result1);
      endfunction
 
      function void my_class::sub();
         int result2;
         result2=b-a;
         $display("After subsration the result2 is =%0d",result2);
      endfunction
 
   module extern_exm;
 
      initial begin:BEGIN_I
          my_class A1;
          A1=new();
          A1.sum();
          A1.sub();
      end:BEGIN_I
 
   endmodule:extern_exm
```  
**Output :**  

On above code with help of scope resolution operator we define sum and sub class function outside the class
so and inside module after  create the object we access the both method then he display result1= 15 and result2=5  

![Untitled Diagram drawio](https://user-images.githubusercontent.com/110447489/194688932-c4dbc788-3a26-40f7-9e61-d215b117dc72.png)


**2.Accessing Static methods/properties**  

Static member of the class is accessed outside of the class by using scope resolution operator  

**Code snippet :**  

```
 class my_class;
     
     int a;
     static int b;
 
     function void display();
        $display("value of a=%0d",a);
        $display("value of b=%0d",b);
     endfunction
 
  endclass:my_class
 
  module static_exm;
 
     initial begin:BEGIN_I
         my_class A1;
         A1 =new();
         A1.a=10;
         $display("Using the scope resolution operator we can access the static properties");
         my_class::b=20;   
         A1.display();
     end:BEGIN_I
 
 endmodule:static_exm  
```  

**Output :** 

On above code with help of scope resolution operator we access the static properties (b) of class inside the module in module is assign the value of  a and b both so it display value of a=10 and value of b=20  

![static-Page-4 drawio](https://user-images.githubusercontent.com/110447489/194688949-42346a73-b71f-4437-b9ba-a003bd2077bb.png)



 
**3.Package parameter accessing without import in module**  

Without importing package we can accessed the package parameter here by using scope resolution operator 

**Code snippet :** 
```
 package my_pkg;
     int a= 5;
 endpackage:my_pkg
 
 module pkg_exm;
 
    int b;
 
    initial begin:BEGIN_I
       b=my_pkg::a;      
       $display("Assining the value of a (properties of package) into b without importing package");
       $display("b=%0d",b);
    end:BEGIN_I
 
 endmodule:pkg_exm  
```

**Output :**  

On above code we access the package properties inside the module without importing the package with help of scope resolution operator here package properties a assign into b so it display b=5

![pkg-Page-2 drawio](https://user-images.githubusercontent.com/110447489/194688967-47beabbc-deed-4fe6-a993-3e7b4864f280.png)



**4.To avoid name Space Collision**  

If the package or class properties and module variable is same then with help of scope resolution we can differentiate both  

**Code snippet :**  
```
 package my_pkg;
    int a=5;
 endpackage :my_pkg
 
 module pkg_exm;
    int a=10;
    int b=20;
    int c,d;
 
    initial begin:BEGIN_I
        $display("value a (package parameter) =%0d and  value of a (module variable)=%0d",my_pkg::a,a);
        c =my_pkg::a+b;
        d=a+b;
        $display("value c=%0d",c);
        $display("value d=%0d",d);
    end:BEGIN_I
 
 endmodule:pkg_exm
 ```  

**Output :**  

On the above code we display the value of a =5 which is define in package without importing and value of a=10 which is define in module and we assign the sum of a and b into c where a is package properties  and assign sum of a and b into d where a is module variable  

![avoid-Page-3 drawio](https://user-images.githubusercontent.com/110447489/194688980-045f4573-ca0d-422c-94ac-7c0ab5ea3499.png)



