#  uvm base_class 
### 1. What is a UVM transaction?  

A UVM Transaction represents data items that are processed by the verification environment. It contains the packet of information in form of variables to hold values to send to the DUT or receive from the DUT. While uvm_transaction provides basic methods for timing, recording, and printing  
 
### 2.difference between uvm_transaction and uvm_sequence_item ?  
* uvm_sequence_item extended from uvm_transaction only .....but ..in uvm_sequence_item class added more functionality to support sequence & sequencer features.  
* uvm_sequence_item provides the hooks for sequencer and sequence , So you can generate transaction by using sequence and sequencer , and uvm_transaction provide only basic methods like do_print and do_record etc .

### 3.what is uvm_object--

 
* The UVM object is a data structure used for testbench configuration and it is the base class available for component and sequence branch. The uvm_object provides methods like create, clone, copy, record, compare, print, etc.

### 4.uvm_report_object

* The uvm_report_object provides reporting functionality for UVM. The message, error, or warning prints are very important for debugging purposes that are being facilitated by the uvm_report_object class.

### 5.Difference between UVM_OBJECT and UVM_COMPONENET.

* UVM components are non-transient whereas UVM objects are transients.

* UVM components are static in nature and exist throughout the simulation and UVM objects are dynamic in nature that has a limited lifetime in the simulation.

* `uvm_component_utils and `uvm_object_utils macros are used for factory registration for UVM components and objects respectively. They can not be used interchangeably.

