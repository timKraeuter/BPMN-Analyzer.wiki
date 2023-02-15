The following graph transformation rule implements `process termination` in Groove:

![Groove Rule to terminate processes without tokens](https://raw.githubusercontent.com/timKraeuter/Towards-behavioral-consistency-in-multi-modeling/main/artifacts/figures/wiki/Terminate.png)

The rule is called **Terminate** and is automatically added during graph grammar generation. The dashed red borders mark parts of negative application conditions, grey parts remain untouched, blue parts are deleted, and green parts are added.

Deleting all messages while terminating a process (see _forAll_ quantification) is a safeguard to avoid infinite state spaces.