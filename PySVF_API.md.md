<html><head></head><body><p>Below is an <strong>English</strong> API reference for <code inline="">pysvf</code>, written in <strong>Markdown</strong> and <strong>table-based</strong> to illustrate class hierarchies. The documentation focuses on how classes relate to each other (one base class and its subclasses in a single table). You may expand or modify the content as needed.</p>
<hr>
<h1><code inline="">pysvf</code> Python API Reference</h1>
<p>The <code inline="">pysvf</code> module provides Python bindings for the <a href="https://github.com/SVF-tools/SVF">SVF</a> static analysis framework, enabling interprocedural analysis of LLVM bitcode in Python. It exposes:</p>
<ol>
<li>A function, <code inline="">analyze(...)</code>, for reading LLVM bitcode and creating an <code inline="">SVFIR</code> object.</li>
<li>Classes representing the interprocedural control-flow graph (ICFG), statements, variables, types, and values from SVF.</li>
</ol>
<hr>
<h2>Global Function</h2>
<h3><code inline="">analyze(bitcodePath: str) -&gt; SVFIR</code></h3>
<p>Analyzes the specified LLVM bitcode and constructs an <code inline="">SVFIR</code> (Program Assignment Graph / IR) object.</p>
<ul>
<li>
<p><strong>Parameters</strong></p>
<ul>
<li><code inline="">bitcodePath</code> (<em>str</em>): Path to the LLVM bitcode file.</li>
</ul>
</li>
<li>
<p><strong>Returns</strong></p>
<ul>
<li><code inline="">SVFIR</code>: The main SVF intermediate-representation object.</li>
</ul>
</li>
</ul>
<p><strong>Usage Example</strong>:</p>
<pre><code class="language-python">import pysvf

pag = pysvf.analyze("example.bc")
icfg = pag.get_icfg()
print(icfg.get_nodes())
</code></pre>
<hr>
<h2>Class Overview</h2>
<p>After you call <code inline="">analyze(...)</code>, you get an <code inline="">SVFIR</code> object. From there, you can inspect:</p>
<ol>
<li><strong>ICFG (nodes and edges)</strong></li>
<li><strong>Statements (<code inline="">SVFStmt</code>)</strong></li>
<li><strong>Variables (<code inline="">SVFVar</code>)</strong></li>
<li><strong>Types (<code inline="">SVFType</code>)</strong></li>
<li><strong>Values (<code inline="">SVFValue</code>)</strong></li>
</ol>
<p>Below are tables grouping each base class together with its subclasses.</p>
<hr>
<h3><code inline="">SVFIR</code></h3>

Class Name | Description | Notable Methods
-- | -- | --
SVFIR | The main SVF intermediate representation (Program Assignment Graph). | - get_icfg() -> ICFG- get_call_sites() -> List[CallICFGNode]


<hr>
<h2>Example Workflow</h2>
<ol>
<li><strong>Analyze Bitcode</strong>
<pre><code class="language-python">import pysvf

pag = pysvf.analyze("example.bc")  # Returns an SVFIR
</code></pre>
</li>
<li><strong>Obtain ICFG</strong>
<pre><code class="language-python">icfg = pag.get_icfg()
nodes = icfg.get_nodes()
print(f"ICFG has {len(nodes)} nodes.")
</code></pre>
</li>
<li><strong>Inspect Nodes and Statements</strong>
<pre><code class="language-python">for node in nodes:
    print(node.to_string())
    for stmt in node.get_svf_stmts():
        print("  ", stmt.to_string())
