#  uvm base_class  
### 1.difference between uvm_transaction and uvm_sequence_item ?  
* uvm_sequence_item extended from uvm_transaction only .....but ..in uvm_sequence_item class added more functionality to support sequence & sequencer features.  
* uvm_sequence_item provides the hooks for sequencer and sequence , So you can generate transaction by using sequence and sequencer , and uvm_transaction provide only basic methods like do_print and do_record etc .