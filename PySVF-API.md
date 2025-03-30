# PySVF API Documentation

## Overview

This document provides an overview of the PySVF API, including classes, methods, and their intended usage.

## Classes and Methods


### functions in `pysvf`
- `get_pag(bitcodePath: str, buildSVFG: bool = False) -> SVFIR`  
  Analyze LLVM bitcode and return SVFIR. If buildSVFG is True, also builds sparse value flow graph.

- `get_icfg() -> ICFG`  
  Get the current interprocedural control flow graph

- `get_callgraph() -> CallGraph`  
  Get the current call graph

- `get_svfg() -> "SVFG"`  
  Get the current sparse value flow graph if it was built

- `get_module_name() -> str`  
  Get the name of the last analyzed module

- `release_pag(pag: SVFIR) -> None`  
  Release the SVFIR, if not, you cannot load another module


### `ICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `to_string(self) -> str`  
  Get the string representation of the ICFG node
- `get_id(self) -> int`  
  Get the id of the ICFG node
- `get_fun(self) -> SVFFunction`  
  Get the function that the ICFG node belongs to
- `get_bb(self) -> "SVFBasicBlock"`  
  Get the basic block that the ICFG node belongs to
- `get_svf_stmts(self) -> List["SVFStmt"]`  
  Get the SVF statements associated with the ICFG node
- `as_fun_entry(self) -> "FunEntryICFGNode"`  
  Downcast to FunEntryICFGNode
- `as_fun_exit(self) -> "FunExitICFGNode"`  
  Downcast to FunExitICFGNode
- `as_call(self) -> "CallICFGNode"`  
  Downcast to CallICFGNode
- `as_ret(self) -> "RetICFGNode"`  
  Downcast to RetICFGNode
- `is_fun_entry(self) -> bool`  
  Check if the ICFG node is a function entry node
- `is_fun_exit(self) -> bool`  
  Check if the ICFG node is a function exit node
- `is_call(self) -> bool`  
  Check if the ICFG node is a function call node
- `is_ret(self) -> bool`  
  Check if the ICFG node is a function return node
- `get_out_edges(self) -> List["ICFGEdge"]`  
  Get the out edges of the ICFG node
- `get_in_edges(self) -> List["ICFGEdge"]`  
  Get the in edges of the ICFG node

### `IntraICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `is_ret_inst(self) -> bool`  
  Check if this is a return instruction

### `InterICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `GlobalICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `CallGraphNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_function(self) -> SVFFunction`  
  Get the function of the call graph node
- `get_id(self) -> int`  
  Get the ID of the call graph node
- `get_name(self) -> str`  
  Get the name of the function
- `get_in_edges(self) -> List[CallGraphEdge]`  
  Get incoming edges of this node
- `get_out_edges(self) -> List[CallGraphEdge]`  
  Get outgoing edges of this node
- `is_reachable_from_prog_entry(self) -> bool`  
  Check if this function is reachable from program entry
- `to_string(self) -> str`  
  Get string representation of this node

### `CallGraphEdge`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_src(self) -> CallGraphNode`  
  Get the source node of the call graph edge
- `get_dst(self) -> CallGraphNode`  
  Get the destination node of the call graph edge
- `get_call_site(self) -> CallICFGNode`  
  Get the call site of the call graph edge
- `get_call_site_id(self) -> int`  
  Get the call site ID
- `get_src_id(self) -> int`  
  Get source node ID
- `get_dst_id(self) -> int`  
  Get destination node ID
- `get_direct_calls(self) -> List[CallICFGNode]`  
  Get direct call ICFG nodes
- `get_indirect_calls(self) -> List[CallICFGNode]`  
  Get indirect call ICFG nodes
- `is_direct_call_edge(self) -> bool`  
  Check if this is a direct call edge
- `is_indirect_call_edge(self) -> bool`  
  Check if this is an indirect call edge
- `to_string(self) -> str`  
  Get string representation

### `CallGraph`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_gnode(self, id: int) -> CallGraphNode`  
  Get the call graph node by ID
- `dump(self) -> None`  
  Dump the call graph to console
- `view(self) -> None`  
  View the call graph (opens visualization)
- `get_call_graph_node(self, fun: "SVFFunction") -> CallGraphNode`  
  Get the call graph node for the given function
- `get_call_graph_node_by_id(self, id: int) -> CallGraphNode`  
  Get the call graph node by ID
- `get_call_graph_node_by_name(self, name: str) -> CallGraphNode`  
  Get the call graph node by function name