</code></pre>
</li>
<li><strong>Drill Down</strong>
<ul>
<li>Retrieve or inspect variables (<code inline="">SVFVar</code>)</li>
<li>Check statement types (e.g., <code inline="">LoadStmt</code>, <code inline="">CallPE</code>)</li>
<li>Explore function objects (<code inline="">SVFFunction</code>), etc.</li>
</ul>
</li>
</ol>
<hr>
<h2>References</h2>
<ul>
<li><strong>SVF Project</strong>: <a href="https://github.com/SVF-tools/SVF">https://github.com/SVF-tools/SVF</a></li>
<li><strong>pybind11</strong>: <a href="https://github.com/pybind/pybind11">https://github.com/pybind/pybind11</a></li>
<li><strong>LLVM</strong>: <a href="https://llvm.org/">https://llvm.org/</a></li>
</ul>
<p><em>This documentation is a high-level overview. For deeper details or advanced usage (like pointer analysis, call graph traversal, or memory modeling), consult the SVF documentation and the underlying C++ source.</em></p></body></html>Below is an **English** API reference for `pysvf`, written in **Markdown** and **table-based** to illustrate class hierarchies. The documentation focuses on how classes relate to each other (one base class and its subclasses in a single table). You may expand or modify the content as needed.

---

# `pysvf` Python API Reference

