# Fuzzing

Fuzzing is the art of unexpected input engineering!

There are many tools to fuzz and generate input. The problem is that is is hard to determine how well the input works on your code.

# Coverage based Fuzzing

If you have access to the source code look no further and use coverage based Fuzzing. This allows very effective finding of problems in code.


# libFuzzer

libFuzzer works in process and works best on libraries.

get clang 5.0 and follow this tutorial
https://github.com/google/fuzzer-test-suite/blob/master/tutorial/libFuzzerTutorial.md

next this one
https://github.com/Dor1s/libfuzzer-workshop


# AFL

Afl is also really nice but more targetting file manipulation.

# Fuzzing embedded devices.

Fuzzing embedded devices is harder specially if you do not have the code or an effective way to determine the impact of your code.

http://honggfuzz.com/ looks promissing


# Resources

* https://fuzzing.info/papers/ nice collection of pappers on Fuzzing
* https://github.com/google/oss-fuzz
* http://angr.io/