## Splitting data
This project expects data to be split into a "Train" and a "Validation" folder. To do that, you can use the `split_train_val.py` script. First place all your data in a "Train" folder, then give the path to train folder (and optionally the split ratio) to the script and it will create the "Validation" folder and move a percentage of the train images there.

## Final dataset structure
<img src="https://user-images.githubusercontent.com/34478245/112122500-b1c1f100-8c03-11eb-8196-78d8fed73619.png" align="center"/>

The `classes.json` file is expected to contain all of the classes names, with one class per line. For example:

```
[
    {
        "name": "good",
        "color": [0,0,0]
    },
    {
        "name": "bad",
        "color": [255,0,0]
    }
]
```


<p align="right">
    <a href="../wiki/Training">Next page</a>
</p>