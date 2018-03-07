### DataProvider

A class to provide data. You need to create a subclass of `DataProvider` and implement all abstract methods. See [data provider demo](https://github.com/jyhong836/MatExManager/blob/master/demos/DemoDataProvider.m).
```matlab
function loaded = load_from_file (DP)
% Load from file and return data in struct 'loaded'.
% You can customize the function to adapt your file format.
  ...
end

function [X, test_X, Y, test_Y] = process_data (DP, ds)
% You can customize the function to adapt your data format.
% For example, you can slice the data dimension.
  ...
end
```