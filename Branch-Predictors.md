A branch predictor module must implement three functions.

***

    void O3_CPU::initialize_branch_predictor()

This function is called when the core is initialized. You can use it to initialize elements of dynamic structures, such as `std::vector` or `std::map`.

***

    uint8_t O3_CPU::predict_branch(uint64_t ip, uint64_t predicted_target, uint8_t always_taken, uint8_t branch_type)

This function is called when a prediction is needed. The parameters passed are:

* ip: The instruction pointer of the branch
* predicted_target: The predicted target of the branch. This is passed directly from the branch target predictor module and may be incorrect.
* always_taken: A boolean value. This parameter will be nonzero if the branch target predictor determines that the branch is always taken.
* branch_type: One of the following
  * `BRANCH_DIRECT_JUMP`: Direct non-call, unconditional branches, whose target is encoded in the instruction
  * `BRANCH_INDIRECT`: Indirect non-call, unconditional branches, whose target is stored in a register
  * `BRANCH_CONDITIONAL`: A direct conditional branch
  * `BRANCH_DIRECT_CALL`: A call to a procedure whose target is encoded in the instruction
  * `BRANCH_INDIRECT_CALL`: A call to a procedure whose target is stored in a register
  * `BRANCH_RETURN`: A return to a calling procedure
  * `BRANCH_OTHER`: If the branch type cannot be determined

***

    void O3_CPU::last_branch_result(uint64_t ip, uint64_t branch_target, uint8_t taken, uint8_t branch_type)


This function is called when a branch is resolved. The parameters are the same as in the previous hook, except that the last three are guaranteed to be correct.