### Detecting the files
-> minimize user input

<br>

search for the cpp files:
```python
cpp_list = glob.glob("./**/*.cpp", recursive=True)
```

search for the sample input and output testcases:
```python
input = glob.glob("./**/input*.txt", recursive=True)
output = glob.glob("./**/output*.txt", recursive=True)
```

<hr>

### Remove the existing .exe file generated
-> prevent the situation that the existing .exe file is used for the testing when there are errors in compiling.
```python
try :
  os.remove("mainCPP.exe")
except :
  pass
```

<hr>

--To be updated--