- `get_nodes(self) -> List[CallGraphNode]`  
  Get all nodes in this call graph
- `is_reachable_between_functions(self, src: "SVFFunction", dst: "SVFFunction") -> bool`  
  Check if there's a path between two functions

### `FunEntryICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_formal_parms(self) -> List["SVFVar"]`  
  Get the formal parameters of the function
- `add_formal_parm(self, parm: "SVFVar") -> None`  
  Add a formal parameter to the function

### `FunExitICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_formal_ret(self) -> "SVFVar"`  
  Get the formal return value of the function
- `add_formal_ret(self, ret: "SVFVar") -> None`  
  Add a formal return value to the function

### `CallICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_caller(self) -> "FunEntryICFGNode"`  
  Get the caller function
- `get_called_function(self) -> SVFFunction`  
  Get the called function
- `get_actual_parms(self) -> List["SVFVar"]`  
  Get the actual parameters of the call
- `add_actual_parm(self, parm: "SVFVar") -> None`  
  Add an actual parameter to the call
- `is_vararg(self) -> bool`  
  Check if the call is a vararg call
- `is_virtual_call(self) -> bool`  
  Check if the call is a virtual call

### `RetICFGNode`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_actual_ret(self) -> "SVFVar"`  
  Get the actual return value
- `add_actual_ret(self, ret: "SVFVar") -> None`  
  Add an actual return value
- `get_call_node(self) -> "CallICFGNode"`  
  Get the call node

### `ICFGEdge`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `to_string(self) -> str`  
  Get the string representation of the ICFG edge
- `is_cfg_edge(self) -> bool`  
  Check if the edge is a CFG edge
- `is_call_cfg_edge(self) -> bool`  
  Check if the edge is a call CFG edge
- `is_ret_cfg_edge(self) -> bool`  
  Check if the edge is a return CFG edge
- `is_intra_cfg_edge(self) -> bool`  
  Check if the edge is an intra CFG edge
- `get_src(self) -> ICFGNode`  
  Get the source node of the edge
- `get_dst(self) -> ICFGNode`  
  Get the destination node of the edge
- `as_intra_cfg_edge(self) -> "IntraCFGEdge"`  
  Downcast to IntraCFGEdge
- `as_call_cfg_edge(self) -> "CallCFGEdge"`  
  Downcast to CallCFGEdge
- `as_ret_cfg_edge(self) -> "RetCFGEdge"`  
  Downcast to RetCFGEdge

### `IntraCFGEdge`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_condition(self) -> "SVFStmt"`  
  Get the condition of the edge
- `get_successor_cond_value(self) -> SVFValue`  
  Get the successor condition value

### `CallCFGEdge`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_call_site(self) -> "CallICFGNode"`  
  Get the call site
- `get_call_pes(self) -> List["CallPE"]`  
  Get the call PEs

### `RetCFGEdge`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_call_site(self) -> "CallICFGNode"`  
  Get the call site
- `get_ret_pe(self) -> "RetPE"`  
  Get the return PE

### `SVFStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `to_string(self) -> str`  
  Get the string representation of the SVF statement
- `get_edge_id(self) -> int`  
  Get the ID of the SVF statement
- `get_icfg_node(self) -> ICFGNode`  
  Get the ICFG node that the SVF statement belongs to
- `get_value(self) -> SVFValue`  
  Get the value of the SVF statement
- `get_bb(self) -> "SVFBasicBlock"`  
  Get the basic block that the SVF statement belongs to
- `is_addr_stmt(self) -> bool`  
  Check if the SVF statement is an address statement
- `is_copy_stmt(self) -> bool`  
  Check if the SVF statement is a copy statement
- `is_store_stmt(self) -> bool`  
  Check if the SVF statement is a store statement
- `is_load_stmt(self) -> bool`  
  Check if the SVF statement is a load statement
- `is_call_pe(self) -> bool`  
  Check if the SVF statement is a call PE
- `is_ret_pe(self) -> bool`  
  Check if the SVF statement is a return PE
- `is_gep_stmt(self) -> bool`  
  Check if the SVF statement is a GEP statement
- `is_phi_stmt(self) -> bool`  
  Check if the SVF statement is a phi statement
- `is_select_stmt(self) -> bool`  
  Check if the SVF statement is a select statement
- `is_cmp_stmt(self) -> bool`  
  Check if the SVF statement is a compare statement
- `is_binary_op_stmt(self) -> bool`  
  Check if the SVF statement is a binary operation statement
