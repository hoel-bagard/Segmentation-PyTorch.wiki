### Train the model

Once you have [the environment all set up](../wiki/Setting-up-the-environment) and your [two config files ready](../wiki/Config-files), training an AI is straight forward. Just run the following command: 
```
CUDA_VISIBLE_DEVICES=1 python train.py
```

Notes:\
The whole code folder will be copied in the checkpoint directory (if saving checkpoints), in order to always have code that goes with the checkpoints. This means that you should not put your virtualenv or checkpoint directory in the code folder.\


<p align="right">
    <a href="../wiki/Results">Next page</a>
</p>