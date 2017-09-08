# Running the task

Before the task is ran, its specification must be posted to blockchain. We assume that the specification is the hash of the initial state of the VM (`start_state`). It is calculated from the following fields:
* `code`: Merkle root of the op code array.
* `stack`: Merkle root of the stack.
* `break_stack1` and `break_stack2`: Merkle roots of the control stack.
* `call_stack`: Merkle root of the function call stack.
* `globals`: WebAssembly global variables.
* `pc`: Program counter.
* `stack_ptr`: Pointer to the top of the stack.
* `break_ptr`: Pointer to the top of the control stack.
* `call_ptr`: Pointer to the top of the call stack.
* `memsize`: Size of the memory.

https://github.com/mrsmkl/spec/blob/master/interpreter/merkle/mrun.ml#L8

The prover will then run the task with off-line interpreter and post the hash of the end state and the number of steps
the computation took. (There will have to be a flag in the VM to tell that the execution has ended or something).

# Challenging the output of the task

If a verifier disagrees with the output, it can post a challenge using contract https://github.com/mrsmkl/spec/blob/master/solidity/interactive.sol

It has the following fields:
* `start_state`: specification of the task.
* `end_state`: the posted result of the computation task.
* `steps`: steps taken in the computation.
* `prover`: address of the prover who claims that the end result of computing from `start_state` is `end_state`.
* `challenger`: address of the challenger that disagrees with the `end_state`
* `next`: tells whose turn it is to make a move next. Can only be `prover` or `challenger`.
* `clock` and `timeout`: if the player whose turn is next hasn't performed the step after `timeout` blocks, that player will lose.
* `idx1`: Last known step that both players agree.
* `idx2`: First known step where bot players disagree.
* `proof[i]`: Perhaps should be called states, these are the hashes of the VM after `i` steps. If there is no hash, it means that it has not been posted to the blockchain yet.

If it is the provers turn, it will use the `report` method to post a hash of a state between `idx1` and `idx2`. For example if binary search is used, this will be hash of state `idx1 + (idx2-idx1)/2` (check formula).

If it is the challengers turn, in binary search it will tell if it agrees or disagrees with the state that prover posted previously.

Eventually if the players do not give up, they will find the first state where they disagree (in `idx2`). Then `proof[idx1]` will have the last state where they agree (`idx2 == idx1+1`). The prover will then have to show that when one instruction is ran in the state with hash `proof[idx1]` then the resulting state is `proof[idx2]`. To make the checking more easy, each step is divided into several "phases", so next the prover will post all the intermediate states between `proof[idx1]` and `proof[idx2]`.

# Checking single instruction

https://github.com/mrsmkl/spec/blob/master/solidity/instruction.sol

## Phases

## Merkle proofs

