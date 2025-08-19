# DPA and SPA

DPA and SPA are side channel attack. Side channel attacks make use of unintended signals in the regular operation performs to derivate what the operation is doing. A well known example of that is measuring the power consumption during a crypto operations to learn more about it.

# Differential power analysis 101

This content is based on what I learned from reading the dpa book linked bellow.

Devices consume power and this power depends on what the device is doing and the technology used to perform the operations. For computers chip based on the CMOS design principle the consumption peak is the biggest when a state change occur and the lowest when no changes occur. The production technology has a big impact on the speed at witch the changes occur and how many static v.s. dynamic current is being drawn. Still it is generally accepted that it should be possible to detect state changes in the chip by measuring the power consumption. These state changes will not tell if a 0 became 1 or a 1 became 0 they just will be a measure of the amount of state change that happened. It might also be possible to detect more detailed state changes but the current model works quite well.

A common way of talking about these changes us using the hamming weight as a measure (the amount of bits one needs to flip to produce the desired state change e.g. 111100 and 111111 have a distance of 2 because the last bit bits need to be flipped to allow 111100 to become 11111.

It is not directly possible to measure the state changes when for instance measuring the power consumption outside of the chip. This is because traces between where we measures and the location where the bit changes happen acts as a filter (capacitance and resistances) and we can therefore not really "see" bit flips. Because of that when doing DPA most tools will focus on trying to measure the power consumption during a clock cycle and define attack strategies based on that.

# Crypto and DPA

Crypto algorithms in use today (AES/RSA) have been proven quite safe in terms of algorithms e.g. with what we currently know it is not possible to (brute force) attack the current algorithms(their algorithmic complexity is high enough) if the implementation is safe. Still the type of attacks used against algorithms when doing DPA or SPA is of a different kind. Side channel attack on crypto take advantage of being able
to get different information about the operation: the Time it takes, finding data dependent operation (modular exponentiation) or the in between results of an operation (for example after the first or last round of AES).

# Far field


https://www.youtube.com/watch?v=K7wqwOzD1Yw
https://www.youtube.com/watch?v=cs08QSIbp-A


# Resources

* [Wikipedia entry on power analysis](https://en.wikipedia.org/wiki/Power_analysis)
* [Noobs 2 side channel attacks](http://www.cryptofails.com/post/70097430253/crypto-noobs-2-side-channel-attacks)
* [Riscure open source side channel tool](https://github.com/Riscure/Jlsca Riscure open source side channel toolkit)
* [very nice jlsca-tutorials on doing DPA on the riscure challenge board](https://github.com/ikizhvatov/jlsca-tutorials/blob/master/rhme2-escalate.ipynb) Capturing done using the ChipWhisperere
* https://reassure.eu/
  * https://reassure.eu/ressources/
    * [GILES, a side-channel and fault injection emulator](https://github.com/sca-research/GILES)
    * [ELMO, a side-channel emulator](https://github.com/bristol-sca/ELMO)
https://cryptography.gmu.edu/fobos/
https://cryptography.gmu.edu/documentation/fobos3/tvgen/dut_protocol.html

# Books/documents
[ENHANCING ELECTROMAGNETIC SIDE-CHANNEL ANALYSIS IN AN OPERATIONAL ENVIRONMENT](http://www.dtic.mil/dtic/tr/fulltext/u2/a589268.pdf)
* [Differential Power Analysis](http://www.cse.msstate.edu/~ramkumar/DPA.pdf)
* [dpabook](http://dpabook.iaik.tugraz.at/)