- `is_unary_op_stmt(self) -> bool`  
  Check if the SVF statement is a unary operation statement
- `is_branch_stmt(self) -> bool`  
  Check if the SVF statement is a branch statement
- `as_addr_stmt(self) -> "AddrStmt"`  
  Downcast the SVF statement to an address statement
- `as_copy_stmt(self) -> "CopyStmt"`  
  Downcast the SVF statement to a copy statement
- `as_store_stmt(self) -> "StoreStmt"`  
  Downcast the SVF statement to a store statement
- `as_load_stmt(self) -> "LoadStmt"`  
  Downcast the SVF statement to a load statement
- `as_call_pe(self) -> "CallPE"`  
  Downcast the SVF statement to a call PE
- `as_ret_pe(self) -> "RetPE"`  
  Downcast the SVF statement to a return PE
- `as_gep_stmt(self) -> "GepStmt":
        """Downcast the SVF statement to a GEP statement"""

    def as_phi_stmt(self) -> "PhiStmt"`  
  Downcast the SVF statement to a phi statement
- `as_select_stmt(self) -> "SelectStmt"`  
  Downcast the SVF statement to a select statement
- `as_cmp_stmt(self) -> "CmpStmt"`  
  Downcast the SVF statement to a compare statement
- `as_binary_op_stmt(self) -> "BinaryOPStmt"`  
  Downcast the SVF statement to a binary operation statement
- `as_unary_op_stmt(self) -> "UnaryOPStmt"`  
  Downcast the SVF statement to a unary operation statement
- `as_branch_stmt(self) -> "BranchStmt"`  
  Downcast the SVF statement to a branch statement

### `AddrStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the address statement
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the address statement
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the address statement
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the address statement
- `get_arr_size(self) -> SVFValue`  
  Get the array size of the address statement

### `CopyStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the copy statement
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the copy statement
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the copy statement
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the copy statement

### `StoreStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the store statement
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the store statement
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the store statement
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the store statement

### `LoadStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the load statement
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the load statement
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the load statement
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the load statement

### `CallPE`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_callsite(self) -> "CallICFGNode"`  
  Get the call site
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the call PE
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the call PE
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the call PE
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the call PE
- `get_fun_entry_icfg_node(self) -> "FunEntryICFGNode"`  
  Get the function entry ICFG node

### `RetPE`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_callsite(self) -> "CallICFGNode"`  
  Get the call site
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the return PE
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the return PE
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the return PE
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the return PE
- `get_fun_exit_icfg_node(self) -> "FunExitICFGNode"`  
  Get the function exit ICFG node

### `GepStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_lhs_var(self) -> "SVFVar"`  
  Get the LHS variable of the GEP statement
- `get_lhs_id(self) -> int`  
  Get the ID of the LHS variable of the GEP statement
- `get_rhs_var(self) -> "SVFVar"`  
  Get the RHS variable of the GEP statement
- `get_rhs_id(self) -> int`  
  Get the ID of the RHS variable of the GEP statement
- `is_constant_offset(self) -> bool`  
  Check if the GEP statement has a constant offset
- `get_constant_offset(self) -> int`  
  Get the constant offset
- `get_constant_byte_offset(self) -> int`  
  Get the constant byte offset
- `get_constant_struct_fld_idx(self) -> int`  
  Get the constant struct field index
- `get_offset_var_and_gep_type_pair_vec(self) -> List["OffsetVarAndGepTypePair"]`  
  Get the offset variable and GEP type pair vector
- `get_src_pointee_type(self) -> "SVFType"`  
  (No documentation)

### `PhiStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_res_var(self) -> "SVFVar"`  
  Get the result variable
- `get_res_id(self) -> int`  
  Get the ID of the result variable
- `get_op_var(self, idx: int) -> "SVFVar"`  
  Get the operand variable
- `get_op_icfg_node(self, idx: int) -> ICFGNode`  
  (No documentation)
- `get_op_var_num(self) -> int`  
  (No documentation)

### `CmpStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_predicate(self) -> int`  
  Get the predicate
- `get_res(self) -> "SVFVar"`  
  Get the result variable
- `get_res_id(self) -> int`  
  Get the ID of the result variable
- `get_op_var(self, ID: int) -> "SVFVar"`  
  Get the operand variable
- `get_op_var_num(self) -> int`  
  Get the number of operands of the compare statement

### `BinaryOPStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_op(self) -> int`  
  Get the opcode
- `get_res(self) -> "SVFVar"`  
  Get the result variable
- `get_res_id(self) -> int`  
  Get the ID of the result variable
