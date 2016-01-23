#### Residuals

Because a linear regression model is not always appropriate for the data, you should assess the appropriateness of the model by defining residuals and examining residual plots.

The difference between the observed value of the dependent variable (y) and the predicted value (ŷ) is called the residual (e). Each data point has one residual.

Residual = Observed value - Predicted value 
e = y - ŷ

Both the sum and the mean of the residuals are equal to zero. That is, Σ e = 0 and e = 0.

Test (1) validate the sum & the mean of the residuals are equal to zero.  
#### Use the iris data to validate the residuals;
     
`attach(iris);`  
 take 'Sepal.Length' as Y, 'Sepal.Width' as X;  
`fit1 <- lm(Sepal.Length~Sepal.Width) ;`  
Place regression plot and residuals plot in the same frame.  
`par(mfrow=c(2,1));`  
`plot(Sepal.Width,Sepal.Length);`  
`curve(fit1$coefficients[1]+fit1$coefficients[2]*x,2,5,col="blue",add=TRUE);`  
`plot(fit1$residuals,col="RED");`  
`curve(x*mean(fit1$residuals),add=TRUE,col="blue");`  
`curve(x*sum(fit1$residuals),add=TRUE,col="yellow");`  

