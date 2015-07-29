```

   
```
# MOSTLY DONE
## 1 Tests:
- [x] discover and run tests in one command  
done: added test.bat  
help: hangs with doctest (see https://github.com/epogrebnyak/make-xls-model/issues/12)
- [x] use pytest for extended testing
- [x] show test coverage (doctest and pytest)
done: coverage.py, but shows high (80-100%) coverage
- [x] more tests from data_source.py
- [ ] to use in new functions 

## 2 Module structure:

- [ ] write more docstrings
- [x] rearrange code to have fewer modules  
done: now 3 files make_xl_model, formula_parser, iterate_in_array
- [x] rename config.py  
done: now globals.py
- [x] depreciate sympy

## 5 Eq preparser:
- [x] symplify equation dicts
- [x] merge preparser with eq parser
- [ ] only current period vars must be allowed on left side. Valid: "x(t)= x(t-1)". Not Valid: "x(t+1) = x(t)"  
done: specified test to pass  
pending: fill issue
- [x] add #comments to equations 
- [x] no '=' -> not a formula

## 1 Vaidation:
- [x] may need to check for continuity of years labels
complete: added check for label continuity
```

   
```
# TODO:
## 3 Update model behaviour:
- [ ] read inputs from sheet
- [ ] write results to model sheet
done: atted to text interface 
- [ ] define calculable cells on model
- [ ] add is_forecast row

## 6 *ar* layout
- [ ] add more columns in *ar* to the left of label columns, use functions like 
    foo(var_label) to populate these column
- [ ] eats cyrillic var descriptions
- [ ] read labels for varibales
- [ ] add empty rows before *label* in ar

```

   
```
# NOT TODO
-----------------------
## 2 Documentation:
- [ ] sphinx

-----------------------
## 3 Excel IO:
- [ ] add a button to run models 
- [ ] make Win32 exe file
- [ ] alternative file output without Excel 

## 4 VE/requirements:
- [ ] virtual env
- [ ] requirements.txt (mentioned in readme.txt)

-----------------------
## 4 Excel 'model' sheet
- [ ] delete everything on 'model' sheet before writing to it 
- [ ] OR delete and create sheet 'model'

Issue filled: https://github.com/epogrebnyak/make-xls-model/issues/13
