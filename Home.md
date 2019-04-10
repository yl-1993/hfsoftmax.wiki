## Pretrained Models

| Model | LFW | CFP-FP | AgeDB-30 |
| ----- |:---:|:------:|:--------:|
|[resnet50](https://drive.google.com/open?id=1C-EdaZGbt7pWqkEK6Rh6xZ3GdxkKB9M5)|0.9927(0.0033)|0.9149(0.0163)|0.9415(0.0187)|

## FAQ
**Q**: "An MPI process has executed an operation involving a call to the "fork()" system call to create a child process."

**A**: The warning indicates your OpenMPI library probably doesn't support threads. You can set `workers=0` or compile with the Intel MPI or MPICH libraries.
