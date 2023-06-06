## Detecting the files

search for the cpp files:
```
cpp_list = glob.glob("./**/*.cpp", recursive=True)
```

search for the sample input and output testcases:
```
input = glob.glob("./**/input*.txt", recursive=True)
output = glob.glob("./**/output*.txt", recursive=True)
```

<hr>

--To be updated--