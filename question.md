#  uvm base_class 
### 1. What is a UVM transaction?  

A transaction in UVM is a class with properties for the signals, such as address and data, plus extra information such as errors or delays. This is great for sending in one piece of stimulus, but you can’t verify a design with a single transaction. You need groups of related transactions.  
 
### 2.difference between uvm_transaction and uvm_sequence_item ?  
* uvm_sequence_item extended from uvm_transaction only .....but ..in uvm_sequence_item class added more functionality to support sequence & sequencer features.  
* uvm_sequence_item provides the hooks for sequencer and sequence , So you can generate transaction by using sequence and sequencer , and uvm_transaction provide only basic methods like do_print and do_record etc .