* Default constructor for uvm_component has two arguments: name and parent
* Default constructor for uvm_object has a single argument: name

   Reason: ( uvm_component is part of the UVM hierarchy, meaning components are structured in a tree-like organization. Each uvm_component needs a parent 
             component to establish its place in the hierarchy.   
             uvm_object is a non-hierarchical entity that does not need a parent.
             Objects like transactions, configurations, and sequence items exist independently.  
* These are hardcoded arguments for the constructor and the user is not allowed to change arguments along with factory usage.
* Uvm_object use uvm_object_param_util() instead of uvm_component_param_util() to declare the classes in the factory. This macro is normally done right after the beginning of the class.
* Uvm_objects doesn’t have build phase, components have it. All that is built in build phase exists from the start of the simulation until the end of simulation.
* UVM_OBJECTS doesn’t have phases at all, only the new/constructor function is defined for them
* Uvm_objects doesn’t have “parent” argument in the super.new(name) . Component have it super.new(name,parent). The same for create function. Objects do obj_t::type_id::create(“obj”); and components can do comp_t::type_id::create(“comp”,this); where this is obviously the parent of the created component.
* Uvm_objects are dynamic objects that once created with “new” and only exist for a specific time in the simulation. They are eliminated once the scope of the task where they were created finish. On the other side, components are semi-static classes that exist from the beginning of the simulation until the end of simulation. In other words, uvm_objects are transient, such as transactions that are created when needed and disappear when not used anymore.

### 6.uvm_root

* The uvm_root class is an implicit top-level class for all UVM components. It also controls the phase mechanism. The UVM automatically creates a single instance of the uvm_root class that is accessed by the uvm_top variable (global variable having uvm_pkg scope)
Any component having a parent specified as null becomes a derived class of uvm_top.
Manages phasing for all components.
It searches for the component based on its hierarchical name using find and find_all methods.

### 7.UVM Transaction

* UVM transaction is used for generating stimulus and its analysis. They are dynamic in nature The simple transactions can be derived from the uvm_transaction class. But sequence-specific transactions are recommended to derive from uvm_sequence_item.


### 8.Difference between uvm_object, uvm_transaction and uvm_sequence_item

* The uvm_transaction class is inherited from uvm_object that adds additional information of a timing, notification events, and recording interface.
* The uvm_sequence_item class is derived from the uvm_transaction class that adds basic functionality for sequence and sequence items like get_sequence_id, set_sequencer, get_sequence, etc.
* uvm_sequence_item extended from uvm_transaction only .....but ..in uvm_sequence_item class added more functionality to support sequence & sequencer features.
* uvm_sequence_item provides the hooks for sequencer and sequence , So you can generate transaction by using sequence and sequencer , and uvm_transaction provide only basic methods like print and copy  etc but in sequence_item class we can define do_print ,do_copy method also

### 9.get_name(), get_full_name,get_type_name();

* If you use `uvm_info(get_full_name()…) then it will show the complete hierarchical path starting from tb_top.test.env… and so on till your object type in the output LOG file.
* if you use get_type_name() then it will return only the class name irrespective of hierarchy.
* If you use get_name() then it will return the string name you defined in the function new() constructor.

### 10.Factory_override-
Simple Definition

Factory override is a UVM feature that allows you to replace one class with another class at runtime without modifying the original testbench code.

Even Simpler Definition

   "Factory override lets us change the type of object created by the factory without changing the source code."

Why do we need Factory Override?

Suppose your environment creates a normal packet:

      Packet pkt;

      pkt = Packet::type_id::create("pkt");

Now, for a new test, you want to use an ErrorPacket instead of Packet.

Without factory override, you would modify the code:

       pkt = ErrorPacket::type_id::create("pkt");

Imagine Packet is created in 100 places.

You would have to change all 100 places.  

**factory.set_type_override_by_type(component_A::get_type(), component_B::get_type());**     
**factory.set_type_override_by_name(component_A, component_B);**    

**factory.set_inst_override_by_type(component_A::get_type(), component_B::get_type(),uvm_test_top.env.agent.*);**       
**factory.set_inst_override_by_name(component_A, component_B,uvm_test_top.env.agent.*)**;       

### 11.Virtual sequence and Virtual sequencer-

https://www.youtube.com/watch?v=PE-Vfq0VUkc  
A virtual sequence is a sequence that does not directly generate transactions but is used to coordinate and initiate sequences on multiple sequencers. The virtual sequence is typically used in cases where you need to run sequences across multiple agents or components of a design, and you want to control them in a synchronized manner.  

**Key Points:**  
Virtual Sequence acts as a controller for multiple sequences running on different sequencers.  
It doesn't generate or send data itself; rather, it initiates and controls the sequences that generate and send transactions.  

virtual sequences in System Verilog (and UVM) provide a powerful way to manage the interaction between multiple sequences and components in a verification environment. Lets take example in Soc we have different-2 team top team and multiple sub-system team so if audio team want to run sequencer and seq then there is dependency b/w top and sub-system team bcz they will asked to the name of handle of seq so to avoid this dependency virtual seq is introduce.
In Virtual sequencer have handle of physical sequencer and inside env class there is class assignment of phy seqr to virtual sequencer.
and virtual sequencer have handle of physical seq and seqr and virtual seqr also and there is $case between v_seqr and m_sequencer and virtual seqr is assigned to physical seqr and we are starting the seqr inside this.

    class virtual_sequence extends uvm_sequence#(uvm_sequence_item);  
      `uvm_object_utils(virtual_sequence)  
      virtual_sequencer v_seqr_h;  
    
    function new(input string name="virtual_sequence");  
      super.new(name);  
     endfunction  
    
     uvm_sequencer#(transaction) seqr1_h;  
     uvm_sequencer#(transaction) seqr2_h;  
  
     sequence1 s1;  
     sequence2 s2;  
     task body();  
     if(!$cast(v_seqr_h,m_sequencer))  
       `uvm_error(get_full_name(),"Virtual sequencer pointer casting failed")  
  
     seqr1_h = v_seqr_h.seq1_h;  
     seqr2_h = v_seqr_h.seq2_h;  
     s1=sequence1::type_id::create("s1");  
     s2=sequence2::type_id::create("s2");  
     repeat(2) begin  
       s1.start(seqr1_h);  
       s2.start(seqr2_h);  
     end  
  
     endtask  
  
     endclass  

### m_sequencer and p_sequencer   

https://asic4u.wordpress.com/2015/12/31/m_sequencer-p_sequencer-difference/  

## why $cast is required in virtual seqr to m_seqr  
In UVM (Universal Verification Methodology), the $cast function is required when assigning the m_sequencer handle to a more specific sequencer type, such as virtual_sequencer. This is because m_sequencer is a generic handle of type uvm_sequencer_base, which is the base class for all sequencers. To access specific methods or properties defined in a derived sequencer class, you need to cast m_sequencer to that specific type.


🧩 Understanding the Need for $cast
When a sequence is started, it is associated with a sequencer. The m_sequencer handle in the sequence points to the sequencer on which the sequence is running. However, m_sequencer is of type uvm_sequencer_base, which doesn't include the specialized methods or properties of the actual sequencer class. To access these specialized features, you need to cast m_sequencer to the specific sequencer type using $cast.

For example, if you have a virtual_sequencer class that extends uvm_sequencer, you can cast m_sequencer to virtual_sequencer to access its specific methods:  

              virtual_sequencer vSeqr;
                   if (!$cast(vSeqr, m_sequencer)) begin
                   `uvm_error(get_full_name(), "Virtual sequencer pointer cast failed")
                  end
                  vSeqr.some_method();  // Access specific method of virtual_sequencer  

In this example, $cast attempts to convert m_sequencer to a virtual_sequencer handle. If the cast fails (i.e., m_sequencer does not point to an object of type virtual_sequencer), it returns null, and you can handle the error accordingly.

✅ Benefits of Using $cast  

Error Handling: Allows you to check if the cast was successful and handle errors gracefully.


Flexibility: Enables the use of polymorphism, allowing sequences to interact with different types of sequencer  

### UVM_SEQ_LIBARARY

The ~uvm_sequence_library~ is a sequence that contains a list of registered
 sequence types. It can be configured to create and execute these sequences
any number of times using one of several modes of operation, including a
user-defined mode.

When started (as any other sequence), the sequence library will randomly
select and execute a sequence from its ~sequences~ queue. If in
<UVM_SEQ_LIB_RAND> mode, its <select_rand> property is randomized and used
as an index into ~sequences~.  When in <UVM_SEQ_LIB_RANDC> mode, the
<select_randc> property is used. When in <UVM_SEQ_LIB_ITEM> mode, only
sequence items of the ~REQ~ type are generated and executed--no sequences
are executed. Finally, when in <UVM_SEQ_LIB_USER> mode, the
<select_sequence> method is called to obtain the index for selecting the
next sequence to start. Users can override this method in subtypes to
implement custom selection algorithms.

     function int unsigned uvm_sequence_library::select_sequence(int unsigned max);
       static int unsigned counter;
       select_sequence = counter;
       counter++;
       if (counter >= max)
        counter = 0;
     endfunction

# UVM_PHASE

* 1) Build Phase:  
The build phases are executed at the start of the UVM Testbench simulation and their overall purpose is to construct, configure and connect the Testbench component hierarchy. All the build phase methods are functions and therefore execute in zero simulation time.

