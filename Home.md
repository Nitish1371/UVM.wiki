# Semaphores  
Semaphore is a built-in class which is provided in the built-in std package of System Verilog. A semaphore allows you to control access to a resource. Conceptually, a semaphore is a bucket. When a semaphore is allocated, a bucket that contains a fixed number of keys is created. With help of semaphore method key can be gets or puts key into the bucket(semaphores).     
In an analogy, semaphore can be understood as a bike rentals shop from where we can use bikes(keys) and the other person(thread/process) can only use the bikes if they are available. And they(thread/process) should wait till the previous bikes are returned.

Now we'll see how to use semaphores in System Verilog.  

**Syntax:**

`semaphore semaphore_name;`   

## Methods:  
Semaphore is a built-in class that provides the following methods:  
1. new()
2. get()
3. put()
4. try_get()  

### 1.new() :  
This method is used to create a semaphore with particular number of keys.

**Syntax:**  

`semaphore_name=new(n);`

Here, key count(i.e., n) is an integer.
By default, n=0.
If a semaphore is not created properly it returns null.  

> Key count is the value that is initially given to the semaphore. If wanted, one can also increase the keys in semaphore by putting more keys (using put() method) into semaphore than the removed number of keys.

