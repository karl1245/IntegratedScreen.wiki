Run test cases separately.Enter given commands into your command prompt. 
If it throws an error about java system path variable then heres
an instruction how to configure your java system path variable: https://bit.ly/2RwiWJd

Positive test cases:

mvnw -Dtest=BasicTest#testSaveWeatherKey test

mvnw -Dtest=BasicTest#testSaveVideoLink test

mvnw -Dtest=BasicTest#testPlayVideo test

Negative test cases:

mvnw -Dtest=BasicTest#testSaveVideoLink test

mvnw -Dtest=BasicTest#testSaveEmptyWeatherKey test