* build:  
Once the UVM Testbench root node component is constructed, the build phase starts to execute. It constructs the testbench component hierarchy from the top downwards. During the build phase uvm_components are indirectly constructed using the UVM factory.

* connect:  
The connect phase is used to make TLM connections between components or to assign handles to testbench resources. It has to occur after the build method so that Testbench component hierarchy could be in place and it works from the bottom-up of the hierarchy upwards.

* end_of_elaboration:  
The end_of_elaboration phase is used to make any final adjustments to the structure, configuration or connectivity of the Testbench before simulation starts. Its implementation can assume that the Testbench component hierarchy and inter-connectivity is in place. This phase executes bottom up.

* 2) Run Phase:  
The UVM Testbench stimulus is generated and executed during the run time phases which follows the build phases. Run phase was present in OVM as well but additional other phases were added to UVM to give finer run-time granularity for tests, scoreboard and other components.

* start_of_simulation:  
The start_of_simulation phase is a function which occurs before the time consuming part of the testbench begins. It is intended to be used for displaying banners; Testbench topology; or configuration information. It is called in bottom up order.

* run phase:  
The run phase occurs after the start_of_simulation phase and is used for the stimulus generation and checking activities of the Testbench. The run phase is implemented as a task, and all uvm_component run tasks are executed in parallel. Transactors such as driver and monitor will nearly always use this phase.

