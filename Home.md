# How to Use Progressive String Splitter for ChatGPT

## 1. Create an instance of Progressive String Splitter

Call the function `CreateSplitter` and promote the returned value to a variable:

<img width="472" alt="create_splitter" src="https://github.com/Cheese-Labs/UEProgressiveStringSplitter/assets/4627169/5053a833-b9e3-42c6-99b1-724f84d7ffe3">

The String Splitter is stateful. The processed strings are recorded internally so they won't be processed again.

Call the function `ResetSplitter` to ensure the splitter is in an initial state:

<img width="422" alt="reset_splitter" src="https://github.com/Cheese-Labs/UEProgressiveStringSplitter/assets/4627169/d3116b5c-22a0-46a9-bef5-af921ee90ddd">

## 2. Use the Progressive String Splitter functions

We offer 3 splitter functions:

* `SplitLatin`: Split Progressive Strings in Latin languages (e.g. English, French, etc.) to sentences;
* `SplitCJK`: Split Progressive Strings in Chinese, Japanese, or Korean, to sentences;
* `Split`: Split Progressive Strings with automated language detection.

All 3 functions above are stateful. You should pass an instance of the Progressive String Splitter created in step 1:

<img width="962" alt="split" src="https://github.com/Cheese-Labs/UEProgressiveStringSplitter/assets/4627169/779ef9fa-ead3-401c-860a-ae23164ad4fc">

Splitter functions should return an array of `String`. If the array was not empty, you got a full sentence. If the array was empty, means the current progressive string did not contain a full sentence.

The returned array usually contains zero or one element for a typical progressive string. But for some rare cases, it may contain multiple elements (sentences). You should use a for each loop to collect every element of the returned string.

If a sentence is returned, it will be recorded internally, and all processed prefix strings will be removed from input strings. This means you can directly use progressive strings (returned from ChatGPT or so) as the input of `Split` functions.

## 3. Wind up the string splitter

Once you received the finish or complete message of progressive strings, the `WindUp` function should be called with the final string:

<img width="961" alt="windup" src="https://github.com/Cheese-Labs/UEProgressiveStringSplitter/assets/4627169/c6d87132-81a7-40b9-b963-91e1ef924871">

The `WindUp` function flushes all received but not returned strings to a sentence, and reset the splitter to its initial state. For a typical progressive string end with a punctuation, the `WindUp` usually returned an empty string. But you should always call the `WindUp` function to reset the splitter to its initial state so it can be used for subsequent strings.

## 4. Download the sample project

<img width="1059" alt="project" src="https://github.com/Cheese-Labs/UEProgressiveStringSplitter/assets/4627169/b31fc848-8cb8-4d47-8741-6b41fb9696dc">

The sample project provides a simulated example of progressive strings. To check an example, go to the [release page](https://github.com/Cheese-Labs/UEProgressiveStringSplitter/releases) to download a binary release (for Windows 64-bit) and run it by yourself.

To check the blueprint for using this plugin, purchase the plugin and install to your engine, clone this project and enable the plugin. You can check Graph of DemoUI widget for an example use of this plugin.
 