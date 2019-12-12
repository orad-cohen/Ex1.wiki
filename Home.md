Welcome to the Ex1 wiki!

### Our project store Polynom and Monoms as complex functions, and draw them with as GUI.
## Basic functionality:
* Create complex functions composed of polynoms or monoms (see Polynom_able wiki below).
* Calculate such function value.
* Initialized a complex function from string (Example:Div(Plus(-1.0x^4+2.4x^2+3.10,0.1x^5-1.2x^1+5.00),-1.0x^4+2.4x^2+3.10))
* Initialized multiple functions from a file, they need to be separated by a new line.
* Save the list of functions into a file.
* Draw all functions initialized, using parameters entered directly or form json file.
Exmaple for uses are found in the test folder.







## Caution:
Our implementation doesn't support Simplifying complex function, such as
Div(x^2-4x+4,x-2) is actually x-2, but when we call our f(x) method at x=2, our implementation will return Double.Infinite instead of zero. this because our interface doesn't support such simplification.

[(Polynom_able readme)](https://github.com/orad-cohen/Ex1/blob/master/Documents/Ex0%20readme.docx)