* pre_reset:  
pre_reset phase starts at the same time as the run phase. Its purpose is to take care of any activity that should occur before the reset. E.g. waiting for a power signal to go active.

* reset:  
As name indicates, reset phase is specially for DUT or Interface specific reset behavior. This phase would be used to generate reset to put the DUT/Interface into a default state.

* post_reset:  
This phase is intended for any activity required just after the reset phase.

* pre_configure:  
This phase is intended for anything that is required to prepare for the DUT configuration process after the DUT is out of reset.

* configure:  
configure phase is used to put the DUT into a known state before the stimulus could be applied to the DUT. For example – programming the control registers of the device for a particular test scenario.

* post_configure:  
This phase is intended to wait for the effect of the configuration to propagate through the DUT.

* pre_main:  
pre_main is used to ensure that all the components needed to generate the stimulus are ready to do so.

*  main:  
main phase is where the stimulus specified by the Test case is generated and applied to the DUT. It completes in two conditions: One is the stimulus gets exhausted and another is when timeout occurs. Sequences are started in this phase to generate the stimulus.

*  post_main:  
Used for any final act after the main phase.

* pre_shutdown:  
This phase is acts like a buffer to apply any stimulus before the shutdown phase starts.

* shutdown:  
The shutdown phase is to ensure that the effects of stimulus generated during the main phase has propagated through the DUT and that the resultant data has drained away. It might also be used to execute the time consuming sequences that read status registers.

* post_shutdown:  
post_shutdown is intended for any final activity before exiting the run phase. After it UVM Testbench starts the cleanup phase.

* 3) Clean up Phase:  
The clean up phases are used to extract information from Scoreboards and Functional Coverage Monitors to determine whether the test case has passed and/or reached its coverage goals. The clean up phases are implemented as functions and therefore take zero time to execute. They work from the bottom to the top of the component hierarchy.

* extract:  
The extract phase is used to retrieve and process information from Scoreboards and Functional Coverage Monitors. This may include the calculation of statistical information used by the report phase. This phase is usually used by Analysis side components.

* check:  
This phase is also used by the Analysis Components. This phase is used to check if the DUT behaved correctly and to find any error that may have occurred during the stimulus execution.

* report:  
The report phase is used to display the results of the simulation to the standard output or to write the results to file. This phase is usually used by Analysis Components.

* final:  
The final phase is used to complete any other outstanding actions that the Testbench has not already completed.
               
                 BUILD      → Top ↓ Bottom

                 RUN        → Parallel

                 CONNECT    → Bottom ↑ Top
                 EOE        → Bottom ↑ Top
                 SOS        → Bottom ↑ Top
                 EXTRACT    → Bottom ↑ Top
                 CHECK      → Bottom ↑ Top
                 REPORT     → Bottom ↑ Top

                FINAL      → Top ↓ Bottom

### Why is build_phase Top → Bottom?
Simple Answer

* A child component cannot build itself until its parent has created it. Therefore, the parent must execute build_phase() first
* "build_phase executes from top to bottom because each parent component is responsible for creating its child components using the factory. If build_phase were bottom to top, the simulator would attempt to execute a child's build_phase() before the parent had created that child object, which is impossible. Therefore, top-down execution is required to construct the UVM component hierarchy correctly." 

### Why connect phase is bottom-top ??
* connect_phase is bottom-up because all components already exist, and child components complete their own connection-related setup before parent components connect or configure the overall hierarchy. This ensures that when a parent performs connections, all child components are fully initialized and ready."  

### what is wrapper means ??

here are many different kinds of “wrappers” used in programming. In it used whenever you want or need to delegate access to a particular object.The uvm_config_db is a wrapper class that provides standardized access to variables of any type into a configuration database using a common set/get API. In this case, a wrapper object is used as a container that holds a handle to the config object. The config object is a class member of the wrapper object.

### what is raied and drop objection. What happened when we do not use the raised and drop the objection. If we do not drop then what will be happen and how to trace which test is not drop.

