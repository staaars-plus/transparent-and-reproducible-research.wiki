## Troubleshooting

1. > My stata kernel starts, but it keeps dying! What do I do?

This may be due to the stata path not being defined. There will be a file called ```.stata_kernel.conf``` in your home directory:

For Windows Users: C:/Users/\<your username\>

For Linux: /home/\<your username\>

For Mac: /Users/\<your username\>

Inside the ```.stata_kernel.conf```, you will find a variable called ```stata_path```. Write, as a string, the location of the Stata executable you are using. An example would be:

```
stata_path = "C:\Users\<your username>\Stata 15\Stata15-se.exe"
```

It should now be working!



2. > My stata kernel doesn't start and the the console states `
AttributeError: 'StataSession' object has no attribute 'stata'`

That is recent bug that has been squashed (see issue [here](https://github.com/kylebarron/stata_kernel/issues/281). Try upgrading the stata kernel: `

```
pip install stata_kernel --upgrade
```
