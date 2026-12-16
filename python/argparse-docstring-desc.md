If you create a script with a module level docstring, this can be used as the description by `argparse`.

```python
"""
This is what the script does. 

Some more detail on this script.
"""

parser = argparse.ArgumentParser(
    description=__doc__
)
parser.add_argument('input_file', default='input.txt',
    metavar='FILE', type = Path, 
    help='path to input file')
args = parser.parse_args()
```


