This class provides sets of preprocessors for feature extraction, kernel computing and etc. An example computing kernel matrixes:
```matlab
function newdata = kernel_preprocessor (data)
% cell array of data vectors -> kernel matrix.
	% Kernel function handler
	ker_fh = @(x1, x2) exp(-gam* sum((x1 - x2).^2));

	% compute kernel
	[ newdata.X, newdata.test_X, newdata.Y, newdata.test_Y ] = ...
		compute_kernel ( ker_fh, data );
end
```
It is noticable that you have to make the data `newdata.X` as a cell array or a struct containing a kernel matrix. This is because the experiment manager can only make cross-validation partition available for these two formats.
