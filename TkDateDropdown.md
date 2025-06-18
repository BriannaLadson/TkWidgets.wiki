# TkDateDropdown
A dropdown designed to let the user select a specific date.

![Date Dropdown Gif](https://github.com/user-attachments/assets/5e5c1596-b459-4f8f-aa12-7bc8c0dfa9e5)


***


## Creating a TkDateDropdown
To create a TkDateDropdown, you pass in a parent widget and any additional options.

`w = TkDateDropdown(parent, option)`


***

## TkDateDropdown Methods
* .get() : Returns the selected date from the dropdown.
* .set() : Sets the dropdown to a specific date. It must match the dropdown's date format.


***

## TkDateDropdown Options
* date_format : Sets the format of the date string that's returned with the .get method. Default format is "%Y/%m/%d".
* no_past_dates: Enables/disables past dates inside of the dropdown. Default value is False.
* min_year: The minimum year option that is available in the dropdown.
* max_year: The maximum year option that is available in the dropdown.


***
## Additional Resources
* [TkDateDropdown Video Tutorial](https://youtu.be/HNSufiw5q7Q?si=qQmBTLPafcCaYHIQ) 