This class implement two methods inside: `getNames` and `getModelByName`. Practically, you need to create a subclass of `ModelProvider` and implement all abstract methods. You can modify the file, [ModelProvider.m](/ModelProvider.m), to add your own models.

#### Example
We want to provide a model who uses SVM as classifier, process data into RBF-kernel matrix.

Easily, you can see the simple demo in [DemoModelProvider](/demos/DemoModelProvider.m) where all functions you need to modify is enclosed here. However, we recommend a more organized way to store these functions.

Step 1: define the string name of the model as `svm_rbf`.
```matlab
function names = getNames ()
    names =  {'svm_rbf', % SVM classifier with RBF kernel
    }; 
end
```

Step 2: provide the elements of the model.
```matlab
function [preprocessor, classifier, modelParam] = getModelByName ( name, options )
    switch name
        case 'svm_rbf'
            modelParam   = ModelParamProvider.svm_rbf(options);
            classifier   = @ClassifierProvider.svm;
            preprocessor = @PreprocessorProvider.kernel_preprocessor;
    end
end
```
The three outputs should be formatted as
+ `preprocessor` (function handler): `newdata = fun (data)` where struct `newdata` should contain three fields: `X`, `Y`, `test_X`, `test_Y` as training data&label, testing datta&label.
+ `classifier` (function handler): `[ W, test_err, train_err ] = fun (data)` where 
  - `data` is a struct with fields like: `data.X.K, data.Y, data.test_X.K, data.test_Y, data.options`;
  - `W` is model, e.g. matrix of classifier coeficients.
  - `test_err`, `train_err`: test/train error rate on the test set.
+ `modelParam` (`ModelParam` object): See [`ModelProvider`](#modelprovider) for how to generate a model parameter space easily.