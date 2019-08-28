# System Type
Choosing `PS` or `PL` sets some of the parameters to ensure that the resulting DynaBurst implementation will be compatible with the PS and PL systems described in the paper. The button **Generate Script** will be enabled only if system type is `PS` or `PL` and will link the Vivado system generators with the generated DynaBurst IP. Setting **System Type** to `custom` unlocks all parameters but does not guarantee the IP to be compatible with the PS or PL system.

# Inputs
The **number of inputs** must be a power of two -- input ports can have their `ARVALID` tied to `0` if not used. All input ports share the same parameters.

The **address width** defines the address span that can be accessed through the memory system, which will be `2 ^ (address width)`. Use the smallest possible value to minimize the width of the cache line tags and thus save FPGA resources.

The memory system can return responses out-of-order. If the AXI masters connected to the inputs support out-of-order responses, the **ID width** defines the width of the `ARID` and `RID` AXI signals. Since each outstanding read from the same port needs a different ID, the maximum number of outstanding reads will be `2 ^ (ID width)`.

For AXI masters that require in-order responses, it is possible to instantiate **reorder buffers** (ROBs) in front of each input. In this case, the **depth** of the reorder buffer defines the maximum number of outstanding reads from each input port. Input ports will still have `ARID` and `RID` signals but will be dangling and can be disregarded.

Increasing the ID width or using deeper ROBs increases resources but also the effectiveness of the memory system by increasing the probability to merge requests to the same wide block returned from memory. Note there is no advantage in using a ROB depth larger than the number of outstanding reads that the AXI master can supply.

# Number of banks
The number of requests and responses that the memory system can ideally sustain corresponds to the **number of banks**. For optimal performance, it should be matched to the number of inputs and to the throughput that each input can sustain. For example, if inputs can sustain one request and one response per cycle, the number of banks should be at least equal to the number of inputs. Note that, in practice, the average number of requests and responses per cycle will be lower than the number of banks due to crossbar collisions and to response handling.

# Cache
Caches are n-way set-associative; the width of cache lines corresponds to the data width of the external memory interface. The cache can be made **blocking** by ticking the corresponding check box.

The cache is optional: if the cache is disabled, data returned from memory will be used to serve the respective primary and secondary misses and then will be discarded.

# Misc
**Max Burst Length** controls the maximum burst length on the output port; setting it to 1 generates a [miss-optimized nonblocking cache](https://github.com/m-asiatici/MSHR-rich) instead of a DynaBurst module.

**Data Buffer Depth**, valid only on DynaBurst architectures (with Max Burst Length greater than one), controls the depth of the data buffer. The data buffer is always implemented with BRAMs except when the depth is 32 where LUTRAM is used instead.

# Miss Handling Architecture (MHA)
If **Blocking cache** is disabled, the number of miss status holding registers (MSHR) and subentries can be configured here.

If **Associative MHA** is enabled, MSHRs will be stored in registers and each MSHR will get a fixed number of subentries. The MHA will stall whenever it runs out of MSHRs or one MSHR runs out of subentries.

If **Associative MHA** is disabled, MSHRs will be stored in hash tables. If **Cuckoo hashing** is disabled, all hash tables will use the same hash function, similarly to a set-associative cache; otherwise, cuckoo hashing will be used.

If **Enable linked list** is disabled, the MHA will stall as soon as an MSHR needs more than one row of subentries.

# External Memory
**Number of Outputs** defines the number of output ports towards the external memory controller. Since requests can be sent out from any port, all ports should share the same address space (as is the case, for example, for the PS HP ports of the Xilinx Zynq-7000 SoCs).

Output **address width** should be greater than or equal to the address width of the input ports. **Address Offset** can be used to add a constant address offset to the addresses that have been received from the inputs before sending them to memory. It can be useful if the memory is mapped to an address range that does not start at address 0. The flow that generates the Vivado project and the SDK C code uses this address as a base address for the SpMV vector, which is the memory region that is accessed irregularly behind our memory system.

**ID Width** is the width of `ARID` and `RID` on the output port. Currently, they will be always tied to 0 as the memory system expects the external memory to respond in-order. Get in touch with us if you want to test our experimental out-of-order memory interface.

**Max Outstanding Requests** controls the maximum number of outstanding reads on the output port. For optimal performance, it should be greater than or equal to the external memory latency in cycles.