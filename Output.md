Go to the compiler and type:
```
say :Hello, world!;
```
Then, press `Compile!`.
In the box below `Compile!` some JavaScript code should appear: it's the compiled code!
If you run it, a window should pop up saying `Hello, world!`.
That's the main output for Count.


Another way is via the console (press Ctrl+Shift+I or F12)
Now, in the compiler, type:
```
debug :debugging!;
```
After running the JavaScript, if you open the console in the compiler's tab and click the `console` tab, there should be a message saying `debugging!`

Any characters in between `:` and `;` make a string.

You can also join strings:
```
say (:Hello, ; + :world!;)
```
_Remember to use the parenthesis!_