- `get_op_var(self, ID: int) -> "SVFVar"`  
  Get the operand variable

### `UnaryOPStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_op(self) -> int`  
  Get the opcode
- `get_res(self) -> "SVFVar"`  
  Get the result variable
- `get_res_id(self) -> int`  
  Get the ID of the result variable
- `get_op_var(self) -> "SVFVar"`  
  Get the operand variable

### `BranchStmt`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_successors(self) -> List[ICFGNode]`  
  Get the successors of the branch statement
- `get_num_successors(self) -> int`  
  Get the number of successors
- `is_conditional(self) -> bool`  
  Check if the branch statement is conditional
- `is_unconditional(self) -> bool`  
  Check if the branch statement is unconditional
- `get_condition(self) -> "SVFVar"`  
  Get the condition variable
- `get_branch_inst(self) -> "BranchInst"`  
  Get the branch instruction

### `ICFG`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_nodes(self) -> List[ICFGNode]`  
  Get the nodes of the ICFG
- `get_gnode(self, id: int) -> ICFGNode`  
  Get the ICFG node with the given ID
- `get_global_icfg_node(self) -> ICFGNode`  
  Get the global ICFG node
- `dump(self, file: str) -> None`  
  Dump the ICFG to a file

### `SVFVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_name(self) -> str`  
  Get the name of the SVF variable
- `get_id(self) -> int`  
  Get the ID of the SVF variable
- `is_pointer(self) -> bool`  
  Check if the SVF variable is a pointer
- `is_const_data_or_agg_data_but_not_null_ptr(self) -> bool`  
  Check if the SVF variable is const data or agg data but not a null pointer
- `is_isolated_node(self) -> bool`  
  Check if the SVF variable is an isolated node
- `get_value_name(self) -> str`  
  Get the value name of the SVF variable
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to
- `ptr_in_uncalled_function(self) -> bool`  
  Check if the pointer is in an uncalled function
- `is_const_data_or_agg_data(self) -> bool`  
  Check if the SVF variable is const data or agg data
- `to_string(self) -> str`  
  Get the string representation of the SVF variable
- `is_val_var(self) -> bool`  
  Check if the SVF variable is a ValVar
- `is_obj_var(self) -> bool`  
  Check if the SVF variable is an ObjVar
- `is_gep_val_var(self) -> bool`  
  Check if the SVF variable is a GepValVar
- `is_gep_obj_var(self) -> bool`  
  Check if the SVF variable is a GepObjVar
- `is_fun_obj_var(self) -> bool`  
  Check if the SVF variable is a FunObjVar
- `is_fun_val_var(self) -> bool`  
  Check if the SVF variable is a FunValVar
- `is_arg_val_var(self) -> bool`  
  Check if the SVF variable is an ArgValVar
- `is_ret_val_var(self) -> bool`  
  Check if the SVF variable is a RetValPN
- `is_dummy_val_var(self) -> bool`  
  Check if the SVF variable is a DummyValVar
- `is_dummy_obj_var(self) -> bool`  
  Check if the SVF variable is a DummyObjVar
- `as_val_var(self) -> ValVar`  
  Downcast the SVF variable to a ValVar
- `as_obj_var(self) -> ObjVar`  
  Downcast the SVF variable to an ObjVar
- `as_gep_val_var(self) -> GepValVar`  
  Downcast the SVF variable to a GepValVar
- `as_gep_obj_var(self) -> GepObjVar`  
  Downcast the SVF variable to a GepObjVar
- `as_fun_obj_var(self) -> FunObjVar`  
  Downcast the SVF variable to a FunObjVar
- `as_fun_val_var(self) -> FunValVar`  
  Downcast the SVF variable to a FunValVar
- `as_arg_val_var(self) -> ArgValVar`  
  Downcast the SVF variable to an ArgValVar
- `as_ret_val_var(self) -> RetValPN`  
  Downcast the SVF variable to a RetValPN
- `as_dummy_val_var(self) -> DummyValVar`  
  Downcast the SVF variable to a DummyValVar
- `as_dummy_obj_var(self) -> DummyObjVar`  
  Downcast the SVF variable to a DummyObjVar

### `ValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_icfg_node(self) -> ICFGNode`  
  Get the ICFG node that the SVF variable belongs to
- `get_value_name(self) -> str`  
  Get the value name of the SVF variable
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to
- `to_string(self) -> str`  
  Get the string representation of the SVF variable
- `is_fun_val_var(self) -> bool`  
  Check if the SVF variable is a FunValVar
