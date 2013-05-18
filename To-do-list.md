1. The file **config.php**: make an array instead of the bunch of variables.
2. The file **classes.php**: make a function which will check the session vaidity. Now the code which is responsible for it repeats many times in many files.
3. The file **readability.php**: fix the problem with the counting of syllables in some words of the french origin (like _phisique_).
4. Fix the problem: proper nouns are not detected as such when they are the first words in the sentence.
5. Make a localization file. Draw all the text from files into a separate array. The pluses are obvious. First off, it is more convenient to edit the interface texts, and the second, it will make the possible implementation of Russian easier.