In test when we raised the objection then the uvm_component will start and all phase are co-ordinate to each other and drop objection means test is end all the phases are completed.
But if did not drop the objection then test will be hung and 
to find out we can use phase.phase_done.display_objections(); or during Simulation we can use the command line +UVM_OBJECTION_TRACE.

Objections are not phases, they are flags that keep an existing phase active.
if you do not implement objections your simulation will end prematurely at time 0.

## configdb 
1-     uvm_config_db#(virtual dut_if)::set(null, "*", "vif", dif);    
       uvm_config_db#(virtual dut_if)::set(this "*", "vif", dif);   

Scope of Configuration:     
First Line (null): The configuration is global and does not reference any specific instance. It can be accessed by any component in the testbench hierarchy.     
Second Line (this): The configuration is tied to the current instance, and while it is accessible to all child components, it is not global to the entire hierarchy.     

Intended Use:
Use the first line when you want to provide a configuration setting that any component in the testbench can access.      
Use the second line when you want to maintain some context about the source of the configuration, limiting it to the current instance and its descendants.    

2-     uvm_config_db#(virtual dut_if)::set(null, "*", "vif", dif);    
       uvm_config_db#(virtual dut_if)::set(null, "uvm_test_top*", "vif", dif);   

Scope of Access:

First Line ("*"): The configuration is available globally to all components, regardless of their instance names.     
Second Line ("uvm_test_top*"): The configuration is restricted to components that match the name pattern, allowing for more controlled access.   

Targeted Configuration:  
The second line is useful when you want to provide specific configurations to a subset of components, making it easier to manage configurations in larger testbenches where not all components need to access the same settings.  

4-       uvm_config_db#(virtual dut_if)::get(this, "*", "vif", dif);   
         uvm_config_db#(virtual dut_if)::get(this "", "vif", dif);  

* The "*" wildcard in the second argument indicates that it will search through all descendant components (children) of the current instance that match the wildcard.Means if get in agent then search into the driver, mon,senqr
* The second argument is an empty string "", which indicates that the search should be limited to the current instance only. It does not look in any child components. It search upper hier like get in agent then search into the env,test and top 

## Why we need a factory registration.
 
 
The `uvm_macro are use to  factory registration. When you define your own class that extends a UVM base class, using this macro automatically registers your class with the UVM factory.By registering components in the factory, you make them reusable across different testbenches.
Using the create method allows you to instantiate your registered classes within the UVM framework. This is particularly helpful for overriding methods

# For do_copy and copy methods why we are calling copy() for both method why not do_copy().

----------------uvm_object-----------------------------------------------
 
                   function void uvm_object::copy (uvm_object rhs);
                   //For cycle checking
                      static int depth;
                     if((rhs !=null)  && (uvm_global_copy_map.get(rhs) != null)) begin
                      return;
                      end
 
                    if(rhs==null) begin
                      uvm_report_warning("NULLCP", "A null object was supplied to copy; copy is ignored", UVM_NONE);
                      return;
                    end
 
                   uvm_global_copy_map.set(rhs, this); 
                    ++depth;
 
                   __m_uvm_field_automation(rhs, UVM_COPY, "");
                    do_copy(rhs);
 
                    --depth;
                    if(depth==0) begin
                     uvm_global_copy_map.clear();
                    end
                  endfunction
 
                function void uvm_object::do_copy (uvm_object rhs);
                 return;
                 endfunction

----------------------------------------- explanation----------------   
uvm_object me copy function define hota hain so when we call obj1.copy(obj2) then ye copy call krta hain and aur copy ho jata hain.   
 
but do_copy me bhi hmlog copy() call krte hai kuki tum dekho uper function me jb copy call hua to uske anadr hi do_copy() bhi call ho rha hain isiliye do_copy me bhi copy() likhte hain and.   
and do_copy() isiliye nhi call krte kuki uvm_object me do_copy bas uvm_callback method hain usme bas nam diya gya hai khuch define nhi hain uper ke code me dekh skte ho.  

## UVM_CALLBACK    
 
https://vlsiverify.com/uvm/uvm-callbacks/   
https://www.youtube.com/watch?v=syHXwZCUUL0
  