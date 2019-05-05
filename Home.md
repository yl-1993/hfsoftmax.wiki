## Pretrained Models

| Model | LFW | AgeDB-30 | CFP-FF | CFP-FP |
| ----- |:---:|:--------:|:------:|:------:|
|[resnet18-softmax]()|0.9900(0.0037)|0.9270(0.0211)|0.9851(0.0044)|0.8834(0.0178)|
|[resnet18-cosface]()|0.9892(0.0040)|0.9302(0.0127)|0.9871(0.0042)|0.8494(0.0173)|
|[resnet50-softmax](https://drive.google.com/open?id=1C-EdaZGbt7pWqkEK6Rh6xZ3GdxkKB9M5)|0.9927(0.0033)|0.9415(0.0187)|0.9926(0.0022)|0.9149(0.0163)|
|[resnet50-cosface]()|0.9947(0.0032)|0.9488(0.0128)|0.9919(0.0045)|0.9023(0.0124)|

## FAQ
**Q**: "An MPI process has executed an operation involving a call to the "fork()" system call to create a child process."

**A**: The warning indicates your OpenMPI library probably doesn't support threads. You can set `workers=0` or compile with the Intel MPI or MPICH libraries.