- `as_fun_val_var(self) -> FunValVar`  
  Downcast the SVF variable to a FunValVar
- `is_arg_val_var(self) -> bool`  
  Check if the SVF variable is an ArgValVar
- `as_arg_val_var(self) -> ArgValVar`  
  Downcast the SVF variable to an ArgValVar
- `is_global_val_var(self) -> bool`  
  Check if the SVF variable is a GlobalValVar
- `as_global_val_var(self) -> GlobalValVar`  
  Downcast the SVF variable to a GlobalValVar
- `is_const_agg_val_var(self) -> bool`  
  Check if the SVF variable is a ConstAggValVar
- `as_const_agg_val_var(self) -> ConstAggValVar`  
  Downcast the SVF variable to a ConstAggValVar
- `is_const_data_val_var(self) -> bool`  
  Check if the SVF variable is a ConstDataValVar
- `as_const_data_val_var(self) -> ConstDataValVar`  
  Downcast the SVF variable to a ConstDataValVar
- `is_const_fp_val_var(self) -> bool`  
  Check if the SVF variable is a ConstFPValVar
- `as_const_fp_val_var(self) -> ConstFPValVar`  
  Downcast the SVF variable to a ConstFPValVar
- `is_const_int_val_var(self) -> bool`  
  Check if the SVF variable is a ConstIntValVar
- `as_const_int_val_var(self) -> ConstIntValVar`  
  Downcast the SVF variable to a ConstIntValVar
- `is_const_null_ptr_val_var(self) -> bool`  
  Check if the SVF variable is a ConstNullPtrValVar
- `as_const_null_ptr_val_var(self) -> ConstNullPtrValVar`  
  Downcast the SVF variable to a ConstNullPtrValVar
- `is_black_hole_val_var(self) -> bool`  
  Check if the SVF variable is a BlackHoleValVar
- `as_black_hole_val_var(self) -> BlackHoleValVar`  
  Downcast the SVF variable to a BlackHoleValVar
- `is_gep_val_var(self) -> bool`  
  Check if the SVF variable is a GepValVar
- `as_gep_val_var(self) -> GepValVar`  
  Downcast the SVF variable to a GepValVar
- `is_ret_val_pn(self) -> bool`  
  Check if the SVF variable is a RetValPN
- `as_ret_val_pn(self) -> RetValPN`  
  Downcast the SVF variable to a RetValPN
- `is_var_arg_val_pn(self) -> bool`  
  Check if the SVF variable is a VarArgValPN
- `as_var_arg_val_pn(self) -> VarArgValPN`  
  Downcast the SVF variable to a VarArgValPN
- `is_dummy_val_var(self) -> bool`  
  Check if the SVF variable is a DummyValVar
- `as_dummy_val_var(self) -> DummyValVar`  
  Downcast the SVF variable to a DummyValVar

### `ObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_value_name(self) -> str`  
  Get the value name of the SVF variable
- `to_string(self) -> str`  
  Get the string representation of the SVF variable
- `is_obj_var(node: SVFVar) -> bool`  
  Check if the SVF variable is an ObjVar
- `as_obj_var(node: SVFVar) -> ObjVar`  
  Downcast the SVF variable to an ObjVar
- `is_base_obj_var(node: ObjVar) -> bool`  
  Check if the SVF variable is a BaseObjVar
- `as_base_obj_var(node: ObjVar) -> BaseObjVar`  
  Downcast the SVF variable to a BaseObjVar
- `is_const_agg_obj_var(self) -> bool`  
  Check if this is a constant aggregate object variable
- `is_const_data_obj_var(self) -> bool`  
  Check if this is a constant data object variable
- `is_const_fp_obj_var(self) -> bool`  
  Check if this is a constant floating point object variable
- `is_const_int_obj_var(self) -> bool`  
  Check if this is a constant integer object variable
- `is_const_null_ptr_obj_var(self) -> bool`  
  Check if this is a constant null pointer object variable
- `is_global_obj_var(self) -> bool`  
  Check if this is a global object variable
- `is_heap_obj_var(self) -> bool`  
  Check if this is a heap object variable
- `is_stack_obj_var(self) -> bool`  
  Check if this is a stack object variable
- `as_const_agg_obj_var(self) -> "ConstAggObjVar"`  
  Cast to ConstAggObjVar if possible
- `as_const_data_obj_var(self) -> "ConstDataObjVar"`  
  Cast to ConstDataObjVar if possible
