# DOING
-----------------------
## 1 Tests:

- [x] discover and run tests in one command  
done: added test.bat  
help: hangs with doctest (see https://github.com/epogrebnyak/make-xls-model/issues/12)
- [x] use pytest for extended testing
- [x] show test coverage (doctest and pytest)
done: coverage.py, but shows high (80-100%) coverage
- [ ] more tests from data_source.py
- [ ] to use in new functions 

-----------------------
## 4 Excel 'model' sheet
- [ ] delete everything on 'model' sheet before writing to it 
- [ ] OR delete and create sheet 'model'

Issue filled: https://github.com/epogrebnyak/make-xls-model/issues/13


# TODO:

-----------------------
## 2 Module structure:

- [ ] write more docstrings
- [ ] rearrange code to have fewer modules
- [x] rename config.py  
done: now globals.py
- [x] depreciate sympy

-----------------------
## 3 Update model behaviour:
- [ ] read inputs from sheet
- [ ] write results to model sheet
- [ ] define calculable cells on model
- [ ] add is_forecast row

-----------------------
## 5 Eq preparser:
- [ ] symplify equation dicts
- [ ] merge preparser with eq parser
- [ ] only current period vars must be allowed on left side. Valid: "x(t)= x(t-1)". Not Valid: "x(t+1) = x(t)"
- [ ] add #comments to equations 
- [ ] no '=' -> not a formula

-----------------------
## 6 *ar* layout
- [ ] add more columns in *ar* to the left of label columns, use functions like 
    foo(var_label) to populate these column
- [ ] eats cyrillic var descriptions
- [ ] add empty rows before *label* in ar

# NOT TODO
## 1 Vaidation:
- [ ] may need to check for continuity of years labels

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
- [ ] reuirements.txt