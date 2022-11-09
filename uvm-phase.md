* basically uvm phase is use for only uvm component.  
### how to override phase  

```
`include "uvm_macros.svh"
import uvm_pkg::*;
 
class test extends uvm_test;
  `uvm_component_utils(test)
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  
  ////////////////////////////Construction Phases
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    
    
    `uvm_info("test","Build Phase Executed", UVM_NONE);
  endfunction
  
  
  
  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    `uvm_info("test","Connect Phase Executed", UVM_NONE);
  endfunction
 
  
  function void end_of_elaboration_phase(uvm_phase phase);
    super.end_of_elaboration_phase(phase);
    `uvm_info("test","End of Elaboration Phase Executed", UVM_NONE);
  endfunction
 
    function void start_of_simulation_phase(uvm_phase phase);
    super.start_of_simulation_phase(phase);
    `uvm_info("test","Start of Simulation Phase Executed", UVM_NONE);
  endfunction
 
  
  //////////////////////////////Main Phases
  
  
  task run_phase(uvm_phase phase);
    `uvm_info("test", "Run Phase", UVM_NONE);   
  endtask
  
  
  //////////////////////////Cleanup Phases
  
  function void extract_phase(uvm_phase phase);
    super.extract_phase(phase);
    `uvm_info("test", "Extract Phase", UVM_NONE); 
  endfunction
  
  
  function void check_phase(uvm_phase phase);
    super.check_phase(phase);
    `uvm_info("test", "Check Phase", UVM_NONE); 
  endfunction
  
  
  function void report_phase(uvm_phase phase);
    super.report_phase(phase);
    `uvm_info("test", "Report Phase", UVM_NONE); 
  endfunction
  
  function void final_phase(uvm_phase phase);
    super.final_phase(phase);
      `uvm_info("test", "Final Phase", UVM_NONE); 
  endfunction
  
  
  
  
endclass
 
 
module tb;
  
  initial begin
    run_test("test");
  end
  
 
