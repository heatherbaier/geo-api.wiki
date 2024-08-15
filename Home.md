How to compile and deploy changes to the API:

```
cd package                                                       
zip -r ../lambda_function.zip . 
cd ..                                                            
zip lambda_function.zip lambda_function.py
```

Upload to AWS LambdaFunctionWithRDS code source.