- `as_const_fp_obj_var(self) -> "ConstFPObjVar"`  
  Cast to ConstFPObjVar if possible
- `as_const_int_obj_var(self) -> "ConstIntObjVar"`  
  Cast to ConstIntObjVar if possible
- `as_const_null_ptr_obj_var(self) -> "ConstNullPtrObjVar"`  
  Cast to ConstNullPtrObjVar if possible
- `as_global_obj_var(self) -> "GlobalObjVar"`  
  Cast to GlobalObjVar if possible
- `as_heap_obj_var(self) -> "HeapObjVar"`  
  Cast to HeapObjVar if possible
- `as_stack_obj_var(self) -> "StackObjVar"`  
  Cast to StackObjVar if possible

### `ArgValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to
- `get_parent(self) -> "SVFVar"`  
  Get the parent of the SVF variable
- `get_arg_no(self) -> int`  
  Get the argument number
- `is_pointer(self) -> bool`  
  Check if the SVF variable is a pointer
- `to_string(self) -> str`  
  Get the string representation of the SVF variable
- `is_arg_of_uncalled_function(self) -> bool`  
  Check if this is an argument of an uncalled function

### `GepValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_constant_field_idx(self) -> int`  
  Get the constant field index
- `get_base_node(self) -> "SVFVar"`  
  Get the base node
- `get_value_name(self) -> str`  
  Get the value name of the SVF variable
- `is_pointer(self) -> bool`  
  Check if the SVF variable is a pointer
- `get_type(self) -> SVFType`  
  Get the type of the SVF variable
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to
- `to_string(self) -> str`  
  Get the string representation of the SVF variable

### `BaseObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_type(self) -> SVFType`  
  Get the type of the SVF variable
- `get_byte_size_of_obj(self) -> int`  
  Get the byte size of the object
- `is_fun_obj_var(self) -> bool`  
  Check if the SVF variable is a FunObjVar
- `as_fun_obj_var(self) -> FunObjVar`  
  Downcast the SVF variable to a FunObjVar
- `is_global_obj_var(self) -> bool`  
  Check if the SVF variable is a GlobalObjVar
- `as_global_obj_var(self) -> GlobalObjVar`  
  Downcast the SVF variable to a GlobalObjVar
- `is_heap_obj_var(self) -> bool`  
  Check if the SVF variable is a HeapObjVar
- `as_heap_obj_var(self) -> HeapObjVar`  
  Downcast the SVF variable to a HeapObjVar
- `is_stack_obj_var(self) -> bool`  
  Check if the SVF variable is a StackObjVar
- `as_stack_obj_var(self) -> StackObjVar`  
  Downcast the SVF variable to a StackObjVar
- `is_const_agg_obj_var(self) -> bool`  
  Check if the SVF variable is a ConstAggObjVar
- `as_const_agg_obj_var(self) -> ConstAggObjVar`  
  Downcast the SVF variable to a ConstAggObjVar
- `is_const_data_obj_var(self) -> bool`  
  Check if the SVF variable is a ConstDataObjVar
- `as_const_data_obj_var(self) -> ConstDataObjVar`  
  Downcast the SVF variable to a ConstDataObjVar
- `is_dummy_obj_var(self) -> bool`  
  Check if the SVF variable is a DummyObjVar
- `as_dummy_obj_var(self) -> DummyObjVar`  
  Downcast the SVF variable to a DummyObjVar
- `get_base_mem_obj(self) -> "MemObj"`  
  Get the base memory object
- `get_icfg_node(self) -> ICFGNode`  
  Get the ICFG node associated with this object variable
- `get_max_field_offset_limit(self) -> int`  
  Get the maximum field offset limit
- `get_num_of_elements(self) -> int`  
  Get the number of elements
- `set_num_of_elements(self, num: int) -> None`  
  Set the number of elements
- `is_array(self) -> bool`  
  Check if this is an array
- `is_black_hole_obj(self) -> bool`  
  Check if this is a black hole object
- `is_const_data_or_const_global(self) -> bool`  
  Check if this is constant data or constant global
- `is_constant_array(self) -> bool`  
  Check if this is a constant array
- `is_constant_byte_size(self) -> bool`  
  Check if this has constant byte size
- `is_constant_struct(self) -> bool`  
  Check if this is a constant struct
- `is_field_insensitive(self) -> bool`  
  Check if this is field insensitive
- `is_function(self) -> bool`  
  Check if this is a function
- `is_global_obj(self) -> bool`  
  Check if this is a global object
- `is_heap(self) -> bool`  
  Check if this is on the heap
