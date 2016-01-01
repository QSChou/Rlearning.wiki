#### Below content is cited from the text book [Probability & Statistics for Engineers & Scientists 9th Edition]

In fitting a multiple linear regression model, particularly when the number of variables exceeds two, a knowledge of matrix theory can facilitate the mathematical manipulations considerably. Suppose that the experimenter has k independent variables x1, x2, . . . , xk and n observations y1, y2, . . . , yn, each of which can be expressed by the equation
yi = β0 + β1x1i + β2x2i + · · · + βkxki + i.
This model essentially represents n equations describing how the response values
are generated in the scientific process. Using matrix notation, we can write the
following equation:
General Linear
Model                   y = Xβ + e


If the matrix A is nonsingular, we can write the solution for the regression
coefficients as
                       b = A^−1g = (X'X)^−1X'y


*NON–SINGULAR MATRICES
DEFINITION. (Non–singular matrix) An n × n
A is called non–singular or invertible if there
exists an n × n matrix B such that
AB = In = BA.
Any matrix B with the above property is
called an inverse of A. If A does not have an
inverse, A is called singular.