endmodule
```
**output**  
```
# UVM_INFO testbench.sv(18) @ 0: uvm_test_top [test] Build Phase Executed
# UVM_INFO testbench.sv(25) @ 0: uvm_test_top [test] Connect Phase Executed
# UVM_INFO testbench.sv(31) @ 0: uvm_test_top [test] End of Elaboration Phase Executed
# UVM_INFO testbench.sv(36) @ 0: uvm_test_top [test] Start of Simulation Phase Executed
# UVM_INFO testbench.sv(44) @ 0: uvm_test_top [test] Run Phase
# UVM_INFO testbench.sv(52) @ 0: uvm_test_top [test] Extract Phase
# UVM_INFO testbench.sv(58) @ 0: uvm_test_top [test] Check Phase
# UVM_INFO testbench.sv(64) @ 0: uvm_test_top [test] Report Phase
# UVM_INFO testbench.sv(69) @ 0: uvm_test_top [test] Final Phase
# UVM_INFO verilog_src/uvm-1.2/src/base/uvm_report_server.svh(847) @ 0: reporter [UVM/REPORT/SERVER]   
```
 ### understanding the execution of build phase 
 top-down approch  
test-> env ->agent -> drv  
```
`include "uvm_macros.svh"
import uvm_pkg::*;
 
 
 
class driver extends uvm_driver;
  `uvm_component_utils(driver) 
  
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    `uvm_info("driver","Driver Build Phase Executed", UVM_NONE);  
  endfunction
  
endclass
 
///////////////////////////////////////////////////////////////
 
class monitor extends uvm_monitor;
  `uvm_component_utils(monitor) 
  
  
  function new(string path = "monitor", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    `uvm_info("monitor","Monitor Build Phase Executed", UVM_NONE); 
  endfunction
  
endclass
 
////////////////////////////////////////////////////////////////////////////////////
 
class env extends uvm_env;
  `uvm_component_utils(env) 
  
  driver drv;
  monitor mon;
  
  function new(string path = "env", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    `uvm_info("env","Env Build Phase Executed", UVM_NONE);
    drv = driver::type_id::create("drv", this);
    mon = monitor::type_id::create("mon", this);
  endfunction
  
endclass
 
 
 
////////////////////////////////////////////////////////////////////////////////////////
 
class test extends uvm_test;
  `uvm_component_utils(test)
  
  env e;
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    `uvm_info("test","Test Build Phase Executed", UVM_NONE);
    e = env::type_id::create("e", this);
  endfunction
  
endclass
 
///////////////////////////////////////////////////////////////////////////
module tb;
  
  initial begin
    run_test("test");
  end
  
 
endmodule
``` 
**output**:  
```
# UVM_INFO testbench.sv(75) @ 0: uvm_test_top [test] Test Build Phase Executed
# UVM_INFO testbench.sv(53) @ 0: uvm_test_top.e [env] Env Build Phase Executed
# UVM_INFO testbench.sv(17) @ 0: uvm_test_top.e.drv [driver] Driver Build Phase Executed
# UVM_INFO testbench.sv(34) @ 0: uvm_test_top.e.mon [monitor] Monitor Build Phase Executed  
```
 ### understanding the execution of connect phase  

bottom-top approch  
```

`include "uvm_macros.svh"
import uvm_pkg::*;
 
 
 
 
///////////////////////////////////////////////////////////////
 
class driver extends uvm_driver;
  `uvm_component_utils(driver) 
  
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    `uvm_info("driver","Driver Connect Phase Executed", UVM_NONE);
  endfunction
  
endclass
 
///////////////////////////////////////////////////////////////
 
class monitor extends uvm_monitor;
  `uvm_component_utils(monitor) 
  
  
  function new(string path = "monitor", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    `uvm_info("monitor","Monitor Connect Phase Executed", UVM_NONE);   
  endfunction
  
endclass
 
////////////////////////////////////////////////////////////////////////////////////
 
class env extends uvm_env;
  `uvm_component_utils(env) 
  
  driver d;
  monitor m;
  
  function new(string path = "env", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    d = driver::type_id::create("d", this);
    m = monitor::type_id::create("m", this);
  endfunction
  
  
  
  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    `uvm_info("env","Env Connect Phase Executed", UVM_NONE);
  endfunction
  
endclass
 
 
 
////////////////////////////////////////////////////////////////////////////////////////
 
class test extends uvm_test;
  `uvm_component_utils(test)
  
  env e;
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    e = env::type_id::create("e", this);
  endfunction
  
  
  
  function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    `uvm_info("test","Test Connect Phase Executed", UVM_NONE);
  endfunction
  
endclass
 
///////////////////////////////////////////////////////////////////////////
module tb;
  
  initial begin
    run_test("test");
  end
  
 
endmodule

```
**output**
```
# UVM_INFO @ 0: reporter [RNTST] Running test test...
# UVM_INFO testbench.sv(20) @ 0: uvm_test_top.e.d [driver] Driver Connect Phase Executed
# UVM_INFO testbench.sv(37) @ 0: uvm_test_top.e.m [monitor] Monitor Connect Phase Executed
# UVM_INFO testbench.sv(64) @ 0: uvm_test_top.e [env] Env Connect Phase Executed
# UVM_INFO testbench.sv(91) @ 0: uvm_test_top [test] Test Connect Phase Executed
```

### run_phase  

* run phase has 4 type.  
1.reset_phase   2.configure_phase   3.main_phase    4.shutdown_phase  
* So usually we do not add the objection in all of a component that exist in our environment instead. We use the reason drop objection in a sequences.
```
`include "uvm_macros.svh"
import uvm_pkg::*;
 
 
class comp extends uvm_component;
  `uvm_component_utils(comp)
  
 
  function new(string path = "comp", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  task reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("comp","Reset Started", UVM_NONE);
     #10;
    `uvm_info("comp","Reset Completed", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  
endclass
 
///////////////////////////////////////////////////////////////////////////
module tb;
  
  initial begin
    run_test("comp");
  end
  
 
endmodule
```  
**output**:  

```
# UVM_INFO @ 0: reporter [RNTST] Running test comp...
# UVM_INFO testbench.sv(17) @ 0: uvm_test_top [comp] Reset Started
# UVM_INFO testbench.sv(19) @ 10: uvm_test_top [comp] Reset Completed
``` 

* if we use all type of run_phase in same code then it we executed in proper manner ot how they are write.  
order is **reset_phase -> configure_phase  ->  main_phase   ->  shutdown_phase**  
```
`include "uvm_macros.svh"
import uvm_pkg::*;
 
 
class comp extends uvm_component;
  `uvm_component_utils(comp)
  
 
  function new(string path = "comp", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  task reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("comp","Reset Started", UVM_NONE);
     #10;
    `uvm_info("comp","Reset Completed", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  task main_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("mon", " Main Phase Started", UVM_NONE);
    #100;
    `uvm_info("mon", " Main Phase Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  task configure_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("mon", " configure Phase Started", UVM_NONE);
    #100;
    `uvm_info("mon", " configure Phase Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  task shutdown_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("mon", " shutdown Phase Started", UVM_NONE);
    #100;
    `uvm_info("mon", " shutdown Phase Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
endclass
 
///////////////////////////////////////////////////////////////////////////
module tb;
  
  initial begin
    run_test("comp");
  end
  
 
endmodule

```
**output**:  

```
# UVM_INFO @ 0: reporter [RNTST] Running test comp...
# UVM_INFO testbench.sv(15) @ 0: uvm_test_top [comp] Reset Started
# UVM_INFO testbench.sv(17) @ 10: uvm_test_top [comp] Reset Completed
# UVM_INFO testbench.sv(31) @ 10: uvm_test_top [mon]  configure Phase Started
# UVM_INFO testbench.sv(33) @ 110: uvm_test_top [mon]  configure Phase Ended
# UVM_INFO testbench.sv(23) @ 110: uvm_test_top [mon]  Main Phase Started
# UVM_INFO testbench.sv(25) @ 210: uvm_test_top [mon]  Main Phase Ended
# UVM_INFO testbench.sv(39) @ 210: uvm_test_top [mon]  shutdown Phase Started
# UVM_INFO testbench.sv(41) @ 310: uvm_test_top [mon]  shutdown Phase Ended

```
**run phase in multiple component**:  
 

```
`include "uvm_macros.svh"
import uvm_pkg::*;
 
 
 
 
///////////////////////////////////////////////////////////////
 
class driver extends uvm_driver;
  `uvm_component_utils(driver) 
  
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  task reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("drv", "Driver Reset Started", UVM_NONE);
    #100;
    `uvm_info("drv", "Driver Reset Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  
  task main_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("drv", "Driver Main Phase Started", UVM_NONE);
    #100;
    `uvm_info("drv", "Driver Main Phase Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  
 
  
endclass
 
///////////////////////////////////////////////////////////////
 
class monitor extends uvm_monitor;
  `uvm_component_utils(monitor) 
  
  
  function new(string path = "monitor", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  task reset_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("mon", "Monitor Reset Started", UVM_NONE);
     #300;
    `uvm_info("mon", "Monitor Reset Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
  
  task main_phase(uvm_phase phase);
    phase.raise_objection(this);
    `uvm_info("mon", "Monitor Main Phase Started", UVM_NONE);
     #400;
    `uvm_info("mon", "Monitor Main Phase Ended", UVM_NONE);
    phase.drop_objection(this);
  endtask
  
endclass
 
////////////////////////////////////////////////////////////////////////////////////
 
class env extends uvm_env;
  `uvm_component_utils(env) 
  
  driver d;
  monitor m;
  
  function new(string path = "env", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    d = driver::type_id::create("d", this);
    m = monitor::type_id::create("m", this);
  endfunction
  
 
  
endclass
 
 
 
////////////////////////////////////////////////////////////////////////////////////////
 
class test extends uvm_test;
  `uvm_component_utils(test)
  
  env e;
  
  function new(string path = "test", uvm_component parent = null);
    super.new(path, parent);
  endfunction
  
  function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    e = env::type_id::create("e", this);
  endfunction
  
  
endclass
 
///////////////////////////////////////////////////////////////////////////
module tb;
  
  initial begin
    run_test("test");
  end
  
 
endmodule

```
**output**  
```
# UVM_INFO @ 0: reporter [RNTST] Running test test...
# UVM_INFO testbench.sv(51) @ 0: uvm_test_top.e.m [mon] Monitor Reset Started
# UVM_INFO testbench.sv(19) @ 0: uvm_test_top.e.d [drv] Driver Reset Started
# UVM_INFO testbench.sv(21) @ 100: uvm_test_top.e.d [drv] Driver Reset Ended
# UVM_INFO testbench.sv(53) @ 300: uvm_test_top.e.m [mon] Monitor Reset Ended
# UVM_INFO testbench.sv(60) @ 300: uvm_test_top.e.m [mon] Monitor Main Phase Started
# UVM_INFO testbench.sv(28) @ 300: uvm_test_top.e.d [drv] Driver Main Phase Started
# UVM_INFO testbench.sv(30) @ 400: uvm_test_top.e.d [drv] Driver Main Phase Ended
# UVM_INFO testbench.sv(62) @ 700: uvm_test_top.e.m [mon] Monitor Main Phase Ended  
```