- `is_stack(self) -> bool`  
  Check if this is on the stack
- `is_static_obj(self) -> bool`  
  Check if this is a static object
- `is_struct(self) -> bool`  
  Check if this is a struct
- `is_var_array(self) -> bool`  
  Check if this is a variable array
- `is_var_struct(self) -> bool`  
  Check if this is a variable struct
- `set_field_insensitive(self) -> None`  
  Set as field insensitive
- `set_field_sensitive(self) -> None`  
  Set as field sensitive

### `GepObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_constant_field_idx(self) -> int`  
  Get the constant field index
- `get_base_node(self) -> "SVFVar"`  
  Get the base node
- `get_type(self) -> SVFType`  
  Get the type of the SVF variable
- `get_value_name(self) -> str`  
  Get the value name of the SVF variable
- `is_pointer(self) -> bool`  
  Check if the SVF variable is a pointer
- `to_string(self) -> str`  
  Get the string representation of the SVF variable

### `FunObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `is_declaration(self) -> bool`  
  Check if the function is a declaration
- `is_intrinsic(self) -> bool`  
  Check if the function is an intrinsic
- `has_address_taken(self) -> bool`  
  Check if the function has its address taken
- `is_vararg(self) -> bool`  
  Check if the function is vararg
- `is_uncalled_function(self) -> bool`  
  Check if the function is an uncalled function
- `has_return(self) -> bool`  
  Check if the function has a return
- `get_function_type(self) -> SVFType`  
  Get the function type
- `get_return_type(self) -> SVFType`  
  Get the return type
- `to_string(self) -> str`  
  Get the string representation of the SVF variable
- `dominates(self, bbKey: SVFBasicBlock, bbValue: SVFBasicBlock) -> bool`  
  Check if one basic block dominates another
- `post_dominates(self, bbKey: SVFBasicBlock, bbValue: SVFBasicBlock) -> bool`  
  Check if one basic block post-dominates another

### `FunValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to
- `is_pointer(self) -> bool`  
  Check if the SVF variable is a pointer
- `to_string(self) -> str`  
  Get the string representation of the SVF variable

### `ConstDataValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `ConstFPValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_fp_value(self) -> float`  
  Get the floating point value

### `ConstIntValVar`

- `get_sext_value(self) -> int`  
  Get the sign extended value
- `get_zext_value(self) -> int`  
  Get the zero extended value

### `ConstNullPtrValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `ConstDataObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `is_const_fp_obj_var(self) -> bool`  
  Check if the SVF variable is a ConstFPObjVar
- `as_const_fp_obj_var(self) -> ConstFPObjVar`  
  Downcast the SVF variable to a ConstFPObjVar
- `is_const_int_obj_var(self) -> bool`  
  Check if the SVF variable is a ConstIntObjVar
- `as_const_int_obj_var(self) -> ConstIntObjVar`  
  Downcast the SVF variable to a ConstIntObjVar
- `is_const_null_ptr_obj_var(self) -> bool`  
  Check if the SVF variable is a ConstNullPtrObjVar
- `as_const_null_ptr_obj_var(self) -> ConstNullPtrObjVar`  
  Downcast the SVF variable to a ConstNullPtrObjVar

### `ConstFPObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_fp_value(self) -> float`  
  Get the floating point value

### `ConstIntObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_sext_value(self) -> int`  
  Get the sign extended value
- `get_zext_value(self) -> int`  
  Get the zero extended value

### `RetValPN`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to

### `VarArgValPN`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_function(self) -> SVFFunction`  
  Get the function that the SVF variable belongs to

### `SVFType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_kind(self) -> int`  
  Get the kind of the SVF type
- `get_byte_size(self) -> int`  
  Get the byte size of the SVF type
- `is_pointer_ty(self) -> bool`  
  Check if the SVF type is a pointer type
- `is_array_ty(self) -> bool`  
  Check if the SVF type is an array type
- `is_struct_ty(self) -> bool`  
  Check if the SVF type is a struct type
- `is_single_value_ty(self) -> bool`  
  Check if the SVF type is a single value type
- `to_string(self) -> str`  
  Get the string representation of the SVF type
- `as_pointer_type(self) -> SVFPointerType`  
  Downcast the SVF type to a SVFPointerType
- `as_integer_type(self) -> SVFIntegerType`  
  Downcast the SVF type to a SVFIntegerType
- `as_function_type(self) -> SVFFunctionType`  
  Downcast the SVF type to a SVFFunctionType
