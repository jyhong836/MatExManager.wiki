This class provide static methods to return `ModelParam` objects which enclose the whole parameter space for model selection. A simple demo:
```matlab
function [ modelParam ] = svm_rbf ( options )
    % Create a ModelParam with parameter space. Format: {'name', range, 'name', range, ...}
	modelParam = ModelParam({'C', power(10, -4:5), ... 
	                         'gam', power(10, 0:-1:-4)}); 
end
```
where we yield two parameter spaces named `C` and `gam`.