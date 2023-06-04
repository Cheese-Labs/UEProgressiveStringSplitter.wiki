## 1. Create an instance of Progressive String Splitter

Call the function `CreateSplitter` and promote the returned value to a variable.

The String Splitter is stateful. The processed strings are recorded internally so they won't be processed again.

Call the function `ResetSplitter` to ensure the splitter is in an initial state.

## 2. Use the Progressive String Splitter functions

We offer 3 splitter functions:

* `SplitLatin`: Split Progressive Strings in Latin languages (e.g. English, French, etc.) to sentences;
* `SplitCJK`: Split Progressive Strings in Chinese, Japanese, or Korean, to sentences;
* `Split`: Split Progressive Strings with automated language detection.

All 3 functions above are stateful. You should pass an instance of the Progressive String Splitter created in step 1.

Splitter functions should return an array of `String`. If the array was not empty, you got a full sentence. If the array was empty, means the current progressive string did not contain a full sentence.

The returned array usually contains zero or one element for a typical progressive string. But for some rare cases, it may contain multiple elements (sentences). You should use a for each loop to collect every element of the returned string.

If a sentence is returned, it will be recorded internally, and all processed prefix strings will be removed from input strings. This means you can directly use progressive strings (returned from ChatGPT or so) as the input of `Split` functions.

## 3. Wind up the string splitter

Once you received the finish or complete message of progressive strings, the `WindUp` function should be called with the final string. The `WindUp` function flushes all received but not returned strings to a sentence, and reset the splitter to its initial state. For a typical progressive string end with a punctuation, the `WindUp` usually returned an empty string. But you should always call the `WindUp` function to reset the splitter to its initial state so it can be used for subsequent strings.

## 4. Download the sample project

The sample project provides a simulated example of progressive strings. To check an example, go to the release page to download a binary release (for Windows 64-bit) and run it by yourself.

To check the blueprint for using this plugin, purchase the plugin and install to your engine, clone this project and enable the plugin. You can check Graph of DemoUI widget for an example use of this plugin.
 