- `as_struct_type(self) -> SVFStructType`  
  Downcast the SVF type to a SVFStructType
- `as_array_type(self) -> SVFArrayType`  
  Downcast the SVF type to a SVFArrayType
- `as_other_type(self) -> SVFOtherType`  
  Downcast the SVF type to a SVFOtherType
- `is_pointer_type(self) -> bool`  
  Check if the SVF type is a pointer type
- `is_integer_type(self) -> bool`  
  Check if the SVF type is an integer type
- `is_function_type(self) -> bool`  
  Check if the SVF type is a function type
- `is_struct_type(self) -> bool`  
  Check if the SVF type is a struct type
- `is_array_type(self) -> bool`  
  Check if the SVF type is an array type
- `is_other_type(self) -> bool`  
  Check if the SVF type is an other type

### `SVFPointerType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF pointer type

### `SVFIntegerType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF integer type
- `set_sign_and_width(self, sign: bool, width: int) -> None`  
  Set the sign and width of the SVF integer type
- `is_signed(self) -> bool`  
  Check if the SVF integer type is signed

### `SVFFunctionType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF function type
- `get_return_type(self) -> SVFType`  
  Get the return type of the SVF function type

### `SVFStructType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF struct type
- `get_name(self) -> str`  
  Get the name of the SVF struct type
- `set_name(self, name: str) -> None`  
  Set the name of the SVF struct type

### `SVFArrayType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF array type
- `get_type_of_element(self) -> SVFType`  
  Get the type of the element
- `set_type_of_element(self, type: SVFType) -> None`  
  Set the type of the element
- `set_num_of_element(self, num: int) -> None`  
  Set the number of elements

### `SVFOtherType`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `print(self) -> None`  
  Print the SVF other type
- `get_repr(self) -> str`  
  Get the representation of the SVF other type
- `set_repr(self, repr: str) -> None`  
  Set the representation of the SVF other type

### `SVFIR`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_icfg(self) -> ICFG`  
  Get the ICFG of the SVFIR
- `get_call_sites(self) -> List[CallICFGNode]`  
  Get the call sites of the SVFIR
- `get_pag_node_num(self) -> int`  
  Get the number of PAG nodes
- `get_call_graph(self) -> "CallGraph"`  
  Get the call graph of the SVFIR
- `get_base_object(self, id: int) -> BaseObjVar`  
  Get the base object with the given ID
- `get_gnode(self, id: int) -> SVFVar`  
  Get the SVFVar with the given ID
- `get_gep_obj_var(self, id: int, offset: int) -> int`  
  Get the GEP object variable ID
- `get_num_of_flatten_elements(self, T: SVFType) -> int`  
  Get the number of flattened elements
- `get_flattened_elem_idx(self, T: SVFType, origId: int) -> int`  
  Get the flattened element index

### `SVFBasicBlock`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.
- `get_id(self) -> int`  
  Get the ID of the basic block
- `get_name(self) -> str`  
  Get the name of the basic block
- `get_icfg_node_list(self) -> List[ICFGNode]`  
  Get the list of ICFG nodes in the basic block
- `front(self) -> ICFGNode`  
  Get the first ICFG node in the basic block
- `back(self) -> ICFGNode`  
  Get the last ICFG node in the basic block
- `__iter__(self) -> Iterator[ICFGNode]`  
  Iterate through ICFG nodes in the basic block
- `get_parent(self) -> SVFFunction`  
  Get the parent function of the basic block
- `get_function(self) -> SVFFunction`  
  Get the function that contains this basic block
- `get_successors(self) -> List["SVFBasicBlock"]`  
  Get the successor basic blocks
- `get_predecessors(self) -> List["SVFBasicBlock"]`  
  Get the predecessor basic blocks
- `get_num_successors(self) -> int`  
  Get the number of successor basic blocks
- `get_bb_successor_pos(self, bb: "SVFBasicBlock") -> int`  
  Get the position of a successor basic block
- `get_bb_predecessor_pos(self, bb: "SVFBasicBlock") -> int`  
  Get the position of a predecessor basic block
- `__repr__(self) -> str`  
  Get the string representation of the basic block
- `__str__(self) -> str`  
  Get the string representation of the basic block

### `DummyValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `GlobalValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `ConstAggValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `BlackHoleValVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `DummyObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `GlobalObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `HeapObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `StackObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `ConstAggObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.

### `ConstNullPtrObjVar`

- `__init__(self, *args, **kwargs) -> None`  
  Not intended for direct instantiation.