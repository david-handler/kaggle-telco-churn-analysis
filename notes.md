## Initial readthrough

Excel file has a single tab; exported to .csv
Account length - number of days account has been open
Location data: state and area code
International: y/n
Voicemail and number of voicemails
Minutes, calls cost -> Can calculate average and median duration
    This is for 3 periods: Day, evening, night
    As well as international
CS call number:
Churn: y/n


358-1921: Not a real phone number or area code.
358 is not in use; available for geographic assignment according to NANP
Area codes, 3 digits and State do not match

3 area codes in total

## New features

Ratio of cost of international
Ignore time of day - how long are people calling in general
Ignore time of day - total cost
Ratio of call to spend value

Socio-economic breakdown of area

How many people per area

## Data cleaning and import

There are no nans or nulls in the dataset
No duplicate rows, no duplicate phone numbers
Area code column does not match phone number area code?
All area codes do not correspond to area codes of number.

## Manual steps

Check for correlation and remove multicoliniarity
How do we deal with an unbalanced dataset

-> SMOTE oversampling
-> Ensemble A/B models

-> Under-sample + update loss function to weight minority class

## Feature selection

## Initial Predictive Model

## Model Evaluation

scale_pos_weight = n_majority / n_minority
Reduced the false negative rate