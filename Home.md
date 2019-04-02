## Pretrained Models
[resnet50](https://drive.google.com/file/d/1lpISiMyhxzKaX886WJzPzLXDl94uFxtv/view?usp=sharing)

## FAQ
**Q**: "An MPI process has executed an operation involving a call to the "fork()" system call to create a child process."

**A**: The warning indicates your OpenMPI library probably doesn't support threads. You can set `workers=0` or compile with the Intel MPI or MPICH libraries.
