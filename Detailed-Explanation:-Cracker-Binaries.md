When Hashtopolis first was developed, it was only designed to work together with Hashcat to distribute tasks to multiple agents. In later development there was the wish to have the possibility to also be able to run it with other cracker software. For example if someone wants to distribute cracking with a very specific implemented algorithm.

Since version 0.5.0 now supports multiple cracker binaries which can be used in parallel on different tasks. So for every task you can select which binary should be used and the client cares about downloading this binary and use it for this task.

Beside the above mentioned requirement to have multiple binaries, it also offers to specify the exact version of the cracker binary to use. This means you can specify the exact version to run and to use the version which gives the best speed for the according hash type.

The only thing you have to make sure, is that the cracker binary version you want to use is compatible with the agent binary (e.g. the agent binary is aware about version specific flags/settings). For this, please consult the agent repository and check the readme for the specific agent binary.