# Semaphores  
Semaphore is a built-in class which is provided in the built-in std package of System Verilog. A semaphore allows you to control access to a resource. Conceptually, a semaphore is a bucket. When a semaphore is allocated, a bucket that contains a fixed number of keys is created. With help of semaphore method key can be gets or puts key into the bucket(semaphores).     
In an analogy, semaphore can be understood as a bike rentals shop from where we can use bikes(keys) and the other person(thread/process) can only use the bikes if they are available. And they(thread/process) should wait till the previous bikes are returned.

Now we'll see how to use semaphores in System Verilog.  

**Syntax:**

`semaphore semaphore_name;`   

## Methods:  
Semaphore is a built-in class that provides the following methods: 

![semaphore method drawio](https://user-images.githubusercontent.com/110447489/194394864-a1d2b037-87d2-436c-abdb-2d5396738fef.png)  
    
          Fig -
 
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
 
     initial begin
        $display("In first initial block At time=[%0t] ",$time);
        sem.get(4);
        $display("Thread 1:Accessing 4 keys from semaphore At time=[%0t] ",$time);
        #5;
        sem.put(4);
        $display("Thread 1:Done using 4 keys At time=[%0t] ",$time);
     end
 
     initial begin
        $display("In second initial block At time=[%0t] ",$time);
        sem.get(2);
        $display("Thread 2:Accessing 2 keys from semaphore At time=[%0t] ",$time);
        #10;
        sem.put(2);
        $display("Thread 2:Done using 2 keys At time=[%0t] ",$time);
     end
 
  endmodule
``` 
**Output:**  

**Github lab link:**  
**Githhub logfile link:**  

**Example-2:**  

**code snippet:**  

In below code we try to explain what happen if we try to get more key than the available key 

```
  module semaphore_exm_2;
 
     semaphore sem=new(6);
 
     initial begin
        $display("In first initial block At time=[%0t]",$time);
        sem.get(4);
        $display("Thread 1:Accessing 4 keys from semaphore  At time=[%0t]",$time);
        #5;
        sem.put(2);
        $display("Thread 1:Done using 2 keys  At time=[%0t]",$time);
        #20;
        $display("Thread 1:Done using the other 2 keys  At time=[%0t]",$time);
     end
 
     initial begin
        $display("In second initial block  At time=[%0t]",$time);
        sem.get(5);
        $display("Thread 2:Accessing 5 keys from semaphore  At time=[%0t]",$time);
        #10;
        sem.put(5);
        $display("Thread 2:Done using 5 keys  At time=[%0t]",$time);
    end
 
  endmodule
```  
**Output:**  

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
 
     initial begin
 
        fork
 
         begin
            $display("person A Waiting for car, time=%0t", $time);
            car_key.get(1);
            $display("person A Got the car, time=%0t", $time);
            #10;
            car_key.put(1);
            $display("person A Returning back car, time=%0t", $time);
         end
 
         begin
            #1;
            $display("person B Waiting for car, time=%0t", $time);
            void'(car_key.try_get(1));
            $display("person B Got the car, time=%0t", $time);
            #10;
            car_key.put(1);
            $display("person B Returning back car, time=%0t", $time);
         end
 
       join
 
    end
 
  endmodule:semaphore_exa_get_try
```  

**Output:**  

**Github lab link:**  
**Github logfile link:**  

----------------------------------------------------------------------------------------------------------------  

# Scope Resolution Operator  
 
Scope Resolution operator is denoted as :: It is used to refer an identifier within the scope of the class. Left side of an scope resolution operator must be class type name, package name, coverage name, typedef name  and right hand side should be like variable name or any method name(task/function).  

In SystemVerilog scope resolution operator (::) being used in following cases:-  

**1-Defining class method outside the class**  

With the help of scope resolution operator we can define the class function/task outside the class 

**2-Accessing Static methods**  

A static member of the class is accessed outside the class by using class resolution operator  

**3- Using Package parameter accessing without importing in module**   

Without importing the package we can access the parameter of package inside the module with help of the scope resolution operetor  

**4-Avoid namespace collision**  

If the package or class properties and module variable is same then with help of scope resolution operator we can differentiate both eaisly.  
 
  
 