The `pysvf` module provides Python bindings for the [[SVF](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF) static analysis framework, enabling interprocedural analysis of LLVM bitcode in Python. It exposes:

1. A function, `analyze(...)`, for reading LLVM bitcode and creating an `SVFIR` object.
2. Classes representing the interprocedural control-flow graph (ICFG), statements, variables, types, and values from SVF.

---

## Global Function

### `analyze(bitcodePath: str) -> SVFIR`
Analyzes the specified LLVM bitcode and constructs an `SVFIR` (Program Assignment Graph / IR) object.

- **Parameters**  
  - `bitcodePath` (*str*): Path to the LLVM bitcode file.

- **Returns**  
  - `SVFIR`: The main SVF intermediate-representation object.

**Usage Example**:
```python
import pysvf

pag = pysvf.analyze("example.bc")
icfg = pag.get_icfg()
print(icfg.get_nodes())
```

---

## Class Overview

After you call `analyze(...)`, you get an `SVFIR` object. From there, you can inspect:

1. **ICFG (nodes and edges)**  
2. **Statements (`SVFStmt`)**  
3. **Variables (`SVFVar`)**  
4. **Types (`SVFType`)**  
5. **Values (`SVFValue`)**  

Below are tables grouping each base class together with its subclasses.

---

### `SVFIR`

| Class Name | Description                                                 | Notable Methods                          |
|------------|-------------------------------------------------------------|------------------------------------------|
| **`SVFIR`**| The main SVF intermediate representation (Program Assignment Graph). | - `get_icfg() -> ICFG`<br>- `get_call_sites() -> List[CallICFGNode]` |

- **Usage**  
  Once you have an `SVFIR` instance (e.g. `pag`), you can access the ICFG, gather call sites, etc.

---

### `ICFG` and Its Nodes

#### ICFG Classes

| Class Name     | Description                                                                             | Notable Methods                                                         |
|----------------|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| **`ICFG`**     | The interprocedural control-flow graph.                                                 | - `get_nodes() -> List[ICFGNode]`<br>- `get_gnode(id: int) -> ICFGNode` <br>- `get_global_icfg_node() -> GlobalICFGNode` |

#### `ICFGNode` and Subclasses

| Class Name           | Description                                                                        | Notable Methods                                                                                                                             |
|----------------------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **`ICFGNode`**       | Base node in the ICFG.                                                             | - `to_string() -> str`<br>- `get_id() -> int`<br>- `get_fun() -> SVFFunction`<br>- `get_bb()`<br>- `get_svf_stmts() -> List[SVFStmt]`<br>- Edges: `get_out_edges()`, `get_in_edges()`<br>- Type checks: `is_fun_entry()`, `is_fun_exit()`, `is_call()`, `is_ret()`<br>- Downcasting: `as_fun_entry()`, `as_fun_exit()`, `as_call()`, `as_ret()` |
| `IntraICFGNode`      | Intraprocedural node (e.g. inside a single function).                              | - `is_ret_inst() -> bool`                                                                                                                   |
| `InterICFGNode`      | Base class for interprocedural nodes (function entries/exits, calls, returns, etc).| *(No unique methods beyond inheritance.)*                                                                                                   |
| `FunEntryICFGNode`   | Represents a function entry.                                                       | - `get_formal_parms() -> [...]`<br>- `add_formal_parm(...)`                                                                                 |
| `FunExitICFGNode`    | Represents a function exit.                                                        | - `get_formal_ret() -> [...]`<br>- `add_formal_ret(...)`                                                                                    |
| `CallICFGNode`       | Represents a call site in the ICFG.                                                | - `get_caller() -> SVFFunction`<br>- `get_called_function() -> SVFFunction`<br>- `get_actual_parms() -> List[...]`<br>- `add_actual_parm(...)`<br>- `is_vararg() -> bool`<br>- `is_virtual_call() -> bool`                                         |
| `RetICFGNode`        | Represents a return site in the ICFG.                                              | - `get_actual_ret() -> List[...]`<br>- `add_actual_ret(...)`                                                                                |
| `GlobalICFGNode`     | Global node that may represent module-level or global initialization code.         | *(No unique methods beyond inheritance.)*                                                                                                   |

---

### `ICFGEdge` and Its Subclasses

| Class Name      | Description                                                     | Notable Methods                                                                                              |
|-----------------|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| **`ICFGEdge`**  | An edge in the ICFG, connecting two `ICFGNode` objects.         | - `to_string() -> str`<br>- `is_cfg_edge()`, `is_call_cfg_edge()`, `is_ret_cfg_edge()`, `is_intra_cfg_edge()`<br>- `get_src()`, `get_dst()`<br>- Downcasting: `as_intra_cfg_edge()`, `as_call_cfg_edge()`, `as_ret_cfg_edge()` |
| `IntraCFGEdge`  | Intraprocedural control-flow edge (within a function).         | - `get_condition() -> SVFValue`<br>- `get_successor_cond_value() -> int`                                                                         |
| `CallCFGEdge`   | Call edge in the ICFG (from call site to callee entry).        | - `get_call_site() -> SVFValue`<br>- `get_call_pes() -> [...]`                                                                                   |
| `RetCFGEdge`    | Return edge in the ICFG (from callee exit back to caller).     | - `get_call_site() -> SVFValue`<br>- `get_ret_pe() -> RetPE`                                                                                     |

---

### `SVFStmt` and Its Subclasses

| Class Name     | Description                                       | Notable Methods                                                                                                            |
|----------------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| **`SVFStmt`**  | A generic statement in SVF (often mirrors an LLVM instruction). | - `to_string() -> str`<br>- `get_edge_id() -> int`<br>- `get_icfg_node() -> ICFGNode`<br>- `get_value() -> SVFValue`<br>- `get_bb() -> SVFBasicBlock`<br>- Type checks: `is_addr_stmt()`, `is_copy_stmt()`, etc.<br>- Downcasting: `as_addr_stmt()`, `as_call_pe()`, etc. |
| `AddrStmt`     | Represents an address-related instruction (e.g., base pointer, GEP base).          | - `get_lhs_var()`, `get_rhs_var()`, `get_arr_size()`                                                                        |
| `CopyStmt`     | A copy statement (e.g., simple `x = y`).          | - `get_lhs_var()`, `get_rhs_var()`                                                                                          |
| `StoreStmt`    | A store instruction.                              | - `get_lhs_var()`, `get_rhs_var()`                                                                                          |
| `LoadStmt`     | A load instruction.                               | - `get_lhs_var()`, `get_rhs_var()`                                                                                          |
| `CallPE`       | Call-point expression, representing a call instruction.         | - `get_callsite()`, `get_fun_entry_icfg_node()`, `get_lhs_var()`, `get_rhs_var()`                                          |
| `RetPE`        | Return-point expression, representing a return instruction.      | - `get_callsite()`, `get_fun_exit_icfg_node()`, `get_lhs_var()`, `get_rhs_var()`                                           |
| `GepStmt`      | GEP (GetElementPtr) instruction.                    | - `is_constant_offset() -> bool`<br>- `get_constant_offset() -> int`<br>- `get_offset_var_and_gep_type_pair_vec() -> [...]` |
| `PhiStmt`      | An SSA phi instruction.                            | - `get_res_var()`, `get_res_id()`, `get_op_icfg_node(idx)`                                                                  |
| `CmpStmt`      | A compare instruction (e.g., `icmp`).              | - `get_predicate() -> int`<br>- `get_op_var(ID) -> SVFVar`                                                                  |
| `BinaryOPStmt` | A binary operation statement (e.g., add, mul).     | - `get_op() -> int`<br>- `get_res() -> SVFVar`, `get_op_var(ID) -> SVFVar`                                                  |
| `UnaryOPStmt`  | A unary operation statement.                       | - `get_op() -> int`<br>- `get_op_var() -> SVFVar`                                                                           |
| `BranchStmt`   | A branch instruction (conditional/unconditional).  | - `get_successors() -> List[...]`<br>- `get_num_successors() -> int`<br>- `is_conditional() -> bool`                         |

---

### `SVFVar` and Its Subclasses

| Class Name              | Description                                                      | Notable Methods                                                                                                 |
|-------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| **`SVFVar`**            | Base class representing a variable in SVF (pointer, object, etc.)| - `get_name() -> str`<br>- `get_id() -> int`<br>- `is_pointer() -> bool`<br>- `get_value_name() -> str`<br>- `get_function() -> SVFFunction`<br>- `ptr_in_uncalled_function() -> bool`<br>- `to_string() -> str` |
| `ValVar`                | A value-based variable (often an instruction operand).          | - `get_icfg_node() -> ICFGNode`<br>- `get_value_name() -> str`<br>- `get_function() -> SVFFunction`             |
| `ObjVar`                | An object-based variable (representing memory objects).          | - `get_value_name() -> str`<br>- `to_string() -> str`                                                           |
| `ArgValVar`             | A function argument variable.                                    | - `get_parent() -> FunEntryICFGNode`<br>- `get_arg_no() -> int`                                                 |
| `GepValVar`             | A GEP-based value variable.                                      | - `get_constant_field_idx() -> int`<br>- `get_base_node() -> SVFVar`<br>- `get_type() -> SVFType`               |
| `BaseObjVar`            | A base object variable (e.g., `HeapObjVar`, `StackObjVar`).      | - `get_type() -> SVFType`<br>- `get_byte_size_of_obj() -> int`                                                  |
| `GepObjVar`             | A GEP-based object variable.                                     | - `get_constant_field_idx() -> int`<br>- `get_base_node() -> SVFVar`<br>- `is_pointer() -> bool`                |
| `FunObjVar`             | Represents a function as an object.                              | - `is_declaration() -> bool`, `is_intrinsic() -> bool`, `has_address_taken() -> bool`, etc.                     |
| `FunValVar`             | Represents a function as a value variable.                       | - `get_function() -> SVFFunction`<br>- `is_pointer() -> bool`                                                   |
| `GlobalValVar`          | Represents a global value variable.                              | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstAggValVar`        | Represents a constant aggregate value.                           | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstDataValVar`       | Represents a constant data value.                                | *(No unique methods beyond inheritance.)*                                                                       |
| `BlackHoleValVar`       | A placeholder for unknown or blackhole values.                   | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstFPValVar`         | A floating-point constant.                                       | - `get_fp_value() -> float`                                                                                     |
| `ConstIntValVar`        | An integer constant.                                             | - `get_sext_value() -> int`<br>- `get_zext_value() -> int`                                                      |
| `ConstNullPtrValVar`    | A null pointer constant.                                         | *(No unique methods beyond inheritance.)*                                                                       |
| `GlobalObjVar`          | A global object variable.                                        | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstAggObjVar`        | A constant aggregate object.                                     | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstDataObjVar`       | A constant data object.                                          | *(No unique methods beyond inheritance.)*                                                                       |
| `ConstFPObjVar`         | A constant floating-point object.                                | - `get_fp_value() -> float`                                                                                     |
| `ConstIntObjVar`        | A constant integer object.                                       | - `get_sext_value() -> int`, `get_zext_value() -> int`                                                          |
| `ConstNullPtrObjVar`    | A constant null pointer object.                                  | *(No unique methods beyond inheritance.)*                                                                       |
| `RetValPN`              | A placeholder for return values.                                 | - `get_function() -> SVFFunction`                                                                               |
| `VarArgValPN`           | A placeholder for vararg values.                                 | - `get_function() -> SVFFunction`                                                                               |
| `DummyValVar`           | A dummy variable node (value).                                   | *(No unique methods beyond inheritance.)*                                                                       |
| `DummyObjVar`           | A dummy variable node (object).                                  | *(No unique methods beyond inheritance.)*                                                                       |

---

### `SVFType` and Subclasses

| Class Name         | Description                                      | Notable Methods                                                                                         |
|--------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **`SVFType`**      | Base class for SVF types (e.g., pointer, array). | - `get_kind() -> int`<br>- `get_byte_size() -> int`<br>- `is_pointer_ty() -> bool`<br>- `to_string() -> str` |
| `SVFPointerType`   | Pointer type.                                    | - `print()`                                                                                               |
| `SVFIntegerType`   | Integer type.                                    | - `print()`, `set_sign_and_width(...)`, `is_signed() -> bool`                                             |
| `SVFFunctionType`  | Function type.                                   | - `print()`, `get_return_type() -> SVFType`                                                               |
| `SVFStructType`    | Structure type.                                  | - `print()`, `get_name() -> str`, `set_name(...)`                                                         |
| `SVFArrayType`     | Array type.                                      | - `print()`, `get_type_of_element() -> SVFType`<br>- `set_type_of_element(...)`, `set_num_of_element(...)` |
| `SVFOtherType`     | Any other type not covered above.                | - `print()`, `get_repr() -> str`, `set_repr(...)`                                                         |

**Type Downcasting**  
You can use functions like `as_pointer_type(type) -> SVFPointerType or None` to convert an `SVFType` to a more specific subclass.

---

### `SVFValue` and Subclasses

| Class Name    | Description                                                                        | Notable Methods                                                                                         |
|---------------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **`SVFValue`**| Base class representing an LLVM IR `Value`.                                         | - `get_kind() -> int`<br>- `get_type() -> SVFType`<br>- `get_name() -> str`<br>- `is_null_ptr() -> bool`<br>- `to_string() -> str` |
| `SVFFunction` | Represents a function in SVF.                                                       | - `is_declaration() -> bool`<br>- `is_intrinsic() -> bool`<br>- `has_address_taken() -> bool`<br>- `get_function_type() -> SVFFunctionType`<br>- `arg_size() -> int`<br>- `get_arg(idx) -> SVFValue`<br>- `dominate(blockA, blockB) -> bool`, etc. |

---

## Example Workflow

1. **Analyze Bitcode**  
   ```python
   import pysvf

   pag = pysvf.analyze("example.bc")  # Returns an SVFIR
   ```
2. **Obtain ICFG**  
   ```python
   icfg = pag.get_icfg()
   nodes = icfg.get_nodes()
   print(f"ICFG has {len(nodes)} nodes.")
   ```
3. **Inspect Nodes and Statements**  
   ```python
   for node in nodes:
       print(node.to_string())
       for stmt in node.get_svf_stmts():
           print("  ", stmt.to_string())
   ```
4. **Drill Down**  
   - Retrieve or inspect variables (`SVFVar`)
   - Check statement types (e.g., `LoadStmt`, `CallPE`)
   - Explore function objects (`SVFFunction`), etc.

---

## References

- **SVF Project**: [https://github.com/SVF-tools/SVF](https://github.com/SVF-tools/SVF)  
- **pybind11**: [https://github.com/pybind/pybind11](https://github.com/pybind/pybind11)  
- **LLVM**: [https://llvm.org/](https://llvm.org/)  

*This documentation is a high-level overview. For deeper details or advanced usage (like pointer analysis, call graph traversal, or memory modeling), consult the SVF documentation and the underlying C++ source.*